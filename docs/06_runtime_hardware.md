---
log:
2026-12-25: Added "Build on a cheap runtime, then move": compile tools on a CPU runtime and rent the larger one only to run them. Measured the CPU runtime's usage rate; the move itself has not been tested end to end yet.
2026-12-09: After merging upstream, `--timeout` is an idle limit (seconds without output; `0` = none), not a total; rewrote the long-job advice accordingly.
2026-12-09: Initial measurements of the hardware behind each runtime type (`examples/probe_hardware.py`), the allocation outcome of each, and how to run long jobs. Measured from a Colab account on the CLI branch that added `--assign-timeout`.
---

# Runtime Hardware and Long Jobs

## Why this matters
The accelerator choice also decides the host VM: its vCPUs and RAM. A CPU-bound job (compilers, simulators,
synthesis) gains nothing from the GPU or TPU itself, only from the host. The Colab UI does not show the host size,
so it was measured.

## Method
`examples/probe_hardware.py` prints `os.cpu_count()`, the scheduler affinity, `lscpu`, `/proc/meminfo`, the root
disk, `nvidia-smi` and the TPU device nodes. Each runtime type got one `colab run` (allocate, run, release), one at a
time, on 2026-12-09 between 22:32 and 22:54 (UTC+8). `colab sessions` showed no assignment left after each batch.

## Results

| Runtime (`colab run` flags) | vCPUs | CPU | RAM | Root disk | Accelerator | Allocation |
|---|---|---|---|---|---|---|
| CPU (none) | 2 | Intel Xeon @ 2.20 GHz (1 core × 2 threads) | 12.7 GiB | 226 GiB | — | OK |
| `--gpu T4` | 2 | Intel Xeon @ 2.00 GHz (1 core × 2 threads) | 12.7 GiB | 236 GiB | Tesla T4, 15360 MiB | OK |
| `--gpu L4` | — | — | — | — | — | `503 Service Unavailable` on the POST, twice |
| `--gpu G4` | — | — | — | — | — | `503 Service Unavailable` on the POST, twice |
| `--gpu A100` | — | — | — | — | — | `503 Service Unavailable` on the POST, twice |
| `--tpu v5e1` | 24 | AMD EPYC 7B13 (12 cores × 2 threads) | 47.0 GiB | 225 GiB | 1 TPU device | `ReadTimeout (read timeout=120)` twice with the default; OK with `--assign-timeout 600` (237 s for the whole run) |
| `--tpu v6e1` | — | — | — | — | — | `ReadTimeout (read timeout=120)` twice with the default; `502 Bad Gateway` after about 240 s with `--assign-timeout 600` |

All measured VMs ran Ubuntu 24.04 on x86_64, and none had a cgroup CPU limit (`cpu.max` = `max`).

Not measured: `--gpu H100` (greyed out in the UI for this account) and the UI's High-RAM option (the CLI has no flag
for it).

Reading the errors:
- `503 Service Unavailable` on the POST of `/tun/m/assign`: no machine of that type was free at the time. A missing
  entitlement is a `400` instead (`colab new` prints a friendly message for that).
- `ReadTimeout ... (read timeout=120)`: the HTTP session's default timeout, not the backend; raise it with
  `--assign-timeout` (docs/01_session_management.md, docs/05_run_command.md).
- `502 Bad Gateway` after a long wait: the backend gave up; retry later.

Takeaway: for CPU-bound work the v5e1 runtime's host (24 vCPUs, 47 GiB) is about twelve times the CPU runtime;
CPU and T4 runtimes have 2 vCPUs. Availability changes over time and by subscription tier, so measure again before
planning around a runtime.

## Build on a cheap runtime, then move
A job that first compiles tools and then runs them does not need the large runtime for the first part. Build on a CPU
runtime, keep the result as an archive on the local machine, and allocate the large runtime only when everything it
needs is ready to upload.

`colab usage` showed 0.08 compute units per hour for one CPU runtime (2026-12-25). The v5e1 rate was not measured:
run `colab usage` right after allocating it and multiply by the expected hours before starting the job.

### When it helps
- The build can overlap with other preparation (writing the job, checking inputs), so its slowness costs no waiting.
- The same tools are needed again: the archive is reusable, and later sessions skip the build.
- The large runtime is hard to get, so its time should go to the job itself.

It does not help when somebody is waiting for the result and the build is large: 2 vCPUs against 24 can take about
twelve times as long. Then build on the large runtime, or build the slow part there and the tools on the CPU runtime.

### Steps
```bash
# 1. Cheap runtime: build in the background, poll, then save the result locally.
colab new -s build
colab upload -s build src.tgz /content/src.tgz
colab exec -s build -f start_build.py     # unpacks, starts build.sh detached, returns at once
colab exec -s build -f poll.py            # repeat until the build reports that it finished
colab download -s build /content/tools.tar.zst tools.tar.zst
colab stop -s build

# 2. Large runtime: only once the job and its inputs are ready.
colab new -s run --tpu v5e1 --assign-timeout 600
colab usage                               # check the hourly rate first
colab upload -s run tools.tar.zst /content/tools.tar.zst
colab exec -s run -f start_job.py
colab download -s run /content/results.tgz results.tgz
colab stop -s run
colab sessions                            # nothing of yours should be left
```

`start_build.py` starts the script detached, so the build does not depend on the `colab exec` connection:

```python
import subprocess
subprocess.run(["tar", "-xzf", "/content/src.tgz", "-C", "/content"], check=True)
subprocess.Popen(["bash", "build.sh"], cwd="/content/job", stdout=open("/content/job/build.log", "w"),
                 stderr=subprocess.STDOUT, stdin=subprocess.DEVNULL, start_new_session=True)
```

### What must match between the two runtimes
- **OS**: both were Ubuntu 24.04 on x86_64 when measured. Compare `/etc/os-release` again before relying on it.
- **CPU**: the CPU runtime was Intel and v5e1 was AMD. Do not compile with `-march=native`; the binary may stop with an
  illegal instruction on the other one.
- **Path**: unpack to the same absolute path. Install prefixes and `rpath` entries are written into the binaries.
- **Shared libraries**: packages installed with `apt-get` are not in the archive. Install the runtime ones again on the
  second VM, and check with `ldd <binary>` that nothing is `not found`.
- **Content**: compare the archive's SHA-256 after each transfer, and run a short known test before the real job.

### Practical notes
- The CPU runtime has 12.7 GiB RAM. Large C++ files can exceed it with a high `make -j`; use `-j2`.
- Order the build so that the pieces needed first are finished first. If the job is ready before the build is, download
  what is done and build the rest on the large runtime.
- Give parallel or agent-run sessions their own state file with the global `--config <path>` option.
- `colab sessions` lists the whole account. A `[?]` row may belong to another project's `--config` file, so find out who
  started it before stopping it.

Status: used on 2026-12-25 to build Verilator and RTL simulators on a CPU runtime. Moving the result to v5e1 has not
been tested yet; update this section with the measured times and rate afterwards.

## Long jobs
- `--timeout` on `colab run` / `colab exec` is an idle limit, not a total: the run fails with `TimeoutError` when the
  kernel sends nothing for that many seconds (default 30; `0` means no limit; `src/colab_cli/runtime.py`). For a long
  job, print progress more often than `--timeout`, or set it above the longest silent stretch (a step that prints
  nothing for 20 minutes needs `--timeout 1800` or more). `--timeout 0` also works, but then a hung kernel is never
  detected.
- Print progress with `print(..., flush=True)`: output through a pipe or a non-interactive kernel is buffered, so
  progress would not reach the CLI until the end, and the idle limit would fire meanwhile.
- Before a long job, run a short probe (40–60 s, one line every 10 s with `flush=True`) with the `--timeout` you plan
  to use, and check that the lines arrive as they are printed (not all at the end) and nothing raises `TimeoutError`.
- While it runs, `colab status` or `colab sessions` shows the session; `colab stop` releases a wedged or unneeded
  runtime. For a TPU, add `--assign-timeout 600` so the allocation itself does not time out.
