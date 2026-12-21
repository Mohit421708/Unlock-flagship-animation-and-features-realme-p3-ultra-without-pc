# Unlock-flagship-animation-and-features-realme-p3-ultra-without-pc
Unlock flagship animations, live blurs, and edge contour strokes on Realme P3 Ultra (RMX5030IN) without PC or root. Back up data first, downgrade to Realme UI 6, run the Shizuku &amp; TransitionPlayer scripts (tp-start.sh / tp.sh) to apply your tier and blur settings, then update back to Realme UI 7 to keep them.

## Required Downloads
* **Realme UI 6 Rollback Package (`RMX5030`):** [Download Official ZIP](https://download.c.realme.com/flash/Rollbackpack/RMX5030/1767_sign_RMX5030_11_A_OTA_0500_all_hq8vj1_00011011.zip)
* **aShell You:** [Download latest APK from GitHub Releases](https://github.com/DP-Hridayan/aShellYou/releases/latest)
* 


# Unlock Flagship Animation and Features — Realme P3 Ultra Without PC

A **non-root** Shizuku & **aShell You** guide for the **Realme P3 Ultra (`RMX5030`)** to unlock flagship-tier animations (`persist.sys.oplus.anim_level 1`), live material blurs, and edge contour strokes without a PC, bootloader unlock, or root access.

> ⚠️ **WARNING: Data Wipe on Downgrade**
> Rolling back from **Realme UI 7** to **Realme UI 6** will erase all personal data on your device. Back up your photos, chats, and local files before starting, and charge your battery to at least 50%.

---

## Step 1: Downgrade from Realme UI 7 to Realme UI 6
1. **Back up everything** important to Google Drive, a PC, or a pendrive.
2. **Download the official rollback package** for your **Realme P3 Ultra (`RMX5030`)** (`.zip` file) directly to your phone's internal storage.
3. **Enable Developer options:** Go to **Settings → About device → Version** and tap **Build number** 7 times.
4. **Install via Local Install:** Go to **Settings → About device → Realme UI** (Software Update) → tap the **three-dot menu** (top right) → **Local install** → select the downloaded Realme UI 6 rollback `.zip` → tap **Extract** and **Install**.
5. Let the phone reboot and finish initial setup on **Realme UI 6**.

*(Video walkthrough for rolling back Realme UI 7 → 6: [YouTube Downgrade Guide](https://www.youtube.com/watch?v=WVqIqHONZ-Q))*

---

## Step 2: Set Up Shizuku & aShell You (No PC)
1. Place `tp-start.sh` and `tp.sh` inside `/sdcard/Download/`.
2. Enable **Wireless debugging** under **Settings → System & updates → Developer options**.
3. Open **Shizuku**, pair it using the Wireless debugging pairing code, and tap **Start**.
4. Open **aShell You** and grant it Shizuku permission.

---

## Step 3: Run the Commands Through aShell You
Open **aShell You** and run each command below one by one *(do NOT put `adb shell` in front of them)*:

### 1. Copy Scripts & Set Permissions
```sh---
cp /sdcard/Download/tp-start.sh /sdcard/Download/tp.sh /data/local/tmp/ && chmod 755 /data/local/tmp/tp-start.sh /data/local/tmp/tp.sh && ls -l /data/local/tmp/tp*.sh
### 2.Check Initial Status --
sh /data/local/tmp/tp.sh status

### 3. Clean Old Socket & Start tp-start.sh---

sh /data/local/tmp/tp.sh exit 2>/dev/null; rm -f /data/local/tmp/tp.sock /data/local/tmp/tp-server.log; (sleep 4 && sh /data/local/tmp/tp-start.sh) >/dev/null 2>&1 & echo "Go to HOME screen now, wait 5s, then tap an app icon"
### 4. Verify Server Status---

sh /data/local/tmp/tp.sh status

(If it is not running yet, run this and repeat the Home → wait 5s → tap app icon step:)
(sleep 4 && sh /data/local/tmp/tp-start.sh) >/dev/null 2>&1 &


### 5. Check current animation level--- 
sh /data/local/tmp/tp.sh exec "getprop persist.sys.oplus.anim_level"


### 6. Unlock Flagship Animation Level--
sh /data/local/tmp/tp.sh exec "setprop persist.sys.oplus.anim_level 1"


### 7. Enable Live Material Blur & Contour Stroke ---
settings put system system_material_blur_enable 1
settings put system system_material_stroke_enable 1


### 8. Reload Launcher & SystemUI to Apply ---
am force-stop com.android.launcher
am crash com.android.systemui

Step 4: Update Back to Realme UI 7
1. Once you confirm the flagship animations, live blur, and contour stroke are active on Realme UI 6, open Settings → About device → Realme UI.
2. Download and install the official Realme UI 7 (Android 16) OTA update.
3. Reboot and enjoy the unlocked animations and blur features on Realme UI 7.
Enjoy
