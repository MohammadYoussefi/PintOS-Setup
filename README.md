# Pintos Installation Guide (Ubuntu)

## What is PintOS?
Pintos is a lightweight, modular teaching operating system for the x86 architecture, designed to help students practically learn core OS concepts such as threading, scheduling, virtual memory, and file systems in a controlled and extensible environment.
This repository provides a **reliable step-by-step installation guide for Ubuntu Linux**, including dependency setup, QEMU installation, Pintos configuration, utility compilation, and validation testing to ensure that Pintos is installed correctly and fully functional.

---

# STEP 1 — Install Dependencies

### 1️ Install required development tools and libraries
```bash
sudo apt install -y build-essential pkg-config zlib1g-dev libglib2.0-dev libc6-dev autoconf libtool libsdl1.2-dev libx11-dev libxrandr-dev libxi-dev perl make git
```
This command installs the essential development packages needed to build Pintos and its utilities.


### 2️ Install QEMU (Pintos Emulator)
```bash
sudo apt install -y qemu-system-x86
```
QEMU is the virtual machine that runs Pintos.


### 3️ Clone Pintos Repository
```bash
git clone https://github.com/MohammadYoussefi/PintOS-Setup.git
```
download the Pintos.



# STEP 2 — Configuration

### 1️ Enter the Pintos Directory
```bash
Move into the downloaded Pintos project folder.
```

### 2️ Get your Pintos absolute path
```bash
pwd
```
This prints the exact path of your Pintos project. You will need it in the next steps.

### 3️ Edit pintos-gdb
#### Open pintos/src/utils/pintos-gdb :
```bash
your_path/src/misc/gdb-macros
```
In line 4, replace the path with your real Pintos path.

### 4️ Edit pintos.pm
#### Open pintos/src/utils/pintos.pm :
```bash
your_path/src/threads/build/loader.bin
```
In line 362 set the absolute path to loader.bin. This ensures Pintos loads the correct bootloader.

### 5️ Edit Edit pintos
#### Open pintos/src/utils/pintos :
```bash
your_path/src/threads/build/kernel.bin
```
At line 260, replace with: This ensures Pintos boots the correct kernel binary.

## Update PATH Environment Variable
```bash
echo 'export PATH=/your_path/src/utils:$PATH' >> ~/.bashrc
source ~/.bashrc
```
This allows you to run Pintos from anywhere in your terminal.
```bash
cat ~/.bashrc | tail -n 5
```
and Verify.

# STEP 3 — Verification
### Run Pintos test in CLI mode
```bash
pintos -v -- -q run alarm-multiple
```
Runs a built-in Pintos test to verify installation.

###  If you have GUI support
```bash
pintos run alarm-multiple
```
Runs Pintos inside QEMU graphical window.


# 🎉 Done!

You now have Pintos fully installed, configured, and verified on Ubuntu.
If you face issues, feel free to improve or contribute to this guide.
