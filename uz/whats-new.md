# Yangiliklar

LivePanel yangi versiyani har 6 soatda va administrator kirganda tekshiradi; u avtomatik yoki **Yangilash** tugmasi bilan o‘rnatiladi — [Yangilanishlar va xabarnomalar](updates-notifications.md). Versiya raqami — sana va vaqt (UTC): `YYYY.MM.DD.HHMM`. Joriy versiya panel menyusining pastida ko‘rinadi. Bu sahifada oxirgi o‘zgarishlar — yangisi tepada.

## 2026.11.30.1337 — Litsenziyalar bo‘limi

- **Sozlamalar → Litsenziyalar**: panel tarkibidagi ochiq kodli kutubxonalar (Go, React, Next.js, CodeMirror, xterm va boshqalar) to‘liq litsenziya matnlari bilan, panel serverga o‘rnatadigan dasturlar (Nginx, Apache, PHP, MariaDB, PostgreSQL, Exim, Dovecot, Roundcube, ClamAV va boshqalar) esa litsenziyalari bilan ko‘rsatiladi. GNU litsenziyalari (GPL, LGPL) alohida belgilangan; har bir litsenziya nomi uning rasmiy matniga olib boradi.

## 2026.11.30.0705 — Xavfsizlik yangilanishi

Barcha serverlarga o‘rnatish tavsiya etiladi.

- Panel sayt papkasida fayl yozganda, arxiv ochganda, papkani tozalaganda yoki faylni ko‘chirganda sayt egasining uy papkasidan tashqariga chiqmaydi: papkaga qo‘yilgan symlink orqali boshqa fayllarga ta’sir qilib bo‘lmaydi. Bu antivirus karantiniga olish va qaytarishga ham tegishli.
- Proxy saytni panelning ichki xizmatlariga (phpMyAdmin, webmail, Adminer, Apache, panelning o‘zi) yo‘naltirib bo‘lmaydi; o‘z ilovangizga (masalan `127.0.0.1:3000`) va tashqi manzillarga proxy avvalgidek ishlaydi — [Sayt sozlamalari](site-settings.md).
- Ilova o‘rnatuvchilari (Joomla, Drupal, Django, Strapi, Ghost) admin va baza parolini buyruq qatorida emas, muhit orqali oladi: o‘rnatish vaqtida serverdagi boshqa foydalanuvchilar parolni ko‘ra olmaydi — [Ilova o‘rnatish](app-installer.md).
- Node.js ilovalarini (Strapi, Next.js) yig‘ishda xotira chegarasi server RAM’i va swap’iga qarab beriladi: kichik serverlarda yig‘ish «heap out of memory» bilan to‘xtab qolmaydi.

## 2026.11.29.1659 — Xavfsizlik yangilanishi

Barcha serverlarga o‘rnatish tavsiya etiladi.

- Backup nusxasini tiklashda ma’lumotlar bazasi faqat o‘sha bazaga ruxsati bor foydalanuvchi bilan yuklanadi: tashqaridan (Google Drive’dan) olingan nusxa endi baza serverining boshqa qismlariga ta’sir qila olmaydi — [Backup](backups.md).
- Parolni tiklash havolasi faqat panelning o‘z manzili (panel domeni yoki server IP’si) bilan yuboriladi.
- Panel tashrif buyuruvchining IP manzilini faqat o‘zining nginx’idan kelgan so‘rovlardan oladi: serverdagi saytlar boshqa IP nomidan kirishga urina olmaydi.

## 2026.11.29.1534 — O‘rnatuvchi: parol har doim ko‘rsatiladi

- O‘rnatish buyrug‘i panel allaqachon o‘rnatilgan serverda qayta ishga tushirilsa, **liveadmin** uchun yangi parol yaratib, uni ekranda ko‘rsatadi — [O‘rnatish](installation.md).
- Bir serverda bir vaqtda faqat bitta o‘rnatish ishlaydi: ikkinchisi «another LivePanel installation is already running» deb to‘xtaydi.
- `livepanel remove` SpamAssassin’ning `/root/.spamassassin` papkasini ham o‘chiradi.

## 2026.11.29.1344 — Debian 12

- Panel endi **Debian 12** ga ham o‘rnatiladi: tizim PHP’si 8.2, boshqa versiyalar (5.6–8.6) packages.sury.org’dan, ma’lumotlar bazasi MariaDB 10.11, PostgreSQL 15, WAF Nginx 1.22.1 uchun — [O‘rnatish](installation.md).
- Sayt PHP versiyasini almashtirganda endi bir lahzalik 502 xatosi chiqmaydi.
- Virus tekshiruvi ClamAV bazalari yuklanmagan bo‘lsa, «toza» demasdan buni aniq aytadi.
- BIND bilan birga `dig` buyrug‘i ham o‘rnatiladi.

## 2026.11.28.1825 — Texnik xizmat rejimi, hotlink, SSH kalitlar, seanslar

- **Texnik xizmat rejimi**: sayt o‘rniga o‘zingiz yozgan sahifa chiqadi, sizning IP’ingiz saytni odatdagidek ko‘radi — [Sayt sozlamalari](site-settings.md).
- **Hotlink himoyasi**: boshqa saytlar rasm va videolaringizni o‘z sahifalarida ko‘rsata olmaydi.
- **SSH kalitlari**: SSH/SFTP’ga parolsiz kirish — [Panel sozlamalari](panel-settings.md).
- **Faol seanslar**: hisobga qayerdan kirilgani va boshqa seanslardan chiqish.

## 2026.11.28.1801 — «Nima yangi» darhol ko‘rinadi

- Yangilanish xabaridagi **Nima yangi** oynasi yangi versiya tavsifini reliz chiqqan zahoti ko‘rsatadi (avval ba’zan bo‘sh chiqardi).

## 2026.11.28.1749 — Tezlik va himoya funksiyalari

- **Pro**: saytga **sahifa keshi** (PHP sahifalar bir necha barobar tez), **WebP va AVIF rasmlar** (30–70% yengil), **saytga alohida Redis** va **davlat bo‘yicha bloklash** — sayt sozlamalarida «Tezlik» va «Himoya» bo‘limlari — [Sayt sozlamalari](site-settings.md).
- **Premium**: **hujum rejimi** — bot hujumi paytida tashrif buyuruvchilar qisqa brauzer tekshiruvidan o‘tadi.
- Panelning o‘ziga davlat bo‘yicha kirish (Pro) — **Sozlamalar → Login himoyasi** — [Panel sozlamalari](panel-settings.md).

## 2026.11.28.1714 — Yangilanish jadvali va virus tekshiruvi

- **Avtomatik yangilash** endi jadval bo‘yicha ishlaydi: har 1–7 kunda bir marta, tanlangan soatda (AM/PM) — [Yangilanishlar va xabarnomalar](updates-notifications.md).
- Yuqoridagi «Yangilanish mavjud» xabarida **Nima yangi** tugmasi bor: o‘rnatishdan oldin versiyada nima o‘zgarganini ko‘rsatadi.
- **Sozlamalar → Virus tekshiruvi**: barcha saytlar ClamAV bilan jadval bo‘yicha tekshiriladi; shubhali fayl topilsa, administratorga email keladi — [Panel sozlamalari](panel-settings.md).
- Email xatlar endi panelning barcha tillarida yoziladi (ispan, ukrain, turk, italyan ham).

## 2026.11.28.1654 — Yangi tillar

- Panel endi **ispan, ukrain, turk va italyan** tillarida ham ishlaydi (til menyuda tanlanadi). Xatlar bu tillarda ingliz tilida keladi.
- Til ro‘yxati ochilganda bayroqlar endi teskari aylanmaydi.

## 2026.11.28.1617 — HTTP orqali kirish

- `http://IP:6563` ochilsa, panel o‘zi `https://` ga yo‘naltiradi.

## 2026.11.28.1534 — Avtomatik yangilash sozlamasi

- **Sozlamalar → Avtomatik yangilash**: yangilanishlarni avtomatik qabul qilishni yoqish yoki o‘chirish mumkin. Standart holatda o‘chirilgan.
- O‘chirilgan bo‘lsa, yangi versiya chiqqanda ekranning yuqori o‘ng burchagida `{versiya} Yangilanish mavjud` xabari va **Yangilash** tugmasi chiqadi; panel tugma bosilganda yangilanadi — [Yangilanishlar va xabarnomalar](updates-notifications.md).

## 2026.11.26.1641 — Veb-firewall (WAF) va wildcard SSL boshqa DNS bilan

- **Veb-firewall (WAF)** — har bir sayt uchun ModSecurity + OWASP CRS: bloklash yoki faqat kuzatish rejimi, WordPress/Drupal/Nextcloud istisnolari, to‘xtatilgan so‘rovlar ro‘yxati va noto‘g‘ri ishlagan qoidani bir bosishda o‘chirish — [Sayt xavfsizligi](site-security.md#veb-firewall-waf).
- **Wildcard SSL DNS boshqa joyda bo‘lsa ham** ishlaydi: registratorda bitta `_acme-challenge` NS yozuvi yetadi, panel aniq yozuvni ko‘rsatadi — [SSL sertifikatlar](ssl.md#wildcard-sertifikat-premium).
- API v2: `GET /sites/waf`, sayt sozlamalarida `waf`, `waf_app`, `waf_skip`.

## 2026.11.26.1605 — Sayt statistikasi

- **Tashriflar hisoboti** (GoAccess) yana ochiladi: oldin sahifa doim «yuklanmoqda» holatida qolardi. Hisobot avvalgidek paneldan ajratilgan (sandbox) holda ochiladi — [Statistika](statistics.md).

## 2026.11.26.1523 — Wildcard SSL va DNSSEC

- **Wildcard SSL (Premium)** — domen va barcha subdomenlari uchun bitta Let’s Encrypt sertifikati (`example.uz` + `*.example.uz`). Panel tekshiruv TXT yozuvini DNS zonasiga o‘zi qo‘shadi va o‘chiradi, sertifikat avtomatik yangilanadi — [SSL sertifikatlar](ssl.md#wildcard-sertifikat-premium).
- **DNSSEC** — zona imzolanadi, panel registratorga qo‘yiladigan DS yozuvini ko‘rsatadi — [Domenlar va DNS](dns.md#dnssec).
- API v2: `POST /sites/ssl` da `wildcard`, `POST /dns` da `dnssec` amali — [API v2](api-reference.md).

## 2026.11.26.0718 — Litsenziya himoyasi

- Free kaliti faol Premium litsenziyani almashtira olmaydi (`409 license_not_better`); bir tarifda muddati uzunrog‘i qoladi.
- Ishlamaydigan «kod bilan faollashtirish» olib tashlandi: pullik kalitlar to‘lovdan keyin o‘zi keladi — [Litsenziya va tariflar](license.md#litsenziya-kalitlari-qanday-himoyalangan).
- livepanel.uz kalitni faqat litsenziya egasi bo‘lgan serverga beradi.

## 2026.11.25 — API v2

- **API v2 (Premium)**: paneldagi deyarli hamma imkoniyat API orqali — saytlar, fayllar, bazalar, DNS, pochta, FTP, cron, zaxira, Git, akkauntlar, limitlar, brending va server. 13 bo‘lim, har biri uchun «o‘qish» va «yozish» ruxsati — [API tokenlar](api-tokens.md), [API v2 ma’lumotnomasi](api-reference.md).
- PHP, Node.js va Bash misollari, OpenAPI fayli: [openapi.json](https://wiki.livepanel.uz/openapi.json). Hujjatni sun’iy intellektga berish uchun har sahifada «AI uchun nusxalash» tugmasi va `.md` havolasi bor.
- Fayl menejeri: mavjud papka yaratilsa `file_exists`; yuklashda `overwrite=1` bilan faylni almashtirish mumkin.
- Zaxira (Google Drive, Dropbox) ulanishi faqat panelning o‘z manziliga qaytadi.
