<div dir="rtl">

# زیرآوا · Zirava

**زیرآوا (Zirava)**، نام تازهٔ Farsi Live، گفتار انگلیسی یا زیرنویس انگلیسیِ روی صفحه را در ویندوز، زنده به زیرنویس فارسی تبدیل می‌کند. نشان تازهٔ برنامه «پیشی» است. همه‌چیز روی رایانهٔ خودتان اجرا می‌شود و صدا، تصویر و زیرنویس‌ها جایی فرستاده نمی‌شوند.

## دانلود برای ویندوز

### [⬇ دانلود آخرین نسخه برای ویندوز ۱۰ و ۱۱ (۶۴ بیتی)](https://github.com/mosi212/farsilive-downloads/releases/latest)

۱. در صفحهٔ دانلود، از بخش **Assets** فایل `FarsiLive-…-Windows-x64.zip` را دانلود و از حالت فشرده خارج کنید.<br>
۲. `FarsiLive-Setup-x64.exe` را اجرا کنید و **Install** را بزنید.<br>
۳. راهنمای فارسی (`FarsiLive-Guide-FA.pdf`) کنار نصب‌کننده است.

اگر Farsi Live از قبل نصب است، همین نصب‌کننده آن را به Zirava ارتقا می‌دهد. تنظیم‌ها و مدل‌های دانلودشده حفظ می‌شوند. نام فایل‌های بستهٔ دانلود در نسخهٔ ۱٫۵٫۰ برای سازگاری همچنان FarsiLive است، اما برنامه و میان‌برهای تازه با نام Zirava نصب می‌شوند.

نصب‌کننده هنوز امضای دیجیتال ندارد، پس ممکن است ویندوز پیام «Windows protected your PC» نشان بدهد. اگر فایل را از همین صفحه گرفته‌اید و عدد بررسی آن درست است (پایین‌تر)، **More info** و سپس **Run anyway** را بزنید.

## چه کار می‌کند

- **صدا:** گفتار انگلیسیِ بازی، فیلم یا هر برنامهٔ دیگری را می‌شنود و زیرنویس فارسی نشان می‌دهد.
- **زیرنویس:** زیرنویس انگلیسیِ روی صفحه را می‌خواند و ترجمهٔ فارسی‌اش را نشان می‌دهد. محدودهٔ زیرنویس را با یک کادر قرمز تنظیم می‌کنید و برای دفعهٔ بعد ذخیره می‌شود.
- **صفحه (آزمایشی):** با یک کلید میان‌بر، متن انگلیسیِ پنجرهٔ بازی یا کل یک نمایشگر را یک بار می‌خواند و ترجمه را همان‌جا نشان می‌دهد. این حالت **آزمایشی** است و ترجمهٔ برچسب‌های کوتاه منو گاهی اشتباه است.
- **نمایش روی بازی** و **زیرنویس OBS** مستقل‌اند: می‌توانید یکی، هر دو یا هیچ‌کدام را روشن کنید. تنظیم OBS در بخش **OBS setup** است.
- هنگام شروع، نسخهٔ تازه را بررسی می‌کند (بدون فرستادن هیچ اطلاعاتی دربارهٔ رایانهٔ شما) و می‌شود این بررسی را خاموش کرد.

## بررسی فایل دانلودشده

کنار هر فایل ZIP یک فایل `.sha256` هست. در PowerShell این را اجرا کنید:

```powershell
Get-FileHash .\FarsiLive-1.5.0-Windows-x64.zip
```

عددی که نشان می‌دهد باید با عدد داخل فایل `.sha256` یکی باشد.

## شرایط استفاده

Zirava رایگان است. می‌توانید آن را نصب و استفاده کنید و فایل اصلی و دست‌نخورده را رایگان با دیگران به اشتراک بگذارید. فروش یا تغییر آن مجاز نیست. متن کامل در [LICENSE.txt](LICENSE.txt) است.

</div>

---

## English

Zirava (زیرآوا), formerly Farsi Live, turns live English speech or on-screen English subtitles into Persian captions on Windows 10 and 11 (x64). Pishi is its new mascot. Everything runs on your PC; no audio, screen content, or captions are uploaded.

- **[Download the latest version for Windows](https://github.com/mosi212/farsilive-downloads/releases/latest)**: extract the ZIP and run `FarsiLive-Setup-x64.exe`. The Persian guide is in the same ZIP as `FarsiLive-Guide-FA.pdf`.
- **Upgrading:** the 1.5.0 installer upgrades Farsi Live to Zirava and retains settings and downloaded models. The legacy download filenames are intentional for updater compatibility; the installed app, registration, and shortcuts use Zirava.
- **Outputs:** **Show over my game** and **OBS captions** work independently, together, or both off. OBS setup remains available in the studio.
- **Screen** mode is **experimental**: short menu labels are often translated wrongly.
- The installer is not code-signed yet, so Windows SmartScreen may warn about it. Check the ZIP against its `.sha256` file with `Get-FileHash` first; then choose **More info** → **Run anyway**.
- At startup Zirava checks this page for a newer version, without sending anything about your PC. You can turn the check off in the studio.
- Zirava is freeware: free to use and to share unchanged, not to sell or modify. See [LICENSE.txt](LICENSE.txt).
