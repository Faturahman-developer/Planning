# Life OS · Smart Shift Planner

Aplikasi web pribadi (satu pengguna) untuk membangun konsistensi harian seorang **Floor Leader restoran cepat saji dengan shift dinamis**. Fokusnya: kerja/SOP, ibadah, workout, skill (Bahasa Inggris + keuangan/saham), dan narik inDriver berbasis komitmen waktu, tanpa burnout.

Bahasa UI: **Indonesia**. Target utama: **HP (mobile-first)**. Tanpa backend, tanpa database server.

## Ringkasan teknis (baca ini dulu)

| Hal | Detail |
|---|---|
| Struktur | **Satu file**: `index.html` (HTML + CSS + JS vanilla di dalamnya) |
| Build | Tidak ada. Tidak ada npm, bundler, atau framework |
| Penyimpanan | `localStorage`, key `lifeos.v1`, satu objek JSON (`S`) |
| Backup | Export/Import JSON di tab Atur |
| Jaringan | Hanya Google Fonts (Sora) dan API jadwal sholat Aladhan. Keduanya opsional, app tetap jalan offline |
| Deploy | Static site di Vercel (Framework Preset: Other, tanpa build command) |
| Rendering | `render()` menimpa `innerHTML` seluruh `#app` dan `#nav` setiap ada perubahan state |

## Konsep produk

1. **Tipe hari (shift)**, dipilih per hari:
   - `open` Opening 06:00–15:00
   - `mid` Middle 12:00–21:00
   - `close` Closing 16:00–01:00 (pulang larut, tidak ada narik/workout berat setelah pulang secara default)
   - `off` Day Off, fleksibel dan paling panjang
2. **Jadwal harian dibangun otomatis** dari template shift (**mode Template**) atau hanya dari jam kerja + ibadah lalu diisi sendiri (**mode Custom**). Hari bisa dibiarkan tanpa shift, durasi tiap blok bisa diisi persis (menit), urutan blok bisa digeser drag, blok **bebas** bisa ditambah kapan saja, blok **pilar opsional** (workout, english, finance, SOP, narik) bisa dinyalakan/dimatikan sehingga chip pilar di header mengikuti, dan blok sesudahnya **bergeser otomatis** (cascading).
3. **Deteksi konflik**: tidur kurang dari minimum sehat, atau aktivitas sebelum kerja melewati jam masuk. Solusi yang ditawarkan: Mode Lelah, atau blok opsional dilewati otomatis.
4. **Mode Lelah**: menurunkan semua durasi ke versi minimum supaya streak tidak putus.
5. **Streak harian ("Day N")**: motivasi utama. Pengguna harus merasa rugi jika streak putus.
6. **Evaluasi** bulanan dan tahunan dari data yang tercatat.

## Struktur kode di `index.html`

Urutan di dalam `<script>`:

1. **Helper waktu**: `tm('HH:MM')` → menit, `hm(menit)` → `'HH:MM'` (wrap 24 jam), `dur(menit)` → `'1j 30m'`, `dstr(Date)` → `'YYYY-MM-DD'`.
2. **State**: `DEF` (default), `S` (state aktif), `save()`, `getDay(ds)`.
3. **Katalog**:
   - `C`: katalog blok aktivitas. Field: `n` nama, `p` pilar, `d` durasi default (menit), `m` durasi Mode Lelah, `f` blok tetap (tidak ikut dikecilkan Mode Lelah).
   - `SH`: template shift. `w` jam kerja `[mulai, selesai]` dalam menit (bisa >1440 untuk melewati tengah malam), `pre` rantai blok sebelum kerja, `post` rantai sesudah kerja. Item rantai berbentuk `[idBlok, durasi, aktifDefault]`. Durasi `0` pada `narik` berarti ambil dari `cfg.narik[shift]`.
   - `OPT`: daftar id blok opsional pilar, diturunkan otomatis dari `C` (semua `C[id].p`). Saat ini: workout, english, finance, sop, narik.
   - `PR`: 5 waktu sholat. `PIL`: label 5 pilar. `WO`/`EN`/`FI`: panduan workout, Inggris, keuangan yang berotasi per hari.
4. **Engine**:
   - `dayWake(ds)` / `dayBed(ds)` / `sleepBetween(bed, wake)`: jam bangun & tidur lintas-hari, termasuk pecah Subuh.
   - `dayBuild(ds)`: menyusun blok harian (urutan custom, kerja tetap, blok bebas, auto-skip blok opsional demi tidur). Mode `custom` tidak memakai rantai template.
   - `requiredWake(ds)`: jam bangun paling lambat agar kerja & blok sebelum kerja (atau blok bebas paling awal) tetap muat.
   - `plan(ds)`: menghasilkan `{d, blocks, off, warns, sleep:{last,tonight}, autoSkipped}` untuk tanggal `ds`.
   - `pillars(ds)`: menghitung `d.pd` (status per pilar) dan `d.ok` (hari selesai).
   - `allStreak()`: streak berjalan sampai kemarin.
5. **Aksi** (dipanggil dari `onclick`/`onpointerdown` inline, jadi harus global): `tog`, `setShift`, `setMode`, `tired`, `bump`, `setDur`, `toggleOpt`, `skipBlk`, `addFree`, `updFree`, `delFree`, `hideWarn`, `clearWarn`, `dragStart`, `openBlk`, `moveBlk` (cadangan), `setName`, `move`, `field`, `narikF`, `ex`, `setTheme`, `exp`, `imp`, `reset`, `fetchBtn`.
6. **View**: `vToday()`, `vEval()`, `vSet()`, dipilih oleh `render()` berdasarkan variabel `view` (`'today' | 'eval' | 'set'`).

## Model data

```js
S = {
  cfg: {
    city, country, start,            // start = tanggal mulai (YYYY-MM-DD)
    wake: {open, mid, close, off},   // 'HH:MM' jam bangun DASAR (fallback/titik awal)
    sleepMin,                        // minimum sehat, jam (default 7)
    sleepTarget,                     // target tidur, jam (default 8) -> penentu jam bangun
    bedOff,                          // jam tidur dasar Day Off (dipakai bila besok tidak memaksa)
    subuhBreak,                      // jeda bangun Subuh lalu lanjut tidur, menit
    narik: {open, mid, close, off},  // durasi default narik, menit
    prayer: {subuh, dzuhur, ashar, maghrib, isya},
    pdate,                           // tanggal terakhir jadwal sholat diambil dari API
    theme                            // '' (ikut sistem) | 'dark' | 'light'
  },
  days: {
    'YYYY-MM-DD': {
      shift,                         // '' (belum diset) | 'open'|'mid'|'close'|'off'
      mode,                          // 'template' (default) | 'custom'
      tired,                         // Mode Lelah aktif
      done: {blockId: true},         // blok yang dicentang
      dur:  {blockId: menit},        // override durasi manual
      on:   {blockId: true|false},   // override aktif/nonaktif blok (termasuk blok pilar opsional)
      order: [blockId, 'work', ...], // urutan blok custom (null = pakai template shift)
      names: {blockId: 'Judul'},     // judul blok custom
      free: [{id, n, s, u}],         // blok bebas: n nama, s mulai (menit), u durasi (menit)
      warnHide: {sleepLast: true},   // peringatan tidur yang disembunyikan
      narik: {mins, orders, income},
      sop, note,                     // catatan teks
      pd: {ibadah, kerja, sehat, skill, narik},  // true | false | null (null = pilar tidak berlaku hari itu)
      ok                             // true jika semua pilar yang berlaku selesai
    }
  },
  fin: { 'YYYY-MM': {sv, md, iv, bz} }  // tabungan, modal, investasi, catatan bisnis
}
```

Kunci pilar: `ibadah`, `kerja` (label "SOP"), `sehat` (Workout), `skill`, `narik`.

## Logika inti

**Prinsip: tidur = kebutuhan lintas-hari yang dilindungi**
- Tidur dihitung per malam `D → D+1`, bukan per hari kalender. Jam bangun hari ini diturunkan dari jam tidur kemarin + `sleepTarget`; jam kerja & waktu sholat adalah jangkar tetap.
- Prioritas: jam kerja & ibadah tetap → target tidur wajib → blok lain (workout, skill, narik, santai) yang menyesuaikan (digeser/dipotong/dilewati).
- Jika Subuh jatuh di tengah rentang tidur, tidur dipecah: tidur → bangun Subuh ±`subuhBreak` menit → lanjut tidur sampai total target terpenuhi.
- Rujukan durasi: National Sleep Foundation — usia 18–25 tahun 7–9 jam. `sleepTarget` default 8, `sleepMin` default 7 (batas peringatan).

**Engine (`dayWake`, `dayBed`, `dayBuild`, `plan`)**
1. `orderOf(ds)` menentukan urutan blok: template shift, atau `d.order` bila user pernah menggeser. Blok setelah `'work'` di urutan menjadi blok setelah kerja; sebelum `'work'` menjadi sebelum kerja.
2. `wake(D)` = `bed(D-1) + sleepTarget` (ditambah jeda Subuh bila perlu), lalu dibatasi oleh `requiredWake(D)` = jam masuk kerja − total durasi blok sebelum kerja (termasuk blok pilar opsional yang dinyalakan dan berada sebelum kerja). Di mode `custom`, dasarnya jam masuk kerja dikurangi blok pilar opsional yang dipilih di `pre`. Blok bebas paling awal juga bisa mempercepat bangun. Jika batas ini lebih awal, durasi tidur lebih pendek (dan bisa memicu peringatan).
3. `dayBuild` menyusun blok mulai `wake`, menaruh `work` tetap di `SH[shift].w`, lalu melanjutkan blok setelahnya. Mode `custom` hanya menaruh kerja (bila ada), blok pilar opsional yang dipilih, lalu blok bebas; rantai template dilewati. Blok pilar opsional yang dipilih diletakkan mengikuti posisi `pre`/`post` shift-nya (sebelum/sesudah kerja) atau setelah kerja jika tidak ada di template. Blok bebas selalu ditaruh di jam absolut pilihannya, bukan mengalir dari `wake`. Blok sebelum kerja yang tidak muat otomatis mengalir ke setelah kerja (mode template).
4. Durasi blok = `d.dur[id]` → default shift/katalog; Mode Lelah memakai `C[id].m` untuk blok non-`f`.
5. Blok nonaktif masuk `off`. Untuk shift `off`, jam tidur dasar memakai `bedOff`, tetapi digeser lebih awal bila besok punya jam masuk pagi.
6. Jika tidur malam ini di bawah `sleepMin` karena blok opsional (tanpa pilar, bukan `f`), blok itu **dilewati otomatis** dari urutan akhir sampai tidur aman; id-nya dicatat di `autoSkipped`. Blok pilar (workout/skill/narik/SOP) dan blok bebas tidak auto-dihapus. Mode `custom` tidak menjalankan auto-skip sama sekali.
7. `warns` berisi dua jenis: `sleepTonight` (malam ini akan kurang) dan `sleepLast` (semalam kurang). Keduanya tampil dengan segmen tidur + Subuh.
8. Sholat disisipkan sebagai blok penanda (`pray`, 10 menit) di jam dari `cfg.prayer`, bukan bagian rantai. Subuh di shift `close` diberi catatan "bangun sebentar lalu lanjut tidur".

**Status shift kosong**
- Hari baru mulai dengan `shift:''` — tidak ada shift yang tampil terpilih. Ini membedakan hari yang sudah dijadwalkan dari yang belum.
- Saat belum ada shift, UI menampilkan dua tombol alur: **Template otomatis** dan **Custom kosong**. Pilihan ini disimpan di `d.mode` dan tetap terlihat setelah shift dipilih.
- Tap shift yang sudah aktif untuk membatalkan pilihan (`shift:''`). Saat batal, override jadwal hari itu (`done`, `dur`, `on`, `order`, `tired`, `names`) dibersihkan, `mode` kembali `'template'`, `free` dan `warnHide` dikosongkan; catatan/narik tetap.
- Hari tanpa shift: `plan()` mengembalikan `noShift` tanpa blok, tidur, atau peringatan; UI menampilkan ajakan memilih shift. `pillars()` menandai hari itu belum selesai.
- `used()` menghitung hari yang punya shift (termasuk Opening), blok bebas, atau peringatan tersembunyi sebagai hari terjadwal, jadi tidak hilang saat reload.

**Mode Template vs Custom**
- `d.mode='template'` (default): rantai blok lengkap dari `SH[shift].pre/post` (olahraga, belajar, keuangan, SOP, santai) seperti biasa. Blok pilar opsional yang dinyalakan dan belum ada di rantai shift ditambahkan di akhir urutan, lalu bisa digeser.
- `d.mode='custom'`: **hanya** blok kerja (bila shift punya jam kerja) + 5 blok sholat + blok pilar opsional yang dipilih. Tidak ada rantai template, Mode Lelah disembunyikan, dan auto-skip tidak berjalan. Day Off di mode custom berarti hanya ibadah (sampai pengguna memilih blok pilar).
- Ganti mode lewat tombol Template/Custom di bawah pemilih shift (`setMode`). Ganti shift tidak menghapus mode/blok bebas; batal shift mengosongkannya.

**Blok opsional pilar**
- Katalog `OPT` berisi semua blok di `C` yang punya `p` (pilar): workout/sehat, english & finance/skill, sop/kerja, narik/narik. Bagian **Blok opsional pilar** menampilkan tombol toggle tiap blok; status aktif dihitung dari ada/tidaknya blok itu di jadwal hari tersebut.
- `toggleOpt(id)` menyalakan blok (`d.on[id]=true`) bila belum ada, atau mematikannya (`d.on[id]=false`) bila sudah ada. Blok yang menyala otomatis dijadwalkan dan **pilar terkait muncul di header serta ikut evaluasi** (`pillars()`), karena blok punya `p`.
- Berbeda dengan **Blok bebas**: blok bebas tidak punya `p`, jadi menulis nama "Ibadah" di blok bebas tidak menambah pilar apa pun. Blok pilar juga tidak pernah dilewati otomatis, sehingga chip pilar tidak hilang tanpa disengaja.
- Menambahkan `C` baru dengan `p` otomatis memperluas `OPT` dan pilihan di UI (tidak perlu mengubah template shift).

**Blok bebas**
- Blok bebas tersimpan di `d.free` sebagai `{id, n, s, u}`: `n` nama, `s` mulai (menit 0–1439), `u` durasi (5–720 menit). Dikelola lewat bagian **Blok bebas** di bawah jadwal: tambah (`addFree`), ubah nama/jam/durasi (`updFree`), hapus (`delFree`).
- Blok bebas ditempatkan di jam absolut yang dipilih (tidak mengalir dari jam bangun) dan punya tanda border hijau di kartu. Bisa dicentang seperti blok lain, tetapi tidak bisa digeser dan tidak punya panel nama/durasi sendiri.
- Blok bebas tidak punya pilar, jadi tidak mempengaruhi `pillars()`; blok ini juga tidak pernah dilewati otomatis. Blok bebas paling pagi ikut membatasi jam bangun (`requiredWake`).
- Bagian ini tersedia di mode Template maupun Custom, tetapi tidak muncul saat hari masih tanpa shift.

**Menyembunyikan peringatan tidur**
- Setiap kartu peringatan punya tombol `×` (`hideWarn(k)`) yang menyimpan `d.warnHide[k]=true`. Peringatan itu tidak ditampilkan lagi di hari tersebut.
- Kartu tidur menampilkan tautan "Tampilkan" (`clearWarn`) untuk mengosongkan `d.warnHide` dan memunculkan peringatan kembali.

**Kustom blok (geser, durasi, judul)**
- **Geser:** di HP, tahan kartu ±0,3 detik lalu tarik ke atas/bawah (atau langsung tarik dari area jam `⠿`). Di desktop, drag kartu dengan mouse. `touchCardStart`/`dragStart` → `dragMove`/`touchMove` → `dragFinish` menghitung target dari posisi kartu, lalu menulis ulang `d.order` (boleh melewati `'work'`). Tidak ada tombol naik/turun; semua jam dihitung ulang dan blok lain ikut menyesuaikan.
- **Durasi:** tap nama blok → isi **Durasi (menit)** persis sesuai keinginan (0–720), atau pakai tombol ±5 menit. `setDur(id, menit)` menyimpan override di `d.dur`.
- `setName(id, teks)` menyimpan judul custom di `d.names`; kosongkan untuk kembali ke nama default.
- Semua edit hanya untuk tanggal `>= today` (hari lampau terkunci). Blok sholat, blok kerja, dan blok bebas tidak bisa digeser; blok kerja tetap di jamnya. Drag juga dinonaktifkan di mode custom.

**`pillars(ds)`**
- Untuk tiap pilar, ambil blok aktif yang `p`-nya sama. Jika tidak ada → `null` (tidak berlaku). Jika ada → `true` hanya bila **semua** blok pilar itu tercentang.
- `d.ok = true` jika ada minimal satu pilar berlaku **dan** semua pilar yang berlaku `true`.
- Harus dipanggil setelah setiap perubahan centang/shift/durasi (`chg()` sudah melakukannya untuk tanggal yang sedang dibuka).

**Streak (anti-curang)**
- Titik nol perjalanan adalah `cfg.start`, dikunci ke `2026-12-12` (Sabtu) lewat migrasi sekali-jalan (`cfg.migratedDay`). Hari sebelum tanggal itu tidak dihitung.
- `allStreak()` menghitung mundur dari **kemarin**: hanya hari dengan `ok === true`, dan berhenti saat tanggal `< cfg.start`. Hari terlewat → hitungan kembali 0.
- Angka di header: `n = mulai ? allStreak() + (hariIni.ok ? 1 : 0) : 0`, dengan `mulai = hariIni >= cfg.start`. Header **selalu memakai hari ini**, bukan tanggal yang sedang dilihat.
- **Centang (`done`) hanya bisa di hari ini.** Tanggal lampau read-only total (tidak bisa dicentang/diubah) dan tanggal mendatang boleh diatur planning-nya (shift, durasi, blok opsional, mode lelah) tetapi **tidak** bisa dicentang. Guard ada di `chg()/field()/narikF()` dan atribut `disabled` di UI.
- Log narik dan catatan ikut hanya bisa diisi di hari ini.
- Streak per pilar (`streak(k)`) memakai batas `cfg.start` yang sama dan hanya tampil di tab Evaluasi.

**Penyimpanan**
- `save()` membuang entri hari yang kosong (fungsi `used()`), kecuali tanggal yang sedang dibuka, supaya menekan ‹ › tidak mengotori data atau menambah "hari tercatat".
- Statistik di Evaluasi (`stats()`) juga hanya menghitung hari yang `used()`.

**Jadwal sholat**
- `fetchPrayer()` memanggil `https://api.aladhan.com/v1/timingsByCity?...&method=20` (metode Kemenag). Dipanggil otomatis saat load jika `cfg.pdate` bukan hari ini. Jika gagal, nilai manual/default di `cfg.prayer` dipakai. Nilai default adalah perkiraan untuk Bandung.

## Konvensi UI (jaga konsistensi)

- **Satu warna aksen: hijau** (`--em`) di atas netral gelap/terang. `--am` sengaja disamakan dengan hijau. Merah (`--rd`) hanya untuk peringatan bentrok jadwal atau tidur kurang. Jangan menambah warna aksen baru.
- Tema lewat `data-theme` di `<html>` dan CSS variable di `:root` / `[data-theme=light]`. Pengaturan tema ada di tab Atur, bukan di header.
- Font: **Sora** untuk seluruh UI. Header "Day N" sengaja kecil, tipis, dengan jarak lega.
- Header hanya berisi: label "Day", angka streak, progress bar tipis, chip pilar. Jangan menambah teks motivasi panjang. Satu kalimat pendek hanya muncul saat streak terancam.
- Chip pilar memakai grid dengan tinggi tetap, jadi tidak bergeser saat ○ berubah jadi ✓.
- Layout maksimal 520px, tombol minimal tinggi 40px, radius sudut seragam, bottom nav 3 kolom sama lebar.
- Detail sekunder (durasi, panduan, lewati blok, judul) disembunyikan di balik ketukan pada nama blok. Log narik, catatan, dan blok opsional ada di `<details>`.
- Blok bisa di-custom: tap nama → ubah **Nama blok** dan **Durasi (menit)** persis. Untuk urutan, tahan kartu lalu geser (di HP) atau drag dengan mouse (di desktop); area jam `⠿` bisa langsung ditarik tanpa menunggu. Jam blok lain otomatis menyesuaikan dan tetap menghormati jam kerja. Blok sholat & kerja terkunci dari geser.
- Shift yang belum diset tampil tanpa tombol aktif; tap shift aktif sekali lagi untuk mengosongkan hari itu. Saat shift sudah dipilih, tombol Template/Custom muncul di bawahnya.
- Kartu tidur menampilkan "Tidur malam ini" (total + segmen Subuh) dan ringkasan "Semalam". Merah hanya bila di bawah `sleepMin`.
- Peringatan tidur punya tombol `×` kecil di kanan atas; jika disembunyikan, kartu tidur menampilkan tautan "Tampilkan".
- Blok bebas tampil seperti kartu biasa dengan border hijau, tanpa panel edit; pengaturannya ada di `<details>` **Blok bebas**.
- Blok pilar opsional punya `<details>` **Blok opsional pilar** berisi tombol toggle (✓ bila aktif) dengan label pilar. Chip pilar di header hanya muncul bila ada blok pilar aktif; ini cara menyamakan tampilan header dengan pilihan blok. Blok bebas tidak pernah menambah chip.
- Input teks memakai `onchange` (bukan `oninput`) supaya `render()` tidak menghapus fokus saat mengetik.

## Cara memodifikasi

- **Tambah jenis blok**: tambahkan di `C`, lalu masukkan ke rantai `pre`/`post` di `SH`. Jika punya `p` (pilar), otomatis ikut perhitungan `pillars()`.
- **Blok bebas**: tidak perlu menambah `C`; blok disimpan per hari di `d.free` dan langsung ditaruh di jam absolutnya oleh `dayBuild()`. Blok bebas sengaja tidak punya pilar dan tidak ikut auto-skip.
- **Blok pilar opsional**: beri `p` pada entri `C`; entri otomatis masuk `OPT` dan muncul di bagian **Blok opsional pilar**. `toggleOpt()` menulis `d.on`; `specOf()` memberi spesifikasi fallback untuk blok pilar yang tidak ada di rantai shift, sehingga bisa dijadwalkan tanpa mengubah template per shift.
- **Mode custom**: `dayBuild()` melewati rantai `pre`/`post` saat `d.mode==='custom'`; `requiredWake()` memakai jam masuk kerja saja. Untuk mengubah perilaku, ubah cabang `mode` di kedua fungsi itu.
- **Ubah jam kerja/shift**: edit `SH[...].w` (menit sejak 00:00, boleh lebih dari 1440); `cfg.wake` hanya jam bangun dasar/fallback karena tidur kini lintas-hari.
- **Ubah kebutuhan tidur**: `cfg.sleepTarget` (target penentu bangun), `cfg.sleepMin` (batas peringatan), `cfg.subuhBreak` (jeda Subuh). Kunci auto-skip ada di `dayBuild()`—blok tanpa pilar (`c.p`) dan bukan `f` yang boleh dilewati demi tidur.
- **Ubah urutan default blok**: atur `SH[shift].pre` / `.post`. User tetap bisa menimpanya per hari lewat `d.order`.
- **Tambah pilar**: tambahkan di `PIL`, beri `p` pada blok terkait. Kolom chip header menyesuaikan jumlah pilar yang berlaku.
- **Ubah syarat streak**: ubah perhitungan `d.ok` di `pillars()`. Pilar tertentu bisa dikecualikan di sana.
- **Perubahan skema data**: harus kompatibel mundur. Pengguna menyimpan data di browser dan melakukan backup JSON. Beri nilai default untuk field baru di `getDay()` / `DEF`, dan jangan mengganti key `lifeos.v1` tanpa migrasi.
- Karena handler memakai `onclick="..."` inline, fungsi dan variabel yang dirujuk (`view`, `date`, dll.) harus tetap berada di scope global script.

## Cara uji cepat tanpa browser

Ekstrak isi `<script>` lalu jalankan di Node dengan stub `document`, `localStorage`, `matchMedia`, dan `fetch`. Panggil `render()` untuk tiap `view`, serta `setShift(...)`, `tog(...)`, `tired()` untuk tiap shift, lalu pastikan tidak ada exception dan `allStreak()` bernilai sesuai ekspektasi.

## Deploy

1. Push folder ini ke GitHub.
2. Vercel → Add New Project → pilih repo → Framework Preset **Other**, tanpa build command → Deploy.

## Batasan dan ide lanjutan

- Belum ada: tampilan perencana mingguan, notifikasi/pengingat, sinkronisasi antar perangkat (saat ini hanya Export/Import JSON), fitur "bekukan streak", PWA/offline cache.
- Satu pengguna, satu perangkat per data. `localStorage` bisa hilang jika browser dibersihkan, jadi sarankan Export berkala.
- Jam default (bangun, durasi blok, jam tidur) adalah asumsi dan bisa diubah di tab Atur.
