# Notes
2. **Which compiler option produces position-independent code, and why is it used for shared-library objects?**
-fPIC

3. **Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?** 
Different architectures (x86 vs RISC), different assembly code (RISC) for the target.

5. Executed in qemu once the loader path was set from the sysroot of the toolchain 


# Setup
```bash
# Download and extrat bootlin toolchain for ARM
wget https://toolchains.bootlin.com/downloads/releases/toolchains/aarch64/tarballs/aarch64--glibc--stable-2024.05-1.tar.xz
tar -xf aarch64--glibc--stable-2024.05-1.tar.xz aarch64--glibc--stable-2024.05-1/      

# Set binary path
echo $PATH
export PATH=$PWD/aarch64--glibc--stable-2024.05-1/bin:$PATH

# Check version and object compilation
aarch64-linux-gcc --version
aarch64-linux-gcc -c message.c -o message.o
aarch64-linux-gcc -c main.c -o message.o
aarch64-linux-gcc -c main.c -o main

# Create plaintext files main.c message.c message.h and Makefile
# Compile
make
```

# Inspection

```bash
aarch64-linux-gnu-readelf -d hello | grep NEEDED
aarch64-linux-gnu-readelf -s hello | grep print_message
aarch64-linux-gnu-readelf -s libmessage.so | grep print_message
aarch64-linux-gnu-readelf -d hello | grep RPATH   
```

Output saved in `inspection.log`

# Execution

```bash
# Install qemu and execute in host machine
sudo apt install qemu-system-arm qemu-user-static
qemu-aarch64 -L aarch64--glibc--stable-2024.05-1/aarch64-buildroot-linux-gnu/sysroot hello
```
