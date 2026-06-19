# 📟 emu8086 Assembly Laboratory Solutions

[![Assembly](https://img.shields.io/badge/Language-Assembly%20x86-blue.svg)](https://en.wikipedia.org/wiki/X86_assembly_language)
[![Platform](https://img.shields.io/badge/Emulator-emu8086-orange.svg)](https://emu8086-microprocessor-emulator.en.softonic.com/)
[![Course](https://img.shields.io/badge/Course-BIM303%20Microcomputers-green.svg)]()

This repository hosts low-level architectural solutions engineered for the **BIM303 Microcomputers** laboratory curriculum. The source code features complete standalone `.~asm` source modules targeting hardware emulation tasks, custom data processing pipeline design, and peripheral device controllers in the **emu8086** environment.

---

## 🌐 Language & Naming Conventions

> [!NOTE]
> Due to regional academic course requirements, portions of the code base—specifically internal jump labels, function names, and runtime variables (e.g., `BASLA`, `GIRIS_DONGUSU`, `kul_secim`)—are defined using **Turkish terminology**. However, the functional algorithm comments, architecture methodologies, and this documentation are maintained in standard global computing formats.

---

## 📂 Repository Layout

```plaintext
├── LAB1.~asm        # Iterative Fibonacci sequence calculation & memory tracking
├── LAB2.~asm        # Structural string cloning and stack-driven array inversion
├── LAB3.~asm        # Bidirectional string mapping via LODSB/MOVSB string primitives
├── LAB4.~asm        # Signed multiplication parsing & conditional state flag analysis
├── LAB5.~asm        # Procedure-driven string mirroring and TTY output via INT 10h
├── LAB6.~asm        # Dynamic lexical input filters & runtime string escape parsers
├── LAB7.~asm        # Hardware-mapped Rock-Paper-Scissors game engine matching external peripherals
└── README.md        # Comprehensive repository documentation
```

---

## 🛠️ Lab Implementations Highlight

### 🎮 LAB 7: Hardware-Mapped Rock, Paper, Scissors Game

A complete CLI game written entirely in x86 Assembly language. It features:

- Interactive player choice processing (`r`/`p`/`s`).
- Error handling mechanisms for invalid user keystrokes.
- Pseudo-random dynamic CPU selection modeling by reading the system clock via `INT 21h / AH=2Ch`.
- Hardware peripheral integration, passing real-time state scores directly onto external 7-Segment displays (Port `2030h`) and LCD matrices (Ports `2040h`/`2050h`).

### 🗂️ LAB 6: Lexical Filter Stream & Terminal Parsing

An advanced dynamic character processing sequence that captures real-time keystrokes asynchronously using `INT 21h / AH=07h`. Evaluates inputs on-the-fly, gracefully terminating application execution (`RET`) if the buffer reads the escape keyword sequence `close`. Otherwise, outputs an ordered comma-separated string stream.

### 🧮 LAB 4: Signed Multiplication & Flag Analysis

Focuses on multiplication tracking of signed immediate parameters using the `IMUL` instruction. Conditional branching flags (`JZ`, `JS`, `JNS`) are processed to dynamically generate status report configurations (`0000h` / `0FFFFh` / `0001h`) inside targeted memory regions.

---

## 🚀 How to Execute

1. Clone this repository locally:
   ```bash
   git clone [https://github.com/berkehansari/emu8086-lab-solutions.git](https://github.com/berkehansari/emu8086-lab-solutions.git)
   ```
2. Open any `.~asm` file inside the **emu8086** IDE environment.
3. Click the **Compile** button to parse the assembly directives.
4. Launch the **Emulator** dashboard and press **Run** to view live runtime environments and memory segment mutations.

---

⭐ **If this repository helps you navigate low-level x86 development, please consider giving it a star!**
