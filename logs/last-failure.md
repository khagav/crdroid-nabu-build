# build-kernel failure - run 4

trigger: workflow_dispatch, commit: 93404120cd8d7f99254292af7638a51e456ca3e3

```
[build-kernel] kernel commit: f3f07e3a4178 (branch 17.0)
[build-kernel] exact commit not fetchable, falling back to branch 17.0
[build-kernel] HEAD = c4c2c19d5ab99a8a895f653b8e51cf6accadf401
[build-kernel] pinned localversion: -gc4c2c19d5ab9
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
