# SONIROIZ KEYVORA

Pemetaan keyboard & mouse ke sentuhan layar untuk game Android (Kotlin + XML, landscape).
Tidak ada aimbot/wallhack/ESP, manipulasi memori, modifikasi file game, atau bypass anti-cheat.

## Cara mendapatkan APK
**Opsi A – GitHub Actions (tanpa install apa pun)**
1. Buat repo GitHub baru, upload seluruh isi folder ini.
2. Tab *Actions* → workflow *Build APK* berjalan otomatis (atau *Run workflow*).
3. Unduh artifact `SONIROIZ-KEYVORA-debug-apk` → install `app-debug.apk`.

**Opsi B – Android Studio**
Open folder ini → tunggu Gradle sync → *Build > Build APK(s)*.
(Gradle wrapper tidak disertakan; Android Studio membuatnya otomatis, atau jalankan `gradle wrapper`.)

## Setelah install
1. Settings → *Buka setelan aksesibilitas* → aktifkan **SONIROIZ KEYVORA**.
   Android 13+ untuk APK manual: Info Aplikasi → ⋮ → *Izinkan setelan terbatas* dulu.
2. Games → *Add Game* → pilih game.
3. Keymap → *Create Keymap* (pilih template) → atur di editor → Save.
4. Games → atur keymap game → *START*.

## Isi
- Splash, Home (status mouse/keyboard/layanan/game/profil nyata), Game Library (add/remove/favorit/cari/urut/start),
  Keymap manager (create/rename/duplicate/delete/import/export/set default),
  Editor kanvas landscape (joystick, touch, mouse click, keyboard key, swipe, macro rekam, free look, scroll, long press,
  undo/redo, grid, safe area, panel properti per tipe, deteksi konflik, test preview),
  Floating ball + panel (mapping, kunci mouse, crosshair, monitor layar), Crosshair (10 gaya), Sensitivitas,
  Info perangkat, Perangkat input, Uji input.

## Batasan jujur (belum diuji di perangkat nyata!)
- Kode sudah dicek tipenya terhadap android.jar API 34, tetapi **belum pernah dijalankan di perangkat**. Harapkan bug; laporkan.
- Sentuhan disuntikkan lewat `AccessibilityService.dispatchGesture` (latensi ~60 ms, maks ±9 sentuhan sekaligus).
- Mouse (klik, wheel, Free Look) butuh *pointer capture* lewat overlay fokus; bisa mengganggu fokus jendela game. Eksperimental.
- Overlay dihosting AccessibilityService, jadi tidak ada izin "tampil di atas aplikasi lain" terpisah.
- FPS game orang lain tidak tersedia untuk aplikasi biasa → ditampilkan `UNAVAILABLE`. Hanya refresh rate layar yang ditampilkan, dengan label jelas.
- Beberapa game melarang input otomatis; Anda bertanggung jawab mematuhi aturan game.
- Tidak diimplementasikan dari spesifikasi awal: ukuran APK 10 MB (tanpa file dummy, ukuran nyata ±5–6 MB), Response Delay, FPS graph,
  screenshot shortcut, Gamepad mapping, fragment Profile/About terpisah (profil game = pilihan keymap per game; About ada di Settings).

## Lisensi
Font Orbitron & Rajdhani: SIL OFL 1.1 (folder `LICENSES`).
