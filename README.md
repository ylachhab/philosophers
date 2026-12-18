# Philosophers

A C implementation of the dining philosophers concurrency exercise.
The standard target uses threads and mutexes. The bonus target uses
processes and semaphores.

```sh
make -C philo
./philo/philo 5 800 200 200 3
```

The arguments are philosopher count, time to die, time to eat, time to
sleep, and an optional meal count. Times are in milliseconds. The
last argument lets a healthy simulation finish after every philosopher
has eaten the specified number of times. Build the separate process
variant with `make -C philo_bonus`.

The synchronization logic protects fork ownership and keeps concurrent
state changes and output coherent. [`philo`](philo) and
[`philo_bonus`](philo_bonus) contain the two implementations.
