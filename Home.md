# Circt playground: Scan chain insertion

## Goal

Can we use Circt to insert a scan chain into a Verilog design?

1. Replace all flipflops with scan flip flops.
2. Connect the scan chain (naively or using a more fancy approach, like using physical placement information)

## Build CIRCT/LLVM

Mostly following https://circt.llvm.org/docs/GettingStarted/.

1. Install dependencies
   1. cmake
   2. ninja
   4. gcc or clang
   3. lld
2. Get the source code.
   ```shell-session
   $ git clone git@github.com:circt/circt.git
   $ cd circt
   $ git submodule init
   $ git submodule update
   ```
1. Build LLVM
   ```shell-session
   $ cd circt
   $ mkdir llvm/build
   $ cd llvm/build
   $ cmake -G Ninja ../llvm \
       -DLLVM_ENABLE_PROJECTS="mlir" \
       -DLLVM_TARGETS_TO_BUILD="host" \
       -DLLVM_ENABLE_ASSERTIONS=ON \
       -DCMAKE_BUILD_TYPE=DEBUG \
       -DLLVM_USE_SPLIT_DWARF=ON \
       -DLLVM_ENABLE_LLD=ON
   $ ninja
   ```
2. Build CIRCT **with Slang enabled** (it's not enabled by default).
   ```shell-session
   $ cd circt
   $ mkdir build
   $ cd build
   $ cmake -G Ninja .. \
       -DMLIR_DIR=$PWD/../llvm/build/lib/cmake/mlir \
       -DLLVM_DIR=$PWD/../llvm/build/lib/cmake/llvm \
       -DLLVM_ENABLE_ASSERTIONS=ON \
       -DCMAKE_BUILD_TYPE=DEBUG \
       -DLLVM_USE_SPLIT_DWARF=ON \
       -DLLVM_ENABLE_LLD=ON \
       -DCIRCT_SLANG_FRONTEND_ENABLED=ON
   $ ninja
   ```


## Test the Verilog parser

Maybe:
```
$ circt-verilog
$ circt-opt -lower-std-to-handshake -lower-handshake-to-firrtl -firrtl-lower-types -lower-firrtl-to-hw -export-verilog
```

## Issues

* Crash when using the `basic.sv` file, part of the integration tests: https://github.com/llvm/circt/issues/7471
* Unable to load `dff.sv` from the cocotb trivial test cases: https://github.com/llvm/circt/issues/7472
