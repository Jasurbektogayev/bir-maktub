# Bir Maktub — GitHub Pages + Firebase

Fayllar: `index.html` (sayt), `firebase-config.js` (Firebase kalitlari), `firestore.rules` (xavfsizlik qoidalari).

## 1. Firebase
1. https://console.firebase.google.com → **Add project** (Analytics shart emas).
2. **Build → Authentication → Get started → Sign-in method → Anonymous → Enable.**
3. **Authentication → Settings → Authorized domains → Add domain:** `USERNAME.github.io` (o‘z domeningiz bo‘lsa, uni ham).
4. **Build → Firestore Database → Create database** (production mode, o‘zingizga yaqin region).
5. Firestore → **Rules** bo‘limiga `firestore.rules` mazmunini qo‘yib, **Publish** qiling.
6. **Project settings → Your apps → Web (`</>`)** → ilovani ro‘yxatdan o‘tkazing, chiqqan `firebaseConfig` qiymatlarini `firebase-config.js` ga ko‘chiring.

## 2. GitHub Pages
1. GitHub'da yangi repo oching (masalan `bir-maktub`), 3 ta faylni yuklang (`index.html` repo ildizida bo‘lsin).
2. **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save.**
3. 1–2 daqiqadan so‘ng sayt `https://USERNAME.github.io/bir-maktub/` manzilida ochiladi.

## 3. Tekshiruv
Maktub yarating → havolani boshqa brauzer/telefonda oching → konvert ochilishi kerak. "Maktublarim" ro‘yxati faqat maktub yaratilgan brauzerda ko‘rinadi (anonim kirish).

## Eslatma
- Rasmlar maktub bilan birga Firestore'da saqlanadi (hujjat chegarasi 1 MB; ilova rasmlarni 520 px gacha kichraytiradi, 4 tagacha).
- Spamdan himoya uchun keyinroq Firebase **App Check** ni yoqishni tavsiya qilamiz.
- Siyosatdagi gaplar (Firebase, anonim kirish) shu sozlamaga mos yozilgan; boshqa xizmat qo‘shsangiz, "Maxfiylik siyosati"ni yangilang1.
