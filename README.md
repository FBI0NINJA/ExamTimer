# ExamTimer

**An exam countdown with warning chimes and a big readable display. Web app (PWA) that works offline.**
إنشاء أحمد سيد

<p align="center">
  <img src="docs/screenshot-setup.png" width="230" alt="Setup">
  <img src="docs/screenshot-running.png" width="230" alt="Running">
  <img src="docs/screenshot-warning.png" width="230" alt="Last minutes">
  <img src="docs/screenshot-arabic.png" width="230" alt="Arabic">
</p>

## What it does
- Type the exam name and length (or tap a preset: 30 min to 3 h). The name is shown big on the screen.
- A very large clock that students can read from the back of the room.
- Warning chimes at the times you choose (60, 30, 15, 10, 5, 2, 1 minutes left). Each one plays a short chime, flashes the screen and shows a message.
- Three long chimes at the end, then the clock counts how far over time it is.
- The clock turns amber, then red in the last minutes. A progress bar shows where the warnings fall.
- Shows the time of day and the finish time.
- Pause and resume, add 5 extra minutes, and a two-tap End so it is never stopped by accident.
- Full screen mode and "keep screen on" so the display does not sleep.
- English and Arabic (right-to-left). No account, no ads, no tracking. Nothing leaves the device.

## Open it
- **Online:** https://fbi0ninja.github.io/ExamTimer/
- On an iPhone, open it in Safari, tap Share, then **Add to Home Screen**. On Android, use the browser menu, **Install app**.
- After the first visit it works with no internet.
- Or download `ExamTimer.zip` from the [Releases](../../releases) page and host the files anywhere.

This is a web app. It is not a native iPhone app and it is not in the App Store.

## What was tested
- A scripted check in desktop Chrome: start, countdown, warning chimes firing at the set times, pause and resume, +5 minutes, over-time display, two-tap end, Arabic switch, saved settings, and the service worker registering.
- Screenshots above come from Chrome at phone size.
- **Not tested** on a real iPhone or in Safari. Sound on phones starts only after a tap (a browser rule), so press "Test sound" first. Keep-screen-on depends on the browser supporting it. Do not rely on it as the only clock in a real exam without trying it on your own device first.

---

## بالعربي
**مؤقت امتحان بنغمات تنبيه وعرض كبير واضح. تطبيق ويب يعمل بدون إنترنت.**
إنشاء أحمد سيد

- اكتب اسم الامتحان ومدته أو اختر مدة جاهزة، ويظهر الاسم على الشاشة.
- ساعة كبيرة جدا تُقرأ من آخر القاعة.
- تنبيهات بنغمة وومضة عند الأوقات التي تختارها (60 و30 و15 و10 و5 و2 و1 دقيقة متبقية)، وثلاث نغمات طويلة عند النهاية ثم يعدّ الزمن الزائد.
- يتحول اللون إلى أصفر ثم أحمر في الدقائق الأخيرة، مع شريط تقدّم.
- إيقاف مؤقت، وإضافة 5 دقائق، وإنهاء يحتاج ضغطتين، وملء الشاشة مع إبقاء الشاشة مضاءة.
- عربي وإنجليزي، بدون حساب وبدون إعلانات، ولا يخرج شيء من جهازك.

**الفتح:** https://fbi0ninja.github.io/ExamTimer/ وعلى الآيفون من سفاري اختر مشاركة ثم إضافة إلى الشاشة الرئيسية. هذا تطبيق ويب وليس تطبيق آيفون أصلي.

**الاختبار:** فحص آلي في متصفح كروم على الكمبيوتر. لم يُجرَّب على آيفون حقيقي أو سفاري. الصوت على الهاتف يبدأ بعد ضغطة واحدة (قاعدة من المتصفح)، فاضغط "جرّب الصوت" أولا.

## License
MIT
