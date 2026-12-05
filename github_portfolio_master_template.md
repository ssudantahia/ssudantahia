&lt;!-- =========================================================================
  TEMPLATE PORTOFOLIO MASTER GITHUB (.MD) — STANDAR INDUSTRI &amp; MODERN
  =========================================================================
  Cara pakai cepat:
  1. Salin seluruh isi file ini ke file README.md di repositori profil GitHub
     Anda (nama repositori harus sama persis dengan username GitHub Anda,
     misal: budi-santoso/budi-santoso).
  2. Gunakan fitur Find &amp; Replace (Ctrl+H / Cmd+H) untuk mengganti semua teks
     di dalam tanda kurung siku [CONTOH_PLACEHOLDER] dengan data asli Anda.
  3. Semua teks di dalam tanda komentar HTML seperti ini tidak akan tampil
     di halaman GitHub, jadi aman dibiarkan sebagai catatan pribadi Anda.
  4. Hapus bagian &quot;PANDUAN MASTER KUSTOMISASI&quot; di paling bawah sebelum publish.
========================================================================= --&gt;


&lt;!-- =========================================================================
  BAGIAN 1: HERO BANNER ADAPTIF (DARK MODE &amp; LIGHT MODE)
  -------------------------------------------------------------------------
  FUNGSI:
  Menampilkan banner gelombang modern di bagian paling atas profil.
  Menggunakan tag HTML &lt;picture&gt; terbaru yang didukung GitHub agar warna
  banner otomatis berubah mengikuti tema pengunjung (Gelap / Terang).

  YANG PERLU DIGANTI:
  - text=[NAMA%20LENGKAP]      -&gt; Ganti nama Anda (spasi ditulis %20).
  - desc=[PERAN%20UTAMA]       -&gt; Ganti jabatan/tagline (spasi ditulis %20).
  - color=0:0F172A,100:1E3A8A  -&gt; Kode warna gradasi Hex tanpa tanda &#39;#&#39;.
  - fontColor=F8FAFC           -&gt; Warna teks banner (Hex tanpa &#39;#&#39;).
  - type=waving                -&gt; Bentuk banner: waving, rect, soft, rounded,
                                  cylinder, transparent, venomb, shark.
========================================================================= --&gt;

&lt;div align=&quot;center&quot;&gt;
  &lt;picture&gt;
    &lt;!-- Tampil otomatis jika pengunjung memakai GitHub Dark Mode --&gt;
    &lt;source media=&quot;(prefers-color-scheme: dark)&quot; srcset=&quot;https://capsule-render.vercel.app/api?type=waving&amp;color=0:0F172A,50:1E293B,100:2563EB&amp;height=210&amp;section=header&amp;text=[NAMA%20LENGKAP]&amp;fontSize=42&amp;fontColor=F8FAFC&amp;fontAlignY=38&amp;desc=[PERAN%20UTAMA%20%7C%20SPESIALISASI]&amp;descAlignY=60&amp;descSize=18&amp;animation=fadeIn&quot; /&gt;
    &lt;!-- Tampil otomatis jika pengunjung memakai GitHub Light Mode --&gt;
    &lt;source media=&quot;(prefers-color-scheme: light)&quot; srcset=&quot;https://capsule-render.vercel.app/api?type=waving&amp;color=0:DBEAFE,50:93C5FD,100:2563EB&amp;height=210&amp;section=header&amp;text=[NAMA%20LENGKAP]&amp;fontSize=42&amp;fontColor=0F172A&amp;fontAlignY=38&amp;desc=[PERAN%20UTAMA%20%7C%20SPESIALISASI]&amp;descAlignY=60&amp;descSize=18&amp;animation=fadeIn&quot; /&gt;
    &lt;!-- Gambar cadangan (fallback) jika browser tidak mendukung tag picture --&gt;
    &lt;img alt=&quot;Header Banner [NAMA_LENGKAP]&quot; src=&quot;https://capsule-render.vercel.app/api?type=waving&amp;color=0:0F172A,100:2563EB&amp;height=210&amp;section=header&amp;text=[NAMA%20LENGKAP]&amp;fontSize=42&amp;fontColor=F8FAFC&amp;fontAlignY=38&amp;desc=[PERAN%20UTAMA%20%7C%20SPESIALISASI]&amp;descAlignY=60&amp;descSize=18&amp;animation=fadeIn&quot; width=&quot;100%&quot; /&gt;
  &lt;/picture&gt;
&lt;/div&gt;


&lt;!-- =========================================================================
  BAGIAN 2: ANIMASI TEKS MENGETIK (DYNAMIC TYPING SVG)
  -------------------------------------------------------------------------
  FUNGSI:
  Menampilkan sub-headline dinamis dengan efek mengetik otomatis untuk
  memperkenalkan keahlian inti Anda secara modern.

  YANG PERLU DIGANTI:
  - lines=... -&gt; Pisahkan setiap kalimat dengan tanda titik koma (;).
                 Ganti spasi dengan tanda plus (+).
  - color=3B82F6 -&gt; Warna teks dalam format Hex tanpa tanda &#39;#&#39;.
  - font=JetBrains+Mono -&gt; Jenis huruf (bisa ganti Fira+Code, Inter, Poppins).
========================================================================= --&gt;

&lt;div align=&quot;center&quot;&gt;
  &lt;a href=&quot;https://[DOMAIN_PORTFOLIO_ANDA]&quot;&gt;
    &lt;img src=&quot;https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;weight=600&amp;size=20&amp;duration=3200&amp;pause=1000&amp;color=3B82F6&amp;center=true&amp;vCenter=true&amp;multiline=false&amp;repeat=true&amp;width=700&amp;lines=[TAGLINE+1+MISAL+Membangun+Sistem+Skalabel];[TAGLINE+2+MISAL+Full-Stack+Engineering+%26+Cloud];[TAGLINE+3+MISAL+Terbuka+untuk+Kolaborasi+Teknis]&quot; alt=&quot;Typing SVG&quot; /&gt;
  &lt;/a&gt;
&lt;/div&gt;

&lt;br /&gt;


&lt;!-- =========================================================================
  BAGIAN 3: BARIS TOMBOL AKSI &amp; KONTAK (SHIELDS.IO MODERN BADGES)
  -------------------------------------------------------------------------
  FUNGSI:
  Menyediakan tautan cepat ke situs portofolio, LinkedIn, Email, dan CV
  menggunakan gaya &quot;for-the-badge&quot; yang tegas dan profesional.

  YANG PERLU DIGANTI:
  - href=&quot;https://...&quot; -&gt; Ganti dengan URL akun/dokumen asli Anda.
  - Format URL Badge:
    https://img.shields.io/badge/[TEKS_TOMBOL]-[WARNA_HEX]?style=for-the-badge&amp;logo=[NAMA_LOGO]&amp;logoColor=white
  - Untuk menghapus tombol yang tidak dipakai, hapus seluruh blok &lt;a&gt;...&lt;/a&gt;.
  - Counter kunjungan (komarev): ganti [USERNAME_GITHUB] dengan username Anda.
========================================================================= --&gt;

&lt;div align=&quot;center&quot;&gt;
  &lt;a href=&quot;https://[DOMAIN_PORTFOLIO_ANDA]&quot; target=&quot;_blank&quot;&gt;
    &lt;img src=&quot;https://img.shields.io/badge/Portfolio-0F172A?style=for-the-badge&amp;logo=vercel&amp;logoColor=white&quot; alt=&quot;Portfolio&quot; /&gt;
  &lt;/a&gt;
  &lt;a href=&quot;https://linkedin.com/in/[USERNAME_LINKEDIN]&quot; target=&quot;_blank&quot;&gt;
    &lt;img src=&quot;https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white&quot; alt=&quot;LinkedIn&quot; /&gt;
  &lt;/a&gt;
  &lt;a href=&quot;mailto:[EMAIL_ANDA]&quot;&gt;
    &lt;img src=&quot;https://img.shields.io/badge/Email-EA4335?style=for-the-badge&amp;logo=gmail&amp;logoColor=white&quot; alt=&quot;Email&quot; /&gt;
  &lt;/a&gt;
  &lt;a href=&quot;https://[LINK_CV_ATAU_RESUME_PDF]&quot; target=&quot;_blank&quot;&gt;
    &lt;img src=&quot;https://img.shields.io/badge/Download_CV-2563EB?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white&quot; alt=&quot;Resume&quot; /&gt;
  &lt;/a&gt;
  &lt;a href=&quot;https://x.com/[USERNAME_X]&quot; target=&quot;_blank&quot;&gt;
    &lt;img src=&quot;https://img.shields.io/badge/X_/_Twitter-000000?style=for-the-badge&amp;logo=x&amp;logoColor=white&quot; alt=&quot;X&quot; /&gt;
  &lt;/a&gt;
  &lt;br /&gt;
  &lt;img src=&quot;https://komarev.com/ghpvc/?username=[USERNAME_GITHUB]&amp;label=PROFILE+VIEWS&amp;color=2563EB&amp;style=for-the-badge&quot; alt=&quot;Profile Views&quot; /&gt;
&lt;/div&gt;

&lt;br /&gt;


&lt;!-- =========================================================================
  BAGIAN 4: RINGKASAN EKSEKUTIF &amp; GITHUB ALERTS (FITUR TERBARU GITHUB .MD)
  -------------------------------------------------------------------------
  FUNGSI:
  Menampilkan kotak sorotan berwarna resmi milik GitHub (GitHub Alerts).
  Sangat efektif untuk menarik perhatian perekrut (recruiter) pada status
  ketersediaan kerja dan nilai jual utama Anda.

  PILIHAN TIPE ALERT GITHUB (ganti kata di dalam [! ... ]):
  - [!NOTE]      -&gt; Biru (Informasi umum / biodata singkat)
  - [!TIP]       -&gt; Hijau (Status tersedia kerja / keunggulan utama)
  - [!IMPORTANT] -&gt; Ungu (Fokus utama / pencapaian penting)
  - [!WARNING]   -&gt; Kuning (Catatan khusus)
  - [!CAUTION]   -&gt; Merah (Peringatan)

  YANG PERLU DIGANTI:
  - Isi teks di bawah &gt; [!TIP] dan paragraf profil singkat Anda.
========================================================================= --&gt;

> [!TIP]
> **Status Saat Ini:** [MISAL: Terbuka untuk peran Senior Software Engineer (Remote / Hybrid) atau proyek konsultasi arsitektur sistem.]
> **Lokasi & Zona Waktu:** [KOTA, NEGARA] (UTC+[ZONA_WAKTU])

## Tentang Saya

Saya adalah **[PERAN_UTAMA]** dengan pengalaman **[JUMLAH_TAHUN]+ tahun** dalam merancang dan membangun **[BIDANG_KEAHLIAN_UTAMA, misal: aplikasi web performa tinggi, layanan backend terdistribusi, dan sistem berbasis data]**. Fokus utama saya adalah menghasilkan kode yang terukur, mudah dipelihara, dan berdampak langsung pada metrik bisnis.

- **Fokus Saat Ini:** [TOPIK_ATAU_PROYEK_YANG_SEDANG_DIKERJAKAN]
- **Keahlian Inti:** [KEAHLIAN_1], [KEAHLIAN_2], dan [KEAHLIAN_3]
- **Pencapaian Sorotan:** [RINGKASAN_DAMPAK_NYATA_ANDA, misal: Mengurangi latensi API sebesar X% atau memimpin migrasi sistem skala produksi]
- **Diskusi & Kolaborasi:** Hubungi saya jika tertarik berdiskusi tentang **[TOPIK_DISKUSI_1]** atau **[TOPIK_DISKUSI_2]**.


&lt;!-- =========================================================================
  BAGIAN 5: PROYEK UNGGULAN (LAYOUT BENTO GRID 2 KOLOM)
  -------------------------------------------------------------------------
  FUNGSI:
  Menampilkan portofolio proyek dalam tata letak kartu 2 kolom berdampingan
  (grid modern) menggunakan HTML &lt;table&gt; agar rapi di layar desktop.

  YANG PERLU DIGANTI:
  1. [NAMA_PROYEK_1..4]     -&gt; Judul proyek.
  2. [URL_GAMBAR_PREVIEW_1] -&gt; Link screenshot/mockup proyek (rasio 16:9).
     Tips: Upload gambar ke folder /assets di repo Anda, lalu pakai path
     relatif seperti `./assets/project-1.png`.
  3. [DESKRIPSI_SINGKAT]    -&gt; 1-2 kalimat tentang masalah &amp; solusi proyek.
  4. [DAMPAK_ATAU_METRIK]   -&gt; Hasil nyata (misal: 10rb+ pengguna, 99.9% uptime).
  5. [LINK_DEMO] &amp; [LINK_REPO] -&gt; URL situs live dan repositori GitHub.
  6. Badge tech stack       -&gt; Sesuaikan nama teknologi dan warna hex.
========================================================================= --&gt;

## Proyek Unggulan

&lt;table&gt;
  &lt;tr&gt;
    &lt;td width=&quot;50%&quot; valign=&quot;top&quot;&gt;
      &lt;h3 align=&quot;center&quot;&gt;[NAMA_PROYEK_1]&lt;/h3&gt;
      &lt;p align=&quot;center&quot;&gt;
        &lt;a href=&quot;https://[LINK_DEMO_PROYEK_1]&quot;&gt;
          &lt;img src=&quot;[URL_GAMBAR_PREVIEW_1_MISAL_./assets/proyek1.png]&quot; alt=&quot;Preview [NAMA_PROYEK_1]&quot; width=&quot;100%&quot; /&gt;
        &lt;/a&gt;
      &lt;/p&gt;
      &lt;p&gt;
        [DESKRIPSI_SINGKAT_PROYEK_1: Jelaskan masalah yang diselesaikan dan arsitektur singkatnya dalam 1-2 kalimat padat.]
      &lt;/p&gt;
      &lt;ul&gt;
        &lt;li&gt;&lt;strong&gt;Dampak:&lt;/strong&gt; [METRIK_ATAU_HASIL_NYATA_PROYEK_1]&lt;/li&gt;
        &lt;li&gt;&lt;strong&gt;Peran:&lt;/strong&gt; [PERAN_ANDA_DI_PROYEK_1]&lt;/li&gt;
      &lt;/ul&gt;
      &lt;p align=&quot;center&quot;&gt;
        &lt;img src=&quot;https://img.shields.io/badge/[TECH_1]-1E293B?style=flat-square&quot; alt=&quot;[TECH_1]&quot; /&gt;
        &lt;img src=&quot;https://img.shields.io/badge/[TECH_2]-1E293B?style=flat-square&quot; alt=&quot;[TECH_2]&quot; /&gt;
        &lt;img src=&quot;https://img.shields.io/badge/[TECH_3]-1E293B?style=flat-square&quot; alt=&quot;[TECH_3]&quot; /&gt;
      &lt;/p&gt;
      &lt;p align=&quot;center&quot;&gt;
        &lt;a href=&quot;https://[LINK_DEMO_PROYEK_1]&quot;&gt;&lt;strong&gt;Live Demo&lt;/strong&gt;&lt;/a&gt; &amp;nbsp;&amp;bull;&amp;nbsp;
        &lt;a href=&quot;https://github.com/[USERNAME_GITHUB]/[REPO_PROYEK_1]&quot;&gt;&lt;strong&gt;Source Code&lt;/strong&gt;&lt;/a&gt;
      &lt;/p&gt;
    &lt;/td&gt;
    &lt;td width=&quot;50%&quot; valign=&quot;top&quot;&gt;
      &lt;h3 align=&quot;center&quot;&gt;[NAMA_PROYEK_2]&lt;/h3&gt;
      &lt;p align=&quot;center&quot;&gt;
        &lt;a href=&quot;https://[LINK_DEMO_PROYEK_2]&quot;&gt;
          &lt;img src=&quot;[URL_GAMBAR_PREVIEW_2_MISAL_./assets/proyek2.png]&quot; alt=&quot;Preview [NAMA_PROYEK_2]&quot; width=&quot;100%&quot; /&gt;
        &lt;/a&gt;
      &lt;/p&gt;
      &lt;p&gt;
        [DESKRIPSI_SINGKAT_PROYEK_2: Jelaskan masalah yang diselesaikan dan arsitektur singkatnya dalam 1-2 kalimat padat.]
      &lt;/p&gt;
      &lt;ul&gt;
        &lt;li&gt;&lt;strong&gt;Dampak:&lt;/strong&gt; [METRIK_ATAU_HASIL_NYATA_PROYEK_2]&lt;/li&gt;
        &lt;li&gt;&lt;strong&gt;Peran:&lt;/strong&gt; [PERAN_ANDA_DI_PROYEK_2]&lt;/li&gt;
      &lt;/ul&gt;
      &lt;p align=&quot;center&quot;&gt;
        &lt;img src=&quot;https://img.shields.io/badge/[TECH_1]-1E293B?style=flat-square&quot; alt=&quot;[TECH_1]&quot; /&gt;
        &lt;img src=&quot;https://img.shields.io/badge/[TECH_2]-1E293B?style=flat-square&quot; alt=&quot;[TECH_2]&quot; /&gt;
        &lt;img src=&quot;https://img.shields.io/badge/[TECH_3]-1E293B?style=flat-square&quot; alt=&quot;[TECH_3]&quot; /&gt;
      &lt;/p&gt;
      &lt;p align=&quot;center&quot;&gt;
        &lt;a href=&quot;https://[LINK_DEMO_PROYEK_2]&quot;&gt;&lt;strong&gt;Live Demo&lt;/strong&gt;&lt;/a&gt; &amp;nbsp;&amp;bull;&amp;nbsp;
        &lt;a href=&quot;https://github.com/[USERNAME_GITHUB]/[REPO_PROYEK_2]&quot;&gt;&lt;strong&gt;Source Code&lt;/strong&gt;&lt;/a&gt;
      &lt;/p&gt;
    &lt;/td&gt;
  &lt;/tr&gt;
  &lt;tr&gt;
    &lt;td width=&quot;50%&quot; valign=&quot;top&quot;&gt;
      &lt;h3 align=&quot;center&quot;&gt;[NAMA_PROYEK_3]&lt;/h3&gt;
      &lt;p align=&quot;center&quot;&gt;
        &lt;a href=&quot;https://[LINK_DEMO_PROYEK_3]&quot;&gt;
          &lt;img src=&quot;[URL_GAMBAR_PREVIEW_3_MISAL_./assets/proyek3.png]&quot; alt=&quot;Preview [NAMA_PROYEK_3]&quot; width=&quot;100%&quot; /&gt;
        &lt;/a&gt;
      &lt;/p&gt;
      &lt;p&gt;
        [DESKRIPSI_SINGKAT_PROYEK_3: Jelaskan masalah yang diselesaikan dan arsitektur singkatnya dalam 1-2 kalimat padat.]
      &lt;/p&gt;
      &lt;ul&gt;
        &lt;li&gt;&lt;strong&gt;Dampak:&lt;/strong&gt; [METRIK_ATAU_HASIL_NYATA_PROYEK_3]&lt;/li&gt;
        &lt;li&gt;&lt;strong&gt;Peran:&lt;/strong&gt; [PERAN_ANDA_DI_PROYEK_3]&lt;/li&gt;
      &lt;/ul&gt;
      &lt;p align=&quot;center&quot;&gt;
        &lt;img src=&quot;https://img.shields.io/badge/[TECH_1]-1E293B?style=flat-square&quot; alt=&quot;[TECH_1]&quot; /&gt;
        &lt;img src=&quot;https://img.shields.io/badge/[TECH_2]-1E293B?style=flat-square&quot; alt=&quot;[TECH_2]&quot; /&gt;
        &lt;img src=&quot;https://img.shields.io/badge/[TECH_3]-1E293B?style=flat-square&quot; alt=&quot;[TECH_3]&quot; /&gt;
      &lt;/p&gt;
      &lt;p align=&quot;center&quot;&gt;
        &lt;a href=&quot;https://[LINK_DEMO_PROYEK_3]&quot;&gt;&lt;strong&gt;Live Demo&lt;/strong&gt;&lt;/a&gt; &amp;nbsp;&amp;bull;&amp;nbsp;
        &lt;a href=&quot;https://github.com/[USERNAME_GITHUB]/[REPO_PROYEK_3]&quot;&gt;&lt;strong&gt;Source Code&lt;/strong&gt;&lt;/a&gt;
      &lt;/p&gt;
    &lt;/td&gt;
    &lt;td width=&quot;50%&quot; valign=&quot;top&quot;&gt;
      &lt;h3 align=&quot;center&quot;&gt;[NAMA_PROYEK_4]&lt;/h3&gt;
      &lt;p align=&quot;center&quot;&gt;
        &lt;a href=&quot;https://[LINK_DEMO_PROYEK_4]&quot;&gt;
          &lt;img src=&quot;[URL_GAMBAR_PREVIEW_4_MISAL_./assets/proyek4.png]&quot; alt=&quot;Preview [NAMA_PROYEK_4]&quot; width=&quot;100%&quot; /&gt;
        &lt;/a&gt;
      &lt;/p&gt;
      &lt;p&gt;
        [DESKRIPSI_SINGKAT_PROYEK_4: Jelaskan masalah yang diselesaikan dan arsitektur singkatnya dalam 1-2 kalimat padat.]
      &lt;/p&gt;
      &lt;ul&gt;
        &lt;li&gt;&lt;strong&gt;Dampak:&lt;/strong&gt; [METRIK_ATAU_HASIL_NYATA_PROYEK_4]&lt;/li&gt;
        &lt;li&gt;&lt;strong&gt;Peran:&lt;/strong&gt; [PERAN_ANDA_DI_PROYEK_4]&lt;/li&gt;
      &lt;/ul&gt;
      &lt;p align=&quot;center&quot;&gt;
        &lt;img src=&quot;https://img.shields.io/badge/[TECH_1]-1E293B?style=flat-square&quot; alt=&quot;[TECH_1]&quot; /&gt;
        &lt;img src=&quot;https://img.shields.io/badge/[TECH_2]-1E293B?style=flat-square&quot; alt=&quot;[TECH_2]&quot; /&gt;
        &lt;img src=&quot;https://img.shields.io/badge/[TECH_3]-1E293B?style=flat-square&quot; alt=&quot;[TECH_3]&quot; /&gt;
      &lt;/p&gt;
      &lt;p align=&quot;center&quot;&gt;
        &lt;a href=&quot;https://[LINK_DEMO_PROYEK_4]&quot;&gt;&lt;strong&gt;Live Demo&lt;/strong&gt;&lt;/a&gt; &amp;nbsp;&amp;bull;&amp;nbsp;
        &lt;a href=&quot;https://github.com/[USERNAME_GITHUB]/[REPO_PROYEK_4]&quot;&gt;&lt;strong&gt;Source Code&lt;/strong&gt;&lt;/a&gt;
      &lt;/p&gt;
    &lt;/td&gt;
  &lt;/tr&gt;
&lt;/table&gt;


&lt;!-- =========================================================================
  BAGIAN 6: TECH STACK &amp; EKOSISTEM TEKNOLOGI (ADAPTIF DARK/LIGHT)
  -------------------------------------------------------------------------
  FUNGSI:
  Menampilkan ikon teknologi modern menggunakan Skill Icons yang otomatis
  menyesuaikan warna latar belakang (dark/light) + tabel matriks keahlian
  terstruktur agar mudah dipindai oleh HRD maupun CTO.

  YANG PERLU DIGANTI:
  - Parameter `i=...` pada URL skillicons.dev:
    Ganti daftar ikon dipisahkan koma (tanpa spasi).
    Contoh kode ikon: ts,js,py,go,rust,java,react,nextjs,vue,tailwind,nodejs,
    express,fastapi,postgres,mongodb,redis,docker,kubernetes,aws,gcp,git,figma.
  - Parameter `perline=8` -&gt; Jumlah ikon per baris.
  - Pastikan daftar `i=...` sama di kedua tag &lt;source&gt; (dark &amp; light) dan &lt;img&gt;.
========================================================================= --&gt;

## Teknologi & Keahlian

&lt;div align=&quot;center&quot;&gt;
  &lt;picture&gt;
    &lt;source media=&quot;(prefers-color-scheme: dark)&quot; srcset=&quot;https://skillicons.dev/icons?i=ts,py,go,react,nextjs,nodejs,postgres,redis,docker,kubernetes,aws,git&amp;perline=6&amp;theme=dark&quot; /&gt;
    &lt;source media=&quot;(prefers-color-scheme: light)&quot; srcset=&quot;https://skillicons.dev/icons?i=ts,py,go,react,nextjs,nodejs,postgres,redis,docker,kubernetes,aws,git&amp;perline=6&amp;theme=light&quot; /&gt;
    &lt;img src=&quot;https://skillicons.dev/icons?i=ts,py,go,react,nextjs,nodejs,postgres,redis,docker,kubernetes,aws,git&amp;perline=6&amp;theme=dark&quot; alt=&quot;Tech Stack Icons&quot; /&gt;
  &lt;/picture&gt;
&lt;/div&gt;

&lt;br /&gt;

| Kategori | Teknologi Utama | Pendukung & Tools |
| :--- | :--- | :--- |
| **Bahasa Pemrograman** | [BAHASA_1], [BAHASA_2], [BAHASA_3] | [BAHASA_PENDUKUNG] |
| **Frontend & UI** | [FRAMEWORK_FE_1], [FRAMEWORK_FE_2] | [STYLING_ATAU_DESIGN_TOOLS] |
| **Backend & API** | [FRAMEWORK_BE_1], [FRAMEWORK_BE_2] | [REST / GraphQL / gRPC] |
| **Database & Storage** | [DB_SQL], [DB_NOSQL] | [CACHE / MESSAGE_BROKER] |
| **Cloud & DevOps** | [CLOUD_PROVIDER], [CONTAINER_TOOL] | [CI_CD_TOOLS, MONITORING] |


&lt;!-- =========================================================================
  BAGIAN 7: DIAGRAM ARSITEKTUR / ALUR KERJA (NATIVE MERMAID.JS)
  -------------------------------------------------------------------------
  FUNGSI:
  Merender diagram vektor interaktif langsung di GitHub tanpa perlu gambar!
  Sangat menonjolkan pola pikir rekayasa (engineering mindset) Anda.

  YANG PERLU DIGANTI:
  - Ubah label di dalam tanda kurung [&quot;...&quot;] sesuai spesialisasi Anda
    (bisa diubah menjadi arsitektur proyek andalan, pipeline AI/Data, atau
    proses desain produk).
  - Ubah `flowchart LR` (kiri ke kanan) menjadi `flowchart TD` jika ingin
    diagram mengalir dari atas ke bawah.
========================================================================= --&gt;

## Pendekatan Rekayasa & Arsitektur Sistem

```mermaid
flowchart LR
    A["1. Analisis Kebutuhan<br/>& Desain Sistem"] --> B["2. Pengembangan Modular<br/>& Clean Code"]
    B --> C["3. Pengujian Otomatis<br/>(Unit & Integration)"]
    C --> D["4. CI/CD Pipeline<br/>& Containerization"]
    D --> E["5. Observability<br/>& Optimasi Performa"]
    E -.->|"Iterasi Berbasis Metrik"| A

    style A fill:#1E3A8A,stroke:#3B82F6,color:#F8FAFC
    style B fill:#1E293B,stroke:#3B82F6,color:#F8FAFC
    style C fill:#1E293B,stroke:#3B82F6,color:#F8FAFC
    style D fill:#1E293B,stroke:#3B82F6,color:#F8FAFC
    style E fill:#065F46,stroke:#10B981,color:#F8FAFC
```


&lt;!-- =========================================================================
  BAGIAN 8: PENGALAMAN, PENDIDIKAN &amp; SERTIFIKASI (COLLAPSIBLE ACCORDION)
  -------------------------------------------------------------------------
  FUNGSI:
  Menggunakan tag HTML &lt;details&gt; dan &lt;summary&gt; agar halaman profil tetap
  ringkas, bersih, dan tidak terlalu panjang saat pertama kali dibuka.
  Pengunjung tinggal mengklik judul untuk membuka detailnya.

  TIPS PENTING:
  - Tambahkan atribut `open` di tag `&lt;details open&gt;` jika ingin salah satu
    bagian langsung terbuka secara default (contohnya Pengalaman Kerja).
  - Selalu sisakan 1 baris kosong setelah &lt;/summary&gt; agar format Markdown
    di dalamnya (bold, bullet, tabel) ter-render dengan benar oleh GitHub.
========================================================================= --&gt;

## Pengalaman & Kredensial

&lt;details open&gt;
&lt;summary&gt;&lt;strong&gt;Pengalaman Kerja&lt;/strong&gt; (Klik untuk buka/tutup)&lt;/summary&gt;

&lt;br /&gt;

### [JABATAN_TERKINI] — [NAMA_PERUSAHAAN_1]
*[BULAN TAHUN MULAI] – Sekarang | [LOKASI / REMOTE]*

- Memimpin pengembangan **[NAMA_FITUR_ATAU_SISTEM]** yang menghasilkan peningkatan **[METRIK_1]** sebesar **[ANGKA]%**.
- Merancang ulang arsitektur **[KOMPONEN]** menggunakan **[TEKNOLOGI]**, menekan biaya/latensi sebesar **[ANGKA]**.
- Berkolaborasi lintas tim (Produk, Desain, QA) serta melakukan code review untuk **[JUMLAH]** engineer.

### [JABATAN_SEBELUMNYA] — [NAMA_PERUSAHAAN_2]
*[BULAN TAHUN MULAI] – [BULAN TAHUN SELESAI] | [LOKASI]*

- Membangun dan memelihara **[SISTEM_ATAU_PRODUK]** yang melayani **[JUMLAH_PENGGUNA/TRAFIK]**.
- Mengotomatisasi proses deployment melalui **[CI/CD_TOOL]** sehingga memangkas waktu rilis dari **[WAKTU_LAMA]** menjadi **[WAKTU_BARU]**.

&lt;/details&gt;

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Pendidikan &amp; Sertifikasi&lt;/strong&gt; (Klik untuk buka/tutup)&lt;/summary&gt;

&lt;br /&gt;

| Tahun | Gelar / Sertifikasi | Institusi / Penerbit | Kredensial |
| :--- | :--- | :--- | :--- |
| **[TAHUN]** | [GELAR_CONTOH: S.Kom. Teknik Informatika] | [NAMA_UNIVERSITAS] | [IPK / PREDIKAT] |
| **[TAHUN]** | [NAMA_SERTIFIKASI_1, misal: AWS Solutions Architect] | [PENERBIT_1] | [Lihat Sertifikat](https://www.google.com/search?q=https://%5BLINK_SERTIFIKAT_1%5D) |
| **[TAHUN]** | [NAMA_SERTIFIKASI_2] | [PENERBIT_2] | [Lihat Sertifikat](https://www.google.com/search?q=https://%5BLINK_SERTIFIKAT_2%5D) |

&lt;/details&gt;

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Tulisan Teknis, Publikasi &amp; Pembicara&lt;/strong&gt; (Klik untuk buka/tutup)&lt;/summary&gt;

&lt;br /&gt;

- **[JUDUL_ARTIKEL_ATAU_TALK_1]** — *[NAMA_PLATFORM/ACARA, TAHUN]* — [Baca / Tonton](https://www.google.com/search?q=https://%5BLINK_PUBLIKASI_1%5D)
- **[JUDUL_ARTIKEL_ATAU_TALK_2]** — *[NAMA_PLATFORM/ACARA, TAHUN]* — [Baca / Tonton](https://www.google.com/search?q=https://%5BLINK_PUBLIKASI_2%5D)

&lt;/details&gt;


&lt;!-- =========================================================================
  BAGIAN 9: ANALITIK &amp; AKTIVITAS GITHUB LANGSUNG (ADAPTIF DARK/LIGHT)
  -------------------------------------------------------------------------
  FUNGSI:
  Menampilkan statistik kontribusi real-time, bahasa pemrograman teratas,
  dan grafik aktivitas commit yang otomatis beradaptasi dengan Dark/Light Mode.

  YANG PERLU DIGANTI:
  - Ganti SEMUA `[USERNAME_GITHUB]` dengan username GitHub Anda.
  - Ganti parameter `theme=` sesuai selera:
    Dark Mode  -&gt; tokyonight, github_dark, radical, onedark, dracula, nord
    Light Mode -&gt; default, transparent, minimal, github_light
  - Parameter `hide_border=true` menghilangkan bingkai agar terlihat modern.
========================================================================= --&gt;

## Analitik & Aktivitas GitHub

&lt;div align=&quot;center&quot;&gt;
  &lt;!-- Kartu Statistik Utama + Bahasa Teratas berdampingan --&gt;
  &lt;picture&gt;
    &lt;source media=&quot;(prefers-color-scheme: dark)&quot; srcset=&quot;https://github-readme-stats.vercel.app/api?username=[USERNAME_GITHUB]&amp;show_icons=true&amp;theme=tokyonight&amp;hide_border=true&amp;bg_color=0D1117&quot; /&gt;
    &lt;source media=&quot;(prefers-color-scheme: light)&quot; srcset=&quot;https://github-readme-stats.vercel.app/api?username=[USERNAME_GITHUB]&amp;show_icons=true&amp;theme=default&amp;hide_border=true&quot; /&gt;
    &lt;img height=&quot;175&quot; src=&quot;https://github-readme-stats.vercel.app/api?username=[USERNAME_GITHUB]&amp;show_icons=true&amp;theme=tokyonight&amp;hide_border=true&amp;bg_color=0D1117&quot; alt=&quot;GitHub Stats&quot; /&gt;
  &lt;/picture&gt;
  &lt;picture&gt;
    &lt;source media=&quot;(prefers-color-scheme: dark)&quot; srcset=&quot;https://github-readme-stats.vercel.app/api/top-langs/?username=[USERNAME_GITHUB]&amp;layout=compact&amp;theme=tokyonight&amp;hide_border=true&amp;bg_color=0D1117&quot; /&gt;
    &lt;source media=&quot;(prefers-color-scheme: light)&quot; srcset=&quot;https://github-readme-stats.vercel.app/api/top-langs/?username=[USERNAME_GITHUB]&amp;layout=compact&amp;theme=default&amp;hide_border=true&quot; /&gt;
    &lt;img height=&quot;175&quot; src=&quot;https://github-readme-stats.vercel.app/api/top-langs/?username=[USERNAME_GITHUB]&amp;layout=compact&amp;theme=tokyonight&amp;hide_border=true&amp;bg_color=0D1117&quot; alt=&quot;Top Languages&quot; /&gt;
  &lt;/picture&gt;
&lt;/div&gt;

&lt;br /&gt;

&lt;div align=&quot;center&quot;&gt;
  &lt;!-- Kartu Streak Kontribusi --&gt;
  &lt;picture&gt;
    &lt;source media=&quot;(prefers-color-scheme: dark)&quot; srcset=&quot;https://streak-stats.demolab.com?user=[USERNAME_GITHUB]&amp;theme=tokyonight&amp;hide_border=true&amp;background=0D1117&quot; /&gt;
    &lt;source media=&quot;(prefers-color-scheme: light)&quot; srcset=&quot;https://streak-stats.demolab.com?user=[USERNAME_GITHUB]&amp;theme=default&amp;hide_border=true&quot; /&gt;
    &lt;img src=&quot;https://streak-stats.demolab.com?user=[USERNAME_GITHUB]&amp;theme=tokyonight&amp;hide_border=true&amp;background=0D1117&quot; alt=&quot;GitHub Streak&quot; /&gt;
  &lt;/picture&gt;
&lt;/div&gt;

&lt;br /&gt;

&lt;div align=&quot;center&quot;&gt;
  &lt;!-- Grafik Aktivitas Commit 30 Hari Terakhir --&gt;
  &lt;picture&gt;
    &lt;source media=&quot;(prefers-color-scheme: dark)&quot; srcset=&quot;https://github-readme-activity-graph.vercel.app/graph?username=[USERNAME_GITHUB]&amp;theme=tokyo-night&amp;bg_color=0D1117&amp;hide_border=true&amp;area=true&quot; /&gt;
    &lt;source media=&quot;(prefers-color-scheme: light)&quot; srcset=&quot;https://github-readme-activity-graph.vercel.app/graph?username=[USERNAME_GITHUB]&amp;theme=github-light&amp;hide_border=true&amp;area=true&quot; /&gt;
    &lt;img src=&quot;https://github-readme-activity-graph.vercel.app/graph?username=[USERNAME_GITHUB]&amp;theme=tokyo-night&amp;bg_color=0D1117&amp;hide_border=true&amp;area=true&quot; width=&quot;100%&quot; alt=&quot;Activity Graph&quot; /&gt;
  &lt;/picture&gt;
&lt;/div&gt;

&lt;!-- OPSIONAL: GRAFIK ULAR KONTRIBUSI (GITHUB ACTIONS)
  Jika Anda mengaktifkan workflow Platane/snk di repo profil Anda, hapus tanda
  komentar di sekitar blok &lt;picture&gt; di bawah ini agar animasi ular tampil:

&lt;div align=&quot;center&quot;&gt;
  &lt;picture&gt;
    &lt;source media=&quot;(prefers-color-scheme: dark)&quot; srcset=&quot;https://raw.githubusercontent.com/[USERNAME_GITHUB]/[USERNAME_GITHUB]/output/github-contribution-grid-snake-dark.svg&quot; /&gt;
    &lt;source media=&quot;(prefers-color-scheme: light)&quot; srcset=&quot;https://raw.githubusercontent.com/[USERNAME_GITHUB]/[USERNAME_GITHUB]/output/github-contribution-grid-snake.svg&quot; /&gt;
    &lt;img alt=&quot;GitHub Contribution Snake&quot; src=&quot;https://raw.githubusercontent.com/[USERNAME_GITHUB]/[USERNAME_GITHUB]/output/github-contribution-grid-snake.svg&quot; /&gt;
  &lt;/picture&gt;
&lt;/div&gt;
--&gt;


&lt;!-- =========================================================================
  BAGIAN 10: AJAKAN KOLABORASI &amp; FOOTER WAVE
  -------------------------------------------------------------------------
  FUNGSI:
  Menutup portofolio dengan ajakan menghubungi Anda (Call-to-Action) dan
  gelombang penutup yang serasi dengan Hero Banner di bagian atas.

  YANG PERLU DIGANTI:
  - Ganti `[EMAIL_ANDA]` dan `[LINK_JADWAL_MEETING]` (misal Calendly/Cal.com).
  - Sesuaikan warna `color=` pada footer agar serasi dengan Bagian 1.
========================================================================= --&gt;

> [!IMPORTANT]
> **Mari Berkolaborasi!** Sedang mencari talenta engineering atau ingin berdiskusi seputar proyek? Kirim email langsung ke **[EMAIL_ANDA]** atau jadwalkan obrolan singkat di **[Jadwalkan Pertemuan](https://www.google.com/search?q=https://%5BLINK_JADWAL_MEETING%5D)**.

&lt;div align=&quot;center&quot;&gt;
  &lt;picture&gt;
    &lt;source media=&quot;(prefers-color-scheme: dark)&quot; srcset=&quot;https://capsule-render.vercel.app/api?type=waving&amp;color=0:2563EB,50:1E293B,100:0F172A&amp;height=110&amp;section=footer&quot; /&gt;
    &lt;source media=&quot;(prefers-color-scheme: light)&quot; srcset=&quot;https://capsule-render.vercel.app/api?type=waving&amp;color=0:2563EB,50:93C5FD,100:DBEAFE&amp;height=110&amp;section=footer&quot; /&gt;
    &lt;img alt=&quot;Footer Banner&quot; src=&quot;https://capsule-render.vercel.app/api?type=waving&amp;color=0:2563EB,100:0F172A&amp;height=110&amp;section=footer&quot; width=&quot;100%&quot; /&gt;
  &lt;/picture&gt;
&lt;/div&gt;


&lt;!-- =========================================================================
  ===========================================================================
  PANDUAN MASTER KUSTOMISASI &amp; REFERENSI PENGGANTIAN
  (HAPUS SELURUH BAGIAN DI BAWAH INI SEBELUM PUSH KE GITHUB)
  ===========================================================================
========================================================================= --&gt;

## Panduan Master Kustomisasi (Hapus Sebelum Publish)

### 1. Daftar Placeholder Global (Gunakan Find & Replace `Ctrl+H`)

Ganti token berikut secara massal agar seluruh link dan widget langsung aktif:

| Token Placeholder | Contoh Pengisian yang Benar | Keterangan Penting |
| :--- | :--- | :--- |
| `[USERNAME_GITHUB]` | `budi-santoso` | Harus sama persis dengan username GitHub Anda (tanpa `@`). |
| `[NAMA%20LENGKAP]` | `Budi%20Santoso` | Khusus di dalam URL banner, ganti spasi dengan `%20`. |
| `[PERAN%20UTAMA%20%7C%20SPESIALISASI]` | `Software%20Engineer%20%7C%20Cloud` | `%20` = spasi, `%7C` = tanda garis tegak `\|`. |
| `[DOMAIN_PORTFOLIO_ANDA]` | `budisantoso.dev` | Tanpa `https://` karena sudah tertulis di template. |
| `[USERNAME_LINKEDIN]` | `budi-santoso-dev` | Bagian akhir dari URL profil LinkedIn Anda. |
| `[EMAIL_ANDA]` | `halo@budisantoso.dev` | Alamat email profesional Anda. |
| `[LINK_CV_ATAU_RESUME_PDF]` | `drive.google.com/file/d/...` | Link publik ke file CV PDF (pastikan akses *Anyone with the link*). |
| `[URL_GAMBAR_PREVIEW_1...]` | `./assets/proyek-1.png` | Simpan gambar di folder `assets/` dalam repo agar selalu cepat dimuat. |

### 2. Cara Mengganti Link & Gambar Lokal vs Eksternal

- **Mengganti Link Tombol (HTML `<a>`):** Ubah teks di dalam atribut `href="https://..."`. Contoh: `<a href="https://linkedin.com/in/nama-anda">`.
- **Mengganti Link Teks (Markdown):** Formatnya `[Teks yang Tampil](https://url-tujuan.com)`.
- **Memasang Gambar Proyek dari Lokal Repo:** Buat folder `assets/` di repositori GitHub Anda, unggah screenshot proyek berukuran ideal `1280x720 px` (rasio 16:9), lalu isi `src="./assets/nama-gambar.png"`.
- **Mematikan Fitur Tertentu:** Jika Anda tidak ingin menampilkan suatu bagian (misalnya tombol X/Twitter atau kartu Streak), cukup hapus blok kode dari tag pembuka hingga tag penutupnya (`<a ...>...</a>` atau `<picture>...</picture>`).

### 3. Cara Mengkustomisasi Parameter Widget Visual

1. **Banner Atas & Bawah (`capsule-render`):**
   - Ganti gaya potongan pada `type=`: `waving`, `soft`, `rounded`, `rect`, `transparent`, `shark`.
   - Ganti palet warna gradasi pada `color=0:HEX1,50:HEX2,100:HEX3` (pakai kode warna Hex 6 digit tanpa `#`).
2. **Teks Mengetik (`readme-typing-svg`):**
   - Tambah atau kurangi kalimat di parameter `lines=`. Pisahkan kalimat dengan `;` dan ganti spasi dengan `+`.
   - Ubah kecepatan ketik pada `duration=3200` (dalam milidetik) dan jeda pada `pause=1000`.
3. **Ikon Teknologi (`skillicons.dev`):**
   - Ubah parameter `i=ts,py,go,...` dengan kode teknologi yang Anda kuasai (daftar kode umum: `html,css,js,ts,react,nextjs,vue,angular,svelte,tailwind,nodejs,express,nestjs,py,django,fastapi,go,rust,java,spring,php,laravel,flutter,kotlin,swift,postgres,mysql,mongodb,redis,firebase,supabase,docker,kubernetes,aws,gcp,azure,linux,git,githubactions,figma`).
   - Pastikan nilai `i=...` diubah di **ketiga** baris (`source dark`, `source light`, dan `img`).
4. **Badge Tombol (`img.shields.io`):**
   - Format: `https://img.shields.io/badge/LABEL-WARNAHEX?style=for-the-badge&logo=NAMALOGO&logoColor=white`.
   - Gunakan tanda garis bawah `_` untuk spasi di bagian `LABEL` (contoh: `Download_CV`).
5. **Statistik GitHub (`github-readme-stats` & `streak-stats`):**
   - Jika ingin menyembunyikan bahasa tertentu (misal HTML/CSS) dari Top Languages, tambahkan `&hide=html,css` di akhir URL `top-langs`.
   - Jika ingin menampilkan lebih banyak bahasa, tambahkan `&langs_count=8`.

### 4. Rekomendasi Palet Warna Modern (Kode Hex Siap Pakai)

| Tema Visual | Warna Gelap (Dark Mode) | Warna Aksen (Accent) | Tema Widget Stats |
| :--- | :--- | :--- | :--- |
| **Midnight Blue (Default)** | `0F172A` / `1E293B` | `2563EB` / `3B82F6` | `tokyonight` |
| **Emerald Tech** | `022C22` / `064E3B` | `10B981` / `34D399` | `algolia` / `github_dark` |
| **Cyber Violet** | `1E1B4B` / `312E81` | `8B5CF6` / `A78BFA` | `radical` / `dracula` |
| **Monochrome Minimalist** | `09090B` / `18181B` | `52525B` / `E4E4E7` | `dark` / `graywhite` |

### 5. Cara Memasang sebagai Profil Utama GitHub

1. Buat repositori baru di GitHub dengan **Repository name** yang sama persis dengan **username GitHub** Anda (GitHub akan menampilkan pesan bahwa ini adalah repositori spesial).
2. Centang **Public** dan **Add a README file**.
3. Buka file `README.md`, klik ikon pensil (Edit), hapus isinya, lalu tempel (paste) seluruh isi template ini setelah selesai Anda isi.
4. Hapus bagian **Panduan Master Kustomisasi** ini, lalu klik **Commit changes**.
