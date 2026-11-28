<p align="center">
  <img src="assets/images/csapp3e-cover.jpg" alt="CMU 15-213 / 15-513: Introduction to Computer Systems (Fall 2015)" width="100%" />
</p>

<h1 align="center">CMU 15-213 / 15-513: Introduction to Computer Systems (Fall 2015)</h1>

<p align="center">
  Coursework, hands-on code examples, labs, and structured study notes for the CMU course <strong>15-213 / 15-513 Introduction to Computer Systems</strong> (CS:APP 3e).
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Book-CS:APP%203e-00599C?style=flat-square&logo=bookstack&logoColor=white" alt="CS:APP 3e" />
  <img src="https://img.shields.io/badge/Course-CMU-990000?style=flat-square" alt="CMU" />
  <img src="https://img.shields.io/badge/Language-C-A8B9CC?style=flat-square&logo=c&logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/Assembly-x86--64-6E4C13?style=flat-square" alt="x86-64 Assembly" />
  <img src="https://img.shields.io/badge/Tool-GDB-FF7F00?style=flat-square" alt="GDB" />
  <img src="https://img.shields.io/badge/Lab-Projects-3776AB?style=flat-square" alt="Lab Projects" />
  <img src="https://img.shields.io/badge/Status-In%20Progress-2ea44f?style=flat-square" alt="In Progress" />
</p>

---

## 📖 About This Repository

This repository contains my coursework, lab implementations, and study notes from CMU 15-213 / 15-513 (*Introduction to Computer Systems*, Fall 2015), pairing conceptual notes with runnable code and lab exercises for quick review of core systems mechanics, edge cases, and debugging workflows.

### Core Topics Covered

| Area | Key Topics |
| :--- | :--- |
| **Data & Architecture** | Bits, bytes, integer & floating-point representations, x86-64 machine-level programming, processor architecture, linking |
| **Performance & Memory** | Program optimization, memory hierarchy, cache, virtual memory, dynamic memory allocation |
| **Control & I/O** | Exceptional control flow, signals, system-level I/O, network & concurrent programming, synchronization |

---

## 🎬 Course Resources

Official course materials and lectures for CMU 15-213 / 15-513 (Fall 2015, *CS:APP 3e*):

- **Course Homepage:** [https://www.cs.cmu.edu/~213/](https://www.cs.cmu.edu/~213/)
- **Fall 2015 Schedule & Slides:** [http://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/schedule.html](http://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/schedule.html)
- **Bilibili Lecture Videos (subbed):** [https://www.bilibili.com/video/BV1iW411d7hd/](https://www.bilibili.com/video/BV1iW411d7hd/)

---

## 🛠️ Build & Run

Compile C programs on a Linux / x86-64 environment using `gcc` or `clang` (use `-Og` for debugging, or `-O1` / `-O2` when required by specific labs or lectures):

```bash
gcc -Og -Wall -Wextra main.c -o main
./main
```

---

## 📌 Disclaimer

This repository is for personal learning, note-taking, and code organization based on coursework from CMU 15-213 / 15-513 *Introduction to Computer Systems* (Fall 2015). All original course materials, lab specifications, and problem sets remain the property of their respective creators — Randal E. Bryant, David R. O'Hallaron, and Carnegie Mellon University.
