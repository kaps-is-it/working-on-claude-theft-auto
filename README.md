# Working on Claude Theft Auto

Honestly, I got GTA VI running on my laptop with the help of this claude-theft-auto repo by fitgirlrepacks(which was a suprise), but at 14–17 FPS on an NVIDIA RTX 5060 Laptop GPU - that too lags comings down to 2-4 fps at many points, it was barely playable. So here I just started with a FitGirl Repack that came with Americas Launcher and tried Darner, the compatibility layer that runs the Xbox build on Windows. Since the game already ran, I wanted to see how much smoother I could make it, and well I DID MADE IT RUN SMOOTHER.

The part I kept coming back to was the opening boat mission where you follow the plane. At first the game would stall or parts of the scene would appear late. Getting through that mission smoothly was a better test for me than chasing the highest FPS number in a cutscene.

## What I changed in Darner

I made a small change in the part of Darner that prepares graphics commands. Darner keeps a list of data it may need to copy to the GPU. When the game wrote to memory, Darner would sometimes take that list apart and rebuild it even if the write touched none of the data on it. My patch leaves the list alone in that case. When a write does touch a pending copy, Darner still processes the affected copies in the same order. I checked both versions against 40 standalone cases. [See the code change](crates/darner-gpu/src/host.rs#L16194)

I also used Darner's built-in warm-up to prepare the graphics pipelines ahead of time. With the earlier 720p build, I logged two roughly one-second freezes while Darner was building those pipelines during the opening. After warming the cache and replaying the same stretch, the worst frame in that eight-second window went from about 1.1 seconds to about 0.2 seconds. That was a separate test from the code patch.

For the patched run, I used both the code change and a warmed cache. I stayed with Series S mode, 720p, DLSS Quality, Half textures, and frame generation off. I also tried a newer Darner build, 2× frame generation, and a lower-resolution texture-streaming experiment. On my laptop, those gave me either worse visuals or no clear improvement.

## How it played

With the patch and warmed cache together, I could actually play the boat-and-plane mission without the big freezes I was used to. In the roughly 44 seconds I could identify in the log, frame-rate samples ranged from 22 to 30 FPS and hovered around 25. Only one of 1,395 frames took longer than 100 ms, and Darner logged no waits to build a pipeline in that stretch.

I could see the people on the boat, the shoreline, and the distant bridge in the parts I checked. Free roaming still had slow stretches and missing scenery. The queue patch saves some CPU work, and the warm-up helped with the freezes I could reproduce. I didn't measure how much the patch alone changed FPS or which scenery loaded.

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
