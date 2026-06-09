# 🔐 BAXBT — Bank Axborot Xavfsizligi Boshqaruv Tizimi

> Interaktiv veb-platforma: bank kiberxavfsizligini boshqarish, risk tahlili va monitoring uchun

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chartdotjs&logoColor=white)

---

## 📌 Loyiha Haqida

**BAXBT** — bank axborot xavfsizligini boshqarish uchun mo'ljallangan interaktiv veb-platforma. Platforma HTML5, CSS3 va JavaScript (Chart.js 4.4.0) texnologiyalari asosida ishlab chiqilgan bo'lib, brauzerda to'g'ridan-to'g'ri ochiladi — qo'shimcha dastur o'rnatish talab qilinmaydi.

Real iqtisodiy ma'lumotlar (ALE, NPV, ROI hisob-kitoblari) va ISO 27001:2022, PCI DSS v4.0, NIST CSF 2.0 standartlari asosida qurilgan.

---

## 🚀 Asosiy Imkoniyatlar

### 📊 Bosh Panel (Dashboard)
- **4 ta KPI karta**: Kritik Risklar, O'rta Risklar, Yopilgan Hodisalar, MTTD (4.2 soat)
- **Kiberhujumlar Dinamikasi** ustun grafigi (2019–2024, 148 → 1,240 ta hodisa)
- **Risk Taqsimoti** donut grafigi (Kritik / Yuqori / O'rta / Past)
- **Defense-in-Depth** qatlamlari paneli (WAF 94%, Zero Trust 88%, IAM/PAM 76%, EDR 91%, AES-256 98%, SIEM 72%)
- **So'ngi hodisalar** jadvali — real vaqt xavfsizlik logi

### 🔢 Risk Matritsasi
- **ALE Grafigi**: 6 ta bank tizimi bo'yicha yillik kutilayotgan zarar (jami 5,278 mln so'm)
- **Miqdoriy jadval**: DDoS, Phishing, Ransomware, SWIFT hujumi va boshqalar uchun `SLE × ARO = ALE` formula asosida hisob
- Risk ball tizimi (1–25): ehtimollik × ta'sir darajasi

### 📋 SIEM Hodisalar Jurnali
- IBM QRadar uslubida vaqt tamg'asi va log yozuvlari
- Jiddiylik darajalari: `KRITIK` / `YUQORI` / `O'RTA` / `PAST`
- Brute-force, phishing, anomal o'tkazmalar va boshqa hodisalar simulatsiyasi

### 📡 Real-Vaqt Monitoring
- **Tizim holati**: Core Banking, SWIFT, ATM, Mobile API, DR Backup
- **Xavfsizlik KPI**: MTTD 4.2 h, MTTR 8.7 h, MFA Coverage 98.1%, Patch Coverage 94.7%
- **Muvofiqlik holati**: ISO 27001 98%, PCI DSS 100%, NIST CSF 87%, GDPR 95%
- **Tarmoq trafik grafigi**: 24 soatlik monitoring + anomaliya aniqlash

### 🛡️ ISO 27001 Nazorat Choralari
- Annex A bo'yicha joriy etilgan xavfsizlik choralari jadvali
- MFA, kriptografiya, SIEM, zaxiralash, BCP/DR choralarining samaradorligi
- Keyingi audit sanalari va rivojlantirish yo'nalishlari

### 🧮 Risk Baholash Formasi
- Yangi tahdidni dinamik baholash (SLE, ARO kiritilganda ALE avtomatik hisoblanadi)
- Ehtimollik va ta'sir darajasi slayderlar
- **AI Tavsiyasi** bloki: Risk Ball asosida avtomatik tavsiyalar (SOC/CISO xabardor etish)

### 💰 NPV va ROI Hisoboti
- 5 yillik NPV dinamikasi (733.5 mln so'm investitsiya → +10.5 mlrd so'm)
- ROI ko'rsatkichi: **~1,334%**
- Qaytarim muddati: **1.0 yil**

---

## 🛠️ Texnologiyalar

| Texnologiya | Versiya | Maqsad |
|---|---|---|
| HTML5 | — | Sahifa tuzilmasi |
| CSS3 | — | Dizayn va responsive layout |
| JavaScript | ES6+ | Interaktivlik va hisob-kitoblar |
| Chart.js | 4.4.0 | Grafiklar va vizualizatsiya |

---

## 📁 Fayl Tuzilmasi

```
BAXBT/
├── index.html          # Bosh panel
├── risk-matrix.html    # Risk matritsasi
├── siem-log.html       # SIEM hodisalar jurnali
├── monitoring.html     # Real-vaqt monitoring
├── iso27001.html       # Nazorat choralari
├── assessment.html     # Risk baholash formasi
├── reports.html        # NPV va ROI hisoboti
├── css/
│   └── style.css
└── js/
    └── charts.js
```

---

## ⚡ Ishga Tushirish

```bash
# Repozitoriyani klonlash
git clone https://github.com/<username>/BAXBT.git

cd BAXBT

# Brauzerda ochish (hech qanday server kerak emas)
open index.html
# yoki
xdg-open index.html   # Linux
start index.html      # Windows
```

> ✅ Qo'shimcha o'rnatish yoki backend talab qilinmaydi — to'g'ridan-to'g'ri brauzerda ishlaydi.

---

## 📸 Skrinshotlar

| Bosh Panel | Risk Matritsasi | SIEM Jurnali |
|---|---|---|
| ![Dashboard](screenshots/01-dashboard-top.png) | ![Risk Matrix](screenshots/03-risk-ale.png) | ![SIEM](screenshots/05-siem-top.png) |

| Monitoring | ISO 27001 | NPV/ROI |
|---|---|---|
| ![Monitoring](screenshots/07-monitoring.png) | ![ISO](screenshots/09-iso27001.png) | ![Reports](screenshots/13-npv-roi.png) |

---

## 📐 Standartlar va Muvofiqlik

- **ISO 27001:2022** — Axborot xavfsizligi boshqaruv tizimi
- **PCI DSS v4.0** — To'lov karta sanoati ma'lumotlar xavfsizligi
- **NIST CSF 2.0** — Kiberxavfsizlik asoslari
- **GDPR** — Ma'lumotlarni himoya qilish
- **Markaziy Bank talablari** — O'zbekiston bank sektori

---

## 👤 Muallif

**Baxtiyor Holiqov**
- Diplom loyihasi — Bank Axborot Xavfsizligi Boshqaruv Tizimi
- GitHub: [@BAXBT](https://github.com/<username>)

---

## 📄 Litsenziya

Ushbu loyiha [MIT License](LICENSE) ostida tarqatiladi.
