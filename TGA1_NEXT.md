# TGA1 NEXT - after gotland_world_night 271-540 is done: iran_missile_city, frames 361-720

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
