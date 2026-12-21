<p align="center"><img src="brand/logo-stacked-transparent.png" alt="Hands to Soul · من اليد إلى الروح" width="360"></p>

<h1 align="center">Hands to Soul · من اليد إلى الروح</h1>

<p align="center"><b>Helping hearing and deaf people talk face to face.</b><br>
<b>تطبيق يساعد السامعين والصم على التواصل وجهًا لوجه.</b></p>

<p align="center">
<a href="https://drsalahalghamdi.github.io/sign-bridge/"><b>▶ Open the app · افتح التطبيق</b></a> ·
<a href="https://drsalahalghamdi.github.io/sign-bridge/guide.html"><b>📖 Step-by-step guide · دليل الخطوات</b></a> ·
<a href="presentation/Hands-to-Soul-Presentation.pdf"><b>Presentation · العرض</b></a> ·
<a href="../../issues/new"><b>💬 Share your opinion · شاركنا رأيك</b></a>
</p>

![Hands to Soul presentation cover](docs/banner.jpg)

---

## English

### What it does
- **They sign → you read.** The camera follows their hands and shows each sign as words, in 12 languages, and can read it aloud.
- **You talk → they read.** Speak or type, then tap **Show them big** to fill the screen with your message.
- **Teach it any sign.** Type the meaning, tap **Record sign**, and hold the sign for 2 seconds. Repeat 2–3 times. Export signs to a file and import them on another phone.
- **Arabic and English screens.**
- **Private.** The camera is processed on the device. No video is uploaded.
- **Installs like an app** and works offline after the first visit.

Languages: English, العربية, 中文, Español, Français, Русский, 日本語, 한국어, हिन्दी, Português, Deutsch, Türkçe.

<p align="center">
<img src="docs/app-en-desktop.png" alt="Hands to Soul in English on a laptop" width="640">
<img src="docs/app-en-phone.png" alt="Hands to Soul in English on a phone" width="200">
</p>

### Try it now
Open **https://drsalahalghamdi.github.io/sign-bridge/** on a phone or laptop and press **Start camera**.

- **iPhone:** Safari › Share › **Add to Home Screen**
- **Android:** Chrome › ⋮ › **Install app**

### Run it on your own Mac
1. Download this project: the green **Code** button › **Download ZIP**, then double-click it.
2. Open **Terminal** (Cmd + Space, type Terminal).
3. Type `cd ` and drag the unzipped folder into the window, press Enter.
4. Run:
   ```
   python3 -m http.server 8000
   ```
5. Open **http://localhost:8000** in Safari or Chrome and allow the camera.
6. Press **Control + C** in Terminal to stop.

Opening `index.html` by double-clicking won't work: browsers only allow the camera on `https` or `localhost`.

### Honest limits
Sign languages differ by country (Saudi, ASL, Chinese and others), and full sign-language translation is still a research problem. Hands to Soul recognises 7 common gestures out of the box (hello, yes, no, I love you, peace, OK, pointing) plus any signs you teach it. It reads hand shapes, so signs that depend on movement or facial expression are harder to tell apart.

### 💬 We want your opinion
Tried it? Tell us what worked, what didn't, and which signs you want next: **[open an issue](../../issues/new)**. Deaf and hard-of-hearing users especially welcome.

---

<div dir="rtl">

## العربية

### ماذا يفعل؟
- **هم يشيرون ← أنت تقرأ.** تتابع الكاميرا اليدين وتعرض كل إشارة ككلمات بـ١٢ لغة، ويمكن نطقها بصوت.
- **أنت تتكلم ← هم يقرؤون.** تحدّث أو اكتب، ثم اضغط **اعرضها لهم بخط كبير** لتملأ رسالتك الشاشة.
- **علّمه أي إشارة.** اكتب المعنى، واضغط **تسجيل الإشارة**، وثبّت الإشارة ثانيتين. كرّر ٢–٣ مرات. يمكنك تصدير الإشارات إلى ملف واستيرادها على جوال آخر.
- **واجهة عربية وإنجليزية.**
- **خصوصية تامة.** تتم معالجة الكاميرا على الجهاز، ولا يُرفع أي فيديو.
- **يُثبَّت كتطبيق** ويعمل بدون إنترنت بعد أول زيارة.

<p align="center">
<img src="docs/app-ar-desktop.png" alt="من اليد إلى الروح بالعربية على الحاسوب" width="640">
<img src="docs/app-ar-phone.png" alt="من اليد إلى الروح بالعربية على الجوال" width="200">
</p>

### جرّبه الآن
افتح **https://drsalahalghamdi.github.io/sign-bridge/** على الجوال أو الحاسوب واضغط **تشغيل الكاميرا**.

- **آيفون:** سفاري › مشاركة › **إضافة إلى الشاشة الرئيسية**
- **أندرويد:** كروم › ⋮ › **تثبيت التطبيق**

### تشغيله على جهاز الماك
١. نزّل المشروع: زر **Code** الأخضر › **Download ZIP**، ثم انقر عليه مرتين.<br>
٢. افتح **الطرفية (Terminal)**: اضغط Cmd + مسافة واكتب Terminal.<br>
٣. اكتب `cd` ومسافة، واسحب المجلد إلى النافذة، ثم Enter.<br>
٤. شغّل الأمر: `python3 -m http.server 8000`<br>
٥. افتح **http://localhost:8000** في سفاري أو كروم واسمح بالكاميرا.<br>
٦. للإيقاف اضغط **Control + C** في الطرفية.

### بصراحة
لغات الإشارة تختلف من بلد لآخر، والترجمة الكاملة للغة الإشارة ما زالت مجال بحث. يتعرّف التطبيق على ٧ إشارات شائعة جاهزة، إضافة إلى أي إشارة تعلّمه إياها. وهو يقرأ شكل اليد، لذا فالإشارات المعتمدة على الحركة أو تعابير الوجه أصعب في التمييز.

### 💬 نريد رأيك
جرّبته؟ أخبرنا بما نجح وما لم ينجح، وما الإشارات التي تريدها: **[شاركنا رأيك هنا](../../issues/new)**. ونرحّب خصوصًا بآراء الصم وضعاف السمع.

</div>

---

## Step-by-step guide · دليل الخطوات

The full illustrated guide covers running on a Mac, putting it online, installing on phones, using the app, presenting, brand files and a launch checklist, in English and Arabic: **[guide.html](https://drsalahalghamdi.github.io/sign-bridge/guide.html)**.

<p align="center"><img src="docs/guide.png" alt="The Hands to Soul step-by-step guide" width="720"></p>

## Presentation · العرض التقديمي

11 slides in English and Arabic: [PDF](presentation/Hands-to-Soul-Presentation.pdf) · [slide images](presentation/slides/).

| | | |
|---|---|---|
| ![](presentation/slides/02-problem.jpg) | ![](presentation/slides/04-how.jpg) | ![](presentation/slides/05-features.jpg) |
| ![](presentation/slides/07-who.jpg) | ![](presentation/slides/08-brand.jpg) | ![](presentation/slides/10-next.jpg) |

## Brand · الهوية

Two golden hands open into a butterfly, set with emeralds and diamonds inside a gold ring: a sign carried from the hand to the soul. Green, pearl and gold, clean and light.<br>
يدان ذهبيتان تتفتّحان فراشةً مرصّعة بالزمرد والألماس داخل حلقة ذهبية: إشارة تنتقل من اليد إلى الروح.

<p align="center">
<img src="brand/logo-stacked-green.png" alt="Logo on green" width="300">
<img src="brand/logo-stacked-pearl.png" alt="Logo on pearl" width="300">
</p>

| Colour | Hex |
|---|---|
| Green | `#0F4A2C` |
| Deep Green | `#08311C` |
| Gold | `#C9A04A` |
| Light Gold | `#E2C27A` |
| Pearl | `#FFFDF7` |

Fonts (free, Google Fonts): **Jost Light** for English, often in spaced capitals, and **IBM Plex Sans Arabic** for Arabic.

Files in [`brand/`](brand/): stacked and horizontal logos (green, pearl, transparent), the emblem alone, app icons without text, 17 gold icons and the Saudi emblem badge. Made in Saudi Arabia · صُنع في المملكة العربية السعودية. The Saudi emblem is used under the project owner's licence.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole app |
| `guide.html` | The illustrated step-by-step guide |
| `manifest.webmanifest`, `sw.js`, `icons/` | Makes it installable and work offline |
| `lib/` | Google MediaPipe Tasks Vision 0.10.14 (Apache-2.0) |
| `models/hand_landmarker.task` | MediaPipe hand landmark model (Apache-2.0) |
| `presentation/` | PDF and slide images |
| `brand/` | Logos, emblem, app icons, gold icons |
| `docs/` | Screenshots for this page |

## Put your own copy online
Fork this repository, then **Settings › Pages › Branch: main, / (root) › Save**. Your link will be `https://YOUR-NAME.github.io/sign-bridge/`.

> The web address still ends in `/sign-bridge/` because that is the repository's name. To change it, rename the repository in **Settings › General** (for example to `hands-to-soul`); the link becomes `https://drsalahalghamdi.github.io/hands-to-soul/`, so update it in this README and on the last slide.
