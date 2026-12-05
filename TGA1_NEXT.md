# TGA1 NEXT - after gotland_world_night 271-540 is done
ORDER (owner OK 12-05): 1) garbo_hook (WHOLE job, frames 250-457, film is live)  2) then iran_missile_city 361-720.
If Iran already started: finish the current frame, stop, do garbo_hook, then re-run the Iran line (resume-safe).

## A. garbo_hook (do this first)
1. https://github.com/hossamrabea202-hub/render-farm-jobs/releases/download/garbo_hook/garbo_hook.zip
   save to `C:\farm\dl\garbo_hook.zip`. Check: 15,184 bytes, sha256
   `22cbb6535bf667bda61c91db9c450b60af6007d07739e828514e6afeb3c1af48`. Unzip into `C:\farm\jobs\`.
2. `python -P C:\farm\jobs\garbo_hook\farm_run.py C:\farm\jobs\garbo_hook --blender C:\farm\blender-4.4.3-windows-x64\blender.exe --pc TGA1 --frames 250-457`
   No .blend: the scene is built by script each frame. Stopped? Run the same line again.
3. After 3 frames: report sec/frame and the FARM_GPU line. Look at frame 300: empty chair + light-paint lines, not black.
4. Done: `C:\farm\jobs\garbo_hook_from_TGA1.zip` -> owner puts it in Drive `My Drive/PC_Jobs/from_TGA1/garbo_hook/`.

## B. iran_missile_city 361-720 (after A)
1. Job zip (public): https://github.com/hossamrabea202-hub/render-farm-jobs/releases/download/iran_missile_city/iran_missile_city.zip
   save to `C:\farm\dl\iran_missile_city.zip`. Check: 2,451,255 bytes, sha256
   `b288c07b3202208af85a38af266bd29f49ce980cbb36e2671daf29b545fd8994`. Unzip into `C:\farm\jobs\`.
2. Render YOUR half only (same Blender 4.4.3):
   `python -P C:\farm\jobs\iran_missile_city\farm_run.py C:\farm\jobs\iran_missile_city --blender C:\farm\blender-4.4.3-windows-x64\blender.exe --pc TGA1 --frames 361-720`
   Stopped? Run the same line again (finished frames are skipped).
3. After 5 frames: report sec/frame and the FARM_GPU line. Look at frame 481: green trucks in a lit concrete tunnel, not black.
4. When done: `C:\farm\jobs\iran_missile_city_from_TGA1.zip` -> the owner puts it in Google Drive `My Drive/PC_Jobs/from_TGA1/iran_missile_city/`.

If TGA1 never started Gotland: do Gotland first (TGA1_START.md), then this.
Rules: never change the job files. Never type passwords. No keys, no YouTube, nothing Public.
