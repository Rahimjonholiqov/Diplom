# 🛡️ BAXBT — Bank Axborot Xavfsizligi Boshqaruv Tizimi
> **Diplom loyihasi** | Holiqov N. | 2025
---
## 📋 Loyiha Haqida
**BAXBT** — O'zbekiston tijorat banklari uchun ishlab chiqilgan interaktiv axborot xavfsizligi boshqaruv platformasi. Platforma real bank muhitidagi xavfsizlik hodisalarini monitoring qilish, riskларni baholash va ISO 27001 muvofiqligini nazorat qilish uchun mo'ljallangan.
Platforma **HTML5**, **CSS3** va **JavaScript (Chart.js 4.4.0)** texnologiyalari asosida ishlab chiqilgan bo'lib, qo'shimcha dastur o'rnatmasdan to'g'ridan-to'g'ri brauzerda ochiladi.
---
## 🖥️ Platforma Modullari
|
 № 
|
 Modul 
|
 Tavsif 
|
|
---
|
-------
|
--------
|
|
 1 
|
**
Bosh Panel
**
|
 Real-vaqt KPI kartalar, kiberhujumlar dinamikasi grafigi, defense-in-depth qatlamlari 
|
|
 2 
|
**
Risk Tahlili
**
|
 ALE = SLE × ARO metodologiyasi, 7 ta asosiy kibertahdid matritsasi 
|
|
 3 
|
**
Hodisalar (SIEM)
**
|
 IBM QRadar uslubida xavfsizlik jurnali, real-vaqt log monitoring 
|
|
 4 
|
**
Monitoring
**
|
 Tizim holati, xavfsizlik KPI, muvofiqlik holati, tarmoq trafik grafigi 
|
|
 5 
|
**
Nazorat Choralari
**
|
 ISO 27001:2022 Annex A bo'yicha 93 ta xavfsizlik chorasi 
|
|
 6 
|
**
Risk Baholash
**
|
 Interaktiv forma, AI tavsiyalar, ALE avtomatik hisoblash 
|
|
 7 
|
**
Hisobotlar
**
|
 5-yillik NPV (+10.5 mlrd so'm), ROI (~1334%), qaytarim muddati (1 yil) 
|
---
## 📊 Asosiy Ko'rsatkichlar
```
Kritik Risklar      : 23 ta         (kechadan +5 ta)
O'rta Risklar       : 78 ta
Yopilgan Hodisalar  : 142 ta        (98.5% yechildi)
MTTD (aniqlash)     : 4.2 soat      (48 soatdan tushirildi)
MFA Coverage        : 98.1%
AES-256 Shifrlash   : 98%
ISO 27001           : 98%
PCI DSS v4.0        : 100%
5-yillik NPV        : +10.5 mlrd so'm
ROI                 : ~1,334%
Qaytarim muddati    : 1.0 yil
```
---
## 🚀 Ishga Tushirish
### 1-usul: To'g'ridan-to'g'ri brauzerda ochish
```bash
# Fayl menejeri orqali
/home/sigma/Documents/Diplom/website/index.html
# Yoki terminalda
firefox /home/sigma/Documents/Diplom/website/index.html
```
### 2-usul: Python local server
```bash
cd /home/sigma/Documents/Diplom/website
python3 -m http.server 8080
```
Keyin brauzerda: `http://localhost:8080`
---
## 📁 Fayl Tuzilmasi
```
Diplom/
├── website/
│   ├── index.html          # Asosiy sahifa (7 ta modul)
│   ├── style.css           # Dark theme CSS stillari
│   ├── app.js              # Interaktiv funksionalligi (Chart.js)
│   └── assets/
│       ├── image1.png      # 1-sahifa — Bosh Panel (Yuqori)
│       ├── image2.png      # 2-sahifa — Bosh Panel (Pastki)
│       ├── image3.png      # 3-sahifa — Risk Matritsasi (ALE grafik)
│       ├── image4.png      # 4-sahifa — Risk Matritsasi (Jadval)
│       ├── image5.png      # 5-sahifa — SIEM Jurnali (Yuqori)
│       ├── image6.png      # 6-sahifa — SIEM Jurnali (Pastki)
│       ├── image7.png      # 7-sahifa — Monitoring (Tizim holati)
│       ├── image8.png      # 8-sahifa — Monitoring (Trafik grafik)
│       ├── image9.png      # 9-sahifa — ISO 27001 (Yuqori)
│       ├── image10.png     # 10-sahifa — ISO 27001 (Pastki)
│       ├── image11.png     # 11-sahifa — Risk Baholash (Forma)
│       ├── image12.png     # 12-sahifa — Risk Baholash (Natijalar)
│       ├── image13.png     # 13-sahifa — NPV/ROI (Grafik)
│       └── image14.png     # 14-sahifa — NPV/ROI (KPI kartalar)
└── Platform BAXBT Holiqov.docx   # Asl Word hujjat
```
---
## 🔧 Texnologiyalar
|
 Texnologiya 
|
 Versiya 
|
 Maqsad 
|
|
-------------
|
---------
|
--------
|
|
 HTML5 
|
 — 
|
 Tuzilma va semantik belgilash 
|
|
 CSS3 
|
 — 
|
 Dark theme, animatsiyalar, responsive 
|
|
 JavaScript (ES6+) 
|
 — 
|
 Interaktivlik va mantiq 
|
|
 Chart.js 
|
 4.4.0 
|
 Interaktiv grafiklar (bar, donut, line) 
|
|
 JetBrains Mono 
|
 — 
|
 Monospace shrift (SIEM log) 
|
|
 Inter 
|
 — 
|
 Asosiy shrift (Google Fonts) 
|
---
## 📐 Xavfsizlik Metodologiyalari
### ALE Metodologiyasi (Miqdoriy Risk Baholash)
```
ALE = SLE × ARO
SLE — Single Loss Expectancy (Bir hodisadagi yo'qotish, mln so'm)
ARO — Annual Rate of Occurrence (Yillik takrorlanish chastotasi)
ALE — Annual Loss Expectancy (Yillik kutilayotgan zarar)
```
### Risk Matritsasi
```
Risk Ball = Ehtimollik (1-5) × Ta'sir (1-5)
20-25 → KRITIK   (Darhol choralar)
15-19 → YUQORI   (72 soat ichida)
 9-14 → O'RTA    (30 kun ichida)
  1-8 → PAST     (Yillik tekshiruv)
```
### Defense-in-Depth (Qatlamli Himoya)
```
1. Perimetr Himoyasi   — WAF / Firewall        : 94%
2. Tarmoq Xavfsizligi  — Zero Trust Network    : 88%
3. Identifikatsiya     — IAM / PAM (CyberArk)  : 76%
4. Endpoint            — EDR / CrowdStrike     : 91%
5. Ma'lumotlar         — AES-256 shifrlash     : 98%
6. Monitoring          — SOC / SIEM (QRadar)   : 72%
```
---
## 📜 Standartlar va Muvofiqlik
|
 Standart 
|
 Daraja 
|
 Status 
|
|
----------
|
--------
|
--------
|
|
 ISO 27001:2022 
|
 98% 
|
 ✅ Sertifikatlangan 
|
|
 PCI DSS v4.0 
|
 100% 
|
 ✅ To'liq muvofiq 
|
|
 NIST CSF 2.0 
|
 87% 
|
 ⚠️ Rivojlantirilmoqda 
|
|
 GDPR 
|
 95% 
|
 ✅ Muvofiq 
|
|
 Markaziy Bank talablari 
|
 100% 
|
 ✅ To'liq muvofiq 
|
---
## 💰 Moliyaviy Tahlil
|
 Ko'rsatkich 
|
 Qiymat 
|
|
-------------
|
--------
|
|
 Investitsiya hajmi 
|
 733.5 mln so'm 
|
|
 Diskont stavkasi 
|
 18% 
|
|
 1-yil NPV 
|
 +2,000 mln so'm 
|
|
 5-yil NPV 
|
**
+10,500 mln so'm
**
|
|
 ROI 
|
**
~1,334%
**
|
|
 Qaytarim muddati 
|
**
1.0 yil
**
|
|
 Jami yillik zarar (ALE) 
|
 5,278 mln so'm 
|
> **Xulosa:** Axborot xavfsizligiga 733.5 mln so'm investitsiya birinchi yilning o'zida o'zini qopladi va 5 yilda 10.5 mlrd so'm sof daromad keltiradi.
---
## 🔍 SIEM — Asosiy Hodisalar
```
09:23:47  [KRITIK]  BRUTE_FORCE: src=185.220.101.45 attempts=847 user=admin → BLOKLANDI
09:23:47  [KRITIK]  WAF rule #4421 faollashtirildi → SOC xabardor qilindi
09:21:03  [YUQORI]  Shubhali o'tkazma: 15,000,000 UZS → AML trigger
09:15:22  [O'RTA]   SSL sertifikat 7 kunda tugaydi → auto_renewal=PENDING
08:44:11  [PAST]    Filial menejeri kirdi: MFA=SUCCESS
08:30:05  [YUQORI]  Phishing email karantinga olindi
07:55:30  [PAST]    CVE-2024-1234 patch o'rnatildi: status=SUCCESS
07:30:00  [PAST]    Backup: 248GB → integrity=VERIFIED
```
---
## 👨‍💻 Muallif
|
|
|
|
---
|
---
|
|
**
Ism Familiya
**
|
 Holiqov N. 
|
|
**
Rol
**
|
 CISO / Security Analyst 
|
|
**
Loyiha
**
|
 Diplom ishi — Axborot xavfsizligi 
|
|
**
Platforma
**
|
 BAXBT v1.0 
|
|
**
Yil
**
|
 2025 
|
---
## 📝 Litsenziya
Bu loyiha diplom ishi maqsadida yaratilgan. Barcha huquqlar himoyalangan.
---
*BAXBT — Bank Axborot Xavfsizligi Boshqaruv Tizimi | © 2025 Holiqov N.*
