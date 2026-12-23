<div align="center">

<img src="../../assets/brand/banner.png" width="100%" alt="Camora: המצלמות וכרטיס הלכידה שלך, מוקלטים ועל כל מסך.">

  <a href="../../LICENSE"><img alt="License" src="https://img.shields.io/badge/license-Apache%202.0-B8A4FF?style=flat-square"></a>
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=flat-square&logo=kotlin&logoColor=white">
  <a href="https://github.com/solvaris-studio/camora/actions"><img alt="Build" src="https://github.com/solvaris-studio/camora/actions/workflows/android.yml/badge.svg"></a>

<a href="../../README.md">English</a> · <b>עברית</b> · <a href="../../docs/readme/README.ar.md">العربية</a> · <a href="../../docs/readme/README.ru.md">Русский</a> · <a href="../../docs/readme/README.es.md">Español</a> · <a href="../../docs/readme/README.fr.md">Français</a> · <a href="../../docs/readme/README.de.md">Deutsch</a> · <a href="../../docs/readme/README.pt.md">Português</a>

</div>

<div dir="rtl">

Camora הופכת טלפון אנדרואיד למרכז וידאו קטן למצלמות שלך: צפייה במצלמות IP ובכרטיסי לכידה HDMI, הקלטה, התראות תנועה, ושידור לכל מסך בבית. בלי חשבון, בלי פרסומות ובלי מעקב.

_Camora נבנתה בעזרת AI ונסקרה בידי המפתח._

<p align="center">
  <img src="../../assets/store/screenshots/he-1-cameras.png" width="23%" alt="">
  <img src="../../assets/store/screenshots/he-2-stream.png" width="23%" alt="">
  <img src="../../assets/store/screenshots/he-3-recordings.png" width="23%" alt="">
  <img src="../../assets/store/screenshots/he-4-settings.png" width="23%" alt="">
</p>

## יכולות

| | | |
|---|---|---|
| 📷 | **מצלמות IP** | RTSP ב-TCP או UDP, חיפוש ONVIF, התחברות מחדש אוטומטית. הסיסמאות מוצפנות בטלפון. |
| 🎮 | **כרטיסי לכידה** | כרטיסי HDMI ב-USB ‏(UVC) עם קול, בחירת מצב ומדידת קצב פריימים חיה. |
| ⏺️ | **הקלטה** | MP4 עם קול, הקלטה כשיש תנועה, מחיקה לפי גיל או נפח, שמירה בגלריה. |
| 🔔 | **התראות תנועה** | שלוש רמות רגישות, התראות, ממשיך לנטר ברקע וגם כשהמסך כבוי. |
| 📺 | **על כל מסך** | נגן דפדפן בהשהיה נמוכה, TS חי לטלוויזיות DLNA, ‏Chromecast, ‏HLS ל-VLC ולנגנים אחרים. |
| ✨ | **איכות** | עד 4K, רמות איכות, ‏H.264 או H.265 לכל מצלמה. |
| 🔒 | **פרטיות** | הכל נשאר ברשת שלך. ‏HTTPS לבחירה, וגישה מרחוק רק אם מפעילים אותה. |
| 🌍 | **8 שפות** | אנגלית, עברית, ערבית, רוסית, ספרדית, צרפתית, גרמנית ופורטוגזית. |

## 📥 הורדה

בקרוב ב-Google Play. עד אז אפשר לבנות מהקוד (למטה).

**[הורדת APK ישירה (לא מ-Google Play)](https://github.com/solvaris-studio/camora/releases/download/v1.0.0/camora-1.0.0.apk)** — גרסה 1.0.0, מתוך [GitHub Releases](https://github.com/solvaris-studio/camora/releases/tag/v1.0.0). יש לאשר קודם במכשיר התקנה ממקור לא מוכר.

**אתר:** https://solvaris-studio.github.io/camora/

## 📺 צפייה במסכים אחרים

| איפה | איך |
|---|---|
| דפדפן במחשב או בטלפון | ההשהיה הנמוכה ביותר (כחצי שנייה) |
| טלוויזיות Samsung ו-DLNA אחרות | TS חי, כמה שניות השהיה מצד הטלוויזיה |
| Chromecast / Google TV | HLS, כמה שניות השהיה מצד המקלט |
| VLC, ‏OBS ונגנים אחרים | כתובת HLS או TS חי |

## 🔧 דרישות

Android 8.0 ומעלה. כרטיס לכידה צריך USB OTG (מתאם או כרטיס עם USB-C). להקלטות ארוכות כדאי מפצל USB-C עם טעינה: כרטיס לכידה וקידוד רציף צורכים הרבה סוללה.

## 🛠️ בנייה מהקוד

צריך JDK 17 ומעלה ו-Android SDK 37.1.

</div>

```bash
git clone https://github.com/solvaris-studio/camora.git
cd camora
./gradlew assembleDebug
adb install -r app/build/outputs/apk/full/debug/app-full-debug.apk
```

<div dir="rtl">

## 📚 מסמכים

- [docs/ARCHITECTURE.md](../../docs/ARCHITECTURE.md): איך הווידאו זורם מהמקור להקלטות ולצופים
- [docs/TESTING.md](../../docs/TESTING.md): בדיקות בלי חומרה: מצלמות RTSP מדומות וכלי מדידה
- [docs/RELEASE.md](../../docs/RELEASE.md): חתימה וגרסאות הפצה
- [.github/CONTRIBUTING.md](../../.github/CONTRIBUTING.md): איך לתרום

## 🔒 פרטיות

ל-Camora אין חשבון, אין פרסומות ואין אנליטיקה, והיא לא שולחת שום דבר למפתח, אלא אם בוחרים בעצמכם "שליחת משוב". [למדיניות הפרטיות](https://solvaris-studio.github.io/camora/he/privacy.html)

## 🤝 תרומה לקוד

דיווחי באגים, רעיונות ובקשות משיכה יתקבלו בשמחה. קודם כדאי לקרוא את CONTRIBUTING.md.

## 📄 רישיון

Apache License 2.0. הרכיבים של צד שלישי והרישיונות שלהם מופיעים באפליקציה (הגדרות, כלים, רישיונות קוד פתוח).

</div>

<!-- solvaris-links:start -->

---

<p align="center" dir="rtl">
  <b>נוצר על ידי Solvaris</b><br>
  <a href="https://solvaris-website.pages.dev/he/projects/camora/">דף הפרויקט</a> · <a href="https://solvaris-website.pages.dev/he/">עוד אפליקציות, משחקים ותוספים</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/@solvaris-studio"><img src="https://img.shields.io/badge/YouTube-FF0000?logo=youtube&amp;logoColor=white" alt="YouTube"></a>
  <a href="https://www.instagram.com/sol.varis/"><img src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&amp;logoColor=white" alt="Instagram"></a>
  <a href="https://www.tiktok.com/@solvaris1"><img src="https://img.shields.io/badge/TikTok-000000?logo=tiktok&amp;logoColor=white" alt="TikTok"></a>
</p>

<p align="center" dir="rtl">
  הפרויקט חינמי. אם הוא עוזר לכם, אפשר לתמוך בפיתוח שלו:
</p>

<p align="center">
  <a href="https://ko-fi.com/solvaris1"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://buymeacoffee.com/solvaris"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&amp;logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://www.patreon.com/c/Solvaris"><img src="https://img.shields.io/badge/Patreon-FF424D?logo=patreon&amp;logoColor=white" alt="Patreon"></a>
</p>

<!-- solvaris-links:end -->
