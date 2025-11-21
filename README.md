# 🚤 Sungai Akses - Aplikasi Navigasi Sungai Banjarmasin

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v3-06B6D4.svg)

**Sungai Akses** adalah aplikasi web mobile-first yang dirancang khusus untuk membantu warga Banjarmasin dalam menavigasi sistem transportasi sungai, khususnya perahu klotok. Aplikasi ini juga ramah aksesibilitas untuk lansia dan pengguna dengan low vision.

---

## 📱 Fitur Utama

### 🚤 **Transportasi Sungai**
- Jadwal klotok real-time
- Informasi dermaga terdekat dengan GPS
- Detail tarif dan ketersediaan kursi
- Rute navigasi ke dermaga

### 📍 **Peta Interaktif**
- Lokasi dermaga di peta
- Tracking GPS pengguna
- Estimasi waktu tempuh
- Informasi jarak

### 📝 **Pelaporan Masalah**
- Form pelaporan sampah, banjir, kerusakan
- Upload foto dokumentasi
- Rekam suara (voice report)
- Auto-capture GPS lokasi
- Tracking status laporan

### ♿ **Aksesibilitas Penuh**
- Mode kontras tinggi
- Pengaturan ukuran teks (12-24px)
- Text-to-speech (bantuan suara)
- Voice command control
- Tombol besar & haptic feedback
- Mode gelap

### 🌿 **Edukasi Ekosistem**
- Database fauna sungai (Bekantan, Ikan Baung, dll)
- Database flora sungai (Bakau, Teratai, dll)
- Tips pelestarian lingkungan
- Info satwa dilindungi
- Fun facts edukatif

### 🔔 **Notifikasi**
- Peringatan cuaca & banjir
- Update jadwal klotok
- Status laporan pengguna
- Pengumuman penting

### 👤 **Profil & Riwayat**
- Statistik perjalanan
- Riwayat laporan
- Dermaga favorit
- Pengaturan akun

### 🛡️ **Dashboard Petugas**
- Verifikasi laporan masuk
- Update status penanganan
- Kirim notifikasi ke warga
- Statistik laporan

---

## 📂 Struktur Folder

```
sungai-akses/
│
├── index.html                  # Landing/Splash Screen
├── home.html                   # Dashboard Utama
├── transportasi.html           # Daftar Dermaga & Klotok
├── dermaga-detail.html         # Detail Jadwal Dermaga
├── dermaga-terdekat.html       # Peta GPS Dermaga Terdekat
├── lapor-masalah.html          # Form Pelaporan Masalah
├── notifikasi.html             # Daftar Notifikasi
├── aksesibilitas.html          # Pengaturan Aksesibilitas
├── profil.html                 # Profil Pengguna
├── info-layanan.html           # Info Fauna & Flora Sungai
├── petugas-dashboard.html      # Dashboard Petugas Kota
│
├── assets/
│   ├── css/
│   │   └── custom.css          # Custom CSS (optional)
│   ├── js/
│   │   ├── main.js             # JavaScript utama
│   │   ├── voice-command.js    # Handler voice command
│   │   └── geolocation.js      # Handler GPS
│   └── images/
│       ├── logo.svg
│       ├── river-bg.jpg
│       └── icons/
│
└── README.md                    # Dokumentasi ini
```

---

## 🎨 Design System

### **Warna Utama**
```css
Primary:    #0EA5E9  /* Sky Blue - tema sungai */
Secondary:  #06B6D4  /* Cyan */
Success:    #10B981  /* Green */
Warning:    #F59E0B  /* Amber */
Danger:     #EF4444  /* Red */
Background: #F8FAFC  /* Light Gray */
Text:       #1E293B  /* Slate */
```

### **Typography**
- **Font Family:** Inter, System UI, sans-serif
- **Heading:** Bold, 24-32px
- **Body:** Regular, 16px
- **Caption:** 14px

### **Layout**
- **Max Width:** 448px (md) - Mobile-first
- **Spacing:** Tailwind's spacing scale
- **Border Radius:** 12-24px (rounded corners)
- **Shadow:** Soft shadows (shadow-md, shadow-lg)

---

## 🚀 Cara Menggunakan

### **1. Clone Repository**
```bash
git clone https://github.com/username/sungai-akses.git
cd sungai-akses
```

### **2. Buka di Browser**
Langsung buka file `index.html` di browser favorit Anda:
```bash
# Atau gunakan Live Server di VS Code
# Atau gunakan simple HTTP server
python -m http.server 8000
# Buka http://localhost:8000
```

### **3. Navigasi Aplikasi**
- Mulai dari **Landing Page** (`index.html`)
- Klik "Mulai Sekarang" untuk ke **Home Dashboard**
- Eksplorasi fitur-fitur melalui menu utama atau bottom navigation

---

## 🛠️ Teknologi

- **HTML5** - Struktur semantic
- **Tailwind CSS 3.x** (via CDN) - Styling utility-first
- **Vanilla JavaScript** - Interaksi dinamis
- **SVG Icons** - Icon scalable & ringan
- **Responsive Design** - Mobile-first approach

### **Library (via CDN)**
```html
<!-- Tailwind CSS -->
<script src="https://cdn.tailwindcss.com"></script>
```

---

## 📱 Halaman & Fitur Detail

### **1. Landing Page** (`index.html`)
- Splash screen dengan animasi
- Preview fitur utama
- CTA "Mulai Sekarang"

### **2. Home Dashboard** (`home.html`)
- Search bar dengan voice command
- Status kondisi sungai real-time
- Quick access menu (4 fitur utama)
- Informasi terbaru
- Bottom navigation

### **3. Transportasi Air** (`transportasi.html`)
- Filter: Semua / Beroperasi / Favorit
- Button "Dermaga Terdekat"
- List dermaga dengan:
  - Status operasional
  - Jumlah klotok aktif
  - Jarak dari user
  - Waktu keberangkatan terdekat

### **4. Detail Dermaga** (`dermaga-detail.html`)
- Hero image dengan gradient
- Info dermaga (alamat, status, stats)
- Keberangkatan selanjutnya (featured card)
- Jadwal hari ini (list)
- Informasi lengkap (jam, tarif, fasilitas)
- Ulasan penumpang

### **5. Dermaga Terdekat** (`dermaga-terdekat.html`)
- Peta simulasi dengan markers
- Your location (GPS pulse)
- Bottom sheet dengan list dermaga
- Sort by distance
- Quick action buttons

### **6. Lapor Masalah** (`lapor-masalah.html`)
- 4 kategori: Sampah, Banjir, Kerusakan, Lainnya
- Auto-detect GPS location
- Text description
- Upload foto (max 5MB)
- Voice recording
- Optional WhatsApp contact
- Laporan terbaru

### **7. Aksesibilitas** (`aksesibilitas.html`)
- **Visual:** Ukuran teks, kontras tinggi, mode gelap, kurangi animasi
- **Audio:** Text-to-speech, voice command, efek suara, kecepatan suara
- **Navigasi:** Tombol besar, haptic feedback
- Test & reset settings

### **8. Notifikasi** (`notifikasi.html`)
- Filter: Semua / Sungai / Klotok / Laporan
- Grouped by: Hari Ini / Kemarin / Lebih Lama
- Color-coded by type:
  - Red: Peringatan darurat
  - Green: Sukses/selesai
  - Blue: Informasi
  - Amber: Proses
  - Purple: Pengumuman

### **9. Profil** (`profil.html`)
- Avatar & stats (perjalanan, laporan, favorit)
- Personal info
- Accessibility settings
- Notification settings
- Favorite places
- Trip & report history
- Help & about
- Logout

### **10. Fauna & Flora** (`info-layanan.html`)
- Stats cards (50+ fauna, 100+ flora, 15 dilindungi)
- Filter: Semua / Fauna / Flora / Dilindungi
- Featured: Bekantan (maskot)
- Species cards dengan:
  - Icon gradient
  - Nama latin
  - Deskripsi
  - Habitat
  - Status konservasi
- Tips pelestarian
- Fun facts

### **11. Dashboard Petugas** (`petugas-dashboard.html`)
- Statistics overview
- Quick actions (verifikasi, update, kirim alert)
- Filter reports
- Report cards dengan:
  - Foto
  - Status (baru/proses/selesai)
  - Location
  - Priority
  - Action buttons

---

## ♿ Fitur Aksesibilitas

### **Untuk Lansia**
✅ Text size adjustment (12-24px)  
✅ High contrast mode  
✅ Large buttons (min 44x44px touch target)  
✅ Clear typography & spacing  
✅ Simplified navigation  

### **Untuk Low Vision**
✅ Text-to-speech untuk semua konten  
✅ Voice command control  
✅ High contrast color schemes  
✅ Screen reader friendly (semantic HTML)  
✅ Focus indicators  

### **Untuk Semua Pengguna**
✅ Haptic feedback  
✅ Sound effects  
✅ Reduce motion option  
✅ Dark mode  
✅ Multi-language support (future)  

---

## 🌐 Browser Support

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

---

## 📝 To-Do List / Future Features

- [ ] Backend integration (API)
- [ ] Real-time GPS tracking
- [ ] Push notifications (PWA)
- [ ] Offline mode (Service Worker)
- [ ] Database integration
- [ ] User authentication
- [ ] Payment gateway (e-ticketing)
- [ ] Multi-language (Bahasa Banjar)
- [ ] Analytics dashboard
- [ ] Social sharing
- [ ] AR navigation (future)

---

## 🤝 Kontribusi

Kontribusi sangat diterima! Silakan:

1. Fork repository
2. Buat branch fitur (`git checkout -b feature/AmazingFeature`)
3. Commit perubahan (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buat Pull Request

---

## 📄 License

Project ini menggunakan lisensi **MIT License** - lihat file [LICENSE](LICENSE) untuk detail.

---

## 👥 Tim Pengembang

- **UI/UX Designer** - Design system & wireframes
- **Frontend Developer** - HTML, CSS, JavaScript implementation
- **Accessibility Specialist** - WCAG compliance
- **Content Writer** - Fauna & flora database

---

## 📞 Kontak

- **Email:** info@sungaiakses.id
- **Website:** https://sungaiakses.id
- **Instagram:** @sungaiakses
- **WhatsApp:** +62 xxx-xxxx-xxxx

---

## 🙏 Acknowledgments

- **Pemerintah Kota Banjarmasin** - Data & support
- **Tailwind CSS** - UI framework
- **Heroicons** - SVG icons
- **Community** - Feedback & testing

---

## 📸 Screenshots

### Landing Page
![Landing](screenshots/landing.png)

### Home Dashboard
![Home](screenshots/home.png)

### Transportasi Air
![Transportasi](screenshots/transportasi.png)

### Detail Dermaga
![Detail](screenshots/detail.png)

### Aksesibilitas
![Aksesibilitas](screenshots/aksesibilitas.png)

### Fauna & Flora
![Fauna](screenshots/fauna.png)

---

## 🌟 Star History

Jika project ini bermanfaat, berikan ⭐ di GitHub!

---

**Made with 💙 for Banjarmasin** 🚤🌊

*"Melestarikan Sungai, Menghubungkan Warga"*