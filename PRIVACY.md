# Maxfiylik siyosati — Tez yuklash

*Oxirgi yangilanish: 2026-yil 7-dekabr. Windows dasturi va brauzer kengaytmasi uchun.*

**Qisqasi: dasturchi sizning ma'lumotlaringizni olmaydi — uning serveri yo'q. Ma'lumotlar kompyuteringizda qoladi va
faqat siz so'ragan ishni bajarish uchun kerakli saytlarga yuboriladi.**

## Brauzer kengaytmasi

Kengaytma quyidagilarni **faqat kompyuteringizdagi Tez yuklash dasturiga** uzatadi (Native Messaging):

- **Yuklash tugmasini bosganingizda yoki biror narsa yuklaganingizda:** yuklash havolasi, sahifa manzili va
  sarlavhasi, video oqimlari manzillari, fayl nomi, hajmi va turi, brauzer nomi va versiyasi
  (User-Agent) hamda shu sayt cookie'lari. Cookie akkaunt bilan kiriladigan fayllarni yuklash uchun kerak.
- **Sahifani shunchaki ko'rganingizda:** brauzer do'konidan (Chrome Web Store) o'rnatilgan kengaytma sahifa haqida hech
  narsa uzatmaydi. Dastur bilan birga kelgan (do'konsiz) kengaytma esa sahifada video bo'lsa, sifatlar tezroq chiqishi
  uchun sahifa manzili, sarlavhasi va video oqimlari manzillarini oldindan, **cookie'siz** uzatadi.
- **To'xtagan yuklash davom ettirilganda:** kerak bo'lsa shu sayt cookie'lari yoki manba sahifasidan topilgan yangi havola.

Brauzerda faqat kengaytma o'chirilgan saytlar ro'yxati va (brauzer yopilguncha) ochiq varaqlardagi video oqimlari
saqlanadi. Kengaytmani istalgan saytda oynachasidan o'chirish mumkin — unda sahifadagi videolar tahlil qilinmaydi.

## Windows dasturi

- **Kompyuteringizda saqlanadi:** sozlamalar, yuklashlar ro'yxati (havola va manba sahifasi bilan), litsenziya kaliti,
  xatolar jurnali — `%APPDATA%\TezYuklash` papkasida. Brauzerdan kelgan cookie'lar faqat xotirada turadi, diskka
  yozilmaydi. Yuklashlarni ro'yxatdan dasturda o'chirasiz; qolganini o'chirish uchun shu papkani o'chiring. Sinov
  muddati belgisi Windows reestrida ham saqlanadi.
- **Internetga murojaat:** siz yuklayotgan (yoki sifati tekshirilayotgan) saytlar — ularga kerak bo'lsa o'sha saytning
  cookie'lari ham yuboriladi; GitHub — dastur, yt-dlp, Deno va vot-cli yangilanishi yoki yuklanishi hamda aniq vaqt;
  proksi sozlamasida "Tekshirish" bosilsa — Google manzili (`connectivitycheck.gstatic.com`).
- **Video tarjimasi** (faqat "Tarjima" tanlansa): video havolasi tarjima ovozini olish uchun Yandex xizmatiga
  yuboriladi. Buni vot-cli dasturi qiladi, u birinchi tarjimada GitHub'dan yuklanadi.
- **Litsenziya** internetsiz tekshiriladi. Kompyuter ID kompyuter belgilarining xeshidan hisoblanadi; uni faqat
  o'zingiz, kalit sotib olishda yuborasiz.
- **Xatolar jurnali** hech qayerga o'zi yuborilmaydi. "Hisobot" faylini faqat o'zingiz yuborasiz.

## Nima qilinmaydi

Reklama, kuzatuv va analitika yo'q. Ma'lumotlar sotilmaydi, reklama uchun yoki to'lov qobiliyatini baholash uchun
ishlatilmaydi. Kengaytma orqali olingan ma'lumotdan foydalanish Chrome Web Store foydalanuvchi ma'lumotlari siyosatiga,
shu jumladan "Limited Use" talablariga mos keladi.

Savollar: https://t.me/otajon2300

---

# Privacy policy — Tez yuklash (English)

*Last updated: December 7, 2026. Covers the Windows app and the browser extension.*

**In short: the developer does not receive your data — there is no developer server. Data stays on your computer and is
sent only to the sites needed to do what you asked for.**

## Browser extension

The extension passes the following **only to the Tez yuklash app on your own computer** (Native Messaging):

- **When you click a download button or download something:** the download link, page address and
  title, addresses of the page's video streams, file name, size and type, browser name and version
  (User-Agent), and the cookies of that site. Cookies are needed to download files that require you to be signed in.
- **When you only view a page:** the extension installed from a browser store (Chrome Web Store) passes nothing about it.
  The extension bundled with the app (installed without a store) passes the page address, title and video stream
  addresses in advance if the page contains a video, **without cookies**, so that the qualities appear faster.
- **When an interrupted download is resumed:** if needed, the cookies of that site or a new link found on the source page.

The browser itself stores only the list of sites where you switched the extension off and, until the browser is closed,
the video streams found in open tabs. You can switch the extension off for any site in its popup; videos on that site are
then not analysed.

## Windows app

- **Stored on your computer:** settings, the download list (with links and source pages), the license key and the error
  log, in `%APPDATA%\TezYuklash`. Cookies received from the browser are kept in memory only and are not written to disk.
  You can remove downloads from the list in the app; delete the folder to remove the rest. A trial period
  marker is also kept in the Windows registry.
- **Network access:** the sites you download from (or whose video qualities are being checked), including that site's own
  cookies when needed; and GitHub, for updates or downloads of the app, yt-dlp, Deno and vot-cli, and for the current time;
  and a Google address (`connectivitycheck.gstatic.com`) when you press "Check" in the proxy settings.
- **Video translation** (only if you choose "Translate"): the video link is sent to Yandex to get the voice-over. This is
  done by the vot-cli tool, which is downloaded from GitHub the first time.
- **The license** is checked offline. The computer ID is a hash of hardware identifiers; only you send it, when buying a key.
- **The error log** is never sent automatically. Only you can send the report file.

## What we do not do

No ads, tracking or analytics. Data is not sold, and is not used for advertising or to determine creditworthiness.
The use of information received through the extension adheres to the Chrome Web Store User Data Policy, including the
Limited Use requirements.

Contact: https://t.me/otajon2300
