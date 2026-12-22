# build-kernel failure - run 6

trigger: push, commit: 5be2bae0bae4b847974dba29fc800c9c092ee6ec

```
[build-kernel] kernel commit: f3f07e3a41785202e990bcd87e6087264fe31d96 (branch 17.0)
[build-kernel] exact commit not fetchable, falling back to branch 17.0
[build-kernel] HEAD = 2a10d4902a4b46784cb1b9e008daa6051eaf7fa6
[build-kernel] pinned localversion: -g2a10d4902a4b
[build-kernel] trying clang r547379
[build-kernel] using clang r547379
Android (13174946, +pgo, +bolt, +lto, +mlgo, based on r547379) clang version 20.0.0 (https://android.googlesource.com/toolchain/llvm-project b718bcaf8c198c82f3021447d943401e3ab5bd54)
Target: x86_64-unknown-linux-gnu
[build-kernel] generating base config from vendor/sm8150-perf_defconfig
/home/runner/kernel-src/scripts/as-version.sh: 59: /home/runner/kernel-src/scripts/min-tool-version.sh: not found
scripts/Kconfig.include:53: Sorry, this assembler is not supported.
make[2]: *** [/home/runner/kernel-src/scripts/kconfig/Makefile:104: vendor/sm8150-perf_defconfig] Error 1
make[1]: *** [/home/runner/kernel-src/Makefile:600: vendor/sm8150-perf_defconfig] Error 2
make: *** [Makefile:153: sub-make] Error 2
```
