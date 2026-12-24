# Philosophers — concurrent resource sharing

A C implementation of the dining philosophers problem from the 1337 / 42 Common Core. Each philosopher runs in a POSIX thread, shares forks with its neighbours and participates in a timed simulation monitored by a separate thread.

## What it demonstrates

- POSIX threads and mutex-based synchronization of shared state.
- Fork acquisition, timestamped events and starvation detection.
- Parsing numeric timing parameters, optional meal limits and the single-philosopher case.

## Build and run

Requirements: Linux/POSIX, a C compiler, GNU Make and pthread support.

```sh
cd philo
make re
./philo 5 800 200 200 3
```

Arguments: `number_of_philosophers time_to_die time_to_eat time_to_sleep [meals_per_philosopher]`. Timing is in milliseconds. Omit the last argument for an open-ended simulation; use Ctrl+C if necessary.

| Scenario | Example |
| --- | --- |
| Single philosopher | `./philo 1 800 200 200` |
| Bounded simulation | `./philo 5 800 200 200 3` |
| Tight timing | `./philo 2 310 200 100` |

These are useful test inputs, not guarantees of scheduling behaviour across different machines. Rebuild after editing with `make re`.

## Source tour

| File | Role |
| --- | --- |
| [philo.c](philo/philo.c) | Monitor, worker routines and lifecycle |
| [parsing.c](philo/parsing.c) | Validation, allocation and thread initialization |
| [time.c](philo/time.c) | Timekeeping and timing helpers |
| [helpers.c](philo/helpers.c) | Shared-resource and synchronization helpers |

**Author:** [Abderrahmane Habibi Ihlane](https://github.com/abdoihlane) · C · pthreads · Linux
