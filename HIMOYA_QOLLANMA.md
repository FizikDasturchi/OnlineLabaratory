# Onlayn Kutubxona — himoya, kurslar va tezkor yuklash (v6) qo'llanmasi

## 0. Kim nima qila oladi (qoidalar shunga mos)

| Kim | Ko'rish / yuklab olish | Material qo'shish | Material o'chirish | Bo'lim (fan) qo'shish, surish, o'chirish | Tavsif yozish |
|---|---|---|---|---|---|
| Kirmagan mehmon | Ha | Yo'q | Yo'q | Yo'q | Yo'q |
| Google bilan kirgan | Ha | **Ha** (tasdiq kutilmaydi) | Faqat o'zi qo'shganini | **Yo'q** | Ha (qoida sizniki, o'zgarishsiz) |
| Admin (3 ta) | Ha | Ha | **Hammanikini** | **Ha** | Ha |

Kirmagan odam Apps Script orqali ham yuklay olmaydi (token shart).

### Kurslar bo'yicha fanlar
Bosh sahifada fanlar **1-kurs, 2-kurs, 3-kurs, 4-kurs, Magistratura, Boshqa fanlar** guruhlariga ajratiladi.
- Hozirgi bo'limlarda kurs belgilanmagan, shuning uchun hammasi "Boshqa fanlar"da turadi (qaysi fan qaysi kursga tegishli ekanini taxmin qilmadim).
- Admin bo'lim kartochkasini ~1 soniya bosib turadi va kurs sarlavhasi ostiga surib qo'yadi. Tartib ham, kurs ham bazaga saqlanadi.
  Bo'sh kurs admin uchun nuqtali ramka bilan ko'rinadi — shunga tashlash mumkin. Sarlavhaning yuqori yarmiga tashlansa — oldingi kursning oxiriga, pastki yarmiga — shu kursning boshiga tushadi.
- Bo'lim yaratish va tahrirlash oynasida ham "Kurs" tanlovi bor (telefonda surishdan oson).
- Oddiy foydalanuvchi kurslar bo'yicha ko'rinishni ko'radi (bo'sh kurslar yashirin). Hech bir bo'lim kursga ajratilmagan bo'lsa, ko'rinish avvalgidek.

### Qoidalarning tushuntirishi (sizdagi qoidalardan farqlari)
- **`authHandoff` ("hujjat 10 daqiqadan keyin o'qilmaydi")**: Telegram Mini App'da Google kirishi vaqtincha hujjat orqali o'tadi: brauzerda kirgan odam tokenini shu hujjatga yozadi, Mini App uni olib darhol o'chiradi. Sizning qoidangizda hujjat o'chirilmay qolsa, kodni bilgan odam uni istalgan vaqt o'qiy olardi. Endi 10 daqiqadan keyin o'qib bo'lmaydi. Foydalanuvchi uchun hech narsa o'zgarmaydi.
- **Admin sharti (`email_verified`)**: admin emaili bilan kirgan odamning emaili Google tomonidan tasdiqlangan bo'lishi kerak. Google orqali kirishda doim shunday, adminlarga ta'sir qilmaydi; faqat kimdir tasdiqlanmagan hisob ochib admin emailini "kiyib olishi"ga qarshi qo'shimcha qulf.
- **Material yaratish**: kimdir boshqa odamning nomidan (`addedBy`) material qo'sha olmaydi; maydonlar turi va uzunligi tekshiriladi.
- **Xabarlar (`userMessages`)**: oddiy foydalanuvchi o'qib bo'lgan xabarini o'zi o'chira oladi (saytdagi kod shuni qiladi; sizdagi qoidada bu rad etilardi).

## 1. Nima topildi va nima qilindi

| Joy | Muammo (eski holat) | Yechim |
|---|---|---|
| **Code.gs (Apps Script)** | Kimlik tekshiruvi yo'q edi: istalgan odam Drive'ga **istalgan fayl** (exe, html…) yuklashi va fayllarni o'chirishi mumkin edi | Har so'rov Firebase ID tokeni bilan keladi, token skriptning o'zida RSA imzosi bo'yicha tekshiriladi. Format (kengaytma + fayl boshi), hajm, fayl egasi, so'rov chastotasi cheklangan |
| **Firestore qoidalari** | Eski README va yuborgan qoidalaringiz: istalgan maydon/uzunlikdagi hujjat, birovning nomidan yozish mumkin; bo'lim qo'shish hammaga ochiq | `firebase/firestore.rules`: maydonlar, turlar, uzunliklar, egalik, bo'lim — faqat admin |
| **Telegram kirish** | Google ID tokeni Firestore'da muddatsiz turishi mumkin | Faqat kirgan yozadi, ro'yxat yopiq, 10 daqiqadan keyin o'qilmaydi |
| **Sayt (index.html)** | `onclick="…('${id}')"` ichida XSS; CSP yo'q; admin faqat brauzerda tekshirilardi | `jsId()`, CSP, `emailVerified`, haqiqiy tekshiruv Firestore va Code.gs'da |

## 2. Nega yuklash sekin edi va nima o'zgardi (theorphys algoritmi asosida)
1. **Uzilishga chidamsizlik.** Bitta tarmoq xatosi → butun sessiya davomida sekin zaxira usul (Apps Script, base64). Endi har bo'lak qayta uriniladi, uzilgach Drive'dan "qancha yetdi" deb so'raladi va yuklash shu joydan davom etadi; internet o'chsa — kutadi.
2. **Har yuklashda butun kutubxona o'qilardi.** Endi faqat shu faylga tegishli 2–3 kichik so'rov.
3. **Finalize sekin** (`DriveApp.setSharing` 3–6 s) → Drive REST API.
4. **Sovuq start va ketma-ket init** → oyna ochilganda skript "uyg'otiladi", navbatdagi fayl uchun sessiya oldindan ochiladi.
5. **Fonda yuklash:** yuklash oynasi yopilsa ham yuklash davom etadi; pastda kichik progress paneli ko'rinadi (bosilsa oyna qayta ochiladi, ✕ — bekor qilish). Sahifani yoki brauzer tabini yopsangiz yuklash to'xtaydi, shuning uchun brauzer ogohlantiradi.
6. Drive'ga hajm/tur oldindan aytiladi; 64 MB dan katta fayllar 16 MB bo'laklar bilan; progressda MB/s va qolgan vaqt.

> Haqiqiy tezlik sizning internetingizga bog'liq. Men tarmoqsiz muhitda ishladim, real soniyalarni o'lchay olmadim; algoritm soxta Drive serveri bilan sinaldi.

## 3. O'rnatish tartibi (shu tartibda)
1. **Sayt:** `index.html` ni GitHub'ga yuklang. Yangi sayt eski Code.gs bilan ham ishlaydi.
2. **Code.gs:** Apps Script'da eski kodni **to'liq** almashtiring → Saqlang → `authorizeOnce` ni **bir marta Run** qiling →
   Deploy → Manage deployments → qalam → **New version** → Deploy (URL o'zgarmaydi).
   `ADMIN_EMAILS` va `ALLOWED_ORIGINS` ni tekshiring. Tekshirish: skript URL'i `{"status":"ishlayapti","version":"v6.0"}` qaytarsin.
3. **Firestore:** Rules ga `firebase/firestore.rules` mazmunini joylang → Publish. (Faqat shu bitta qoida kerak: Storage ishlatilmaydi va yoqish shart ham emas.)
4. **API kalitni cheklash (tavsiya):** Google Cloud Console → Credentials → Browser key → Website restrictions:
   `https://fizikdasturchi.github.io/*` va `https://onlinelibrary-d1a08.firebaseapp.com/*`.
5. **App Check (tavsiya):** Firebase Console → App Check → reCAPTCHA v3 → ochiq kalitni `index.html` dagi `APPCHECK_SITE_KEY` ga qo'ying.
   Bir necha kun kuzatib, keyin Firestore uchun Enforce qiling (bazani bot/skriptlardan himoya qiladi).
6. *(Ixtiyoriy)* Firestore → TTL: `authHandoff.createdAt`.

### Sinov ro'yxati
- [ ] Google bilan kirish (brauzer va Telegram Mini App).
- [ ] PDF yuklash; 2–3 fayl birdaniga; yuklash paytida Wi-Fi'ni 10 soniya o'chirib yoqish — davom etishi kerak.
- [ ] Yuklash boshlab, oynani yoping: pastda panel chiqib, yuklash davom etishi, tugagach xabar chiqishi kerak.
- [ ] Oddiy foydalanuvchi: "+ Bo'lim qo'shish" ko'rinmasligi; boshqa odamning kitobida "O'chirish" ko'rinmasligi.
- [ ] Admin: bo'lim qo'shish/tahrirlash, kartochkani 1 soniya bosib turib kursga surish, sahifani yangilab saqlanganini ko'rish, boshqaning kitobini o'chirish.
- [ ] Bildirishnomalar: oddiy foydalanuvchi yuklaydi → admin ko'radi.
- [ ] F12 → Console: `Refused to…` (CSP) yoki `permission-denied` (qoidalar) xabarlari bo'lmasligi kerak.

## 4. Formatlar va cheklovlar
- Fayllar: `.pdf .doc .docx .ppt .pptx`, eng ko'pi **200 MB**; havolalar: video va sayt. Server fayl boshini ham tekshiradi.
- Yangi format uchun: Code.gs `TYPES`, index.html `EXT_TYPE` (+ `accept`, `ALLOWED_EXT_HINT`), (yangi tur bo'lsa) firestore.rules `type in [...]`. `html/svg/js/exe` qo'shmang.
- Soatiga 60 fayl, 10 soniyada 60 so'rov (`UPLOADS_PER_HOUR`, `REQ_PER_10S`).

## 5. Halol eslatmalar
- **Eski fayllar** (v6 dan oldin yuklangan) egasi Drive'da yozilmagan: ularni Drive'dan faqat admin o'chira oladi (foydalanuvchi kitobni saytdan o'chirsa, Drive'da fayl yetim qolishi mumkin).
- Tavsif qoidasi sizniki bo'lgani uchun, tizimga kirgan har kim istalgan kitobning tavsifini o'zgartira oladi (sayt ichidagi cheklovlar esa avvalgidek).
- Apps Script IP ni ko'rmaydi: cheklov akkaunt bo'yicha. Token bekor qilinsa, u ≤15 daqiqa (Apps Script) / ≤1 soat (Firebase) ishlashi mumkin.
- GitHub Pages HTTP sarlavhalarini qo'ya olmaydi; CSP `unsafe-inline` ga muhtoj (saytda ko'p `onclick`). Kuchliroq himoya uchun Cloudflare.
- Bosh sahifa har ochilganda butun `books` o'qiladi — kitoblar ko'paysa Firestore bepul kvotasini yeydi.
- Men Firebase/Drive/Apps Script va brauzerda sinay olmadim: Code.gs tokeni va yuklash algoritmi, kurs guruhlash va surish mantiqi Node'da sinaldi; qoidalar emulyatorda sinalmadi.
