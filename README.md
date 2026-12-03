<div align="center">

# hey, I'm Vladimir 👋

*4th-year CTI student @ UPT · Web Software Engineer Intern @ Nokia · hardware tinkerer · co-author of a published paper*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mihai-vladimir-ghimpau-2062a9317/)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat&logo=github&logoColor=white)](https://vladimirtm.github.io/Personal-Website/)
[![Email](https://img.shields.io/badge/Gmail-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:vladimirghimpau@gmail.com)

</div>

---

I'm a fourth-year Computer and Information Technology student at **Politehnica University of Timișoara**, currently interning as a **Web Software Engineer at Nokia**. My work spans the full stack — from writing Verilog for custom CPUs and real-time firmware for STM32 to building web apps — and I like the projects that sit at the intersection of both worlds.

I co-authored a **paper** on real-time embedded drivers for MPU accelerometers, built a song-recognition system on an FPGA, and designed a 16-bit CPU from scratch complete with a SHA-256 mining core. When I'm not in the lab, I'm probably reading or figuring out what to build next.

---

## 🚀 Featured Projects

### 📟 [Parsecs_RT](https://github.com/VladimirTM/Parsecs_RT) — Layered Real-Time Communication Stack on STM32
Three **STM32F407** boards (one master, two slaves) talking over **I2C** with **FreeRTOS**. The layered PARSECS stack is ported from an SPI implementation, with DMA transfers, ACK/NACK framing, BER-encoded Get/Set/Call messages and slave hot-plug.

`C` `FreeRTOS` `STM32` `I2C` `DMA`

---

### 💊 [MedHaven](https://github.com/VladimirTM/MedHaven) — Medication Safety for Older Adults *(🥈 2nd place, UniHack 2026)*
Built in 48 hours with Mihnea-Florin Remețan for the Medical Renaissance track. A prototype that builds a medication list from photos of boxes and prescriptions, deterministically checks for interactions, duplicates and age-inappropriate drugs, and shares one record with the patient, family and GP.

`Swift` `SwiftUI` `Python` `FastAPI`

---

### 🥡 [Netrom-Eco-Meal](https://github.com/VladimirTM/Netrom-Eco-Meal) — Surplus Food Rescue Platform *(NetRom Summer Camp)*
A web app where food businesses sell surplus packages at a discount. Features three user roles, live stock updates, Stripe checkout, split group orders and QR pickup passes.

`React` `TypeScript` `ASP.NET Core` `SignalR` `Stripe`

---

### 🛒 [Netrom-Smart-Shopping-Assistant](https://github.com/VladimirTM/Netrom-Smart-Shopping-Assistant) — AI-Powered E-Commerce *(Liga AC Labs)*
A full-stack store with semantic product search, AI cart analysis and a ReAct-style agent for budget shopping. REST API with JWT and role-based authorization, plus a React SPA.

`C#` `ASP.NET Core` `EF Core` `PostgreSQL` `Semantic Kernel` `OpenAI` `React` `TypeScript`

---

### 🧠 [IAS-Overclockers-SoC](https://github.com/VladimirTM/IAS-Overclockers-SoC) — 16-bit CPU with Crypto Mining ASIP
A full **16-bit Von Neumann CPU** implemented in Verilog with a custom 56-instruction ISA, a Python-based assembler, and a SHA-256-inspired **MINE instruction** for hardware-accelerated cryptocurrency mining. Also ships with a complete Memory-Mapped I/O subsystem (keyboard, display, timer) and 524 passing tests across 24 module testbenches.

`Verilog` `Python` `Assembly` `Digital Design` `Make`

---

### 🎵 [ShazamFPGA](https://github.com/VladimirTM/ShazamFPGA) — Song Recognizer on FPGA
Built for the Digital Logic course — a Shazam-inspired **song fingerprinting and recognition system** running on an FPGA. Implements the Radix-2 butterfly FFT, builds spectrogram fingerprints, and matches against a database. A genuinely fun mix of signal processing and hardware design.

`Verilog` `Python` `SystemVerilog` `FPGA` `Signal Processing`

---

### 📡 [ProiectDSPLabs](https://github.com/VladimirTM/ProiectDSPLabs) — Real-Time MPU6050 Driver *(Published)*
An embedded driver stack for the **MPU6050 accelerometer/gyroscope** on ARM microcontrollers (LPC2148, LPC2294), designed for **predictable real-time response** in critical IoT applications. This work was co-authored and published in a peer-reviewed journal.

> 📄 *"Real-Time Communication Driver for MPU Accelerometer Using Predictable Non-Blocking"* — Stangaciu, Ghimpău, Sztanarec · [Computers, Materials & Continua, Vol. 85 No. 2 (2025)](https://www.techscience.com/cmc/v85n2/63847)

`C` `Embedded Systems` `ARM` `LPC2148` `LPC2294` `IoT`

---

### 🗺️ [TreasureHunt](https://github.com/VladimirTM/TreasureHunt) — OS Project: Multi-Process Treasure Hunt Manager
An **Operating Systems** course project built in C and Shell. Implements a full CLI-based treasure hunt management system backed by binary file storage and UNIX directory operations. Features a **Treasure Hub** interactive interface that forks a background monitor process, communicates with it via **pipes**, and collects results from multiple child processes running in parallel — one per hunt — for score aggregation. Covers forking, IPC, signals, symbolic links, and logging.

`C` `Shell` `UNIX` `Processes` `IPC` `Make`

---

### 📚 More
- [LFTC](https://github.com/VladimirTM/LFTC) — AtomC translator (Formal Languages and Compilers)
- [Sobi-Library](https://github.com/VladimirTM/Sobi-Library) — library manager with Node.js, Express, EJS and PostgreSQL
- [Personal-Website](https://github.com/VladimirTM/Personal-Website) — my [portfolio site](https://vladimirtm.github.io/Personal-Website/)
- [FTC Robot](https://github.com/VladimirTM/Program-Atestat-Ghimpau-Mihai-Vladimir) — led the software team in FTC 2021–2022 (Java)

---

## 🛠️ Tech Stack

<p align="left">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/c/c-original.svg" alt="C" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/cplusplus/cplusplus-original.svg" alt="C++" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/csharp/csharp-original.svg" alt="C#" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" alt="Java" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="JavaScript" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original.svg" alt="HTML5" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original.svg" alt="CSS3" width="40" height="40"/>
  <img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="Git" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" alt="Linux" width="40" height="40"/>
  <img src="https://cdn.worldvectorlogo.com/logos/arduino-1.svg" alt="Arduino" width="40" height="40"/>
  <img src="https://upload.wikimedia.org/wikipedia/commons/2/21/Matlab_Logo.png" alt="MATLAB" width="40" height="40"/>
</p>

**Also working with:** Verilog · SystemVerilog · STM32 · FreeRTOS · TypeScript · React · ASP.NET Core · Entity Framework Core · Blazor · Node.js · PostgreSQL · SQL · PowerBI · FPGA toolchains (Quartus, Icarus Verilog, GTKWave)

---

## 📊 GitHub Stats

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=vladimirtm&theme=dark&hide_border=false)](https://git.io/streak-stats)

<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=vladimirtm&theme=github_dark" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=vladimirtm&theme=github_dark" />

</div>

---

## 🏆 Highlights

- 🏢 **Web Software Engineer Intern @ Nokia** (Oct 2025 – present)
- 🥈 **2nd place at UniHack 2026** — MedHaven
- ☀️ **NetRom Summer Camp** (Jun – Jul 2026) — .NET program, EcoMeal
- 🔬 **DSPLabs Research** — co-authored a published paper on real-time embedded drivers
- 🅰️ **Liga AC Labs 2026** — Smart Shopping Assistant @ NetRom Software
- 🅿️ **Liga AC Labs 2025** — Smart Parking Systems @ Magna (Python image processing, Embedded C, Arduino)
- 🎓 **CTI-RO @ UPT** — Faculty of Automation and Computers (2023 – present)
- 🌍 **C1 English** (Cambridge Advanced) · **B1 French**
- 🗄️ **Oracle Database Design** certification

---

<div align="center">
  <i>I build things that are half hardware, half software, and fully overengineered. Let's connect.</i>
</div>
