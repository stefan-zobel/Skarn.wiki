**An actor web server in Skarn and five ways to do it in Python.** One acceptor, N workers, each connection handed to a
free worker. In Skarn with actors, in Python 3.14 with threads (with and without the GIL), subinterpreters, processes and
prefork. All of them are driven by the same load generator, in one run, and every answer is checked.

| Machine | Software | Load | Runs |
|---|---|---|---|
| Laptop, 6 cores / 12 threads | Windows · CPython 3.14.7, GIL and free-threading builds · Skarn Release build | 16 clients · 5 rounds · medians | 330 load runs · 0 failures |

## Summary

- **Skarn is ahead or level on every absolute measure, behind on none:** throughput, latency, time per request, start
  time, memory.
- **For CPU-bound requests** Skarn serves 2.0 to 2.7 times as many as the best Python contender at every worker count,
  with a lower p50 and p99. That is mostly the interpreter: one unit of work takes CPython 2.3 times as long.
- **For pure I/O** prefork draws level at four and six workers (±2.3 %). Elsewhere Skarn leads by 7 to 10 %.
- **Scaling is where Python comes closest:** subinterpreters reach 4.7× and free-threaded threads 4.4× on twelve
  workers, Skarn 5.4×. Threads with the GIL do not scale at all.
- **Isolation is expensive in Python:** twelve subinterpreters take 67 MB and 281 ms to the first answer, twelve Skarn
  actors 6 MB and 44 ms. Free-threading is cheap (15.5 MB, 76 ms), but its threads share memory.

| Key figure | Skarn | Python |
|---|--:|--:|
| requests/s, CPU-bound, 12 workers | **5,033** | 1,897 (subinterpreters, the best) |
| speed-up 1 → 12 workers, CPU-bound | **5.4×** | 4.7× subinterp · 4.4× free-threaded · 1.0× GIL |
| time per CPU-bound request, one worker | **1.07 ms** | 2.31 ms (the fastest) |
| private memory, 12 workers | **6.2 MB** | 15.5 MB free-threaded · 67 MB subinterp |
| start to first answer, 12 workers | **44 ms** | 76 ms free-threaded · 281 ms subinterp |

**Contents:** [CPU-bound](#part-1--cpu-bound-work8000) ·
[Pure I/O](#part-2--pure-io-) ·
[Time per request](#part-3--time-per-request) ·
[Start time and memory](#part-4--the-price-of-isolation-start-time-and-memory) ·
[Method](#method-why-the-comparison-is-fair)

## Part 1 · CPU-bound: `/work/8000`

Each request computes for about 1 ms (Skarn) or 2 ms (Python): the digit sum of all numbers from 1 to 8000, the same
loop statement for statement in both languages. More workers can compute more at once, provided the model allows real
parallelism.

![CPU-bound throughput by worker count](images/actor-server/cpu-throughput.svg)

![CPU-bound speed-up by worker count](images/actor-server/cpu-speedup.svg)

![CPU-bound latency at 12 workers](images/actor-server/cpu-latency-12.svg)

16 clients wait at the same time, so the latency includes the time spent in the queue. With one worker, that is 16
requests one after another.

- **Threads with the GIL stay at 1.0×** at every worker count, and their p99 grows with more threads (39 → 49 ms). The
  GIL lets only one thread run Python code at a time. This is where classic Python is really weak.
- **Without the GIL the same code scales 4.4×.** The subinterpreters scale best of the Python contenders (4.7×) and
  stayed 7 to 15 % ahead of free-threading in every round. Processes and prefork reach 4.3×.
- **Up to six workers the subinterpreters scale as well as Skarn** (3.3× against 3.1× at four); at twelve Skarn pulls
  ahead. The factor flatters the slower interpreter, though: accepting and handing over cost both about the same, and
  next to work that takes twice as long it weighs less.
- **In absolute terms Skarn is 2.0 to 2.7× ahead.** At twelve workers its p99 (4.7 ms) is below every Python
  contender's median.

<details>
<summary>All values: CPU-bound</summary>

| Contender | Workers | requests/s | min–max | speed-up | p50 ms | p95 ms | p99 ms |
|---|--:|--:|--:|--:|--:|--:|--:|
| **Skarn (actors)** | 0 | 1,050 | 899–1,114 | – | 15.2 | 16.0 | 17.0 |
| **Skarn (actors)** | 1 | 936 | 911–953 | 1.0× | 17.0 | 17.6 | 17.7 |
| **Skarn (actors)** | 2 | 1,743 | 1,576–1,854 | 1.9× | 9.1 | 9.6 | 9.9 |
| **Skarn (actors)** | 4 | 2,907 | 2,457–3,176 | 3.1× | 5.4 | 6.1 | 6.4 |
| **Skarn (actors)** | 6 | 3,614 | 3,139–4,136 | 3.9× | 4.3 | 5.3 | 5.7 |
| **Skarn (actors)** | 12 | 5,033 | 3,959–5,495 | 5.4× | 3.0 | 3.9 | 4.7 |
| Python subinterp | 1 | 406 | 395–413 | 1.0× | 39.2 | 41.6 | 42.2 |
| Python subinterp | 2 | 821 | 727–860 | 2.0× | 19.3 | 20.4 | 22.9 |
| Python subinterp | 4 | 1,347 | 1,118–1,449 | 3.3× | 11.7 | 13.5 | 14.4 |
| Python subinterp | 6 | 1,562 | 1,266–1,814 | 3.8× | 10.0 | 12.6 | 13.5 |
| Python subinterp | 12 | 1,897 | 1,446–2,120 | 4.7× | 7.8 | 10.7 | 13.7 |
| Python free-threaded | 0 | 412 | 396–432 | – | 38.6 | 39.7 | 41.3 |
| Python free-threaded | 1 | 385 | 369–401 | 1.0× | 41.3 | 43.1 | 44.1 |
| Python free-threaded | 2 | 763 | 678–791 | 2.0× | 20.7 | 22.1 | 24.8 |
| Python free-threaded | 4 | 1,204 | 1,033–1,371 | 3.1× | 13.0 | 15.4 | 17.1 |
| Python free-threaded | 6 | 1,399 | 1,136–1,567 | 3.6× | 11.1 | 13.7 | 14.8 |
| Python free-threaded | 12 | 1,704 | 1,352–1,882 | 4.4× | 9.1 | 11.5 | 12.9 |
| Python threads (GIL) | 0 | 436 | 426–461 | – | 36.4 | 37.2 | 37.7 |
| Python threads (GIL) | 1 | 425 | 414–437 | 1.0× | 37.6 | 39.1 | 39.5 |
| Python threads (GIL) | 2 | 425 | 418–439 | 1.0× | 37.5 | 40.1 | 41.1 |
| Python threads (GIL) | 4 | 429 | 425–438 | 1.0× | 37.0 | 42.0 | 46.4 |
| Python threads (GIL) | 6 | 425 | 423–435 | 1.0× | 37.2 | 44.2 | 49.3 |
| Python threads (GIL) | 12 | 424 | 347–435 | 1.0× | 37.3 | 43.8 | 48.2 |
| Python procs | 1 | 410 | 403–437 | 1.0× | 38.6 | 41.1 | 42.6 |
| Python procs | 2 | 796 | 708–855 | 1.9× | 19.8 | 22.1 | 23.2 |
| Python procs | 4 | 1,134 | 994–1,263 | 2.8× | 13.9 | 16.1 | 16.8 |
| Python procs | 6 | 1,345 | 1,137–1,529 | 3.3× | 11.8 | 13.6 | 14.3 |
| Python procs | 12 | 1,770 | 1,404–2,075 | 4.3× | 8.7 | 11.2 | 12.3 |
| Python prefork | 1 | 432 | 426–459 | 1.0× | 36.9 | 37.5 | 37.8 |
| Python prefork | 2 | 858 | 747–893 | 2.0× | 18.5 | 19.2 | 21.5 |
| Python prefork | 4 | 1,299 | 1,153–1,535 | 3.0× | 11.7 | 14.7 | 16.5 |
| Python prefork | 6 | 1,516 | 1,268–1,757 | 3.5× | 10.0 | 12.9 | 14.0 |
| Python prefork | 12 | 1,861 | 1,415–2,006 | 4.3× | 8.4 | 10.2 | 11.2 |

0 workers: the acceptor answers itself, without workers, as a baseline. Measured for Skarn and the two threads
contenders only.

</details>

## Part 2 · Pure I/O: `/`

Accept, read a line, answer, close. Almost nothing is computed here. The bottleneck is the connections themselves, the
hand-off to the worker, and the load generator running on the same machine. More workers therefore help little.

![Pure I/O throughput by worker count](images/actor-server/io-throughput.svg)

![Pure I/O speed-up by worker count](images/actor-server/io-speedup.svg)

![Pure I/O latency at 12 workers](images/actor-server/io-latency-12.svg)

- **For I/O Python is not weak.** Prefork, where every process accepts connections itself (as gunicorn does), is level
  with Skarn at four and six workers, at about 20,000 requests/s.
- **Free-threading is the best Python contender with one worker** (15,700 against Skarn's 16,700): the acceptor and
  the worker do not take turns. At four workers one slow round (10,800) pulls its median down.
- **Threads with the GIL keep up but stay between 12,300 and 14,100.** Handing each connection to another process
  halves the throughput (`procs`).

<details>
<summary>All values: pure I/O</summary>

| Contender | Workers | requests/s | min–max | speed-up | p50 ms | p95 ms | p99 ms |
|---|--:|--:|--:|--:|--:|--:|--:|
| **Skarn (actors)** | 0 | 14,852 | 13,784–16,287 | – | 1.0 | 1.4 | 1.7 |
| **Skarn (actors)** | 1 | 16,731 | 13,912–17,555 | 1.0× | 0.9 | 1.3 | 1.8 |
| **Skarn (actors)** | 2 | 19,889 | 15,382–21,037 | 1.2× | 0.7 | 1.0 | 1.5 |
| **Skarn (actors)** | 4 | 20,645 | 17,096–21,240 | 1.2× | 0.7 | 1.0 | 1.6 |
| **Skarn (actors)** | 6 | 19,511 | 16,980–21,331 | 1.2× | 0.7 | 1.1 | 1.7 |
| **Skarn (actors)** | 12 | 20,280 | 17,092–21,053 | 1.2× | 0.7 | 1.2 | 1.5 |
| Python subinterp | 1 | 11,257 | 8,071–12,327 | 1.0× | 1.3 | 2.0 | 2.2 |
| Python subinterp | 2 | 14,216 | 12,065–15,132 | 1.3× | 1.0 | 1.5 | 2.0 |
| Python subinterp | 4 | 15,392 | 12,743–15,746 | 1.4× | 1.0 | 1.4 | 2.0 |
| Python subinterp | 6 | 15,282 | 12,963–16,565 | 1.4× | 1.0 | 1.5 | 2.0 |
| Python subinterp | 12 | 14,996 | 8,602–16,100 | 1.3× | 1.0 | 1.3 | 1.9 |
| Python free-threaded | 0 | 14,514 | 9,150–14,890 | – | 1.0 | 1.3 | 1.6 |
| Python free-threaded | 1 | 15,682 | 13,011–15,838 | 1.0× | 0.9 | 1.3 | 1.7 |
| Python free-threaded | 2 | 16,947 | 13,630–17,702 | 1.1× | 0.9 | 1.1 | 1.9 |
| Python free-threaded | 4 | 14,643 | 10,808–17,444 | 0.9× | 1.0 | 1.4 | 1.9 |
| Python free-threaded | 6 | 16,342 | 13,696–17,128 | 1.0× | 0.9 | 1.2 | 1.6 |
| Python free-threaded | 12 | 16,882 | 13,545–17,164 | 1.1× | 0.9 | 1.2 | 1.9 |
| Python threads (GIL) | 0 | 14,213 | 11,846–14,648 | – | 1.1 | 1.3 | 1.5 |
| Python threads (GIL) | 1 | 12,320 | 10,684–12,700 | 1.0× | 1.2 | 1.7 | 2.1 |
| Python threads (GIL) | 2 | 13,389 | 11,539–14,352 | 1.1× | 1.1 | 1.4 | 1.7 |
| Python threads (GIL) | 4 | 13,766 | 11,553–14,369 | 1.1× | 1.1 | 1.4 | 1.7 |
| Python threads (GIL) | 6 | 14,056 | 11,769–14,367 | 1.1× | 1.1 | 1.4 | 1.9 |
| Python threads (GIL) | 12 | 13,624 | 11,655–14,249 | 1.1× | 1.1 | 1.5 | 1.9 |
| Python procs | 1 | 6,487 | 6,357–7,718 | 1.0× | 2.4 | 2.8 | 3.1 |
| Python procs | 2 | 9,771 | 8,404–10,711 | 1.5× | 1.6 | 2.0 | 2.3 |
| Python procs | 4 | 10,000 | 8,093–10,180 | 1.5× | 1.5 | 1.9 | 2.4 |
| Python procs | 6 | 9,550 | 8,376–10,115 | 1.5× | 1.6 | 2.0 | 2.6 |
| Python procs | 12 | 9,846 | 8,416–9,872 | 1.5× | 1.6 | 1.9 | 2.3 |
| Python prefork | 1 | 12,746 | 10,065–14,246 | 1.0× | 1.2 | 1.6 | 2.0 |
| Python prefork | 2 | 18,187 | 15,530–19,507 | 1.4× | 0.8 | 1.1 | 2.0 |
| Python prefork | 4 | 20,176 | 16,227–21,756 | 1.6× | 0.7 | 1.1 | 1.8 |
| Python prefork | 6 | 19,663 | 17,083–21,219 | 1.5× | 0.7 | 1.2 | 1.9 |
| Python prefork | 12 | 18,430 | 16,649–19,575 | 1.4× | 0.7 | 1.3 | 1.9 |

0 workers: the acceptor answers itself, without workers, as a baseline. Measured for Skarn and the two threads
contenders only.

</details>

## Part 3 · Time per request

With one worker that is busy all the time, 1 / throughput is the time a request occupies it, from accepting to closing.
Next to it is the pure computing time of `work(8000)` on one thread, without HTTP.

![Time per CPU-bound request with one worker](images/actor-server/time-per-request-cpu.svg)

The lighter part shows the pure computing time: Skarn 0.83 ms, CPython 1.90 ms, free-threaded 1.98 ms. The rest is HTTP
and hand-off: about 0.25 ms for Skarn and 0.4 to 0.6 ms for Python.

![Time per I/O request with one worker](images/actor-server/time-per-request-io.svg)

There is no work here. This is what accepting, handing over, reading, answering and closing cost. The hand-off to
another process costs the most.

## Part 4 · The price of isolation: start time and memory

This is where the cost of each model itself shows, independent of interpreter speed. A Skarn actor is a thread with its
own heap over a shared program image. A Python thread shares everything; a subinterpreter loads its modules itself, a
process loads everything.

![Start to first answer at 12 workers](images/actor-server/startup-12.svg)

| Start to first answer, ms | Skarn (.skbc) | Skarn (source) | subinterp | free-threaded | threads (GIL) | procs | prefork |
|---|--:|--:|--:|--:|--:|--:|--:|
| 1 worker | 12 | 54 | 100 | 80 | 76 | 150 | 148 |
| 12 workers | 12 | 44 | 281 | 76 | 78 | 212 | 212 |

![Private memory at 12 workers](images/actor-server/memory-12.svg)

Private pages, each counted once. The pale extension shows the RSS: for processes it counts the same libraries several
times and rises to 211 MB.

- **A subinterpreter costs about 5 MB and 17 ms.** Twelve take 67 MB and 0.28 s to the first answer, because, as in
  Skarn, all workers are created before the first `accept`. Twelve Skarn actors cost 6 MB and 44 ms.
- **Processes are heavier still:** 122 MB private, just over 0.2 s.
- **Threads are cheap, with or without the GIL:** 76 to 80 ms and 11 to 16 MB. Without the GIL they also compute in
  parallel, and that makes free-threading Python's best balance.
- **What free-threading costs is safety, not speed.** Its threads can change the same object at the same time, and
  guarding that is the programmer's job. Skarn's actors share nothing: a message is copied, and the checker keeps what
  cannot be copied out of messages.

## Method: why the comparison is fair

Python may look a little weak here, but not because of the way it was measured. Every Python variant therefore
got its best mechanism from the standard library.

- **The same client for everyone.** The load generator checks every answer, and for `/work` the exact value
  (`work 8000 = 136008`). So both sides provably compute the same thing.
- **The same architecture.** One acceptor, N workers, one request per connection. Free workers report to the acceptor,
  and it hands a connection only to a worker that has reported.
- **Free-threading on the same code.** Both threads contenders run the very same server. One runs on the GIL build of
  CPython 3.14.7, the other on the official free-threading build of the same version (`python-freethreaded`). The script
  checks that the GIL is really off at run time.
- **No queue that polls.** `concurrent.interpreters.Queue.get()` sleeps 10 ms whenever the queue is empty. That would
  have stalled every subinterpreter worker after every connection. The subinterpreters therefore talk over a local
  socket pair, which blocks in the operating system.
- **The fastest hand-off:** `socket.share()` between processes, not the slower pickling path.
- **Prefork as a variant of its own,** for the fair objection that a Python server would not pass sockets between
  processes.
- **The same start.** Every server announces its port right after `listen` and accepts at once. Only then does the
  first request go out. Otherwise, on Windows, a connect to a port that is not yet listening costs about 0.5 s.
- **One run, rotating order, medians.** All six contenders were measured in the same run. Every run starts with a short
  warm-up, the order of the contenders changes in each of the five rounds, and memory is measured in runs of its own,
  so sampling it does not slow the throughput runs.
- **Interpreter speed and scaling kept apart.** The speed-up relates each contender to its own 1-worker value, and
  `work(8000)` is timed alone on one thread.

**Not measured**

- **asyncio:** a single thread, like Skarn's `std::poll` loop, so not a comparison of actor models.
- **Other operating systems:** all numbers are from Windows.

The load generator runs on the same machine and shares the cores with the server; that holds for every contender alike.
Throughput values are medians of five rounds; the tables show the spread (min–max).

## Reproduce it

The code is in the repository:
[`demo/actor_server/`](https://github.com/stefan-zobel/Skarn/tree/feature/concurrency/demo/actor_server) (`server.skn`,
`loadgen.skn`) and
[`demo/actor_server/python/`](https://github.com/stefan-zobel/Skarn/tree/feature/concurrency/demo/actor_server/python)
(`server.py`, `workers.py`, `bench.py`). Its README explains how to run the benchmark. Absolute numbers depend on the
machine; compare the contenders within one run.
