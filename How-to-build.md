First, we should obtain the toolchains from Yocto.
+ Build the SDK through the Yocto Project.
```bash
$ bitbake core-image-minimal -c populate_sdk
```
+ After the SDK is successfully created, we can find the result at the path `fsl-community-bsp/build/tmp/deploy/sdk`
```bash
fsl-community-bsp/build/tmp/deploy/sdk$ ls
fsl-framebuffer-glibc-x86_64-core-image-minimal-cortexa7t2hf-neon-imx6ullevk-toolchain-5.0-snapshot-20251030.host.manifest
fsl-framebuffer-glibc-x86_64-core-image-minimal-cortexa7t2hf-neon-imx6ullevk-toolchain-5.0-snapshot-20251030.sh
fsl-framebuffer-glibc-x86_64-core-image-minimal-cortexa7t2hf-neon-imx6ullevk-toolchain-5.0-snapshot-20251030.spdx.json
fsl-framebuffer-glibc-x86_64-core-image-minimal-cortexa7t2hf-neon-imx6ullevk-toolchain-5.0-snapshot-20251030.target.manifest
fsl-framebuffer-glibc-x86_64-core-image-minimal-cortexa7t2hf-neon-imx6ullevk-toolchain-5.0-snapshot-20251030.testdata.json
```

+ Copy the file [1] to your target host environment. It can be Ubuntu or a Docker environment.

Then, we can install the toolchains into the host environment.
```bash
$ ./fsl-framebuffer-glibc-x86_64-core-image-minimal-cortexa7t2hf-neon-imx6ullevk-toolchain-5.0-snapshot-20251030.sh
```

After that, we can start building the U-Boot source code:
+ Go into the U-Boot source code folder.
+ Set up the environment (assuming you are using the default path from the toolchain installation) and start building.
```bash
$ source /opt/fsl-framebuffer/5.0-snapshot-20251030/environment-setup-cortexa7t2hf-neon-fsl-linux-gnueabi 

$ make distclean
$ make mx6ull_14x14_evk_emmc_defconfig
$ make u-boot.imx -j 8
```

> [1] fsl-framebuffer-glibc-x86_64-core-image-minimal-cortexa7t2hf-neon-imx6ullevk-toolchain-5.0-snapshot-20251030.sh