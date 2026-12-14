# Screenwriter Studio — Windows installers

Screenwriter Studio is a Windows desktop app for writing screenplays in Hebrew, Russian, Arabic, Amharic and
English, with local voice dictation and PDF/DOCX export. This repository holds only the installers; the source code
is not published here.

## Download

**[Screenwriter Studio 0.3.1](https://github.com/yonatanh90/screenwriter-studio-releases/releases/tag/v0.3.1)** (test version)

- Direct link: https://github.com/yonatanh90/screenwriter-studio-releases/releases/download/v0.3.1/Screenwriter-Studio_0.3.1_x64-setup.exe
- Size: 85,643,856 bytes
- SHA-256: `42d5ff4505073089a69b5a7a9c14834f5ce55552b8170af286336f81bc20b596`
- Earlier versions: [all releases](https://github.com/yonatanh90/screenwriter-studio-releases/releases)

## Install

1. Windows 10 or 11, 64-bit. Run the installer. No administrator rights, Python or other tools are needed.
2. The installer is not code-signed yet. Windows may show "Windows protected your PC": choose **More info**, then
   **Run anyway**.
3. Microsoft's WebView2 is part of Windows 11 and current Windows 10. If it is missing, the installer downloads it
   from Microsoft (this needs an internet connection).
4. Speech and translation models are downloaded inside the app only when you click their download button (on the
   dictation page or the dictation bar).
5. To check the download, run in PowerShell `Get-FileHash .\Screenwriter-Studio_0.3.1_x64-setup.exe`; the result
   must equal the SHA-256 above.
6. Uninstalling keeps your projects and backups in `%APPDATA%\com.screenwriterstudio.app`.
7. Updating: run the new installer over the old version; projects and settings are kept. From 0.3.1 on, the app can
   also offer new versions itself: it asks once whether it may check, and installs a new version only when you
   click **Install and restart**. Versions 0.2.2 and earlier have no such check.

<div dir="rtl" lang="he">

## עברית

**הורדה:** [Screenwriter Studio 0.3.1](https://github.com/yonatanh90/screenwriter-studio-releases/releases/tag/v0.3.1) (גרסת ניסיון), קובץ `Screenwriter-Studio_0.3.1_x64-setup.exe`.

1. ל־Windows 10 או 11 (64 ביט). מריצים את קובץ ההתקנה; לא צריך הרשאות מנהל, Python או כלים אחרים.
2. הקובץ עדיין לא חתום דיגיטלית. אם Windows מציג "Windows protected your PC", לוחצים More info ואז Run anyway.
3. רכיב WebView2 של Microsoft כלול ב־Windows 11 וב־Windows 10 מעודכן. אם הוא חסר, ההתקנה מורידה אותו מ־Microsoft (צריך אינטרנט).
4. מודלים להכתבה קולית ולתרגום יורדים מתוך האפליקציה רק כשלוחצים על כפתור ההורדה שלהם (בעמוד ההכתבה או בסרגל ההכתבה).
5. בדיקת הקובץ: ב־PowerShell מריצים `Get-FileHash .\Screenwriter-Studio_0.3.1_x64-setup.exe`, והתוצאה צריכה להיות זהה ל־SHA-256 שלמעלה.
6. הסרת התוכנה משאירה את הפרויקטים והגיבויים בתיקייה `%APPDATA%\com.screenwriterstudio.app`.
7. עדכון: מריצים את קובץ ההתקנה החדש מעל הגרסה הקודמת, והפרויקטים וההגדרות נשמרים. מגרסה 0.3.1 ואילך האפליקציה יכולה גם להציע גרסאות חדשות בעצמה: היא שואלת פעם אחת אם מותר לה לבדוק, ומתקינה גרסה חדשה רק אחרי לחיצה על "התקנה והפעלה מחדש". בגרסאות 0.2.2 ומטה אין בדיקה כזו.

</div>
