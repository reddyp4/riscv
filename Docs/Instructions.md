Setting up QEMU to run RISC-V C code on macOS involves installing the necessary tools and then compiling and running your code.
1. Install Homebrew (if not already installed):
Homebrew simplifies the installation of various tools on macOS.
Code

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
2. Install RISC-V Toolchain and QEMU:
Use Homebrew to install the RISC-V toolchain and QEMU with RISC-V support.
Code

brew tap riscv-software-src/riscv
brew install riscv-tools qemu
3. Set up Environment Variables:
Ensure the RISC-V toolchain binaries are in your system's PATH. Add the following line to your shell's configuration file (e.g., ~/.zshrc or ~/.bash_profile):
Code

export PATH="$PATH:/opt/riscv/bin"
After adding the line, source the file to apply the changes:
Code

source ~/.zshrc # or source ~/.bash_profile
4. Write your C code:
Create a simple C program, for example, hello.c:
C

#include <stdio.h>

int main() {
    printf("Hello from RISC-V!\n");
    return 0;
}
5. Compile your C code for RISC-V:
Use the RISC-V GCC compiler to compile your C code.
Code

riscv64-unknown-elf-gcc -o hello hello.c
This command compiles hello.c and creates an executable named hello targeting a generic bare-metal RISC-V environment.
6. Run the compiled code on QEMU:
Use qemu-system-riscv64 to emulate a RISC-V system and run your compiled executable.
Code

qemu-system-riscv64 -M virt -kernel hello -nographic
-M virt: Specifies the generic virtual machine platform.
-kernel hello: Loads your compiled hello executable as the kernel.
-nographic: Runs QEMU without a graphical interface, outputting to the terminal.
This setup allows you to compile and execute RISC-V C code within a simulated environment on your macOS machine.