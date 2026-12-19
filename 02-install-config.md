# فصل ۲ — نصب، پیکربندی و اتصال امن به گیت‌هاب

> 🎯 **هدف این فصل:** یک نصب تمیز و بی‌دردسر روی ویندوز داشته باشی، تنظیمات حرفه‌ای را یک‌بار برای همیشه بزنی، با **SSH** بدون رمز و توکن‌پرانی به گیت‌هاب وصل شوی (حتی روی اینترنت ایران!) و در آخر هم اولین مخزن تمرینی‌ات را راه بیندازی.

---

## ۲.۱ — نصب Git روی ویندوز

1. برو به **https://git-scm.com/download/win** و آخرین نسخه (**Git 2.5x**، مثل **2.55/2.56**) را دانلود کن.
2. حین نصب، این گزینه‌ها را دقیق انتخاب کن (بقیه همان پیش‌فرض عالی است):

| صفحه نصب | گزینه پیشنهادی | چرا؟ |
|---|---|---|
| Select Components | پیش‌فرض (**Git Bash** + Git GUI تیک‌خورده) | **Git Bash** ترمینال اصلی ما در این دوره است |
| **Choosing the default editor** | **Use Visual Studio Code as Git's default editor** ⭐ | پیام‌های کامیت و rebase داخل VS Code باز می‌شوند — راحت‌ترین حالت! |
| Adjusting your PATH | **Git from the command line and also from 3rd-party software** | گیت در همه‌جا (VS Code، ترمینال، اسکریپت‌ها) در دسترس است |
| HTTPS transport | OpenSSL (پیش‌فرض) | استاندارد و بدون دردسر |
| **Line ending conversions** | **Checkout Windows-style, commit Unix-style** ⭐ | پایین‌تر توضیح می‌دهم — جان‌تو را از diffهای الکی نجات می‌دهد! |
| Terminal emulator | **Use MinTTY** (پیش‌فرض) | خیلی تمیزتر از cmd قدیمی است |
| Experimental options | فعلاً تیک نزن | تا پایداری کامل، آرامش بیشتر |

3. تست کن که درست نصب شده:

```bash
git --version
# git version 2.5x.windows.1
```

### ⚠️ داستان CRLF / LF — زخمی که هر دولوپر ویندوزی یک‌بار می‌خورد!

ویندوز ته هر خط را با `CRLF` (`\r\n`) می‌بندد، ولی لینوکس و مک با `LF` (`\n`). اگر این تنظیم نباشد، یک روز صبح فایل را باز می‌کنی و گیت جیغ می‌زند که «کل ۵۰۰ خط فایل عوض شده!» — در حالی که تو فقط یک نقطه گذاشتی!

راه‌حل دولایه:
- هنگام نصب: `core.autocrlf=true` (موقع باز کردن روی ویندوز `CRLF` تحویلت می‌دهد، موقع کامیت همیشه `LF` ذخیره می‌کند).
- **روش استاندارد و تیمی ⭐:** توی ریشه هر پروژه یک فایل **`.gitattributes`** بگذار تا روی سیستم همه بچه‌های تیم (ویندوز، مک، لینوکس) یک قانون اجرا شود:

```text
# .gitattributes
* text=auto eol=lf     # همه فایل‌های متنی: توی مخزن همیشه LF ذخیره شو
*.png binary           # عکس و فایل باینری را اصلاً دست نزن
*.sh text eol=lf       # اسکریپت‌ها و هوک‌های گیت حتماً LF بمانند!
```

---

## ۲.۲ — هشدار حیاتی ویندوز: Git Bash در برابر PowerShell 5.1 🚨

این یکی از آن گیرهایی است که ساعت‌ها وقت مبتدی‌ها را می‌سوزاند. حواست کامل اینجا باشد:

> ⚠️ **فرق Git Bash با PowerShell 5.1 (نسخه پیش‌فرض ویندوز):**
> 1. **عملگر `&&` در PowerShell 5.1 خطای سینتکس می‌دهد!** مثلاً دستور `git add . && git commit -m "init"` در Git Bash عالی کار می‌کند، ولی در PowerShell 5.1 قرمز می‌شود و می‌گوید `The token '&&' is not a valid statement separator`! (توی PowerShell 5.1 باید به‌جایش از `;` استفاده کنی.)
> 2. **ریدایرکت `>` در PowerShell 5.1 فایل را با فرمت `UTF-16LE` همراه با `BOM` می‌سازد!** یعنی اگر با `echo "..." > .git/hooks/pre-commit` یا `> .gitignore` فایل بسازی، هوک‌های گیت می‌ترکند و گیت بعضی فایل‌هایت را قاطی می‌بیند! در **Git Bash** خروجی همیشه تمیز و `UTF-8` است.
> 3. **راه‌حل طلایی توی VS Code:** `Ctrl + Shift + P` را بزن → تایپ کن `Terminal: Select Default Profile` → **Git Bash** را انتخاب کن. از این لحظه به بعد هر ترمینالی داخل VS Code باز کنی، خودکار Git Bash است!

---

## ۲.۳ — پیش‌گرم: دستورات کلیدی Git Bash

**Git Bash** یک محیط لینوکسی کوچک روی ویندوز است. لازم نیست هزار تا دستور حفظ کنی — همین چندتا کار ۹۹٪ روزهای کاری‌ات را راه می‌اندازند:

```bash
pwd                     # الان کجام؟ (Print Working Directory)
ls -la                  # لیست فایل‌ها با جزئیات؛ -a فایل‌های مخفی مثل .git را هم نشان می‌دهد
cd my-app               # برو توی پوشه؛  cd ..  یک پله بالا؛  cd ~  پوشه خانه

mkdir docs              # پوشه بساز
touch notes.txt         # فایل خالی بساز
cp app.js app.bak.js    # کپی
mv app.js src/          # جابه‌جایی (یا تغییر نام!)
rm notes.txt            # حذف فایل
rm -rf old-folder/      # حذف پوشه — ⚠️ بدون سطل بازیافت!

cat README.md           # نمایش محتوای فایل
echo "hi" > file.txt    # ریختن متن توی فایل (> بازنویسی کامل؛ >> افزودن به انتها)
grep -rn "TODO" src/    # جست‌وجوی یک کلمه در کل پوشه (r=بازگشتی، n=شماره خط)
chmod +x script.sh      # اجرایی کردن اسکریپت (برای هوک‌های فصل ۱۴ لازم می‌شود)
```

سه ترفند ریز برای ۲ برابر کردن سرعتت:
- **Tab** = تکمیل خودکار اسم فایل‌ها (تایپ طولانی ممنوع!)
- **↑ / ↓** = چرخیدن بین دستورات قبلی، **Ctrl+C** = لغو دستور گیرکرده، **clear** = تمیز کردن صفحه
- **پایپ `|`** = خروجی یک دستور را بده ورودی دستور بعدی، مثلاً: `git log --oneline | grep "feat"`

> 💡 همین چند دستور ساده پایه هوک‌ها و اسکریپت‌های خودکار فصل ۱۴ است. ده دقیقه تمرین امروز، ساعت‌ها راحتی در ادامه!

---

## ۲.۴ — پیکربندی حرفه‌ای: یک‌بار برای همیشه

گیت سه سطح تنظیمات دارد: `system` (کل ویندوز) ← `global` (فقط کاربر تو ⭐) ← `local` (فقط همان یک مخزن). تنظیمات محلی همیشه بر بقیه اولویت دارند:

```mermaid
flowchart LR
    S["system<br/>کل ویندوز"] --> G["global<br/>کاربر تو ⭐"]
    G --> L["local<br/>فقط این مخزن (بالاترین اولویت)"]
    style G fill:#3b82f6,color:#fff
    style L fill:#22c55e,color:#fff
```

این تنظیمات **global** را یک‌بار بزن و لذت ببر:

```bash
# ۱. هویت تو — دقیقاً همان ایمیلی که توی گیت‌هاب ثبت کردی!
#    (تا کامیت‌هایت به پروفایلت وصل شوند و مربع‌های سبز پر شوند)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# ۲. شاخه پیش‌فرض برای مخزن‌های جدید
git config --global init.defaultBranch main

# ۳. ادیتور پیش‌فرض (VS Code)
git config --global core.editor "code --wait"

# ۴. چند alias (میان‌بر) طلایی — یک‌بار بساز، یک عمر حال کن!
git config --global alias.st "status -sb"
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global alias.last "log -1 HEAD --stat"
git config --global alias.unstage "restore --staged"

# ۵. تنظیمات حرفه‌ای برای کار تیمی بی‌دردسر ⭐
git config --global push.autoSetupRemote true   # موقع اولین push شاخه جدید، خودکار upstream بساز
git config --global pull.rebase true            # موقع pull تاریخچه تمیز و خطی بماند (به‌جای mergeهای الکی!)
                                                # (اگر تیمت rebase دوست ندارد: pull.ff only)
git config --global fetch.prune true            # شاخه‌های حذف‌شده روی ریموت را خودکار از لیست محلی پاک کن
git config --global rerere.enabled true         # اگر یک تعارض را یک‌بار حل کردی، دفعه بعد خودکار یادش بماند!

# ۶. ذخیره رمز/توکن در ویندوز (برای وقتی با HTTPS کار می‌کنی)
git config --global credential.helper manager
```

> 🤓 **اصطلاح دولوپری:** **`rerere`** مخفف *Reuse Recorded Resolution* است — یعنی «حافظه تعارض‌ها»! وقتی روی یک شاخه بزرگ دو بار مجبور می‌شوی یک **Conflict** (تعارض) تکراری را حل کنی، گیت می‌گوید «اینو قبلاً خودم دیدم، خیالت راحت خودم حلش می‌کنم!»

چک نهایی تنظیماتت:

```bash
git config --global --list
```

> 💡 از این به بعد **`git lg`** بهترین دوستت در ترمینال است — نقشه کل شاخه‌ها فقط با ۵ کلید! توی VS Code هم افزونه **GitLens** را نصب کن تا تاریخچه و نویسنده هر خط را زنده کنار کدت ببینی.

---

## ۲.۵ — اتصال امن به گیت‌هاب: SSH، GitHub CLI و توکن‌ها ⭐

برای اینکه گیت‌هاب تو را بشناسد و موقع `push`/`pull` گیر ندهد، سه مسیر رسمی وجود دارد:

| روش | چیست؟ | کی به کارت می‌آید؟ |
|---|---|---|
| **SSH Key** (کلید رمزنگاری) | جفت‌کلید خصوصی + عمومی؛ یک‌بار تنظیم، همیشه بی‌رمز | ⭐ استاندارد شرکت‌ها و کار روزمره |
| **GitHub CLI (`gh auth login`)** | ورود تعاملی با مرورگر (بدون درگیری دستی با توکن!) | سریع‌ترین و تمیزترین راه مدرن روی HTTPS |
| **HTTPS + PAT** (**Personal Access Token** — توکن دسترسی شخصی) | یک رمز موقت و محدود به‌جای پسورد واقعی اکانت | اسکریپت‌ها، CI/CD یا سرورهای خاص |

> 🔐 **الزام امنیتی گیت‌هاب (2FA و Passkeys):** گیت‌هاب برای توسعه‌دهندگان فعال، **2FA** (**Two-Factor Authentication** — تایید دومرحله‌ای) یا **Passkey** (کلید عبور بیومتریک/سخت‌افزاری) را اجباری کرده. دیگر با رمز ساده اکانت هیچ‌وقت نمی‌توانی `git push` کنی — حتماً روی اکانتت 2FA/Passkey را روشن کن!

### الف) ساخت کلید SSH (توی Git Bash)

```bash
# ۱. ساخت جفت‌کلید ed25519 (سریع، کوتاه و استاندارد مدرن)
ssh-keygen -t ed25519 -C "you@example.com"
# برای مسیر پیش‌فرض Enter بزن؛ passphrase اختیاری ولی برای لپ‌تاپ شرکت توصیه می‌شود

# ۲. نمایش کلید عمومی تا کپی‌اش کنی
cat ~/.ssh/id_ed25519.pub
# ssh-ed25519 AAAAC3NzaC...xyz you@example.com
```

> 🔑 دو فایل ساخته می‌شود: `id_ed25519` (**کلید خصوصی** — مثل کلید گاوصندوق خانه؛ **هرگز هیچ‌جا آپلود یا ارسال نکن!**) و `id_ed25519.pub` (**کلید عمومی** — همان قفل بازی که تحویل گیت‌هاب می‌دهی).

```mermaid
flowchart LR
    PC["لپ‌تاپ تو<br/>id_ed25519 (خصوصی - مخفی)"] <-->|"تایید خودکار و بی‌رمز 🔐"| GH["گیت‌هاب<br/>id_ed25519.pub (عمومی)"]
    style PC fill:#f59e0b,color:#fff
    style GH fill:#22c55e,color:#fff
```

اضافه‌کردن به گیت‌هاب:
1. GitHub → پروفایل → **Settings → SSH and GPG keys → New SSH key**
2. یک Title قابل تشخیص بگذار (مثلاً `Home-PC` یا `Work-Laptop`) و محتوای `.pub` را paste کن.
3. تست اتصال:

```bash
ssh -T git@github.com
# Hi <username>! You've successfully authenticated, but GitHub does not provide shell access. 🎉
```

### ب) راه‌اندازی سریع با GitHub CLI (`gh`)

اگر ابزار **GitHub CLI** (`gh`) را نصب داری، فقط همین یک دستور را بزن:

```bash
gh auth login
```

توی چند سوال ساده می‌گوید GitHub.com را انتخاب کن، روش HTTPS یا SSH را بردار، مرورگر باز می‌شود و در ۱۰ ثانیه لاگین و ذخیره امن تمام است!

### ج) فرق دو نوع PAT (Fine-grained در برابر Classic)

اگر زمانی نیاز به ساخت توکن دستی در **Settings → Developer settings → Personal access tokens** داشتی:

- **Fine-grained PAT (نسل جدید و امن‌تر ⭐):** فقط به مخزن‌هایی که خودت انتخاب می‌کنی دسترسی دارد، فقط پرمیشن لازم (مثلاً `Contents: Read and write`) را می‌دهی و تاریخ انقضای مشخص دارد.
- **Classic PAT (نسل قدیمی):** دسترسی خیلی باز به کل مخزن‌ها می‌دهد — فقط وقتی استفاده کن که یک ابزار قدیمی هنوز از Fine-grained پشتیبانی نمی‌کند.

> 🚨 اگر حتی یک لحظه شک کردی کلید خصوصی یا توکنت لو رفته، همان ثانیه از تنظیمات گیت‌هاب **Revoke** (باطل) کن و یکی جدید بساز! (اگر هم اشتباهی توی کامیت رفت، فصل ۱۳ نجاتت می‌دهد.)

---

## ۲.۶ — ویژه اینترنت ایران و شبکه‌های محدود 🌍

خیلی وقت‌ها همه‌چیزت درست است ولی موقع `git clone` یا `ssh -T` گیر می‌کنی روی `Connection timed out` یا `port 22: Connection refused`! دو راه‌حل تمیز و بی‌دردسر:

**۱. وقتی پورت `22` بسته است → SSH از روی پورت `443`!**
گیت‌هاب خودش یک درِ پشتی رسمی روی پورت `443` (همون پورت امن وب/HTTPS) دارد. این ۴ خط را بگذار توی فایل `~/.ssh/config`:

```text
Host github.com
  Hostname ssh.github.com
  Port 443
  User git
```

حالا دوباره `ssh -T git@github.com` را تست کن — خیلی وقت‌ها یک‌دفعه‌ای باز می‌شود!

**۲. تنظیم پروکسی لوکال برای گیت (فقط در صورت استفاده از ابزار پروکسی):**

```bash
# تنظیم پروکسی روی پورت دلخواه (مثلاً 10808 — عدد را مطابق ابزار خودت بگذار)
git config --global http.proxy http://127.0.0.1:10808
git config --global https.proxy http://127.0.0.1:10808

# هر وقت خواستی پروکسی را خاموش کنی:
git config --global --unset http.proxy
git config --global --unset https.proxy
```

---

## ۲.۷ — اولین مخزن واقعی: `init` و `clone`

دو راه برای شروع هر پروژه:

### الف) شروع پروژه از صفر — `init`

```bash
mkdir my-app && cd my-app
git init
# Initialized empty Git repository in .../my-app/.git/
```

پوشه مخفی `.git` ساخته شد — مغز کل تاریخچه! **هیچ‌وقت داخلش چیزی را دستی پاک یا ویرایش نکن** (فقط نگاه کن و یاد بگیر).

### ب) دریافت پروژه موجود از گیت‌هاب — `clone` (کار روز اول توی شرکت!)

```bash
# دکمه سبز Code روی گیت‌هاب → تب SSH → کپی آدرس:
git clone git@github.com:username/my-project.git
cd my-project
git lg    # با میان‌بر خودمان، سریع نبض تاریخچه پروژه را بگیر!
```

چک‌لیست روز اولت در هر شرکت جدید (دقیقاً همین است!):

```bash
# ۱. ایمیل شرکت را به تیم بده تا به مخزن دعوتت کنند
# ۲. کلید SSH لپ‌تاپ کارت را روی اکانتت ثبت کن
# ۳. کلون کن و نگاهی به شاخه‌ها بینداز:
git clone git@github.com:company-name/project.git
cd project && git lg
npm install   # یا هر دستور نصب پکیجی که پروژه لازم دارد
```

---

## ۲.۸ — ساخت زمین تمرین امن دوره: `git-playground`

از این فصل تا آخر کتاب، تمام آزمایش‌ها و خرابکاری‌های کنترل‌شده را اینجا انجام می‌دهیم تا هیچ پروژه‌ای آسیب نبیند:

```bash
mkdir git-playground && cd git-playground
git init
echo "# زمین تمرین گیت" > README.md
git add README.md
git commit -m "chore: init playground"
```

حالا چرخه **Untracked → Staged → Committed** را زنده ببین:

```bash
echo "v1" > app.js
git st
# ?? app.js           ← Untracked (ردیابی‌نشده): گیت هنوز نمی‌شناسدش!

git add app.js
git st
# A  app.js           ← Added / Staged: رفت توی سبد کامیت بعدی

git commit -m "feat: add app v1"
git st
# nothing to commit, working tree clean ✅
```

---

## ✅ جمع‌بندی فصل

- **Git** روی ویندوز با ادیتور پیش‌فرض **VS Code** و کنترل **CRLF/LF** (`core.autocrlf=true` + `.gitattributes`) نصب شد.
- در ویندوز مراقب تفاوت **Git Bash** و **PowerShell 5.1** باش (`&&` و ریدایرکت `>` UTF-16LE BOM!).
- تنظیمات **global** یک‌بار زده شدند: هویت، `defaultBranch main`، `pull.rebase true`، `fetch.prune true`، `rerere.enabled true` و میان‌برهای `st`/`lg`/`last`/`unstage`.
- اتصال امن با **SSH (`ed25519`)**، **GitHub CLI (`gh auth login`)** و آشنایی با **2FA/Passkeys** و **Fine-grained vs Classic PAT**.
- راه‌حل‌های شبکه و اینترنت ایران: SSH روی پورت `443` (`ssh.github.com:443`) و `http.proxy`.
- زمین تمرین **`git-playground`** آماده بازی کردن است!

## 📝 تمرین فصل ۲

1. همه میان‌برهای (alias) و تنظیمات حرفه‌ای (`pull.rebase`, `fetch.prune`, `rerere`) این فصل را بزن و `git lg` را روی یکی از مخزن‌های لوکالت اجرا کن.
2. کلید SSH بساز و به گیت‌هاب وصل کن (اگر از قبل داری، فقط `ssh -T git@github.com` بزن و تایید کن). ببین چند کلید روی سیستمت هست: `ls ~/.ssh/*.pub`.
3. پوشه `git-playground` را بساز و چرخه کامل `untracked` → `staged` → `committed` را با `git st` ببین.
4. به یکی از پروژه‌های شخصی‌ات فایل `.gitattributes` با محتوای بخش ۲.۱ اضافه کن.
5. توی **Git Bash**: برو داخل یک پروژه و `grep -rn "TODO" .` بزن تا ببینی چند TODO جا مانده؛ بعد `cd ~` و `ls` بزن — اینجا کجای کامپیوترت است؟

<details><summary>جواب‌ها و نکات تمرین</summary>

- **تمرین ۲:**
```bash
ls ~/.ssh/*.pub
ssh -T git@github.com
```
اگر پیام `Hi <username>!` را دیدی، کارت تمام است! داشتن چند کلید (مثلاً یکی لپ‌تاپ، یکی سیستم خانه) کاملاً عادی است، ولی هر از گاهی کلید دستگاه‌های قدیمی را از گیت‌هاب پاک کن. اگر هم پورت ۲۲ گیر کرد، بخش ۲.۶ (`ssh.github.com:443`) را ست کن.
- **تمرین ۵:** مسیر `~` همان پوشه خانه کاربری تو در ویندوز است (`C:\Users\YourUsername`).
</details>

➡️ **فصل بعد:** هنر کار با `diff`، `staging` تکه‌تکه و نوشتن کامیت‌های بامعنا و تمیز — چیزی که در مصاحبه و ریویو کد واقعاً نمره می‌گیرد!
