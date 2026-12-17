[English](README.md) · **العربية**

<div dir="rtl">

# CloudLink (LAN)

مشاركة الملفات بين حاسوب Linux وهاتف أندرويد على نفس الواي فاي. بدون إنترنت، بدون حساب، بدون سيرفر وسيط. كل جهاز يعمل كخادم وكعميل في نفس الوقت. يُقرَن الجهازان مرة واحدة بمقارنة رمز من 6 أرقام، وبعدها كل اتصال موثَّق من الطرفين ومشفّر من طرف إلى طرف. المواصفات في `protocol/PROTOCOL.md`.

## هيكل الريبو

```
protocol/    PROTOCOL.md + test_vectors.json (المرجع الوحيد، يختبر عليه Python وKotlin)
linux_app/   نواة Python (core/) وسطر أوامر (main_cli.py) وواجهة GTK4 (main_gtk.py) واختبارات
android/     تطبيق Kotlin: خدمة أمامية + واجهة Jetpack Compose
packaging/   build_deb.sh وملف .desktop
.github/     CI: اختبارات Python وحزمة .deb، واختبارات أندرويد وAPK
```

## Linux

```bash
sudo apt install ./cloudlink_2.1.0_all.deb     # أو: packaging/build_deb.sh
# إذا تستخدم ufw:
sudo ufw allow 47616/tcp && sudo ufw allow 47615/udp && sudo ufw allow 5353/udp
cloudlink-gtk                                   # الواجهة الرسومية
```

أوامر سطر الأوامر: `cloudlink devices | pair <ip> | ls <dev> [path] | get <dev> <path> | put <dev> <file> [dest] | serve`

## أندرويد

ابنِه عبر GitHub Actions (الملف `cloudlink-apk`) أو محلياً: `cd android && gradle assembleDebug` (يحتاج Android SDK وJDK 17). عند أول تشغيل اسمح بالإشعارات وبـ **All files access**. التطبيق يشغّل خدمة أمامية حتى تصله الأجهزة المقرونة حتى لو التطبيق مغلق.

## الاقتران

1. نفس الواي فاي، وافتح CloudLink على الجهازين.
2. اضغط **Pair** بجانب الجهاز الآخر (أو *Connect by IP*).
3. اقبل على الجهاز الآخر.
4. الشاشتان تعرضان نفس الأرقام الستة: أكّد **Same**.

## الاكتشاف

آليتان تعملان معاً: **mDNS / DNS-SD** (الأساسية) ومنارات **UDP** على المنفذ 47615 (احتياطية). كلتاهما مجرد تلميحات، والثقة تأتي من الاقتران ومصافحة الجلسة.

</div>

## الترخيص

هذا المشروع تحت [رخصة MIT](LICENSE).
