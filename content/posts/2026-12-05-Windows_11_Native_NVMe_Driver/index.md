---
title: "Enable the Native NVMe Driver on Windows 11 (Unofficial Registry Trick)"
date: 2026-12-05
description: Windows 11 ships Microsoft's new native NVMe driver, but it is switched off. Why you might want it, what it brings, and how to turn it on with three registry values on Windows 11 24H2 and newer. An unofficial trick, not supported by Microsoft.
draft: false
tags:
  - windows
categories:
  - developer
---

Since Windows Server 2025, Microsoft has a new storage driver that talks to NVMe SSDs directly. Windows 11 already ships the same driver, but it is switched off, and Microsoft only supports it on Windows Server. With a few registry values you can turn it on anyway.

I did this a while ago with the registry values that went around in December 2025. Then, without any message, my SSD was back on the old driver. Microsoft had blocked those values in spring 2026. The trick still works, though; it just needs a different value now. Here is the current way, tested on my own PC with Windows 11 26H2 and a Crucial P5 Plus.

> **Caution:** This is a trick, not an official feature. Microsoft has not released the native NVMe driver for Windows 11 and supports it only on Windows Server 2025. Microsoft has already blocked the first version of this trick once, and a future update may switch you back to the old driver or break it in another way. SSD tools such as Samsung Magician or WD Dashboard do not work with the new driver yet, and BitLocker may ask for its recovery key after the switch. Make a backup (ideally an image of the SSD), have your BitLocker recovery key at hand, and do it at your own risk.

## What the native driver changes

Until now, Windows has treated an NVMe SSD like an old SCSI disk. Every request goes through a translation layer that converts SCSI commands into NVMe commands. That worked, but it costs CPU time and does not use what NVMe can do, such as many parallel queues.

The new stack with the driver `nvmedisk.sys` drops that translation and talks NVMe directly. Microsoft announced it in December 2025 for Windows Server 2025 and measured up to about 80 % more IOPS and about 45 % fewer CPU cycles per I/O for 4K random reads, compared to Windows Server 2022. Those numbers come from server hardware, though.

On a desktop, do not expect your games to load twice as fast. Tom's Hardware and others tested the trick on Windows 11 and saw the biggest gains with small random reads and writes, in some tests up to 85 %, while large sequential copies hardly change. In daily use, that means a little snappier system with less CPU load on disk access. Whether that is worth an unofficial trick is up to you. For me it is a fun one to play with.

## Requirements

### Hardware

- An NVMe SSD. SATA SSDs and hard disks are not affected.

### Software

- Windows 11 24H2 or newer (I use 26H2).
- A PowerShell window opened as administrator.
- A current backup and your BitLocker recovery key, if BitLocker is on.

## Enable the native NVMe driver

### Suspend BitLocker

If BitLocker encrypts your system drive, suspend it for the next restart. Otherwise it may ask for the recovery key after the driver switch:

```powershell
Suspend-BitLocker -MountPoint 'C:' -RebootCount 1
```

BitLocker turns itself back on after the restart.

### Set the registry values

Run this in the administrator PowerShell. It creates the three feature overrides under `HKLM:\SYSTEM\CurrentControlSet\Policies\Microsoft\FeatureManagement\Overrides` and shows them at the end:

```powershell
$key = 'HKLM:\SYSTEM\CurrentControlSet\Policies\Microsoft\FeatureManagement\Overrides'
New-Item -Path $key -Force | Out-Null
foreach ($id in '3244671118','1853569164','156965516') {
    New-ItemProperty -Path $key -Name $id -PropertyType DWord -Value 1 -Force | Out-Null
}
Get-ItemProperty -Path $key | Select-Object '3244671118','1853569164','156965516','735209102'
```

The value `3244671118` is the new one. It replaces `735209102` from the original trick, which Microsoft blocked. If you still have `735209102` from back then, it does no harm; it just does nothing anymore.

### Restart

Restart Windows. The driver only switches at boot.

### Check that it works

Open the Device Manager. With the native driver, your SSD no longer shows up under **Disk drives** but under **Storage disks**. You can also ask PowerShell:

```powershell
Get-PnpDevice -PresentOnly -Class NvmeDisk
```

If this lists your SSD, it runs on `nvmedisk.sys`. If the list is empty and the SSD is still under **Disk drives**, the trick does not work on your build. In that case, try the ViVeTool way below.

## Alternative: ViVeTool

[ViVeTool](https://github.com/thebookisclosed/ViVe) is an open-source tool that switches hidden Windows features. When Microsoft blocked the first registry values, this way kept working. Unpack ViVeTool, open an administrator terminal in its folder and run:

```powershell
vivetool /enable /id:60786016,48433719
```

Then restart. To undo it, run the same command with `/disable` instead of `/enable`.

## Undo the trick

If something misbehaves, remove the values and restart:

```powershell
$key = 'HKLM:\SYSTEM\CurrentControlSet\Policies\Microsoft\FeatureManagement\Overrides'
Remove-ItemProperty -Path $key -Name '3244671118','1853569164','156965516','735209102' -ErrorAction SilentlyContinue
```

After the restart, your SSD is back under **Disk drives** with the old driver.

## Conclusion

The native NVMe driver is a real improvement that Windows 11 already carries around but keeps switched off. Three registry values turn it on, and you can turn it off again just as easily. Keep in mind that this is an unofficial trick: Microsoft does not support it on Windows 11, has blocked it once already, and may do so again with any update. So check the Device Manager after big updates now and then. I am curious when Microsoft finally releases it officially.

## Further links

- [Microsoft: Announcing Native NVMe in Windows Server 2025](https://techcommunity.microsoft.com/blog/windowsservernewsandbestpractices/announcing-native-nvme-in-windows-server-2025-ushering-in-a-new-era-of-storage-p/4477353)
- [heise: SSD-Nachbrenner: Auch Windows 11 hat Microsofts neuen NVMe-Treiber](https://www.heise.de/news/SSD-Nachbrenner-Auch-Windows-11-hat-Microsofts-neuen-NVMe-Treiber-11121353.html)
- [heise: SSD turbo: NVMe driver quietly switched back](https://www.heise.de/en/news/SSD-Turbo-NVMe-driver-quietly-switched-back-11273631.html)
- [WinFuture: Microsoft sperrt Registry-Hack für schnellere NVMe-SSDs](https://winfuture.de/news,157694.html)
- [Tom's Hardware: Windows 11 SSD performance with the hacked native NVMe driver](https://www.tomshardware.com/pc-components/ssds/windows-11-rockets-ssd-performance-to-new-heights-with-hacked-native-nvme-driver-up-to-85-percent-higher-random-workload-performance-in-some-tests)
- [Tom's Hardware: Microsoft blocks the registry trick](https://www.tomshardware.com/software/windows/microsoft-blocks-the-registry-hack-trick-that-unlocked-native-nvme-performance-on-windows-11)
- [ViVeTool on GitHub](https://github.com/thebookisclosed/ViVe)

{{< support >}}
