# Bigication — Class 12 (PWA)

Ye ek installable web app hai. Phone me icon ban jaata hai, full screen khulta hai,
aur ek baar khulne ke baad internet ke bina bhi chalta hai.

## Kya-kya hai is folder me

```
index.html              app ka shell (splash + home tiles)
hi.html                 Hindi app (Digant 2)
en.html                 English app (Rainbow 2)
manifest.webmanifest    app ka naam, icon, colour
sw.js                   offline cache (service worker)
icons/                  app icons (192, 512, maskable, apple)
media/splash.mp4        start hone wala intro animation
media/splash.jpg        video ka poster
vendor/                 PDF reader (pdf.js)
notes/                  50 PDF notes (hi01-hi29, en01-en21)
```

## Host kaise karein (free, 10 minute)

### Raasta A — Netlify Drop (sabse aasan)

1. Browser me kholo: https://app.netlify.com/drop
2. Is **pwa** folder ko drag-and-drop kar do
3. Turant ek link milega jaise `https://xxxx.netlify.app`
4. Us link ko phone me Chrome me kholo

### Raasta B — GitHub Pages

1. github.com par account banao
2. **New repository** → naam `bigication` → **Public** → Create
3. **Add file → Upload files** → is folder ki **saari files aur folders** upload karo
   (folder structure waise hi rakhna — `icons/`, `notes/`, `vendor/`, `media/`)
4. **Settings → Pages** → Branch: `main`, Folder: `/ (root)` → **Save**
5. 1–2 minute baad link milega: `https://<tumhara-naam>.github.io/bigication/`

## Phone me install kaise karein

1. Upar wala HTTPS link Chrome me kholo
2. Video chalega, phir home screen aayegi
3. Chrome ka menu (⋮) → **"Add to Home screen"** ya **"Install app"**
4. Ab icon phone ke home screen par aa jaayega — browser bar ke bina khulega

> Zaroori: `file://` se kholne par install nahi hoga. HTTPS link se kholna padega.

## Aage kuch badla to

`sw.js` ke pehle line me `VERSION` ko badal do (`bigication-v1` → `v2`),
warna phone purana cached version dikhata rahega.

## Notes

- 50 PDF notes app ke andar hi hain — alag se kuch nahi chahiye
- Notes pehli baar kholne par cache ho jaate hain, uske baad offline chalte hain
- Keyboard: Enter/Space = card palto / slide reveal, ← → = agla-pichla,
  + / − = zoom, 0 = reset, Esc = band
