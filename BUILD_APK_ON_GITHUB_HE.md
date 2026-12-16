# בניית APK ל-PlayRO עם Rates קבועים של 1000x

הפרויקט דורש סביבת macOS על Apple Silicon לצורך בניית Android. קובץ ה-Workflow המצורף (`.github/workflows/build-android.yml`) משתמש ב-GitHub Actions כדי לבצע את הבנייה בענן, בלי להתקין Android Studio במחשב האישי.

## הפעלה

1. צור Fork לריפו המקורי של PlayRO בחשבון GitHub שלך.
2. העלה/מזג ל-Fork את השינויים מהחבילה הזו, כולל הקובץ `ios/server-data/npc/custom/playro/server_settings.txt` וקובץ ה-Workflow שבתיקיית `.github/workflows/`.
3. פתח את לשונית **Actions** ב-Fork ואשר הפעלת GitHub Actions אם תתבקש.
4. בחר **Build PlayRO Android APK** ולחץ **Run workflow**.
5. כשהריצה מסתיימת בהצלחה, פתח את הריצה והורד את ה-Artifact בשם **PlayRO-1000x-Android-APK**.
6. חלץ את ה-ZIP שהורדת, העבר את קובץ ה-APK לטלפון והתקן אותו.

## חשוב: קובצי המשחק

ה-APK אינו מכיל את קובצי הלקוח המקוריים של Ragnarok (כ-4.8GB). לפי `data/README.md` של הפרויקט, יש לספק עותק תואם של קובצי kRO 2025-07-16, כולל `data.grf` ו-`official_data.grf`, בתיקייה `Download/PlayRO` בטלפון. בהפעלה הראשונה האפליקציה אמורה לבקש הרשאת גישה לקבצים.

## חתימה ועדכונים

הבנייה יוצרת keystore חדש בסביבת ה-CI וחותמת את ה-APK. מאחר שסביבת GitHub זמנית, בנייה עתידית תשתמש במפתח חתימה אחר; כדי להתקין APK חדש כזה מעל הקודם ייתכן שיהיה צורך להסיר את הגרסה הקודמת (הסרת האפליקציה עלולה למחוק נתונים מקומיים — גבה שמירות קודם).

ה-Workflow מייצר APK ל-ARM64, המתאים למכשירי Android מודרניים כגון Samsung Galaxy S24+.
