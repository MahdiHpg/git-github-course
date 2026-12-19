# فصل ۱۰ — گیت‌هاب و ریموت‌ها: push، pull، fetch و فورک

> 🎯 **هدف این فصل:** رابطه‌ی بین لپ‌تاپ خودت و گیت‌هاب رو مثل روز روشن کنی: `origin` و `upstream` دقیقاً چین؟ فرق واقعی `fetch` و `pull` چیه؟ `fork` کِی لازمه؟ و توی ایران چطور بی‌دردسر به گیت‌هاب وصل بشی؟

---

## ۱۰.۱ — Remote: آدرسِ دفتر اصلی پروژه توی فضای ابری

فکر کن روی میزت یه دفترچه یادداشت داری (این **مخزن لوکال** توئه). حالا یه گاوصندوق ابری روی اینترنت هم هست که کل تیم کپی دفترچه رو اونجا نگه می‌دارن — به این می‌گن **`Remote`** (ریموت / مخزن دور).

برای دیدن آدرسش:

```bash
git remote -v
# origin  git@github.com:username/my-project.git (fetch)
# origin  git@github.com:username/my-project.git (push)
```

- **`origin`** (خاستگاه / ریموت پیش‌فرض — فقط یه اسم قراردادِ بین‌المللیه؛ می‌تونستی اسمش رو بذاری `mamad` ولی همه می‌ذارن `origin`!)
- یه مخزن می‌تونه چند تا ریموت داشته باشه (مثلاً `origin` = فورک خودت، `upstream` = مخزن اصلی شرکت یا پروژه اوپن‌سورس)

این نمودار رو یه بار عمیق نگاه کن — کل مفهوم ریموت‌ها توی همین سه جعبه‌ست:

```mermaid
flowchart LR
    subgraph L["💻 سیستم تو (Local)"]
        WD["کدهای روی میز کار<br/>(Working Dir)"]
        LM["شاخه لوکال<br/>main"]
        OM["آینه‌ی ریموت (Tracking Branch)<br/>origin/main"]
        WD --- LM
        LM -.->|"diff / merge / rebase"| OM
    end
    subgraph R["☁️ گیت‌هاب (Remote: origin)"]
        RM["شاخه اصلی روی سرور<br/>main"]
    end
    RM -->|"git fetch (فقط دانلود به آینه)"| OM
    LM -->|"git push (ارسال کامیت‌های جدید)"| RM
    RM ==>|"git pull (= fetch + merge/rebase)"| WD
```

شاخه‌های آینه‌ای رو می‌تونی با این دستور ببینی:

```bash
git branch -a
# * feature/x
#   main
#   remotes/origin/main        ← آینه‌ی آخرین وضعیت ریموت (فقط با fetch آپدیت می‌شه!)
#   remotes/origin/HEAD
```

> 🔑 **مفهوم کلیدی که ۹۰٪ سوءتفاهم‌ها رو می‌کُشه:** **`origin/main`** (شاخه ردیابی / **Tracking Branch**) یه وضعیت *زنده* از اینترنت نیست! فقط یه **عکس‌فوری لوکال** از آخرین باریه که `fetch` زدی. گیت تقریباً تمام کارهاش رو آفلاین انجام می‌ده — تا وقتی `fetch` نزنی، اصلاً خبر نداره همکارت دیروز چی پوش کرده!

---

## ۱۰.۲ — `fetch` در مقابل `pull`: فرق مهمی که توی شرکت نجاتت می‌ده

| دستور | دقیقاً چیکار می‌کنه؟ | کِی بزنیش؟ |
|---|---|---|
| **`git fetch`** (دریافت بی‌خطر) | فقط خبرهای جدید ریموت رو دانلود می‌کنه توی آینه‌ی `origin/*` — **اصلاً به کدهای تو دست نمی‌زنه!** | وقتی می‌خوای اول ببینی چی اومده، بعد تصمیم بگیری |
| **`git pull`** (کشیدن و ادغام) | `fetch` + `merge` (یا `rebase`) مستقیم توی شاخه فعلیت | وقتی مطمئنی می‌خوای همه‌چیز بیاد و همین‌جا ادغام بشه |

الگوی تمیز و بی‌استرس:

```bash
git fetch origin
git lg --all                 # اول با چشم خودت ببین همکارت چی آورده
git diff main origin/main    # دقیقاً چه خط‌هایی فرق کرده؟
git merge origin/main        # (یا rebase) — تصمیم آگاهانه!
```

> 💡 **توصیه حرفه‌ای:** عادت کن **`fetch` → نگاه → بعد ادغام**. `pull` کورکورانه دقیقاً همون چیزیه که یهویی می‌زنتت توی دیوار Merge Conflict! اگه هم دوست داری با `pull` کار کنی، نسخه‌ی تمیزترش **`git pull --rebase`** هست تا تاریخچه خطی بمونه (فصل ۸).

---

## ۱۰.۳ — `push` و تنظیم `upstream` (دقیق بدون قاطی کردن!)

وقتی یه شاخه‌ی جدید روی سیستمت می‌سازی، گیت اول نمی‌دونه این شاخه به کدوم شاخه روی گیت‌هاب وصله (**`upstream`** / بالادست جفت‌شده). دو راه کاملاً متفاوت برای جفت‌سازی داریم:

**راه ۱ — دستی و کلاسیک (توی همه‌ی نسخه‌های گیت):**

```bash
git push -u origin feature/x
# -u یعنی --set-upstream: شاخه لوکال رو به origin/feature/x جفت کن
# از دفعه بعد، روی همین شاخه فقط می‌زنی: git push
```

**راه ۲ — تنظیم یک‌بار برای همیشه از Git 2.37+ به بعد (`push.autoSetupRemote`):**

```bash
git config --global push.autoSetupRemote true
# بعد از زدن این تنظیم، حتی روی شاخه کاملاً جدید فقط می‌زنی:
git push
# گیت خودش شاخه هم‌نام روی origin می‌سازه و upstream رو اتومات ست می‌کنه!
```

> ✅ **دقت فنی:** این دو تا رو با هم قاطی نکن! فلگ `-u` همیشه بوده و برای هر شاخه جدید دستی زده می‌شه؛ ولی تنظیم `push.autoSetupRemote true` ویژگی مدرن **Git 2.37+** هست که باعث می‌شه دیگه لازم نباشه هر دفعه `-u origin <branch>` تایپ کنی.

چند واقعیت مهم درباره `push`:
- `push` فقط کامیت‌های **جدید** رو می‌فرسته (چیزایی که قبلاً رفته، دوباره آپلود نمی‌شن).
- به طور پیش‌فرض، گیت فقط وقتی اجازه `push` می‌ده که ریموت عقب‌تر باشه (**`Fast-forward`** / روبه‌جلو ساده). اگه همکارت زودتر پوش کرده باشه، گیت ترمز می‌کنه:
  ```text
  ! [rejected] main -> main (fetch first)
  ```
  راه‌حل درست: `git pull --rebase` و بعد دوباره `git push` — **هرگز** اولین واکنشت force push نباشه!
- اگه روی شاخه **شخصی خودت** `rebase` یا `amend` زدی و SHAها عوض شدن، از **`git push --force-with-lease`** (پوش اجباری با اجازه و ترمز دستی! — اگه کسی وسط کار پوش کرده باشه، جلوت رو می‌گیره تا کارش نپره) استفاده کن.

```bash
git push --delete origin feature/old     # پاک کردن شاخه از روی گیت‌هاب
git push origin v1.2.0                   # فرستادن تگ (فصل ۹)
```

---

## ۱۰.۴ — `clone`، `fork` و فرقشون

سه راه برای گرفتن یه پروژه از گیت‌هاب:

| روش | کِی استفاده‌ش می‌کنی؟ | سهم در شرکت |
|---|---|---|
| **`clone`** (کپی لوکال) | عضو تیمی و دسترسی نوشتن (write) داری ⭐ | ۹۵٪ موارد |
| **`fork` + `clone`** (انشعاب) | پروژه **Open Source** (متن‌باز) که اجازه push مستقیم به مخزن اصلیش رو نداری | مشارکت در پروژه‌های خارجی |
| دانلود ZIP | فقط یه نگاه بندازی و پاک کنی | توی کار حرفه‌ای ازش استفاده نکن 😄 |

- **`clone`** = یه کپی از مخزن روی **لپ‌تاپ خودت**
- **`fork`** = یه کپی کامل از مخزن توی **اکانت گیت‌هاب خودت** (روی ابر)

چرخه‌ی استاندارد مشارکت توی پروژه‌های اوپن‌سورس:

```bash
# ۱. توی سایت گیت‌هاب دکمه Fork رو بزن → github.com/your-username/cool-lib ساخته می‌شه
git clone git@github.com:your-username/cool-lib.git
cd cool-lib

# ۲. آدرس مخزن اصلی (بالادست) رو اضافه کن:
git remote add upstream git@github.com:original/cool-lib.git
git remote -v
# origin    git@github.com:your-username/cool-lib.git   (فورک خودت — مقصد push)
# upstream  git@github.com:original/cool-lib.git        (مخزن اصلی — فقط fetch)

# ۳. قبل از شروع کار، از منبع اصلی آپدیت بگیر:
git fetch upstream
git switch main && git merge upstream/main   # یا rebase
git push origin main

# ۴. شاخه بزن، کد بزن، به origin پوش کن، و به upstream درخواست Pull Request بده!
```

---

## ۱۰.۵ — ساخت مخزن و تمیزکاری یک‌بار برای همیشه

توی گیت‌هاب: **New repository** → اسم، عمومی/خصوصی. بعد از لوکال:

```bash
git remote add origin git@github.com:your-username/new-project.git
git push -u origin main
```

چند کار یک‌بار برای همیشه که پروژه‌هات رو از حالت «تمرین دانشجویی» می‌کشه بیرون و می‌بره سطح حرفه‌ای:

| مورد | چرا مهمه؟ |
|---|---|
| `README.md` تمیز | اولین چیزی که مصاحبه‌گر می‌بینه: چیه، چرا ساخته شده، چطور اجرا می‌شه |
| `.gitignore` از روز اول | `node_modules` و `.env` نپرن بالا (فصل ۹) |
| About + Topics | توی جستجوی گیت‌هاب راحت پیدا بشی |
| لایسنس (مثلاً MIT) | پروژه عمومی بدون لایسنس یعنی «همه حقوق محفوظه» و کسی جرات نداره ازش استفاده کنه |

---

## ۱۰.۶ — نکته کاربردی برای ایران و محدودیت‌ها 🌐

اگه موقع `ssh` یا `git push` خطای تایم‌اوت یا بلاک خوردی (مخصوصاً روی بعضی اینترنت‌ها یا پورت ۲۲):
- **SSH روی پورت ۴۴۳:** گیت‌هاب یه درِ پشتی رسمی روی پورت HTTPS (`443`) داره! توی فایل `~/.ssh/config` بذار:
  ```text
  Host github.com
    Hostname ssh.github.com
    Port 443
    User git
  ```
  بعد با `ssh -T git@github.com` تستش کن.
- **پراکسی برای HTTPS:** اگه از ابزار گذر از تحریم روی پورت لوکال استفاده می‌کنی (مثلاً `10809`)، فقط روی HTTPS می‌تونی ست کنی:
  ```bash
  git config --global http.https://github.com.proxy http://127.0.0.1:10809
  ```
  *(فراموش نکن اگه روزی خاموشش کردی، با `--unset` برش داری که خطا نگیری!)*

---

## ۱۰.۷ — یک روز عادی با ریموت توی شرکت

```bash
git switch main && git pull --rebase     # صبح: آپدیت تمیز
git switch -c fix/invoice-total          # شاخه برای تسک امروز
# ... کد، تست ...
git add -p && git commit -m "fix(invoice): round totals correctly"
git fetch origin                         # ببین main جلو رفته یا نه
git rebase origin/main                   # (اگه لازمه) تاریخچه خطی
git push -u origin fix/invoice-total     # اولین پوش (یا فقط git push با autoSetupRemote)
# → روی گیت‌هاب: Compare & pull request (فصل ۱۱!)
```

---

## ✅ جمع‌بندی فصل

- `origin` اسم قراردادی مخزن روی ابره؛ `origin/main` فقط **آینه‌ی لوکاله** و تنها با `fetch` تازه می‌شه.
- **`fetch` = فقط دانلود؛ `pull` = `fetch` + ادغام.** عادت حرفه‌ای: `fetch` → نگاه → ادغام (`--rebase`).
- `-u` جفت‌سازی دستی هر شاخه جدیده؛ `push.autoSetupRemote true` (از Git 2.37+) این کار رو برای همیشه خودکار می‌کنه.
- **`fork`** کپی مخزن روی اکانت گیت‌هاب خودته برای مشارکت اوپن‌سورس؛ **`clone`** کپی روی لپ‌تاپته.
- توی ایران، `ssh.github.com` روی پورت `443` خیلی وقت‌ها نجات‌بخش اتصال SSH به گیت‌هابه.

## 📝 تمرین فصل ۱۰

1. توی یکی از پروژه‌هات `git remote -v` رو اجرا کن — روی SSH هست یا HTTPS؟ اگه HTTPS قدیمی‌ه، با `git remote set-url` مهاجرتش بده روی SSH.
2. تنظیم `git config --global push.autoSetupRemote true` رو بزن، یه شاخه آزمایشی بساز و ببین فقط با `git push` ساده (بدون `-u`) چطور کار می‌کنه!
3. یه مخزن اوپن‌سورس محبوب رو `fork` کن، `clone` کن، `upstream` رو اضافه کن و `git fetch upstream` بزن.
4. `git fetch` بزن و بعد با `git diff main origin/main` ببین لوکالت با ریموت چه فرقی داره.

<details><summary>جواب‌ها</summary>

1. مهاجرت به SSH:
```bash
git remote -v
git remote set-url origin git@github.com:USER/REPO.git
ssh -T git@github.com        # تست اتصال
git fetch && git push        # تایید نهایی
```
2. اگه نسخه گیتت `2.37` یا بالاتر باشه، بعد از `git config --global push.autoSetupRemote true` روی شاخه جدید با `git push` خالی، خود گیت شاخه رو روی `origin` می‌سازه و upstream رو جفت می‌کنه.
3. اگه `git remote -v` هم `origin` (اکانت خودت) و هم `upstream` (مخزن اصلی) رو نشون بده، زیرساخت مشارکتت کاملاً آماده‌ست.
4. خروجی خالی یعنی لوکالت و آخرین وضعیت ریموت دقیقاً یکی هستن؛ اگه چیزی نشون داد، قبل از `merge`/`rebase` می‌دونی چه تغییری قراره بیاد.
</details>

➡️ **فصل بعد:** [فصل ۱۱ — Pull Request: قلب همکاری در گیت‌هاب](./11-pull-requests.md)
