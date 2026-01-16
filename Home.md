<div align="center">
<h1> 🚀 Rapid Texter GUI - Wiki</h1>

![Rapid Texter GUI](https://img.shields.io/badge/Rapid_Texter-GUI-41CD52?style=for-the-badge)
![Qt](https://img.shields.io/badge/Qt-6.8-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey?style=for-the-badge)

**Dokumentasi lengkap untuk Rapid Texter GUI - Aplikasi typing test modern dengan antarmuka grafis.**

</div>

---

## 📖 Tentang Aplikasi

**Rapid Texter GUI** adalah aplikasi typing test dengan antarmuka grafis modern yang dibangun menggunakan Qt/QML 6.8. Aplikasi ini merupakan versi GUI (Graphical User Interface) dari aplikasi terminal-based **[Rapid Texter (TUI)](https://github.com/aleafarrel-id/rapid-texter)**.

> [!IMPORTANT]
> **Migrasi dari TUI ke GUI**
> 
> Aplikasi ini adalah hasil migrasi dari versi TUI (Terminal User Interface). Kedua versi berbagi direktori data yang sama, sehingga:
> - 📜 **History** - Semua riwayat typing session tersinkronisasi
> - 📈 **Progress** - Progress campaign dan level tersimpan
> - ⚙️ **Settings** - Pengaturan dan preferensi terbagi antar keduanya
>
> Untuk dokumentasi lebih lengkap termasuk konsep dasar typing test, silakan kunjungi **[Wiki Rapid Texter (TUI)](https://github.com/aleafarrel-id/rapid-texter/wiki)**.

---

## 📚 Daftar Dokumentasi

| Halaman | Deskripsi |
|---------|-----------|
| [[Multiplayer-Overview]] | Gambaran umum sistem multiplayer dan arsitektur jaringan |
| [[Create-Room-Flow]] | Alur host membuat room multiplayer |
| [[Join-Room-Flow]] | Alur guest bergabung ke room yang tersedia |
| [[Full-Mesh-Flow]] | Pembentukan koneksi Full Mesh antar pemain |
| [[Complete-Multiplayer-Flow]] | Alur lengkap sistem multiplayer dari awal sampai akhir |
| [[Multiplayer-History-Format]] | Format JSON penyimpanan riwayat multiplayer (GUI eksklusif) |

---

## ⚡ Fitur Utama

- **✨ Modern GUI** - Dibangun dengan Qt/QML 6.8, menghadirkan antarmuka yang estetik dan responsif
- **🌐 Multi-Language** - Tersedia dalam mode Indonesia & English
- **💻 Programmer Mode** - Latihan mengetik simbol dan sintaks coding
- **📊 Visual Statistics** - Monitor WPM, Accuracy, dan Progress Charts
- **🎮 Multiplayer** - Mode bermain bersama hingga 8 pemain dalam LAN
- **🎨 Themes & Animations** - Transisi menu yang halus dan desain yang nyaman di mata
- **🎵 Sound Effects** - Audio feedback saat mengetik benar atau salah

---

## 🌐 Arsitektur Multiplayer

Sistem multiplayer Rapid Texter menggunakan arsitektur **Peer-to-Peer (P2P) Full Mesh**, di mana setiap klien terhubung langsung ke semua klien lainnya.

### Komponen Jaringan

| Komponen | Port | Fungsi |
|----------|------|--------|
| **UDP Discovery** | 52766 | Penemuan room di jaringan LAN |
| **TCP Mesh** | 52765 | Koneksi data antar peer |
| **Authority** | - | Floating Authority dengan aturan UUID terendah |

---

## 🔗 Link Terkait

- **Repository**: [rapid-texter-gui](https://github.com/aleafarrel-id/rapid-texter-gui)
- **TUI Version**: [rapid-texter](https://github.com/aleafarrel-id/rapid-texter)
- **TUI Wiki**: [Rapid Texter Wiki (TUI)](https://github.com/aleafarrel-id/rapid-texter/wiki)
- **Releases**: [Download](https://github.com/aleafarrel-id/rapid-texter-gui/releases)

---

<div align="center">

*Developed 2026 by Alea Farrel & Team*

</div>
