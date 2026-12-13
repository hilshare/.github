# HILShare

[![Tested on HILShare](https://img.shields.io/badge/tested_on-HILShare-2457c5)](https://hilshare.dev)

Five dev boards on a Raspberry Pi 500 at my home, free for your GitHub Actions. Push your Rust, C
or C++ code, and a GitHub workflow runs it on each board. When the queue is empty, the results of
all five boards are on your commit in about 2 to 3 minutes. You don't need a board, a toolchain
or a secret.

New here? [hilshare.github.io](https://hilshare.github.io) is the quick tour: how to start, what
runs on the boards, and what doesn't.

![The Raspberry Pi 500, the USB hub and the five dev boards on my desk](boards.jpg)

If you are a hobbyist/student writing embedded code, a common cheap test is running it on emulation. What you _really_ want is to run on real hardware. But access to hardware takes money, time and other setup costs upfront.

For people who'd rather not deal with that, I figured heck, why don't I put five different boards on a Pi and open it to the world? Did I mention it's FREE?

I connected it to GitHub Actions so you can natively add it as a simple CI step in your pipelines. To the end user, the experience is the same as any other pipeline step - you define your tests and HILShare takes care of the rest. It queues your stuff on your desired list of boards, runs it, and gives you the pass/fail results directly on your pipeline. You can monitor the queue at [hilshare.dev](https://hilshare.dev).

Every run gives you a table like this one, with the time of each check on each board. These are
real figures from [the examples](https://github.com/hilshare/examples), in microseconds:

| Check | Nucleo-F411RE | Pico 2 | XIAO ESP32-C3 | nRF52840-DK | Nucleo-H753ZI |
|---|---:|---:|---:|---:|---:|
| Orientation from 400 IMU samples, x-io Fusion | 1,887 | 1,141 | 33,415 | 3,146 | 368 |
| Kalman filter, 200 steps, `adskalman` | 4,849 | 2,729 | 62,531 | 10,330 | 757 |
| A* path across a 64×64 grid map, plain Rust | 12,570 | 6,979 | 6,511 | 21,305 | 1,968 |

And here's how it shows up in your workflow run, from the template's one check:

![The HILShare step summary of a template run: all 5 boards passed, with the time of fibonacci on each board](step-summary.png)

Before you jump in: your app gets the CPU and memory of each board, but no GPIO or other
peripherals, so it's for compute code. Your GitHub account has to be at least 30 days old. And the
boards are open every day from 8 AM to 2 PM US Central time, while I'm home to keep an eye on them.

- Start from a template: open the [Rust template](https://github.com/hilshare/template-rust) or
  the [C++ template](https://github.com/hilshare/template-cpp) and hit "Use this template". Signed
  in already? Make your repo in one click:
  [Rust](https://github.com/new?template_name=template-rust&template_owner=hilshare) or
  [C and C++](https://github.com/new?template_name=template-cpp&template_owner=hilshare).
- [Six examples](https://github.com/hilshare/examples) on the five boards: sensor fusion, a Kalman
  filter and plain algorithms, in Rust and C++.
- [The GitHub Action](https://github.com/hilshare/action), with the exit codes and the limits.
- [The boards, live](https://hilshare.dev).
- [Show and tell](https://github.com/hilshare/show-and-tell): send what you made, and I pick five
  favorites each month.
- [Discussions](https://github.com/orgs/hilshare/discussions): ask in Q&A.

The boards: a Nucleo-F411RE, a Raspberry Pi Pico 2, a XIAO ESP32-C3, an nRF52840-DK and a
Nucleo-H753ZI. Each one runs [Tock](https://github.com/tock/tock), an embedded operating system
written in Rust. Tock keeps each app in its own memory with the memory protection hardware of the
chip. If your app crashes, only your app stops, and the board stays up for the next person.

The kernel on the boards is my own build of Tock, and its source isn't public yet. Opening it up
is next on my list, so you can read exactly what runs under your app.

Built and run by [Anmol Kathail](https://github.com/kmolan).
