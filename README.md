# pipa-parts
list of pipa parts
| Block Device | Partition Name | Purpose / Contents |
| :--- | :--- | :--- |
| `/dev/sda1` | `switch` | Qualcomm boot mode switch flag |
| `/dev/sda2` | `ssd` | Secure Software Download / RPMB metadata |
| `/dev/sda3` | `dbg` | Qualcomm debug policy |
| `/dev/sda4` | `bk01` | Xiaomi LBA alignment/padding block |
| `/dev/sda5` | `bk02` | Xiaomi LBA alignment/padding block |
| `/dev/sda6` | `bk03` | Xiaomi LBA alignment/padding block |
| `/dev/sda7` | `bk04` | Xiaomi LBA alignment/padding block |
| `/dev/sda8` | `keystore` | Android hardware keystore metadata |
| `/dev/sda9` | `frp` | Android Factory Reset Protection |
| `/dev/sda10` | `countrycode` | Xiaomi regional SKU / country code |
| `/dev/sda11` | `misc` | Bootloader Control Block (`reboot bootloader` / `recovery`) |
| `/dev/sda12` | `bk06` | Xiaomi LBA alignment/padding block |
| `/dev/sda13` | `logfs` | ABL UEFI boot logs (FAT) |
| `/dev/sda14` | `ffu` | UFS Field Firmware Update staging |
| `/dev/sda15` | `oops` | Kernel panic / crash log buffer |
| `/dev/sda16` | `devinfo` | Bootloader unlock state & device flags |
| `/dev/sda17` | `oem_misc1` | Xiaomi OEM hardware/factory flags |
| `/dev/sda18` | `metadata` | Android dynamic partition & encryption metadata |
| `/dev/sda19` | `bk08` | Xiaomi LBA alignment/padding block |
| `/dev/sda20` | `splash` | Boot splash logo bitmap |
| `/dev/sda21` | `bk09` | Xiaomi LBA alignment/padding block |
| `/dev/sda22` | `persist` | Factory sensor calibration & Wi-Fi/BT MACs |
| `/dev/sda23` | `persistbak` | Backup copy of `persist` |
| `/dev/sda24` | `mtdblk` | Xiaomi MTD emulation / NV storage |
| `/dev/sda25` | `logdump` | Crash/system log dump buffer |
| `/dev/sda26` | `minidump` | Kernel minidump buffer |
| `/dev/sda27` | `rawdump` | Full RAM dump buffer |
| `/dev/sda28` | `cust` | Xiaomi regional preloads |
| `/dev/sda29` | `super` | Android dynamic partitions (`system`, `vendor`, `product`, `odm`) |
| `/dev/sda30` | `vbmeta_system_a` | Android Verified Boot metadata (Slot A) |
| `/dev/sda31` | `vbmeta_system_b` | Android Verified Boot metadata (Slot B) |
| `/dev/sda32` | `bk010` | Xiaomi LBA alignment/padding block |
| `/dev/sda33` | `rescue` | Xiaomi recovery/rescue cache |
| `/dev/sda34` | `userdata` | Android `/data` (bulk storage) |
| `/dev/sdb1` | `xbl_a` | Primary eXtensible Boot Loader (Slot A) |
| `/dev/sdb2` | `xbl_config_a` | Primary XBL hardware/DDR config (Slot A) |
| `/dev/sdc1` | `xbl_b` | Backup eXtensible Boot Loader (Slot B) |
| `/dev/sdc2` | `xbl_config_b` | Backup XBL hardware/DDR config (Slot B) |
| `/dev/sdd1` | `ALIGN_TO_128K_1` | 128 KB GPT sector alignment padding |
| `/dev/sdd2` | `cdt` | Configuration Data Table (board hardware ID) |
| `/dev/sdd3` | `ddr` | Calibrated DDR RAM training parameters |
| `/dev/sdd4` | `mdmddr` | Modem/subsystem DDR memory training data |
| `/dev/sde1` | `aop_a` | Always-On Processor firmware (Slot A) |
| `/dev/sde2` | `bk41_a` | Alignment/reserved block (Slot A) |
| `/dev/sde3` | `tz_a` | TrustZone / QSEE secure monitor (Slot A) |
| `/dev/sde4` | `hyp_a` | Qualcomm Hypervisor EL2 firmware (Slot A) |
| `/dev/sde5` | `modem_a` | NON-HLOS firmware (ADSP, CDSP, SLPI, Venus, Wi-Fi) (Slot A) |
| `/dev/sde6` | `bluetooth_a` | Bluetooth NVM/rampatch firmware (Slot A) |
| `/dev/sde7` | `mdtpsecapp_a` | Qualcomm MDTP secure app (Slot A) |
| `/dev/sde8` | `mdtp_a` | Qualcomm Mobile Device Theft Protection (Slot A) |
| `/dev/sde9` | `abl_a` | Android Bootloader UEFI (Slot A) |
| `/dev/sde10` | `dsp_a` | Hexagon DSP `.so` libraries (`dspso.bin`) (Slot A) |
| `/dev/sde11` | `keymaster_a` | Hardware Keymaster TA (Slot A) |
| `/dev/sde12` | `boot_a` | Boot image (Slot A) |
| `/dev/sde13` | `cmnlib_a` | TrustZone common library (Slot A) |
| `/dev/sde14` | `cmnlib64_a` | TrustZone 64-bit common library (Slot A) |
| `/dev/sde15` | `devcfg_a` | Qualcomm TZ/Hyp device access config (Slot A) |
| `/dev/sde16` | `qupfw_a` | QUPv3 SPI/I2C/UART controller firmware (Slot A) |
| `/dev/sde17` | `vbmeta_a` | Root AVB descriptor (Slot A) |
| `/dev/sde18` | `dtbo_a` | Stock Android DT overlays (Slot A) |
| `/dev/sde19` | `uefisecapp_a` | ABL UEFI security app (Slot A) |
| `/dev/sde20` | `multiimgoem_a` | OEM multi-image boot config (Slot A) |
| `/dev/sde21` | `multiimgqti_a` | Qualcomm multi-image boot config (Slot A) |
| `/dev/sde22` | `vm-linux_a` | Qualcomm Gunyah/protected VM image (Slot A) |
| `/dev/sde23` | `featenabler_a` | Qualcomm feature enabler TA (Slot A) |
| `/dev/sde24` | `imagefv_a` | ABL splash/fastboot image firmware volume (Slot A) |
| `/dev/sde25` | `vendor_boot_a` | Android GKI vendor ramdisk (Slot A) |
| `/dev/sde26` | `aop_b` | Always-On Processor firmware (Slot B) |
| `/dev/sde27` | `bk41_b` | Alignment/reserved block (Slot B) |
| `/dev/sde28` | `tz_b` | TrustZone / QSEE secure monitor (Slot B) |
| `/dev/sde29` | `hyp_b` | Qualcomm Hypervisor EL2 firmware (Slot B) |
| `/dev/sde30` | `modem_b` | NON-HLOS firmware (Slot B) |
| `/dev/sde31` | `bluetooth_b` | Bluetooth firmware (Slot B) |
| `/dev/sde32` | `mdtpsecapp_b` | Qualcomm MDTP secure app (Slot B) |
| `/dev/sde33` | `mdtp_b` | Qualcomm MDTP image (Slot B) |
| `/dev/sde34` | `abl_b` | Android Bootloader UEFI (Slot B) |
| `/dev/sde35` | `dsp_b` | Hexagon DSP `.so` libraries (Slot B) |
| `/dev/sde36` | `keymaster_b` | Hardware Keymaster TA (Slot B) |
| `/dev/sde37` | `boot_b` | Boot image (Slot B) |
| `/dev/sde38` | `cmnlib_b` | TrustZone common library (Slot B) |
| `/dev/sde39` | `cmnlib64_b` | TrustZone 64-bit common library (Slot B) |
| `/dev/sde40` | `devcfg_b` | Qualcomm TZ/Hyp device access config (Slot B) |
| `/dev/sde41` | `qupfw_b` | QUPv3 SPI/I2C/UART controller firmware (Slot B) |
| `/dev/sde42` | `vbmeta_b` | Root AVB descriptor (Slot B) |
| `/dev/sde43` | `dtbo_b` | Stock Android DT overlays (Slot B) |
| `/dev/sde44` | `uefisecapp_b` | ABL UEFI security app (Slot B) |
| `/dev/sde45` | `multiimgoem_b` | OEM multi-image boot config (Slot B) |
| `/dev/sde46` | `multiimgqti_b` | Qualcomm multi-image boot config (Slot B) |
| `/dev/sde47` | `vm-linux_b` | Qualcomm Gunyah/protected VM image (Slot B) |
| `/dev/sde48` | `featenabler_b` | Qualcomm feature enabler TA (Slot B) |
| `/dev/sde49` | `vendor_boot_b` | Android GKI vendor ramdisk (Slot B) |
| `/dev/sde50` | `imagefv_b` | ABL splash/fastboot image firmware volume (Slot B) |
| `/dev/sde51` | `bk42` | Alignment/reserved block |
| `/dev/sde52` | `bk43` | Alignment/reserved block |
| `/dev/sde53` | `bk44` | Alignment/reserved block |
| `/dev/sde54` | `dip` | Device Information Partition / factory calibration |
| `/dev/sde55` | `apdp` | Application Processor Debug Policy |
| `/dev/sde56` | `gsort` | Xiaomi factory calibration / sorting data |
| `/dev/sde57` | `msadp` | Modem Subsystem Debug Policy |
| `/dev/sde58` | `spunvm` | Secure Processor Unit (SPU) NVM storage |
| `/dev/sde59` | `limits` | Thermal/power limits calibration |
| `/dev/sde60` | `limits-cdsp` | Compute DSP thermal/power limits |
| `/dev/sde61` | `storsec` | UFS RPMB / storage security metadata |
| `/dev/sde62` | `uefivarstore` | ABL UEFI non-volatile variable store |
| `/dev/sde63` | `secdata` | Security version / anti-rollback data |
| `/dev/sde64` | `vm-keystore` | Protected VM keystore |
| `/dev/sde65` | `vm-data` | Protected VM data |
| `/dev/sdf1` | `ALIGN_TO_128K_2` | 128 KB GPT sector alignment padding |
| `/dev/sdf2` | `modemst1` | Modem/QMI subsystem EFS #1 |
| `/dev/sdf3` | `modemst2` | Modem/QMI subsystem EFS #2 |
| `/dev/sdf4` | `fsg` | Golden backup of modem EFS |
| `/dev/sdf5` | `fsc` | Modem EFS cookie |
| `/dev/sdf6` | `bk51` | Xiaomi LBA alignment/padding block |
| `/dev/sdf7` | `mdm1m9kefs3` | External/secondary modem EFS #3 |
| `/dev/sdf8` | `mdm1m9kefs1` | External/secondary modem EFS #1 |
| `/dev/sdf9` | `mdm1m9kefs2` | External/secondary modem EFS #2 |
| `/dev/sdf10` | `mdm1m9kefsc` | External/secondary modem EFS cookie |

do not touch: sdb(LUN1), sdc(LUN2), sdd(LUN3), sdf(LUN5)

you can use unused android partitions but can't modify table. Use with caution: vendor_boot_a(/dev/sde25), vendor_boot_b(/dev/sde49), dtbo_a(/dev/sde18), dtbo_b(/dev/sde43), mdtp_a(/dev/sde8), mdtp_b(/dev/sde33), vm-linux_a(/dev/sde22), vm-linux_b(/dev/sde47)

special parts: vbmeta_ab(flash vbmeta_disabled.img), boot_ab(booted by abl, put your chainloaded bootloader here), dtbo_ab(dont leave stock, erase)

parts that can safely be merged:sda25-34






DO NOT USE INFO PROVIDED, NOT FINISHED NOR FULLY TESTED, THIS IS ASSUMPTION BASED ON EXPERIENCE, soon to be fixed
