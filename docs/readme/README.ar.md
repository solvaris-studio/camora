<div align="center">

<img src="../../assets/brand/banner.png" width="100%" alt="Camora: كاميراتك وبطاقة الالتقاط، مسجلة وعلى كل شاشة.">

  <a href="../../LICENSE"><img alt="License" src="https://img.shields.io/badge/license-Apache%202.0-B8A4FF?style=flat-square"></a>
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=flat-square&logo=kotlin&logoColor=white">
  <a href="https://github.com/solvaris-studio/camora/actions"><img alt="Build" src="https://github.com/solvaris-studio/camora/actions/workflows/android.yml/badge.svg"></a>

<a href="../../README.md">English</a> · <a href="../../docs/readme/README.he.md">עברית</a> · <b>العربية</b> · <a href="../../docs/readme/README.ru.md">Русский</a> · <a href="../../docs/readme/README.es.md">Español</a> · <a href="../../docs/readme/README.fr.md">Français</a> · <a href="../../docs/readme/README.de.md">Deutsch</a> · <a href="../../docs/readme/README.pt.md">Português</a>

</div>

<div dir="rtl">

يحوّل Camora هاتف أندرويد إلى مركز فيديو صغير لكاميراتك: شاهد كاميرات IP وبطاقات التقاط HDMI، وسجّلها، واحصل على تنبيهات الحركة، واعرضها على أي شاشة في المنزل. بلا حساب ولا إعلانات ولا تتبع.

_تم بناء Camora بمساعدة الذكاء الاصطناعي ومراجعته من قِبل المطوّر._

<p align="center">
  <img src="../../assets/store/screenshots/he-1-cameras.png" width="23%" alt="">
  <img src="../../assets/store/screenshots/he-2-stream.png" width="23%" alt="">
  <img src="../../assets/store/screenshots/he-3-recordings.png" width="23%" alt="">
  <img src="../../assets/store/screenshots/he-4-settings.png" width="23%" alt="">
</p>

## الميزات

| | | |
|---|---|---|
| 📷 | **كاميرات IP** | RTSP عبر TCP أو UDP، اكتشاف ONVIF، إعادة اتصال تلقائية. كلمات المرور مشفرة على الهاتف. |
| 🎮 | **بطاقات الالتقاط** | بطاقات التقاط HDMI عبر USB ‏(UVC) مع الصوت واختيار الوضع وقياس معدل الإطارات. |
| ⏺️ | **التسجيل** | MP4 مع الصوت، تسجيل عند الحركة، حذف حسب العمر أو المساحة، حفظ في المعرض. |
| 🔔 | **تنبيهات الحركة** | ثلاث درجات حساسية وإشعارات، ويستمر في المراقبة في الخلفية ومع إطفاء الشاشة. |
| 📺 | **على كل شاشة** | مشغّل متصفح بتأخير منخفض، ‏TS مباشر لتلفزيونات DLNA، ‏Chromecast، و-HLS لـ VLC. |
| ✨ | **الجودة** | حتى 4K، إعدادات جودة مسبقة، ‏H.264 أو H.265 لكل كاميرا. |
| 🔒 | **الخصوصية** | كل شيء يبقى على شبكتك. ‏HTTPS اختياري، والوصول عن بُعد فقط إن فعّلته. |
| 🌍 | **8 لغات** | الإنجليزية والعبرية والعربية والروسية والإسبانية والفرنسية والألمانية والبرتغالية. |

## 📥 الحصول على Camora

قريبًا على Google Play. حتى ذلك الحين يمكنك بناؤه من المصدر (أدناه).

**[تنزيل APK مباشرة (ليس من Google Play)](https://github.com/solvaris-studio/camora/releases/download/v1.0.0/camora-1.0.0.apk)** — الإصدار 1.0.0 من [GitHub Releases](https://github.com/solvaris-studio/camora/releases/tag/v1.0.0). اسمح أولًا بالتثبيت من مصادر غير معروفة على جهازك.

**الموقع:** https://solvaris-studio.github.io/camora/

## 📺 المشاهدة على شاشات أخرى

| أين | كيف |
|---|---|
| متصفح الكمبيوتر أو الهاتف | أقل تأخير (نحو نصف ثانية) |
| تلفزيونات Samsung وغيرها (DLNA) | TS مباشر، تأخير بضع ثوانٍ من التلفزيون |
| Chromecast / Google TV | HLS، تأخير بضع ثوانٍ من جهاز الاستقبال |
| VLC و-OBS ومشغلات أخرى | عنوان HLS أو TS مباشر |

## 🔧 المتطلبات

أندرويد 8.0 أو أحدث. تحتاج بطاقة الالتقاط إلى USB OTG. للتسجيلات الطويلة استخدم موزع USB-C مع الشحن.

## 🛠️ البناء من المصدر

تحتاج JDK 17 أو أحدث و-Android SDK 37.1.

</div>

```bash
git clone https://github.com/solvaris-studio/camora.git
cd camora
./gradlew assembleDebug
adb install -r app/build/outputs/apk/full/debug/app-full-debug.apk
```

<div dir="rtl">

## 📚 التوثيق

- [docs/ARCHITECTURE.md](../../docs/ARCHITECTURE.md): كيف ينتقل الفيديو من المصدر إلى التسجيلات والمشاهدين
- [docs/TESTING.md](../../docs/TESTING.md): الاختبار بلا أجهزة: كاميرات RTSP وهمية وأدوات قياس
- [docs/RELEASE.md](../../docs/RELEASE.md): التوقيع وإصدارات النشر
- [.github/CONTRIBUTING.md](../../.github/CONTRIBUTING.md): كيفية المساهمة

## 🔒 الخصوصية

لا حساب ولا إعلانات ولا تحليلات في Camora، ولا يرسل شيئًا إلى المطوّر إلا إذا اخترت "إرسال ملاحظات" بنفسك. [اقرأ سياسة الخصوصية](https://solvaris-studio.github.io/camora/privacy.html)

## 🤝 المساهمة

نرحب بتقارير الأخطاء والأفكار وطلبات الدمج. اقرأ CONTRIBUTING.md أولًا.

## 📄 الترخيص

Apache License 2.0. مكونات الطرف الثالث وتراخيصها مذكورة في التطبيق (الإعدادات، الأدوات، تراخيص المصادر المفتوحة).

</div>

<!-- solvaris-links:start -->

---

<p align="center" dir="rtl">
  <b>من تطوير Solvaris</b><br>
  <a href="https://solvaris-website.pages.dev/ar/projects/camora/">صفحة المشروع</a> · <a href="https://solvaris-website.pages.dev/ar/">المزيد من التطبيقات والألعاب والإضافات</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/@solvaris-studio"><img src="https://img.shields.io/badge/YouTube-FF0000?logo=youtube&amp;logoColor=white" alt="YouTube"></a>
  <a href="https://www.instagram.com/sol.varis/"><img src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&amp;logoColor=white" alt="Instagram"></a>
  <a href="https://www.tiktok.com/@solvaris1"><img src="https://img.shields.io/badge/TikTok-000000?logo=tiktok&amp;logoColor=white" alt="TikTok"></a>
</p>

<p align="center" dir="rtl">
  هذا المشروع مجاني. إذا أفادك، يمكنك دعم تطويره:
</p>

<p align="center">
  <a href="https://ko-fi.com/solvaris1"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://buymeacoffee.com/solvaris"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&amp;logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://www.patreon.com/c/Solvaris"><img src="https://img.shields.io/badge/Patreon-FF424D?logo=patreon&amp;logoColor=white" alt="Patreon"></a>
</p>

<!-- solvaris-links:end -->
