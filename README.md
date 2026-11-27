# Screenwriter Studio — Windows installers

Screenwriter Studio is a Windows desktop app for writing screenplays in Hebrew, Russian, Arabic, Amharic and
English, with local voice dictation and PDF/DOCX export. This repository holds only the installers; the source code
is not published here.

## Download

**[Screenwriter Studio 0.2.1](https://github.com/yonatanh90/screenwriter-studio-releases/releases/tag/v0.2.1)** (test version)

- Direct link: https://github.com/yonatanh90/screenwriter-studio-releases/releases/download/v0.2.1/Screenwriter-Studio_0.2.1_x64-setup.exe
- Size: 85,360,973 bytes
- SHA-256: `6534d42be54f63916c04d1f8493bc7497d6fee5c3edd22fc6f261be01b3d3d0e`

## Install

1. Windows 10 or 11, 64-bit. Run the installer. No administrator rights, Python or other tools are needed.
2. The installer is not code-signed yet. Windows may show "Windows protected your PC": choose **More info**, then
   **Run anyway**.
3. Microsoft's WebView2 is part of Windows 11 and current Windows 10. If it is missing, the installer downloads it
   from Microsoft (this needs an internet connection).
4. Speech models are downloaded inside the app only when you ask for them.
5. To check the download, run in PowerShell `Get-FileHash .\Screenwriter-Studio_0.2.1_x64-setup.exe`; the result
   must equal the SHA-256 above.
6. Uninstalling keeps your projects and backups in `%APPDATA%\com.screenwriterstudio.app`.

<div dir="rtl" lang="he">

## עברית

**הורדה:** [Screenwriter Studio 0.2.1](https://github.com/yonatanh90/screenwriter-studio-releases/releases/tag/v0.2.1) (גרסת ניסיון), קובץ `Screenwriter-Studio_0.2.1_x64-setup.exe`.

1. ל־Windows 10 או 11 (64 ביט). מריצים את קובץ ההתקנה; לא צריך הרשאות מנהל, Python או כלים אחרים.
2. הקובץ עדיין לא חתום דיגיטלית. אם Windows מציג "Windows protected your PC", לוחצים More info ואז Run anyway.
3. רכיב WebView2 של Microsoft כלול ב־Windows 11 וב־Windows 10 מעודכן. אם הוא חסר, ההתקנה מורידה אותו מ־Microsoft (צריך אינטרנט).
4. מודלים להכתבה קולית יורדים מתוך האפליקציה רק כשמבקשים.
5. בדיקת הקובץ: ב־PowerShell מריצים `Get-FileHash .\Screenwriter-Studio_0.2.1_x64-setup.exe`, והתוצאה צריכה להיות זהה ל־SHA-256 שלמעלה.
6. הסרת התוכנה משאירה את הפרויקטים והגיבויים בתיקייה `%APPDATA%\com.screenwriterstudio.app`.

</div>
