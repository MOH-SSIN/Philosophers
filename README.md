<div align="center">

# Philosophers

**The classic dining philosophers problem, solved in C with threads and mutexes.**

![Language](https://img.shields.io/badge/language-C-00599C?style=flat-square&logo=c&logoColor=white)
![School](https://img.shields.io/badge/42-1337-000000?style=flat-square)
![Concurrency](https://img.shields.io/badge/concurrency-pthreads%20%2B%20mutexes-blueviolet?style=flat-square)
![ThreadSanitizer](https://img.shields.io/badge/ThreadSanitizer-no%20warnings-4c1?style=flat-square)
![Flags](https://img.shields.io/badge/flags-Wall%20Wextra%20Werror-orange?style=flat-square)

[Overview](#overview) ·
[Getting started](#getting-started) ·
[Rules](#the-rules) ·
[Implementation](#implementation) ·
[Examples](#examples) ·
[Structure](#project-structure)

</div>

---

<div align="center">
  <img src="screenshots/timeline_ok.jpg" alt="Timeline of a simulation where nobody dies" width="100%">
  <br>
  <sub>A real run of <code>./philo 5 800 200 200 3</code>, drawn from the program's output.</sub>
</div>

## Overview

Several philosophers sit around a table. Each one alternates between **eating**, **sleeping** and **thinking**. To eat, a philosopher needs two forks, but there is only one fork between each pair of neighbors. If a philosopher waits too long without eating, they die.

The project is a hands-on introduction to **multithreading**: sharing resources between threads, avoiding data races and deadlocks, and keeping precise timing.

---

## Getting started

```sh
git clone https://github.com/MOH-SSIN/Philosophers.git
cd Philosophers/philo
make
./philo 5 800 200 200
```

| Rule | Description |
| --- | --- |
| `make` | Builds `philo` |
| `make clean` | Removes the object files |
| `make fclean` | Removes the object files and the executable |
| `make re` | Rebuilds everything |

### Usage

```sh
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_times_each_philosopher_must_eat]
```

| Argument | Meaning |
| --- | --- |
| `number_of_philosophers` | Number of philosophers, and also the number of forks |
| `time_to_die` (ms) | A philosopher dies if this time passes since the start of their last meal (or the start of the simulation) |
| `time_to_eat` (ms) | Time spent eating, holding two forks |
| `time_to_sleep` (ms) | Time spent sleeping |
| `number_of_times_each_philosopher_must_eat` | Optional. The simulation stops when every philosopher has eaten at least this many times |

Without the last argument, the simulation runs until a philosopher dies.

### Output

Every state change is printed with a timestamp in milliseconds since the start of the simulation:

```
timestamp_in_ms philosopher_id message
```

```
0 1 has taken a fork
0 1 has taken a fork
0 1 is eating
200 1 is sleeping
400 1 is thinking
```

Messages never overlap, and a death is announced within a few milliseconds of its real time.

### Input checks

The program prints `invalid arguments` and exits with status 1 when the number of arguments is wrong, or when a value is negative, not a number, or too large for an `int`.

---

## The rules

- Each philosopher is a thread, and there is one fork between each pair of neighbors.
- A philosopher eats only with **two forks**.
- Philosophers do not communicate and do not know when another one is about to die.
- A simulation must never deadlock, and the data must be protected from races.
- With a single philosopher, there is only one fork: they take it, wait, and die.

---

## Implementation

### Threads

| Thread | Role |
| --- | --- |
| **One per philosopher** | Loops on: take forks, eat, sleep, think |
| **One monitor** | Every millisecond, checks whether a philosopher has exceeded `time_to_die` and whether everyone has eaten enough, then stops the simulation |

### Mutexes

| Mutex | Protects |
| --- | --- |
| `forks[i]` | One per fork |
| `print_mutex` | The output, so lines do not mix |
| `last_meal_mutex` | The time of each philosopher's last meal, read by the monitor |
| `num_eat_mutex` | The remaining meal counter |
| `stop_mutex` | The flag that stops the simulation |

### Avoiding deadlocks

```mermaid
flowchart TD
    A["Philosopher starts"] --> B{"Even id?"}
    B -- yes --> C["Wait time_to_eat first<br/>so neighbors do not grab forks together"]
    B -- no --> D
    C --> D["Lock left fork, then right fork"]
    D --> E["Eat: update last meal, wait time_to_eat"]
    E --> F["Release both forks"]
    F --> G["Sleep, then think"]
    G --> H{"Simulation stopped?"}
    H -- no --> D
    H -- yes --> I["Exit the thread"]
```

Philosophers with an even id start after a delay of `time_to_eat`, so two neighbors never compete for the same forks at the very beginning. Before and after every blocking step, each thread checks the stop flag, which lets all threads exit cleanly as soon as someone dies or everyone has eaten enough.

### Precise timing

`ft_usleep` does not sleep for the whole duration in one call. It sleeps in slices of 100 microseconds and checks the clock each time, which keeps the delay accurate. Timestamps come from `gettimeofday`.

---

## Examples

### No one dies

`./philo 5 800 200 200 3`: with 800 ms to die and only 200 ms to eat, there is enough time for everyone. The two groups of philosophers take turns, and the simulation stops once everyone has eaten 3 times.

<div align="center">
  <img src="screenshots/timeline_ok.jpg" alt="Timeline of a simulation where nobody dies" width="100%">
</div>

### A philosopher dies

`./philo 4 310 200 100`: eating takes 200 ms, so only two philosophers can eat at a time. Philosopher 1 finishes at 200 ms, but the forks it needs are held by philosopher 2 until 400 ms. It cannot start another meal before its 310 ms limit and dies.

<div align="center">
  <img src="screenshots/timeline_die.jpg" alt="Timeline of a simulation where a philosopher dies" width="100%">
</div>

```
200 3 is sleeping
200 1 is sleeping
...
300 3 is thinking
300 1 is thinking
311 1 died
```

### Single philosopher

```sh
$ ./philo 1 800 200 200
0 1 has taken a fork
800 1 died
```

---

## Testing

The program was run under **ThreadSanitizer** on several scenarios (with and without the meal limit, with a death, and with a single philosopher). No data race was reported.

```sh
cc -Wall -Wextra -Werror -g -fsanitize=thread main.c src/*.c utils/*.c -o philo_tsan
./philo_tsan 5 800 200 200 3
```

---

## Project structure

```
Philosophers/
├── screenshots/              Images used in this README
└── philo/
    ├── Makefile
    ├── main.c                Entry point and thread joining
    ├── include/philo.h       Structures and prototypes
    ├── src/
    │   ├── ft_parsing_1.c        Argument validation
    │   ├── prepare_simulation.c  Allocation and initialization
    │   ├── lancer_simulation.c   Threads: philosophers and monitor
    │   ├── routine.c             Eat, sleep, think and display
    │   └── ft_free.c             Cleanup
    └── utils/                Time, atoi, output helpers
```

---

<div align="center">

Made by [**MOH-SSIN**](https://github.com/MOH-SSIN) · 1337 / 42 Network

</div>
