# Working on Claude Theft Auto

Honestly, I got GTA VI running on my laptop with the help of this claude-theft-auto repo by fitgirlrepacks(which was a suprise), but at 14–17 FPS on an NVIDIA RTX 5060 Laptop GPU - that too lags comings down to 2-4 fps at many points, it was barely playable. So here I just started with a FitGirl Repack that came with Americas Launcher and tried Darner, the compatibility layer that runs the Xbox build on Windows. Since the game already ran, I wanted to see how much smoother I could make it, and well I DID MADE IT RUN SMOOTHER.

The part I kept coming back to was the opening boat mission where you follow the plane. At first the game would stall or parts of the scene would appear late. Getting through that mission smoothly was a better test for me than chasing the highest FPS number in a cutscene.

## What I changed

- I settled on Series S mode with a 720p render resolution, DLSS Quality, Half textures, and frame generation off. That combination worked best in my testing on an RTX 5060 Laptop GPU.
- I used Darner's existing shader and pipeline warm-up to prepare the graphics work the game would otherwise stop to do mid-scene. In one repeat of the opening, the worst frame in the same eight-second stretch went from about 1.1 seconds to about 0.2 seconds.
- I changed the graphics command code to skip rebuilding its pending-copy queue when a memory write doesn't touch anything in it. That saves a little work without changing which copies are needed. The old and new queue code agreed in 40 standalone checks.

I also tried a newer Darner build, 2× frame generation, and a lower-resolution texture-streaming experiment. On my laptop those gave me either worse visuals or no clear improvement. This repo starts from the older Darner release I had better results with.

## How it played

The patched build felt a lot better to me in the boat-and-plane mission. In the roughly 44 seconds I could identify in the log, the game hovered around 25 FPS, with samples between 22 and 30. Of 1,395 frames, one took longer than 100 ms. The scene felt much smoother even though the FPS counter was still mostly in the 20s.

The run had both the code change and the warmed pipeline cache, so I can't give either one all the credit. Free roaming still has slower stretches and missing scenery. I tested on one laptop, and this is still a work in progress.

## Build and try it

On Windows, use the Rust toolchain pinned in this repo and the Microsoft C++ Build Tools. From the root of the repo, run the release build.

```powershell
cargo build --release --locked -p darner
```

Point Darner at your own Xbox game files, kept outside this repo.

```powershell
.\target\release\darner.exe play "D:\path\to\game_scarlett_master.exe" --series-s --dlss quality --set DARNER_TEXTURE_QUALITY=half
```

Let the shader preload finish when Darner offers it. The original Darner documentation has the full setup and troubleshooting guide. This repo is the Darner source and my changes. You'll need to supply your own game files. [Darner setup guide](UPSTREAM.md)

## Credits

The compatibility layer comes from Darner and its contributors. My changes build on [Darner v2026.12.02.01](https://github.com/tyr0nsur/Darner/tree/v2026.12.02.01). I've kept the upstream documentation, credits, and license here. [Upstream documentation](UPSTREAM.md) · [Credits](CREDITS.md) · [License](LICENSE)
