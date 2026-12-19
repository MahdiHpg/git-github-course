# فصل ۱۴ — Git Hooks: نگهبان‌های خودکار روی خط تولید 🛡️

> 🎯 **هدف این فصل:** یاد بگیری چطور برای گیت «نگهبانِ دمِ در» بذاری — اسکریپت‌هایی که قبل از کامیت، روی پیام و قبل از `push` خودکار اجرا می‌شن تا اشتباه‌های تکراری (مثل `.env` توی کامیت یا پیام بی‌سروته) اصلاً **نتونن** رخ بدن!

---

## ۱۴.۱ — `Git Hook` اصلاً چیه؟

فکر کن توی یه کارخونه شکلات‌سازی، دمِ در خروج یه مامور کنترل کیفیت ایستاده. اگه شکلاتی بسته‌بندیش باز باشه، مامور می‌گه: «ایست! برگرد درستش کن بعد رد شو.» به این مامورها توی گیت می‌گن **`Git Hook`** (قلاب / نگهبان خودکار گیت).

```mermaid
flowchart LR
    A["git commit"] --> B{"pre-commit<br/>(چک محتوا)"}
    B -->|"exit 0 ✅"| C{"commit-msg<br/>(چک پیام)"}
    B -->|"exit ≠ 0 🚫"| X["کامیت لغو!"]
    C -->|"exit 0 ✅"| D["کامیت ثبت شد"]
    C -->|"exit ≠ 0 🚫"| X
    D --> E["git push"]
    E --> F{"pre-push<br/>(اجرای تست‌ها)"}
    F -->|"exit 0 ✅"| G["ارسال به گیت‌هاب + CI"]
    F -->|"exit ≠ 0 🚫"| Y["پوش لغو!"]
```

دو خانواده هوک داریم:

| خانواده | کجا اجرا می‌شه؟ | مثال | دنیای واقعی |
|---|---|---|---|
| **Client-side** (سمت کاربر) | روی لپ‌تاپ خودت | `pre-commit`، `commit-msg`، `pre-push`، `post-merge` | موضوع همین فصل — با Husky بین کل تیم پخش می‌شه |
| **Server-side** (سمت سرور) | روی سرور قبل از قبول `push` | `pre-receive`، `update` | توی گیت‌هاب دسترس مستقیم نداری — معادلش **Rulesets و CI** هست (فصل ۱۱ و ۱۵) |

> 🎯 **قاعده‌ی طلایی هوک‌ها:** **کد خروج (`Exit Code`) همه‌چیزه!** اگه اسکریپت با `0` تموم شه یعنی «راه بازه، رد شو»؛ اگه با هر عدد دیگه (مثلاً `1`) تموم شه یعنی «ایست! عملیات لغو.»

---

## ۱۴.۲ — تور پوشه `.git/hooks` و فعال‌سازی

یادته توی فصل ۴ پوشه‌ی `.git/hooks/` رو رد کردیم؟ حالا وقتشه درش رو باز کنیم:

```bash
ls .git/hooks/
# applypatch-msg.sample   pre-commit.sample   commit-msg.sample ...
# pre-push.sample         post-merge.sample   ...
```

- فایل‌های `.sample` نمونه‌های آماده ولی *خاموش* هستن — برای فعال‌سازی فقط پسوند `.sample` رو بردار.
- اسم فایل باید دقیقاً همون اسم هوک باشه (مثلاً `pre-commit`).
- توی **Git Bash** باید مجوز اجرا بهش بدی: `chmod +x .git/hooks/pre-commit`.
- زبانش مهم نیست: شل، پایتون، Node.js... فقط خط اولش **`Shebang`** (خط راهنمای مفسر، مثل `#!/bin/sh`) درست داشته باشه!

```bash
cp .git/hooks/pre-commit.sample .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

> 🚨 **نکته مهم تیمی:** هوک‌های داخل `.git/hooks/` **توی گیت نسخه‌بندی نمی‌شن** — با `push` به همکارت نمی‌رسن! راه‌حل تیمیش توی بخش ۱۴.۶ هست (`core.hooksPath` و **Husky**).

---

## ۱۴.۳ — اولین نگهبان: `pre-commit`

می‌خوایم مطمئن شیم حتی ساعت ۳ نصفه‌شب با چشم خواب‌آلود هم `.env` رو کامیت نمی‌کنی:

```sh
#!/bin/sh
# .git/hooks/pre-commit — اجازه نمی‌ده .env کامیت بشه
if git diff --cached --name-only | grep -q "^\.env$"; then
  echo "🚫 .env nemitoone commit beshe!"
  echo "   fix: git restore --staged .env"
  exit 1
fi
exit 0
```

دستور جادویی این وسط:

```bash
git diff --cached --name-only   # لیست دقیق فایل‌های staged در همین کامیت
```

تستش کن: یه فایل `.env` بساز، `git add .env` بزن و سعی کن کامیت کنی — گیت سریع ترمز می‌کشه! کدهای `staged` هم سالم می‌مونن، فقط کامیت انجام نمی‌شه.

> 💡 **ایده‌های واقعی شرکتی برای `pre-commit`:** گیر دادن به `console.log` جامونده، بستن راه فایل‌های `*.local`، و اجرای ESLint/Prettier روی فایل‌های staged.

---

## ۱۴.۴ — `commit-msg`: پلیس پیام‌های مرتب (اتصال به فصل ۳)

توی فصل ۳ استاندارد **Conventional Commits** (`feat:`، `fix:` و...) رو یاد گرفتی. حالا یه نگهبان بذار که پیام‌های ناقص و بی‌سروته نتونن اصلاً وارد تاریخچه بشن:

```sh
#!/bin/sh
# .git/hooks/commit-msg — پیام باید Conventional باشه
msg="$(cat "$1")"
pattern="^(feat|fix|chore|docs|style|refactor|perf|test|build|ci)(\(.+\))?!?: .+"
if ! echo "$msg" | grep -qE "$pattern"; then
  echo "🚫 payam commit motabar nist. mesal: feat: add login form"
  exit 1
fi
```

- آرگومان `$1` مسیر یه فایل موقته که پیام کامیتت توش نوشته شده (این هوک *پیام* رو می‌بینه، نه کد رو).
- اگه با `exit 1` ردش کنه، کامیت اصلاً ساخته نمی‌شه و از این به بعد پیام‌های شلخته و نامنظم هیچ‌وقت وارد تاریخچه‌ت نمی‌شن!

---

## ۱۴.۵ — `pre-push`: آخرین سد قبل از گیت‌هاب

قبل از اینکه کد بره روی سرور، بذار تست‌ها یه بار پاس بشن تا باعث شکستن CI و معطل کردن کل تیم نشی:

```sh
#!/bin/sh
# .git/hooks/pre-push — بدون تست سبز، push ممنوع
npm test --silent || { echo "🚫 test ha fail shodan — push laghv shod"; exit 1; }
```

یه رفیق خیلی خوش‌قلب از همین خانواده هم `post-merge` هست:

```sh
#!/bin/sh
# .git/hooks/post-merge — بعد از هر pull/merge، پکیج‌ها رو خودکار آپدیت کن
npm install --silent
```

---

## ۱۴.۶ — هوک در تیم: `core.hooksPath` و `Husky` ⭐

چون `.git/hooks` همراه مخزن push نمی‌شه، تیم‌ها از دو راه استفاده می‌کنن:

**راه ۱ — خود گیت (`core.hooksPath`):** یه پوشه `.githooks/` بساز و کامیت کن؛ هر عضو تیم یک بار این دستور رو بزنه:

```bash
git config core.hooksPath .githooks
```

**راه ۲ — استاندارد دنیای JS/TS: `Husky` + `lint-staged`:**

```bash
npm install --save-dev husky lint-staged
npx husky init                       # پوشه .husky/ ساخته می‌شه + core.hooksPath ست می‌شه
echo "npx lint-staged" > .husky/pre-commit   # ⚠️ فقط داخل Git Bash بزن!
```

> ⚠️ **هشدار مخصوص ویندوز و PowerShell 5.1 (خیلی مهم!):** دستور `echo "npx lint-staged" > .husky/pre-commit` رو **فقط توی Git Bash** بزن! **PowerShell 5.1** به‌صورت پیش‌فرض فایل رو با انکودینگ **UTF-16LE و BOM** ذخیره می‌کنه که باعث می‌شه مفسر `sh` هوک رو خراب بخونه و کرش کنه! اگه توی ویندوز هستی و Git Bash باز نیست، فایل `.husky/pre-commit` رو توی **VS Code** با انکودینگ **UTF-8 (بدون BOM)** و پایان خط **LF** بساز و ذخیره کن.

و توی `package.json` فقط فایل‌هایی که همین الان `staged` شدن رو خودکار مرتب کن (**`lint-staged`**):

```json
{
  "lint-staged": {
    "*.{js,ts,tsx}": ["eslint --fix", "prettier --write"]
  }
}
```

همون جادویی که توی شرکت موقع کامیت می‌بینی کدت خودکار فرمت و فیکس می‌شه، دقیقاً کارِ همین دو تا ابزاره!

---

## ۱۴.۷ — پرش از هوک: `--no-verify` و اخلاق تیمی

هوک‌های سمت کاربر رو همیشه می‌شه دور زد:

```bash
git commit --no-verify -m "wip"     # پرش از pre-commit و commit-msg
git push --no-verify                # پرش از pre-push
```

- یک بار وسط بحران؟ طبیعیه. ولی اگه هر روز `--no-verify` می‌زنی، یعنی هوکت بد نوشته شده یا زیادی کُنده — اصلاحش کن نه اینکه همیشه دورش بزنی!
- به‌خاطر همین، سیستم حرفه‌ای از **`Defense in Depth`** (دفاع چندلایه — اگه یکی رد شد، نفر بعدی می‌گیردش!) استفاده می‌کنه: هوک محلی (بازخورد سریع) + **CI روی گیت‌هاب** (فصل ۱۵) + **Rulesets** (فصل ۱۱).

---

## ✅ جمع‌بندی فصل

- `Git Hook` = اسکریپت خودکار توی نقاط حساس چرخه گیت؛ `exit 0` یعنی اجازه، غیرصفر یعنی لغو.
- `pre-commit` محتوای staged رو می‌بینه، `commit-msg` پیام رو (`$1`)، `pre-push` آخرین سد قبل از ارساله.
- هوک‌های `.git/hooks/` نسخه‌بندی نمی‌شن → برای تیم از `core.hooksPath` یا **Husky + lint-staged** استفاده کن.
- **مراقب PowerShell 5.1 باش:** موقع ساخت فایل هوک از `echo ... >` توی PowerShell 5.1 استفاده نکن (به‌خاطر باگ BOM/UTF-16). همیشه Git Bash یا VS Code با UTF-8 بدون BOM.
- `--no-verify` فقط برای اضطراره؛ نگهبان واقعی و اجباری همیشه CI و Rulesets هستن.

## 📝 تمرین فصل ۱۴

1. هوک `pre-commit` بخش ۱۴.۳ رو بساز، `chmod +x` بزن و با یک `.env` داخل stage تستش کن؛ بعد `--no-verify` رو امتحان کن.
2. هوک `commit-msg` بخش ۱۴.۴ رو نصب کن و با `git commit -m "یه چیزی زدم"` بذار ردت کنه؛ بعد با یه پیام Conventional واقعی کامیت موفق بزن.
3. یه هوک `pre-push` بنویس که اگه `git status --porcelain` خالی نبود (فایل untracked یا ویرایش‌نشده مونده بود)، جلوی `push` رو بگیره.
4. (چالش) یه `post-merge` بنویس که تاریخ آخرین pull رو توی فایل `.last-pull` ثبت کنه.

<details><summary>جواب‌ها</summary>

1. وقتی `.env` توی stage باشه، کامیت رد می‌شه و پیام خطای خودت چاپ می‌شه. با `--no-verify` گیت از هوک می‌پره و کامیت ثبت می‌شه (ولی `.env` رو بلافاصله با `git reset --soft HEAD~1` و `git restore --staged .env` برگردون!).
2. پیام `"یه چیزی زدم"` الگوی regex رو پاس نمی‌کنه → رد؛ پیام `"feat: add hero button"` پاس می‌کنه → ثبت.
3. کد `pre-push`:
```sh
#!/bin/sh
if [ -n "$(git status --porcelain)" ]; then
  echo "🚫 working directory tamiz nist — aval commit ya stash kon"
  exit 1
fi
```
4. کد `post-merge`:
```sh
#!/bin/sh
date >> .last-pull
```
</details>

➡️ **فصل بعد:** [فصل ۱۵ — GitHub Actions و ابزارهای حرفه‌ای دور گیت](./15-actions-tools.md)
