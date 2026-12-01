# Panduan Proyek ArknightsDB untuk AI

## Tujuan

Bangun dan rawat basis data operator playable Arknights, termasuk operator kolaborasi. Anggap struktur dan data yang sudah ada sebagai sumber kebenaran proyek. Jangan mengarang data yang tidak didukung sumber; gunakan JSON `null` atau array kosong sesuai skema jika suatu nilai memang tidak tersedia.

## Struktur folder

```text
Project_arknightsDB/
├── Note.md
├── OperatorList.json
├── OperatorSources.json
└── Operators/
    └── <codeName><fileNo>/
        ├── <codeName>detail.json
        └── narrative.json
```

- Nama folder operator adalah gabungan `codeName` dan `fileNo`, tanpa pemisah.
- Jangan membuat kembali JSON ringkas `[codeName].json` langsung di `Operators/`; file tersebut pernah dihapus sesuai permintaan.
- Setiap folder operator berisi satu file detail dan satu `narrative.json`.
- Tidak ada aset gambar operator di struktur proyek saat ini. Jangan mengunduh atau menambahkan gambar tanpa permintaan baru.
## Sumber dan pembaruan

- Gunakan Arknights Terra Wiki (`https://arknights.wiki.gg/`) untuk data operator yang tercakup di sana.
- Gunakan data game Arknights yang sesuai server untuk statistik, talent, skill, dan base skill. Data EN dapat dipakai untuk operator yang sudah tersedia di Global; data CN dapat menjadi rujukan untuk operator CN-only.
- Simpan semua URL dan tanggal pemeriksaan sumber, termasuk sumber cerita/dialog, hanya di `OperatorSources.json`.
- `OperatorSources.json` merangkum sumber dalam grup `gameData.EN`, `gameData.CN`, `wiki`, `derived`, dan `narrative`. Referensi rilis khusus dikelompokkan di `specialReleaseReferences`; aturan dan batasan data dirangkum di `dataNotes`.
- Jika data tidak ditemukan atau belum terkonfirmasi, jangan menebak. Gunakan `null`/array kosong yang sesuai dan catat keterbatasannya.
- Tag operator harus berbahasa Inggris. Normalisasikan tag Mandarin ke padanan Inggris yang tepat; jangan mengubah nama diri hanya untuk menerjemahkannya.
- Terjemahkan data berbahasa Mandarin ke bahasa Inggris. Jika terjemahan Inggrisnya belum resmi, tandai sebagai terjemahan tidak resmi di `OperatorSources.json`.
- Jangan menyalin teks cerita, plot, atau baris dialog secara verbatim ke basis data.

## `OperatorList.json`

File ini adalah indeks utama dan berbentuk object:

```json
{
  "summary": {},
  "operators": []
}
```

`summary` memuat tanggal snapshot, jumlah operator per server, jumlah entri file, URL sumber roster, jumlah faction unik, dan `factionCounts`.

Setiap entri `operators` hanya memuat field berikut, dalam urutan ini:

1. `InternalName`
2. `fileNo`
3. `codeName`
4. `realName`
5. `DateofBirth`
6. `class`
7. `branch`
8. `release`

Aturan field:

- `InternalName` adalah ID internal game; jangan menggantinya dengan `id`.
- `realName` harus sama dengan `codeName` jika nama asli memang sama; jika tidak diketahui, gunakan `null`.
- `DateofBirth` memakai ejaan tanggal seperti yang dipublikasikan wiki, atau `null` jika tidak tersedia.
- Field profil yang lebih lengkap tetap tersedia di `profile` pada file detail operator, bukan di indeks ini.
- `release` menggunakan key `global` dan `China` (huruf besar pada `China`). Setiap server berisi `{ "event": "...", "date": "YYYY-MM-DD" }` atau `null` jika belum playable di server tersebut.
- `release.event` adalah nama event/update, bukan nomor versi klien. Jangan menambahkan field lama `note` atau key `cn`.

### Ringkasan dan urutan

- `summary.entriesInFile` harus cocok dengan jumlah entri operator.
- `summary.uniqueFactionCount` dan `summary.factionCounts` adalah metadata snapshot sumber roster; jangan menghitung ulang dari entri indeks yang tidak menyimpan field faction.
- Urutkan roster berdasarkan tanggal debut playable paling awal di antara `release.global.date` dan `release.China.date`. Nilai `null` tidak dipakai sebagai tanggal.
- Total server adalah angka eksternal dari sumber wiki; jangan mengubahnya agar sama dengan jumlah entri file tanpa bukti. Tanggal dan cakupan pemeriksaan sumber disimpan di `OperatorSources.json`.

## Folder operator dan file detail

`<codeName>detail.json` mengelompokkan data dengan urutan top-level berikut:

```text
profile
recruitment
stat
potential
talent
skill
baseskill
```

`profile` memuat data identitas, klasifikasi, trait, tag, riwayat/kemampuan, organisasi, negara, tim, dan faction. Urutkan `branch` setelah `class`, serta `tag` setelah `position`. Indeks operator di `OperatorList.json` hanya menyimpan delapan field yang didokumentasikan di atas.

`recruitment` hanya memuat:

```text
limited
isAlter
alterOf
release
```

Jangan menduplikasi `rarity`, `class`, `branch`, `position`, atau `tag` di `recruitment`.

Struktur `stat`:

- `Attributes`: promosi tertinggi yang tersedia dan level maksimum pada promosi tersebut, serta keterangan basis perhitungan.
- `HP`, `ATK`, `DEF`, `RES`, `redeploymentTime`, `DP`, `block`, dan `attackInterval`.
- `trustBonus` memisahkan bonus trust dari statistik dasar.
- Gunakan promosi tertinggi yang benar-benar tersedia bagi operator. Jika tidak mencapai Elite 2, nyatakan promosi aktual di `stat.Attributes.promotion`.
- Statistik dasar tidak memasukkan bonus trust atau potential.

Struktur `potential`:

- Array berisi rank `1` sampai `6` yang tersedia.
- Rank 1 adalah kondisi dasar; rank berikutnya mencatat efek upgrade yang benar.

Struktur `talent`:

- Array objek `{ "name": "...", "details": [...] }`.
- Setiap detail memuat kondisi promosi dan satu atau lebih deskripsi untuk variasi potential yang relevan.

Struktur `skill`:

- Setiap skill mencatat nama, `activation`, `spType`, `duration`, dan `levels`.
- Simpan hanya level `7` dan `M3` (level 10 game). Jika salah satu level tidak tersedia, simpan level yang tersedia saja.
- Jangan menggunakan label `10`; level maksimum yang dimaksud harus ditulis `M3`.

Struktur `baseskill`:

- Setiap entri memuat `name`, `condition`, `effect`, dan `buffId`.
- `name` dan `effect` tidak boleh `null` jika sumbernya tersedia.
- Jangan gunakan placeholder seperti `See source for the full effect.`. Tulis efek ringkas yang akurat berdasarkan data sumber; jangan mengarang nilai atau kondisi.

File detail tidak boleh memuat field `story`, `plot`, atau `sources`. Metadata sumber proyek berada di `OperatorSources.json`.

### `narrative.json`

File ini menyimpan ringkasan cerita dan parafrasa dialog operator secara terpisah dari data detail:

```json
{
  "operator": "Amiya",
  "story": [
    {
      "title": "Judul cerita",
      "summary": "Ringkasan dengan kata-kata sendiri.",
      "sourceRefs": ["narrative.Amiya.story"]
    }
  ],
  "dialogue": [
    {
      "context": "Konteks atau kategori dialog",
      "paraphrase": "Parafrasa singkat dengan kata-kata sendiri.",
      "sourceRefs": ["narrative.Amiya.dialogue"]
    }
  ]
}
```

- Buat file ini di setiap folder operator. `story` dan `dialogue` berupa array kosong jika belum ada data terverifikasi.
- Isi hanya ringkasan cerita atau parafrasa dialog; jangan menyalin transkrip, plot, atau baris dialog verbatim.
- `sourceRefs` merujuk ke catatan sumber operator terkait di `OperatorSources.json`, di bawah `sources.narrative`. Jangan menaruh URL atau tanggal pemeriksaan di file ini.
- Jangan mengarang isi atau sumber; biarkan array kosong jika belum diverifikasi.
- Tambahkan URL dan `checkedAt` per operator dan per bagian (`story`/`dialogue`) hanya setelah halaman sumber tersebut diperiksa. Gunakan `relatedUrls` untuk halaman tambahan yang mendukung bagian yang sama. Setiap `sourceRefs` harus cocok dengan key yang tersedia.
- Cakupan ringkasan tidak boleh dianggap lengkap hanya karena 435 file tersedia; bagian tanpa sumber terverifikasi harus tetap berupa array kosong dan keterbatasan cakupan dicatat.
- Field ini hanya berlaku di `narrative.json`; jangan menambahkannya ke file detail operator.

## Konsistensi saat menambahkan atau memperbarui operator

1. Baca file dan sumber terkait sebelum mengubah data; pertahankan perubahan yang sudah ada.
2. Verifikasi identitas operator, server playable, tanggal/event debut, status limited/alter, dan data profil.
3. Perbarui entri di `OperatorList.json` dan file detail dalam satu perubahan yang konsisten.
4. Perbarui `summary`, `factionCounts`, `uniqueFactionCount`, serta `OperatorSources.json` jika data atau sumber berubah.
5. Pastikan field indeks yang tersedia di master (`InternalName`, `codeName`, `realName`, `DateofBirth`, `class`, `branch`, dan `release`) konsisten dengan file detail.
6. Simpan JSON UTF-8 yang valid, dengan `null` JSON (bukan string `"null"`), tanpa komentar atau trailing comma.

## Pemeriksaan sebelum menyelesaikan perubahan

- Semua JSON dapat diparse.
- Setiap operator memiliki `InternalName` unik dan satu folder operator yang tidak bertabrakan.
- Jumlah folder dan file detail harus sesuai dengan jumlah entri master.
- Setiap folder operator memiliki `narrative.json` yang valid.
- Tidak ada JSON operator langsung di root `Operators/`.
- Semua field indeks yang tersedia dan juga tercatat di detail konsisten; key server tetap `global` dan `China`.
- `summary.entriesInFile`, jumlah faction unik, dan `factionCounts` sesuai data aktual.
- Level skill hanya berlabel `7` atau `M3`.
- Tidak ada placeholder deskripsi dan tidak ada `name`/`effect` base skill yang kosong jika data tersedia.
- File detail tidak boleh memuat field `story`, `plot`, atau `sources`; narasi disimpan di `narrative.json` dan harus berupa ringkasan/parafrasa, bukan transkrip.