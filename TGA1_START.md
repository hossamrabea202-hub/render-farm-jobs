# TGA1 START - render job gotland_world_night, frames 271-540

You are Claude on school PC TGA1. No admin needed. Do these steps, report short and numbered.

1. Make empty folders `C:\farm\`, `C:\farm\dl\`, `C:\farm\jobs\`.
2. Blender 4.4.3 portable (no installer):
   download https://download.blender.org/release/Blender4.4/blender-4.4.3-windows-x64.zip into `C:\farm\dl\`, unzip into `C:\farm\`
   -> `C:\farm\blender-4.4.3-windows-x64\blender.exe`
3. Python 3.10+ (if `python --version` fails): python.org "Windows embeddable package (64-bit)" zip, unzip to `C:\farm\python\`, use `C:\farm\python\python.exe`.
4. Job zip (public, no sign-in):
   https://github.com/hossamrabea202-hub/render-farm-jobs/releases/download/gotland_world_night/gotland_world_night.zip
   save to `C:\farm\dl\gotland_world_night.zip`. Check: 54,580,642 bytes, sha256
   `c36701b5580c658d8f4cdd6637f2cf89706655f594c94f995aa92442505b6e85`. Unzip into `C:\farm\jobs\`.
5. Render YOUR half only:
   `python -P C:\farm\jobs\gotland_world_night\farm_run.py C:\farm\jobs\gotland_world_night --blender C:\farm\blender-4.4.3-windows-x64\blender.exe --pc TGA1 --frames 271-540`
   Stopped? Run the same line again (finished frames are skipped).
6. After 5 frames: report sec/frame and the FARM_GPU line. Look at frame 391: night Gotland harbour, not black.
7. When done: `C:\farm\jobs\gotland_world_night_from_TGA1.zip` -> the owner puts it in Google Drive `My Drive/PC_Jobs/from_TGA1/gotland_world_night/`.

Rules: never change the job files. Never type passwords (the owner signs in). No keys, no YouTube, nothing Public.
Read `FARM_HOWTO.md` inside the job folder for the full farm rules.
