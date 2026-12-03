Operating Systems - Worksheet 2.2
Jonathan Elves - 23025337

Introduction

This worksheet extends the operating system developed in Part 1 by implementing keyboard input and a basic command-line interface. A basic shell allows the user to enter commands and interact with the operating system

Collaboration

This project is an individual submission, all code, testing and documentation were completed by me.

Development Environment

- Languages: C and Assembly
- Assembler: NASM
- Compiler: GCC
- Emulator: QEMU
- Bootloader: GRUB

Project Files

- source/loader.s: Starts the kernel.
- source/kmain.c: Contains the main kernel code and shell.
- drivers/framebuffer.c: Displays text.
- drivers/keyboard.c: Handles keyboard input.
- drivers/interrupts.c: Handles interrupts and keyboard input.
- drivers/pic.c: Controls hardware interrupts.
- drivers/io.s: Handles low-level hardware input and output.
- Other Assembly and header files: Support the interrupt system and shared definitions.
- Makefile: Builds and runs the project.
- screenshots/: Contains screenshots of the operating system.

Tasks

Task 1 - Interrupts

An interrupt tells the processor that something needs attention. I used interrupts so the operating system can respond when a key is pressed.

Task 2 - IDT

The Interrupt Descriptor Table (IDT) stores information about which function should handle an interrupt. I set this up so the keyboard interrupt can be handled correctly.

Task 3 - PIC

The PIC manages hardware interrupts. I configured it so the keyboard can send interrupts to the correct part of the operating system.

Task 4 - Keyboard driver

The keyboard driver allows the operating system to recieve key presses. It reads information from the keyboard and changes it into characters that the system can understand.

Task 5 - Circular buffer

A circular buffer temporarily stores the characters typed by the user. It reuses space when it reaches the end, allowing more characters to be stored. 

Task 6 - getc() and readline()

I created two functions to handle keyboard input.

- getc() reads one character.
- readline() collects characters until Enter is pressed.

Backspace is also supported so the user can correct their input.

Task 7 - Shell commands

I created a basic shell that allows the user to enter commands. The operating system checks which command was entered and runs the correct function.

help - shows available commands
echo (text) - displays entered text
clear - clears the screen
version - shows the operating system version
shutdown - shuts down the virtual machine

Building and Running

Build the project: make
Run it using QEMU: make run
Clean the project: make clean

Testing

Starting the operating system   - Pass
Typing on the keyboard          - Pass
Using backspace                 - Pass
Pressing enter                  - Pass
Using help                      - Pass
Using echo                      - Pass
Using clear                     - Pass
Using version                   - Pass
Using shutdown                  - Pass
Entering an unknown command     - Pass

Evidence

Boot screen: ![Boot prompt](screenshots/boot.png)
Clear command: ![Clear prompt](screenshots/clear.png)
Echo command: ![Echo prompt](screenshots/echo.png)
Help command: ![Help prompt](screenshots/help.png)
Shutdown command: ![Shutdown prompt](screenshots/shutdown.png)
Framebuffer Output: ![Framebuffer](screenshots/framebuffer_output.png)
EAX Log: ![EAX Log](screenshots/eax_log.png)

What I Learned

This worksheet helped me understand how a user can interact with an operating system. I learned how keyboard input works, how interrupts are handled and how a basic command-line shell can be created.

Improvements

Possible improvements include adding support for capital letters, Shift and Caps Lock, and improving how keyboard input and commands are handled.