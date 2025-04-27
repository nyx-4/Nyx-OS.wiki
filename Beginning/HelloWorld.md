# Introduction
- **What**: We'll write a simple kernel for `32-bit x86` and boot the kernel.
- **Where**: We'll develop OS under UNIX-like OS such as Linux, Windows user can use WSL, MinGW, or Cygwin.
- **How**: We'll use existing technologies, rather than making our _Programming Language_, _Compiler_, _Bootloader_, etc.
- **Which**: We'll use `GNU Linker (ld)`, `GNU Assembler (as)`, `GNU Compiler Collection (gcc)`, `C++ Language`, `GRUB Bootloader`, and `ELF (as executables)`. And optionally `GNU Make (make)`, and `QEMU (qemu-system-i386)`.
- **Why Cross-Compiler**: We'll not be able to compile our OS without cross-compiler, because the default compiler produces code specifically for Linux, and our OS is not Linux (similar it may be).
- **Scope**: The kernel developed here is bare minimum, and will be extended further later on. For this simple case, we need three files, `boot.s`, `kernel.cpp`, `linker.ld`

## Booting the Operating System (`boot.s`)
- **What**: To boot the an OS, we need a bootloader. We'll write our own Bootloader someday, but for this part, we'll use `GRUB`.
- **Where**: It is the job of Bootloader to load the kernel at an appropirate place in Memory, so `GRUB` will handle that nicely for us. But it'll need some _Magic Number_ to properly handle control to our Kernel.
- **How**: To setup these global _Magic Number_, we'll need assembly as Stack is not setup and C++ need stack to setup for running. For _Bootstrap Assembly_ choose either [GNU Assembly](https://wiki.osdev.org/Bare_Bones#Bootstrap_Assembly) or [NASM](https://wiki.osdev.org/Bare_Bones_with_NASM).
- **How-to Assemble**: Use `i686-elf-as boot.s -o boot.o` where `i686-elf` is the `$PREFRIX` we choose while Cross-Compiling.
## Implementing the Kernel (`kernel.cpp`)
- **Environments**: There are two types of environments:
    - **Hosted**: means that there is a C-Standard library and other Runtime features.
    - **Freestanding**: means no Standard library, only if you provided one. Almost over a hundred headers like `stdint.h`, `stdbool.h`, `stddef.h` etc are supported, and they only consist of `typedef`'s
- **Writing Kernel**:  
    - **Simple Kernel**: A simple kernel that boots up the system and prints a simple string can be found at [Writing a Kernel in C](https://wiki.osdev.org/Bare_Bones#Writing_a_kernel_in_C).
    - **Porting to C++**: Right now, the kernel do not support C++ features, but to compile it under `.cpp` extension add `extern "C"` before `void kernel_main(void)`.
- **Linking Kernel**:
    - To link the kernel to bootstrap assembly, use the script from [ Linking the Kernel](https://wiki.osdev.org/Bare_Bones#Linking_the_Kernel)
## Running it in Qemu:  
- **Make**: The `make` script provided with this OS can be used to run NyxOS.
    - **ISO**: To make _NyxOS.iso_ file, use `make iso`
    - **Run ISO**: To run iso, use `make runiso`. 
    - **Run without ISO**: (Faster) Recommended way for debugging, use `make run`.