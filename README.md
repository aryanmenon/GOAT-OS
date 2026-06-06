# GOAT-OS

A bootable x86 operating system built from scratch in C and x86 Assembly — no Linux, no libraries, no shortcuts.

Built to understand how computers actually work at the lowest level: from BIOS handoff through protected mode switching, interrupt handling, device drivers, and an interactive shell.

---

## What It Does

| Feature | Implementation |
|---|---|
| Bootloader | 512-byte x86 Assembly boot sector |
| Protected mode | GDT setup, CR0 flip, far jump pipeline flush |
| Kernel | Written in C, loaded at 0x1000 |
| Video driver | Direct VGA buffer access at 0xb8000 |
| Interrupt system | IDT with 256 entries, ISRs and IRQs |
| Timer | PIT driver via port I/O (IRQ0) |
| Keyboard | Scancode translation table (IRQ1) |
| Shell | Interactive command input and parsing |
| Memory allocator | Page-aligned bump allocator (kmalloc) |
| Debugging | GDB remote debugging via QEMU |

---

## Architecture
BIOS
└── Bootloader (boot/bootsect.asm)
├── Loads kernel from disk into 0x1000
├── Sets up GDT
├── Switches to 32-bit protected mode
└── Jumps to kernel entry point
└── Kernel (kernel/kernel.c)
├── IDT — 256 interrupt handlers
├── PIC remapping (IRQs 0-15 → 32-47)
├── Timer driver (cpu/timer.c)
├── Keyboard driver (drivers/keyboard.c)
├── Video driver (drivers/screen.c)
└── Shell (kernel/kernel.c)
---

## Build and Run

### Requirements

```bash
sudo apt install build-essential nasm qemu-system-x86 gdb
```

### Run

```bash
make
make run
```

### Debug with GDB

```bash
make debug
# In GDB:
# b kernel_main
# continue
# next
# print *video_memory
```

---

## Shell Commands

| Command | Result |
|---|---|
| `PAGE` | Allocate a 4KB page via kmalloc, print address |
| `END` | Halt the CPU |
| anything else | Echo back to screen |

---

## Key Design Decisions

**Why a bump allocator for kmalloc?**
A simple pointer-increment allocator is sufficient for early kernel boot allocation. No fragmentation complexity needed at this stage — the kernel allocates a handful of structures at boot and never frees them.

**Why identity-map the kernel at 0x1000?**
Keeps the bootloader at 0x7C00 (BIOS standard) and the kernel safely above it with room for the IVT and BIOS data area below. Clean separation of concerns.

**Why remap the PIC to IRQs 32-47?**
Default PIC mapping (IRQs 0-15) conflicts with CPU exception vectors 0-31. Remapping avoids ambiguity in the IDT — every interrupt number maps unambiguously to either a CPU exception or a hardware IRQ.

**Why pass registers_t as a pointer to interrupt handlers?**
The C ABI allows callees to modify stack contents. Passing the struct by value means the handler could corrupt the saved register state. Passing by pointer ensures the handler operates on the actual saved context.

---

## Project Structure
boot/        — bootloader, GDT, protected mode switch
cpu/         — IDT, ISRs, IRQs, ports, timer
drivers/     — keyboard, screen
kernel/      — kernel main, shell
libc/        — mem, string utilities
---

## What I Learned

Every OS concept became concrete instead of abstract:
- Memory addressing and segmentation from the CPU's perspective
- How the BIOS hands off control and what "booting" actually means
- Why protected mode exists and what the GDT actually does
- How interrupts propagate from hardware through the PIC to your handler
- Why calling conventions matter when the stack is all you have

---

## Resources

- [cfenollosa/os-tutorial](https://github.com/cfenollosa/os-tutorial)
- [OSDev Wiki](https://wiki.osdev.org)
- [Operating Systems: Three Easy Pieces](https://ostep.org)
- Intel x86 Software Developer Manual Vol 3
