# 🕌 تطبيق محمد عبد العظيم الطويل الإسلامي

تطبيق إسلامي شامل لمواقيت الصلاة والأذان، تكريماً لوالدي رحمه الله.

## ✨ الميزات

- ✅ **مواقيت صلاة دقيقة** - معالجة من Aladhan API
- ✅ **أذان تلقائي** - في الوقت المحدد مباشرة
- ✅ **إشعارات قوية** - تنبيهات واهتزاز عند وقت الصلاة
- ✅ **يعمل في الخلفية** - حتى لو التطبيق مغلق
- ✅ **واجهة جميلة** - تصميم عصري وسهل الاستخدام
- ✅ **دعم جميع المدن** - ابحث عن أي مدينة

## 🚀 البدء السريع

### 1. افتح GitHub Codespaces

```
1. روح GitHub repo بتاعك
2. اضغط Code (أخضر)
3. اختر Codespaces
4. اضغط Create codespace on main
```

### 2. في Terminal

```bash
chmod +x gradlew
./gradlew assembleDebug
```

### 3. احمل الـ APK

في File Explorer:
```
app → build → outputs → apk → debug → app-debug.apk
```

اضغط كليك يمين → Download

### 4. ركب على الموبايل

1. افتح Files
2. روح Downloads
3. اضغط على app-debug.apk
4. اختر Install

## 📱 المتطلبات

- Android 7.0+ (API 24+)
- انترنت (لجلب مواقيت الصلاة)
- صلاحيات الموقع (اختياري)

## 🏗️ البنية التقنية

```
islamic-prayer-app/
├── app/
│   ├── src/main/
│   │   ├── java/com/islamic/prayertimes/
│   │   │   ├── MainActivity.java
│   │   │   └── PrayerAlarmReceiver.java
│   │   ├── assets/www/
│   │   │   └── index.html (الواجهة الرئيسية)
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── gradle/ (configuration)
├── build.gradle (root)
└── settings.gradle
```

## 🔧 المتطلبات

- JDK 17+
- Android SDK 34
- Gradle 8.4

## 📝 الملفات المهمة

| الملف | الوصف |
|------|-------|
| MainActivity.java | النشاط الرئيسي (WebView) |
| PrayerAlarmReceiver.java | معالج الإشعارات |
| index.html | الواجهة والكود JavaScript |
| build.gradle | إعدادات البناء |
| .github/workflows/build.yml | بناء تلقائي (GitHub Actions) |

## 🌐 الـ APIs المستخدمة

- **Aladhan API** - مواقيت الصلاة والتاريخ الهجري
- **Android AlarmManager** - جدولة الإشعارات
- **WebView** - عرض الواجهة

## 🆘 استكشاف الأخطاء

### ❌ البناء فشل

```bash
./gradlew clean
./gradlew assembleDebug
```

### ❌ الإشعارات ما تظهر

تأكد من:
- ✅ Settings → Notifications مفعّل
- ✅ التطبيق به صلاحيات الإشعارات

### ❌ مواقيت غير دقيقة

- تأكد من اتصالك بالإنترنت
- جرّب مدينة أخرى
- API تحدّث كل ساعة

## 📚 المراجع

- [Android Documentation](https://developer.android.com)
- [Aladhan API](https://aladhan.com/api)
- [WebView Guide](https://developer.android.com/guide/webapps)

## 📄 الترخيص

مشروع مفتوح المصدر للاستخدام الشخصي والتعليمي.

## 🙏 تكريم

> "تكريماً لوالدي الحاج محمد عبد العظيم الطويل رحمه الله"

---

**استمتع بالتطبيق!** 🕌 ✨
