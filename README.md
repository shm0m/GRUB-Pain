# GRUB-Pain

A small 32-bit x86 kernel written in assembly and booted by GRUB: screen output and keyboard input. The GRUB menu also boots a Linux.

## Demo

https://github.com/user-attachments/assets/ead4596f-9346-4171-952d-075466c48215

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/shm0m/GRUB-Pain.git
   ```

2. Run the ISO with qemu:
   ```bash
   qemu-system-x86_64 -cdrom iso/painos.iso -m 512
   ```

## Built with

x86 assembly, GNU Make, QEMU

## Authors

Shaïma  
Andy ANDRIAMANGA  
Matéo DEROUBAIX

Contributions are welcome — fork the repository and submit a pull request.
