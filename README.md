# نور & عمر — موقع دعوة خطوبة (نسخة ديمو)

نسخة تجريبية من موقع دعوة الخطوبة، بنفس التصميم والحركات والموسيقى، لكن بأسماء وهمية
وصور بديلة، عشان ينفع تتعرض كشغل جاهز من غير بيانات ناس حقيقية.

اللينك: https://mohamedmostafa24681000-wq.github.io/wedding-demo/

## الملفات

```
index.html        ← الموقع كامل (تصميم + JS، ملف واحد)
manifest.json     ← إعدادات PWA
sw.js             ← Service Worker (كاش + إشعارات)
card1..card5.svg  ← صور الكاروسيل الخمسة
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

خمس صور من [Stocksnap.io](https://stocksnap.io) برخصة CC0 (استخدام حر، من غير شرط إسناد):

- `card1.svg` — https://cdn.stocksnap.io/img-thumbs/960w/C88W3AOISN.jpg
- `card2.svg` — https://cdn.stocksnap.io/img-thumbs/960w/M2PEE4SOEZ.jpg
- `card3.svg` — https://cdn.stocksnap.io/img-thumbs/960w/MMHT9YFRTF.jpg
- `card4.svg` — https://cdn.stocksnap.io/img-thumbs/960w/ZSG4QPA1QE.jpg
- `card5.svg` — https://cdn.stocksnap.io/img-thumbs/960w/2LGS3BWYF1.jpg

كل صورة مقصوصة 4:5 (520×650) ومضغوطة WebP. الملفات مكتوبة كـ SVG وفيه الصورة
جوه بصيغة base64، عشان تفضل ملفات مستقلة من غير ما تتحول لصور ثقيلة.
لو عايز تستبدل صورة: بدّل الملف بملف صورة عادي (jpg/webp) وغيّر الامتداد في
`index.html`، أو خلّي المقاس 4:5 والوش في الثلث الأعلى.

## الصوت والفيديو

الموسيقى (`music.mp3`) وفيديو الخلفية (`background.mp4`) بيتحملوا من النسخة
الأصلية اللي على GitHub Pages (`/wedding/`)، عشان حجمهم ٤ ميجا. لو عايزهم جوه
الريبو ده، ارفع الملفين وبدّل الروابط في `index.html` بمسارات محلية.

## التشغيل محلياً

```bash
python3 -m http.server 8000
```

وبعدين افتح `http://localhost:8000`. لو فتحت الملف مباشرة (`file://`) الموسيقى
والـ Service Worker مش هيشتغلوا، لازم سيرفر.
