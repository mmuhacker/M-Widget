<div align="center">

<img src="assets/icon.png" width="120" alt="Madarik AI News Widget">

---

# Madarik AI News Widget

**أداة شاشة رئيسية لأندرويد تعرض آخر الأخبار التقنية من ثمانية مصادر.**

*An Android home-screen widget that shows the latest tech headlines from Eight  sources.*

---

[![License](https://img.shields.io/badge/%EF%BA%97%EF%BA%AE%EF%BA%A7%EF%BB%B4%EF%BA%BA%20%EF%BA%A7%EF%BA%8E%D8%B5-%EF%BA%8D%EF%BB%9F%EF%BA%98%EF%BA%AE%EF%BA%A7%EF%BB%B4%EF%BA%BA-8A2BE2?logo=law)](https://github.com/mmuhacker/M-Widget/blob/main/LICENSE.md)
[![by](https://img.shields.io/badge/mmuhacker-%EF%BA%97%EF%BB%84%EF%BB%AE%EF%BB%B3%EF%BA%AE-blue?logo=github)](https://github.com/mmuhacker)
![Version](https://img.shields.io/badge/1.0-%EF%BA%8D%EF%BB%B9%EF%BA%BB%EF%BA%AA%EF%BA%8D%EF%BA%AE-blue?logo=semver)
![Android](https://img.shields.io/badge/%EF%BA%84%EF%BB%A7%EF%BA%AA%EF%BA%AE%EF%BB%AE%EF%BB%B3%EF%BA%AA-7.0%2B-3DDC84?logo=android&logoColor=white)
[![Madarik AI](https://img.shields.io/badge/Madarik-Tools-orange)](https://github.com/mmuhacker)
![Language](https://img.shields.io/badge/Java-framework%20only-orange)
![RTL](https://img.shields.io/badge/RTL-Arabic%20ready-blue)

---

[العربية](#العربية) • [English](#english)

</div>

---

<div dir="rtl">

## العربية

### ما هي؟

أداة **Madarik AI News Widget** هي أداة (Widget) صغيرة تضعها على شاشتك الرئيسية، فترى عناوين الأخبار التقنية بنظرة واحدة، وتضغط على أي عنوان لفتح الخبر كاملًا في متصفحك. ولا تعتمد على أي مكتبة خارجية.

---

### المميزات

- **ثمانية مصادر:** The Hacker News، الجزيرة (قسم التقنية)، البيان، الشرق، العربية، AITnews، Unlimit Tech، أراجيك.
- **قائمة قابلة للتمرير:** كل عنوان يظهر كاملًا بلا قص، ويمكن التمرير إن زادت الأخبار عن حجم الأداة.
- **شكلان:** مضغوط (افتراضي) وعادي، وتتغير القياسات بتكبير الأداة أو تصغيرها.
- **متجاوب مع الوضع:** يتحول إلى الوضع الفاتح/الداكن تلقائيًا مع إعداد النظام.
- **دعم كامل للعربية:** واجهة من اليمين إلى اليسار (RTL).
- **تحديث تلقائي:** كل ساعتين تقريبًا (يمكن تغييره)، وزر ⟳ للتحديث اليدوي.
- **صفحة إعدادات (⚙):** تفعيل/إيقاف كل مصدر، عدد الأخبار (من 3 إلى 8)، شكل الأداة، فترة التحديث.
- **صفحة ترحيب** بخطوات الإضافة إلى الشاشة الرئيسية.
- **يحتفظ بآخر خبر** لكل مصدر إذا فشل الاتصال، فلا تظهر الأداة فارغة.
- **خفيفة وخاصة:** لا حسابات ولا تتبع ولا إعلانات.

---

### التثبيت

1. نزّل ملف `.apk` من صفحة [Releases](../../releases)، أو من الرابط المباشر:

<div align="center">
   
[![Download](https://img.shields.io/badge/Download-Madarik--Widget-gold?)](https://github.com/mmuhacker/M-Widget/releases/latest/download/MadarikWidget.apk)<br>

</div>

2. ثبّته (قد تحتاج السماح بالتثبيت من مصادر غير معروفة).
3. افتح التطبيق مرة واحدة لتظهر صفحة الترحيب.

---

### إضافة الأداة إلى الشاشة الرئيسية

1. اضغط ضغطة مطولة على الشاشة الرئيسية.
2. اختر تبويب **التطبيقات المصغرة (Widgets)**.
3. ابحث عن **Madarik AI News** وأضفها إلى الشاشة.

> إذا ظهرت الأداة بحجم غير مناسب، اضغط عليها مطولًا واسحب حوافها لتغيير حجمها. الوضع «عادي» يحتاج ارتفاعًا أكبر من «مضغوط».

---

### الإعدادات

اضغط ⚙ في رأس الأداة:

| الخيار | القيم |
|---|---|
| المصادر | تفعيل/إيقاف كل مصدر (يجب إبقاء مصدر واحد على الأقل) |
| عدد الأخبار | من 3 إلى 8 |
| شكل الأداة | مضغوط / عادي |
| فترة التحديث | ساعة / ساعتان / 6 ساعات / متوقف |

---

### الخصوصية

لا يجمع التطبيق أي بيانات عنك ولا يرسل شيئًا إلى أي خادم تابع للمطور. يتصل فقط بخلاصات الأخبار العامة (RSS) لجلب العناوين، وتُحفظ الإعدادات وآخر خبر لكل مصدر محليًا على جهازك.

---

### ملاحظات وقيود معروفة

- **مصادر الجزيرة والبيان والشرق** تُجلب عبر Google News RSS بفلترة الموقع، وقد يتغير سلوكها أو تتأخر أحيانًا. وبعض المصادر الأخرى لها رابط احتياطي عبر Google News إن تعذّر الرابط المباشر.
- **التحديث التلقائي تقريبي:** أندرويد قد يؤخره لتوفير البطارية، وبعض الأجهزة (Samsung وXiaomi وغيرها) تحتاج استثناء التطبيق من تحسين البطارية ليعمل بانتظام.
- عند الضغط على خبر تظهر شاشة التطبيق لحظة قصيرة قبل فتح المتصفح، وذلك بسبب قيود أندرويد 14 على قوائم الأدوات.
- المحتوى المعروض (العناوين) ملك لمصادره الأصلية، والأداة تعرض العنوان ورابط الخبر فقط.

---

### الترخيص

انظر ملف [LICENSE.md](LICENSE.md) (Madarik Custom License). يرجى الاطلاع عليه قبل الاستخدام أو إعادة التوزيع.

---

<div align="center">
   
### المطور

مطور مستقل — **Muhannad Daher**

[![GitHub](https://img.shields.io/badge/GitHub-mmuhacker-black?style=flat&logo=github)](https://github.com/mmuhacker)<br>
<a href="https://wa.me/966538893002">
  <img src="https://img.shields.io/badge/WhatsApp-@C5_C3c-25D366?style=flat&logo=whatsapp&logoColor=white" alt="WhatsApp">
</a><br>
[![Mail](https://img.shields.io/badge/Gmail-Madarik_AI-red?style=flat&logo=gmail&logoColor=white)](mailto:madarik.ai.info@gmail.com)

</div>
</div>

---
---

## English

### What is it?

**Madarik AI News Widget** is a small Android home-screen widget that shows the latest tech headlines at a glance. Tap any headline to open the full story in your browser. It uses no third-party libraries.

---

### Features

- **Eight sources:** The Hacker News, Al Jazeera (Tech), Albayan, Asharq, Al Arabiya, AITnews, Unlimit Tech, ARageek.
- **Scrollable list:** every headline is shown in full with no clipping, and you can scroll when there are more items than fit.
- **Two layouts:** compact (default) and normal; sizes adapt as you resize the widget.
- **Theme-aware:** switches between light and dark automatically with the system setting.
- **Full Arabic support:** right-to-left (RTL) interface.
- **Auto-refresh:** about every 2 hours (configurable), plus a manual ⟳ button.
- **Settings page (⚙):** toggle each source, number of items (3 to 8), widget layout, refresh interval.
- **Welcome page** with steps to add the widget to your home screen.
- **Keeps the last headline** for each source if the connection fails, so the widget never looks empty.
- **Light and private:** no accounts, no tracking, no ads.

---

### Install

1. Download the `.apk` from the [Releases](../../releases) page, or use the direct link:

<div align="center">
   
[![Download](https://img.shields.io/badge/Download-Madarik--Widget-gold?)](https://github.com/mmuhacker/M-Widget/releases/latest/download/MadarikWidget.apk)<br>

</div>

2. Install it (you may need to allow installs from unknown sources).
3. Open the app once to see the welcome page.

---

### Add the widget to your home screen

1. Long-press an empty area of the home screen.
2. Open the **Widgets** tab.
3. Find **Madarik AI News** and add it to the screen.

> If the widget looks the wrong size, long-press it and drag its edges to resize. The "normal" layout needs more height than "compact".

---

### Settings

Tap ⚙ in the widget header:

| Option | Values |
|---|---|
| Sources | Turn each source on or off (at least one must stay on) |
| Number of items | 3 to 8 |
| Layout | Compact / Normal |
| Refresh interval | 1 hour / 2 hours / 6 hours / Off |

---

### Privacy

The app collects no data and sends nothing to any developer-owned server. It only connects to public news feeds (RSS) to fetch headlines. Settings and the latest headline for each source are stored locally on your device.

---

### Known limitations

- **Al Jazeera, Albayan and Asharq** are fetched through Google News RSS with a site filter, so their behavior may change or lag at times. Some other sources fall back to Google News if their direct feed is unavailable.
- **Auto-refresh is approximate:** Android may delay it to save battery, and some devices (Samsung, Xiaomi and others) need the app excluded from battery optimization to refresh regularly.
- Tapping a headline briefly shows the app screen before the browser opens, due to Android 14 restrictions on widget lists.
- Displayed content (headlines) belongs to its original publishers; the widget shows only the title and a link to the story.

---

### License

See [LICENSE.md](LICENSE.md) (Madarik Custom License). Please read it before use or redistribution.

---

<div align="center">
   
### Author

Independent developer — **Muhannad Daher**

[![GitHub](https://img.shields.io/badge/GitHub-mmuhacker-black?style=flat&logo=github)](https://github.com/mmuhacker)<br>
<a href="https://wa.me/966538893002">
  <img src="https://img.shields.io/badge/WhatsApp-@C5_C3c-25D366?style=flat&logo=whatsapp&logoColor=white" alt="WhatsApp">
</a><br>
[![Mail](https://img.shields.io/badge/Gmail-Madarik_AI-red?style=flat&logo=gmail&logoColor=white)](mailto:madarik.ai.info@gmail.com)

</div>

---
