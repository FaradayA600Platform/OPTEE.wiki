Welcome to the OPTEE wiki!

Where to get source code?
The ARM Trusted Firmware for Faraday A600 Platform is maintained in the Git repository at github.com/FaradayA600Platform, and you can browse it online at here.

Toolchian
Download from: gcc-linaro-6.5.0-2018.12-i686_aarch64-linux-gnu

How to build the OP-TEE image:
# make PLATFORM=a600 CFG_ARM64_core=y

They will generate a few images in the “/OPTEE/out/arm-plat-a600/core” folder when the compile procedure  completed. 

# ls -l *.bin
-rw-rw-r-- 1 bcchen bcchen 312140   一  27 16:07 tee.bin
-rw-rw-r-- 1 bcchen bcchen     28   一  27 16:07 tee-header_v2.bin
-rw-rw-r-- 1 bcchen bcchen      0   一  27 15:10 tee-pageable.bin
-rw-rw-r-- 1 bcchen bcchen      0   一  27 16:07 tee-pageable_v2.bin
-rwxrwxr-x 1 bcchen bcchen 312112   一  27 16:07 tee-pager.bin
-rw-rw-r-- 1 bcchen bcchen 312112   一  27 16:07 tee-pager_v2.bin

Then pack tee-paper_v2.bin to fip.bin via ftptool.

# ./tools/fiptool/fiptool create --soc-fw build/a600/debug/bl31.bin --tos-fw ../optee/out/arm-plat-a600/core/tee-pager_v2.bin --nt-fw ../../U-boot_202104/u-boot.bin fip.bin
