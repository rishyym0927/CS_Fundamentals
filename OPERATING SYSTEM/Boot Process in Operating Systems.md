
The boot process is the sequence of steps that takes a computer from a powered-off state to a fully usable system. Since the CPU cannot directly load the operating system from disk, the boot process happens in multiple well-defined stages, where each stage loads the next one.

---

## 1. BIOS / UEFI (Firmware Stage)

When the computer is powered on, the CPU begins execution from a fixed memory location that contains firmware code known as **BIOS** (Basic Input/Output System) or **UEFI** (modern replacement for BIOS).

The firmware performs a **POST (Power-On Self Test)** to check basic hardware components such as RAM, keyboard, CPU, and storage devices. If hardware checks pass, the firmware determines the **boot device** based on the boot order configuration.

After selecting the boot device (HDD, SSD, USB, etc.), the firmware loads a small program called the **bootloader** into memory and transfers control to it.

At this point, the firmware’s role is finished.

---

## 2. Bootloader (e.g., GRUB)

The bootloader is a small program whose main job is to load the operating system kernel into memory.

A bootloader may support:
- Multiple operating systems
- Kernel selection
- Boot parameters

In Linux systems, a common bootloader is **GRUB**. The bootloader locates the kernel image on disk, loads it into RAM, sets up initial CPU state, and passes control to the kernel along with boot parameters.

The bootloader does **not** manage hardware or processes—it only prepares the system to start the OS.

---

## 3. Kernel Initialization

Once control is transferred, the **kernel** becomes the central authority of the system.

During kernel initialization, the kernel:
- Sets up memory management (paging, virtual memory)
- Initializes CPU scheduling and process management
- Detects and initializes hardware devices
- Mounts the root file system
- Initializes interrupt handling and system calls

After finishing initialization, the kernel creates the **first user-space process**, traditionally called `init` (or `systemd` in modern Linux systems). This process always has **PID 1**.

From this point onward, the system switches from kernel-controlled startup to user-space control.

---

## 4. Init / systemd (User Space Initialization)

The init system is responsible for starting all **system services** and background processes required for a usable system.

Examples include:
- Networking services
- Logging services
- Device managers
- Graphical display managers

Modern Linux systems use **systemd**, which starts services in parallel to speed up boot time.

Once all required services are running, the init system starts either:
- A **login shell** (for servers or terminal systems), or
- A **graphical user interface (GUI)** for desktop systems

At this stage, the system is fully booted and ready for user interaction.

---

## Why the Boot Process Is Designed This Way

The boot process is divided into stages because:
- The CPU cannot access disk directly at power-on
- Firmware is minimal and hardware-focused
- The bootloader bridges disk and OS
- The kernel handles core system management
- User space handles services and applications

---
<!-- Image reference removed: Pasted image 20260103233828.png (image not found in repository) -->