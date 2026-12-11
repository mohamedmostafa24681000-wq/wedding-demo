# نور & عمر — موقع دعوة خطوبة (نسخة ديمو)

نسخة تجريبية من موقع دعوة الخطوبة، بنفس التصميم والحركات والموسيقى، لكن بأسماء وهمية
وصور بديلة، عشان ينفع تتعرض كشغل جاهز من غير بيانات ناس حقيقية.

## الملفات

```
index.html        ← الموقع كامل (تصميم + JS، ملف واحد)
manifest.json     ← إعدادات PWA
sw.js             ← Service Worker (كاش + إشعارات)
card1..card5.webp ← صور الكاروسيل الخمسة
music.mp3         ← الموسيقى الخلفية
background.mp4    ← فيديو خلفية الهيرو
```

## الأسماء

الأسماء الوهمية: **نور & عمر**. موجودة في ٦ أماكن:

| المكان | السطر |
| --- | --- |
| عنوان الصفحة | `<title>` |
| وصف الصفحة (SEO) | `<meta name="description">` |
| الهيرو | `<span class="gr">Nour</span>` و `<span class="gr">Omar</span>` |
| الفوتر | `<div class="ft-names">` |
| نص الإشعار | داخل `remindBtn` |
| ملف التقويم (ICS) | `SUMMARY:` |

وكمان في `manifest.json` (`name` و `short_name` و `description`) وفي `sw.js`
(اسم الكاش ونص الإشعار).

## الصور

الصور من [Stocksnap.io](https://stocksnap.io) برخصة CC0 (استخدام حر، من غير شرط إسناد):

- `card1.webp` — https://cdn.stocksnap.io/img-thumbs/960w/C88W3AOISN.jpg
- `card2.webp` — https://cdn.stocksnap.io/img-thumbs/960w/M2PEE4SOEZ.jpg
- `card3.webp` — https://cdn.stocksnap.io/img-thumbs/960w/MMHT9YFRTF.jpg
- `card4.webp` — https://cdn.stocksnap.io/img-thumbs/960w/ZSG4QPA1QE.jpg
- `card5.webp` — https://cdn.stocksnap.io/img-thumbs/960w/2LGS3BWYF1.jpg

كل صورة مقصوصة 4:5 (600×750) ومضغوطة WebP، عشان الكروت في الكاروسيل بتعرضها
بـ `object-fit:cover` من فوق. لو غيّرت الصور، خلّي المقاس 4:5 والوش في الثلث الأعلى.

## الصوت والفيديو

`music.mp3` و `background.mp4` كانوا متضمّنين جوه الـ HTML كـ base64 (وكانوا بيكبروا
الصفحة لحد 6 ميجا). دلوقتي بقوا ملفات منفصلة والمتصفح بيعمل لها كاش لوحده، فالصفحة
نفسها بقت ٣٢ كيلوبايت.

## التشغيل محلياً

```bash
python3 -m http.server 8000
```

وبعدين افتح `http://localhost:8000`. لو فتحت الملف مباشرة (`file://`) الموسيقى
والـ Service Worker مش هيشتغلوا، لازم سيرفر.

## النشر على GitHub Pages

Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)`.
