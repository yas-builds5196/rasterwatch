<p align="center"><img src="images/icon.png" width="96" alt="Rasterwatch icon"></p>
<h1 align="center">Rasterwatch</h1>
<p align="center"><b>See what your graphics card is doing, and why your game is slow.</b><br>A free GPU monitor for Windows, for NVIDIA, AMD and Intel.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-11%20%7C%2010-0078D4" alt="Windows 11 and 10">
  <img src="https://img.shields.io/badge/price-free-2ea44f" alt="Free">
  <img src="https://img.shields.io/badge/kernel%20driver-none-2ea44f" alt="No kernel driver">
  <img src="https://img.shields.io/badge/status-early%20version-orange" alt="Early version">
</p>

<h3 align="center"><a href="../../releases/latest">⬇ Download</a> · <a href="#start">Start</a> · <a href="#help-with-your-graphics-card">Help with your card</a> · <a href="../../issues/new/choose">Report a problem</a></h3>

<p align="center"><img src="images/performance.png" width="720" alt="The Performance page with a graph for each part of the graphics card"></p>

## What it does

- **Live graphs** of everything your GPU does: 3D, video, copy and compute, memory, clocks, temperature, power and fans.
- **Why is it slow?** Play for a minute and get a plain answer: the graphics card, the processor, a frame limit, heat or full memory.
- **Every program** that uses the GPU, with its graphics memory, processor use and RAM.
- **Will this AI model fit?** See how a model in Ollama, LM Studio or llama.cpp fills your card, before you load it.
- **My games** remembers each check and tells you if a new driver made a game faster or slower.
- **Card details, health check, alerts, a small widget** and a diary of what used your GPU.

If your driver does not report a value, Rasterwatch says "Not reported". It never guesses.

| Why is it slow? | Diary |
|---|---|
| ![A plain answer: the processor is the limit](images/slow.png) | ![A month of GPU use, day by day](images/diary.png) |
| **Overview** | **My games** |
| ![One tile for each graphics card](images/overview.png) | ![Games with their last results](images/games.png) |

<sub>The pictures show simulated graphics cards.</sub>

## Start

1. **Download** `Rasterwatch-…-win-x64.zip` from the [latest release](../../releases/latest). The "Source code" files there are not the app.
2. **Extract it:** right-click the ZIP, choose *Extract All…*, then *Extract*.
3. **Open the app:** in the extracted folder, double-click **`Rasterwatch.exe`**. It has the chip icon, and Windows may show it as just *Rasterwatch*.

There is nothing to install. Keep all files of the folder together.

**"Windows protected your PC"?** The app is not signed yet, so Windows warns about it. Compare the checksum on the release page first. If it matches, choose *More info*, then *Run anyway*:

```powershell
Get-FileHash .\Rasterwatch-*.zip
```

**To remove it,** turn off *Start with Windows* in Settings if you used it, close the app, and delete its folder and `%LOCALAPPDATA%\Rasterwatch`.

## Private by design

- No account, no ads, no telemetry.
- No kernel driver. Only measuring frame rates needs an administrator, and Windows asks you first.
- Your diary, games and settings stay on your PC.
- The app sends no reports by itself. You choose what to post here.

## Help with your graphics card

Only a few cards have been tried so far. A report from yours is the best help you can give.

| Graphics card | Tried on real hardware? |
|---|---|
| NVIDIA | ✅ RTX 5080 and RTX 3080 Ti |
| Intel, inside the processor | ✅ Iris Xe and Core Ultra 200S |
| **AMD, all cards** | ❌ **Not yet: reports wanted** |
| Intel Arc cards | ❌ Not yet: reports wanted |
| Windows 10, laptops with two GPUs | ❌ Not yet: reports wanted |

1. In the app: *Settings → Hardware report → Save*. It takes about a minute.
2. Read the file. It leaves out your name, your PC's name and serial numbers.
3. [Send it here](../../issues/new?template=hardware-report.yml). Everybody can see what you post.

Found a problem or have an idea? [Tell us here](../../issues/new/choose).

## Licence

Rasterwatch is **free to use, but not open source**. This page has the download and the forms, not the source code. See [LICENSE](LICENSE), and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the parts made by others.

<sub>Rasterwatch is an independent project and is not affiliated with, endorsed by, or sponsored by Microsoft, NVIDIA, AMD, Intel or any other company named here. All names belong to their owners. Readings come without warranty.</sub>
