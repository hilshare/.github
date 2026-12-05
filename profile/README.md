# HILShare

[![Tested on HILShare](https://img.shields.io/badge/tested_on-HILShare-2457c5)](https://hilshare.dev)

Five dev boards on a Raspberry Pi 500 at my home, free for your CI. Push your Rust or C++ code, and
a GitHub workflow runs it on each board.

- Start from a template: [Rust](https://github.com/hilshare/template-rust) or
  [C++](https://github.com/hilshare/template-cpp).
- [Six examples](https://github.com/hilshare/examples), each with a real library, on the five boards.
- [The GitHub Action](https://github.com/hilshare/action), with the exit codes and the limits.
- [The boards, live](https://hilshare.dev).
- [Discussions](https://github.com/orgs/hilshare/discussions): show what you made in Show and tell,
  and ask in Q&A.

The boards: a Nucleo-F411RE, a Raspberry Pi Pico 2, a XIAO ESP32-C3, an nRF52840-DK and a
Nucleo-H753ZI. Each one runs [Tock](https://github.com/tock/tock), an embedded operating system
written in Rust. Tock isolates each app with hardware memory protection. Thus a bug in your app
stops only your app, and the board stays up.

![The Raspberry Pi 500, the USB hub and the five dev boards on my desk](boards.jpg)

If you are a hobbyist/student writing embedded code, a common cheap test is running it on emulation. What you _really_ want is to run on real hardware. But access to hardware takes money, time and other setup costs upfront. For people who'd rather not deal with that, I figured heck, why don't I put five different boards on a Pi and open it to the world? Did I mention it's FREE? I connected it to github actions so you can natively add it as a simple CI step in your pipelines. To the end user, the experience is the same as any other pipeline step - you define your tests and HILShare takes care of the rest. It queues your stuff on your desired list of boards, runs it, and gives you the pass/fail results directly on your pipeline. You can monitor the queue here: https://hilshare.dev/

Built and run by [Anmol Kathail](https://github.com/kmolan).
