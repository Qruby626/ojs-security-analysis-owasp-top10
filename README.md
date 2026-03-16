# OJS Security Analysis using OWASP Top 10 (2021)

## Deskripsi

Repositori ini berisi dokumentasi hasil **analisis keamanan aplikasi web Open Journal Systems (OJS)** yang dilakukan menggunakan pendekatan **OWASP Top 10 (2021)**.

Penelitian ini dilaksanakan dalam kegiatan **Kerja Praktik di Pusat Sistem Informasi Universitas Bale Bandung** dengan tujuan untuk mengidentifikasi potensi kerentanan keamanan pada sistem jurnal elektronik yang dapat memengaruhi aspek **kerahasiaan (confidentiality), integritas (integrity), dan ketersediaan (availability)** layanan sistem.

Evaluasi keamanan dilakukan menggunakan metode **Vulnerability Assessment berbasis passive scanning non-intrusive**, sehingga pengujian tidak melakukan eksploitasi aktif terhadap sistem.

---

# Tujuan Penelitian

Tujuan dari penelitian ini adalah:

1. Melakukan **Attack Surface Analysis** untuk memetakan aset digital dan permukaan serangan sistem OJS.
2. Mengidentifikasi potensi kerentanan keamanan menggunakan pendekatan **OWASP Top 10 (2021)**.
3. Melakukan analisis risiko menggunakan **Common Vulnerability Scoring System (CVSS v3.1)**.
4. Menyusun rekomendasi teknis untuk meningkatkan keamanan aplikasi web.

---

# Metodologi

Evaluasi keamanan dilakukan melalui beberapa tahapan berikut:

1. **Exploration**

   * Wawancara dengan pengelola sistem
   * Observasi sistem OJS

2. **Attack Surface Analysis**

   * Identifikasi domain dan subdomain
   * Technology fingerprinting
   * Network and service mapping
   * Endpoint analysis

3. **Vulnerability Assessment**

   * Pemeriksaan konfigurasi server
   * Analisis HTTP security headers
   * Analisis cookie keamanan
   * Identifikasi kerentanan layanan jaringan

4. **OWASP Top 10 Mapping**

   * Klasifikasi kerentanan berdasarkan standar OWASP Top 10 (2021)

5. **Risk Analysis**

   * Penilaian tingkat risiko menggunakan **CVSS v3.1**

---

# Tools yang Digunakan

Tools yang digunakan dalam evaluasi keamanan sistem antara lain:

* Kali Linux
* Google Dorking
* Subfinder
* WhatWeb
* Wappalyzer
* Nmap
* Nikto
* Nmap NSE
* OWASP ZAP
* Searchsploit

Tools tersebut digunakan untuk melakukan proses:

* Information Gathering
* Technology Fingerprinting
* Network Scanning
* Vulnerability Detection

---

# Ringkasan Temuan

Beberapa temuan utama dalam evaluasi keamanan sistem meliputi:

* Endpoint sistem yang terindeks pada mesin pencari
* Eksposur file konfigurasi sistem
* Pengungkapan informasi teknologi server
* Header informasi `X-Powered-By`
* HTTPS tanpa implementasi **HSTS**
* Potensi kerentanan **Slowloris**
* Konfigurasi **CORS** yang belum optimal
* Cookie tanpa atribut keamanan **Secure**

Selain itu, ditemukan beberapa referensi kerentanan yang berkaitan dengan:

* Open Journal Systems (OJS)
* PHP

yang dianalisis menggunakan database **Common Vulnerabilities and Exposures (CVE)**.

---

# Struktur Repository

```id="repo01"
ojs-security-analysis
│
├── methodology
│   └── owasp-top10-methodology.md
│
├── tools
│   └── tools-used.md
│
├── findings
│   └── vulnerability-summary.md
│
└── README.md
```

---

# Rekomendasi Keamanan

Beberapa rekomendasi peningkatan keamanan sistem antara lain:

* Mengimplementasikan **HTTP Strict Transport Security (HSTS)**
* Menyembunyikan header informasi server
* Mengaktifkan atribut keamanan cookie (`Secure`, `HttpOnly`)
* Mengonfigurasi CORS secara lebih ketat
* Melakukan pembaruan perangkat lunak secara berkala
* Melakukan evaluasi keamanan sistem secara periodik

---

# Catatan Etika

Evaluasi keamanan pada penelitian ini dilakukan dengan prinsip **ethical security assessment**.

Seluruh pengujian dilakukan dengan pendekatan **passive scanning non-intrusive** tanpa melakukan eksploitasi aktif terhadap sistem target.

---

# Penulis

**Thifal Hasna Aulia Habibah**
Program Studi Teknik Informatika
Fakultas Teknologi Informasi
Universitas Bale Bandung

---

# Lisensi

Dokumentasi ini disediakan untuk tujuan **edukasi dan penelitian keamanan aplikasi web**.
