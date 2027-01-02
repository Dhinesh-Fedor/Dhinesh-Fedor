<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img src="assets/hero-dark.svg" width="100%" alt="Hi, I'm Fedor. Dhinesh Kumar M, working towards systems engineering. A broken mirror shows a small house with a cat in its lit window, under the moon.">
</picture>

I study computer science. I'm quiet and curious, and I like the moon, the sound of rain, and violins. When something works, I want to know **how**, so I open it up and look.

I work mostly in **C, C++, Go and Python**, on systems programming, distributed systems and backend development.

### Things I took apart

<img src="assets/icon-sshm.svg" width="76" align="left" alt="">

**[sshm](https://github.com/Dhinesh-Fedor/Secure-SHM)** · C<br>**How do two programs share memory without trusting each other?** Fast messages over shared memory where each side can write only to its own part, and the kernel enforces it.

<br clear="left">

<img src="assets/icon-ipc.svg" width="76" align="left" alt="">

**[Low-Latency IPC](https://github.com/Dhinesh-Fedor/Low-Latency-IPC)** · C++<br>**What makes one system faster than another?** Sockets, mutex channels and ring buffers, timed against each other. The fastest averaged 2.05M round trips a second, with a median of 424 ns.

<br clear="left">

<img src="assets/icon-elf.svg" width="76" align="left" alt="">

**[TinyELF](https://github.com/Dhinesh-Fedor/TinyELF)** · C<br>**What actually happens when a program runs?** A minimal ELF64 loader that checks a static program, maps it into memory, builds its starting stack and runs it.

<br clear="left">

<img src="assets/icon-store.svg" width="76" align="left" alt="">

**[Key-Value Store](https://github.com/Dhinesh-Fedor/Key-Value-Store)** · C++<br>**How does a database remember?** An in-memory database that serves many clients at once, speaks the Redis protocol, expires keys and recovers after a crash.

<br clear="left">

<img src="assets/icon-cache.svg" width="76" align="left" alt="">

**[LAN Artifact Cache](https://github.com/Dhinesh-Fedor/LAN-Artifact-Cache)** · Go<br>**Why download a file again if the next computer has it?** Computers on a network find each other and share files, each checked by its SHA-256 hash.

<br clear="left">

<img src="assets/icon-nitro.svg" width="76" align="left" alt="">

**[NitroSense for Linux](https://github.com/Dhinesh-Fedor/NitroSense-Linux)** · C++<br>**Who controls the fans when there is no Windows?** Fan, power and keyboard light control for the Acer Nitro 5, with plain Wayland and Cairo.

<br clear="left">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/crack-light.svg">
  <img src="assets/crack-dark.svg" width="100%" alt="">
</picture>

### Where I live

<a href="https://github.com/Dhinesh-Fedor/Fedoraa-shell"><img src="assets/desktop.jpg" width="100%" alt="The Fedoraa desktop: a mirror on chains, rain, and a line of Russian poetry"></a>

<img src="assets/icon-fedoraa.svg" width="76" align="left" alt="">

**[Fedoraa](https://github.com/Dhinesh-Fedor/Fedoraa-shell)** is my own desktop for Arch Linux and Hyprland: a broken mirror, rain, a moon and a few lines of Russian poetry. It has its own [icons](https://github.com/Dhinesh-Fedor/Fedoraa-icons), [login screen](https://github.com/Dhinesh-Fedor/Fedoraa-sddm) and [configs](https://github.com/Dhinesh-Fedor/Fedoraa-configs). What I run on top of it is in my [dotfiles](https://github.com/Dhinesh-Fedor/dotfiles).

<br clear="left">

### Fixes I sent to others

Waiting for review at the moment.

- **SwayNotificationCenter**: [a crash when the popup window is hidden](https://github.com/ErikReider/SwayNotificationCenter/pull/798) and [a freeze when the song changes](https://github.com/ErikReider/SwayNotificationCenter/pull/797)
- **AMD skillgauge**: [runs that stopped on a character the console cannot show](https://github.com/amd/skillgauge/pull/87)
- **Qualcomm pytactl**: [configs that did not load because of numbers or punctuation in a comment](https://github.com/qualcomm/pytactl/pull/81)
- **Bosch doxysphinx**: [files left behind by clean](https://github.com/boschglobal/doxysphinx/pull/203) and [relative inputs with an output folder elsewhere](https://github.com/boschglobal/doxysphinx/pull/202)

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/crack-light.svg">
  <img src="assets/crack-dark.svg" width="100%" alt="">
</picture>

### The professional part

- **Published research:** *A lightweight hybrid CNN-transformer model for smoke removal in laparoscopic surgery images*. First author, with four co-authors. Frontiers in Artificial Intelligence, 2026
- **Smart India Hackathon 2025:** winning team in the college internal round, among more than 1,500 participants
- **Education:** Integrated M.Tech in Computer Science and Engineering (Business Analytics)
- **I also use:** Linux, POSIX, TCP/IP, epoll, SQL, CMake, Flask, PyTorch, TensorFlow
- **Still learning:** the Linux kernel, device drivers, CPUs, compilers and linking

**Want to work together?** [Write to me](mailto:dhineshkumar.m.work@gmail.com) or look at my [portfolio](https://dhinesh-fedor.github.io/portfolio-website/).

<p align="center"><i>Some things you understand by taking them apart.<br>Others, only by staying with them.</i></p>
