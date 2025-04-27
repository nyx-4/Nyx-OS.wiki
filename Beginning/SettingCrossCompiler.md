# Introduction
- **Cross-Compiler**: A cross-compiler is a compiler that runs on _machine A_ and produce code for _machine B_.
- **Why Cross-Compiler**: Defaulft compiler do not know that it has to produce code for _machine B_, so we have to tell the compiler that it is supposed to make executables for _machine B_ not _machine A_.
- **Which compiler**: Choose the compiler of your choice, but choose the latest version of it (unlesss, if you really need to). Make sure that the compiler that is being compiled, and the one compiling are same major version, like (14.2.x used to compile 14.2.x),
- **Which binutils**: Make sure to also choose the latest and greatest binutils. Also note that not all combinations of binutils and gcc works together.
- **Which target platform**: Choose a suitable [Target triplet](https://wiki.osdev.org/Target_Triplet).

## Preparing for build
- **Choosing compiler**: The compiler that we have choosed is `gcc 14.2.0` and `binutils 2.44`, the latest at the time of development.
- **Choosing target**: The target triplet that we choosed is `i686-elf`.
- **Tools needed**: You need the following tools to build the cross-compiler for `gcc`.  
    ```bash
    # Debian/Ubuntu/WSL etc
    sudo apt install build-essential bison flex libgmp3-dev libmpc-dev libmpfr-dev texinfo libisl-dev

    # Gentoo
    sudo emerge --ask sys-devel/gcc dev-build/make sys-devel/bison sys-devel/flex dev-libs/gmp dev-libs/mpc dev-libs/mpfr sys-apps/texinfo dev-libs/isl 
    
    # Fedora
    sudo dnf install gcc gcc-c++ make bison flex gmp-devel libmpc-devel mpfr-devel texinfo isl-devel
    
    # Arch
    pacman -Syu base-devel gmp libmpc mpfr
    ```
- **Downloading Source-code**: Download source code from [Binutils website](https://gnu.org/software/binutils/) and [GCC Website](https://gnu.org/software/gcc/) and extract in `$HOME/Downloads`.

## The build
- **Checking host compiler version**: First run `gcc --version` to make sure that default gcc has same major build as the cross-compiler, if it is not update your system first or [build host GCC first](https://wiki.osdev.org/Building_GCC).
- **Preparation**: 
    - Decide where to install new compiler, globally(`/usr/local/cross`) or just for you(`$HOME/opt/cross`).
    - Choose a suitable [Target triplet](https://wiki.osdev.org/Target_Triplet). We chose `i686-elf`.
    ```bash
    export PREFIX="$HOME/opt/cross"
    export TARGET=i686-elf
    export PATH="$PREFIX/bin:$PATH"
    ```
- **Binutils**: 
    - Now, compile binutils (assembler, disassembler, and various other useful stuff) for cross-compiling.
    - `--disable-nls`: Tells not to include _Native Language Support_, only supporting error messages in English.
    - `--with-sysroot`: Enables sysroot suppoort in GCC by pointing to an empty directory.
    ```bash
    cd $HOME/Downloads

    mkdir build-binutils
    cd build-binutils
    ../binutils-x.y.z/configure --target=$TARGET --prefix="$PREFIX" --with-sysroot --disable-nls --disable-werror
    
    make -j8
    make -j8 install
    ```
- **GDB**:
    - If you wish to use GNU De-Bugger, you can cross-compile it also.
    ```bash
    ../gdb.x.y.z/configure --target=$TARGET --prefix="$PREFIX" --disable-werror
    
    make -j8 all-gdb
    make -j8 install-gdb
    ```
- **GCC**:
    - It will take a while to build your cross-compiler, _wait for it_.
    - `--disable-nls`: Same as in binutils above.
    - `--without-headers`: Tells GCC to not rely on any pre-made header files
    - `--enable-languages`: Tells GCC to only compile support for C/C++
    ```bash
    cd $HOME/Downloads

    # The $PREFIX/bin dir _must_ be in the PATH. We did that above.
    which -- $TARGET-as || echo $TARGET-as is not in the PATH

    mkdir build-gcc
    cd build-gcc
    ../gcc-x.y.z/configure --target=$TARGET --prefix="$PREFIX" --disable-nls --enable-languages=c,c++ --without-headers --disable-hosted-libstdcxx

    make -j8 all-gcc
    make -j8 all-target-libgcc
    make -j8 all-target-libstdc++-v3
    make -j8 install-gcc
    make -j8 install-target-libgcc
    make -j8 install-target-libstdc++-v3
    ```
## Using the new compiler
- **Checking Cross-Compiler**: The **naked** cross-compiler that we just build can't compile C/C++ codes, because it do not have access to C runtimes and C Libraries. Run `$PREFIX/bin/$TARGET-gcc --version` to see if it is installed.
- **Adding to Path**: In order to directly use `$TARGET-gcc`, add it to path using `export PATH="$PREFIX/bin:$PATH"` for current session. To add permanently, add it to the `~/.profile` or your shell specific file.