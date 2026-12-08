# Shopneel releases

Installers and updates for the Shopneel Windows POS app. This repository holds no source code: each
[release](https://github.com/NafisianCastle/shopneel-releases/releases) is published by Shopneel's release workflow.

## Install

Download [Shopneel-Setup.exe](https://github.com/NafisianCastle/shopneel-releases/releases/latest/download/Shopneel-Setup.exe)
(always the latest stable version) and run it. No administrator rights are needed. You sign in with your Shopneel
account; see [shopneel.app](https://shopneel.app).

Installed apps update themselves from the latest stable release here. Releases marked *Pre-release* are betas and
don't reach installed apps.

## Check the download

Each release has `Shopneel-Setup.exe.sha256`. In PowerShell:

```powershell
(Get-FileHash .\Shopneel-Setup.exe -Algorithm SHA256).Hash
```

The result must match the hash in that file (letter case doesn't matter).

## Help

support@shopneel.app
