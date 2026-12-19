# فصل ۱۵ — GitHub Actions و ابزارهای حرفه‌ای دور گیت

> 🎯 **هدف این فصل:** بفهمی **CI** (یکپارچه‌سازی پیوسته) دقیقاً چیه، اولین **workflow** واقعی خودت رو روی گیت‌هاب با **Actions مدرن و Node 24** راه بندازی، و با ابزارهایی آشنا شی که یک مخزن معمولی رو تبدیل می‌کنن به یه پروژه استاندارد شرکتی!

---

## ۱۵.۱ — CI چیه و چرا همه‌ی شرکت‌ها عاشقشن؟

تصور کن هر بار یه آشپز توی رستوران یه غذا می‌پزه، یه ربات دقیق توی آشپزخونه فوری مزه، دما و تمیزیش رو تست کنه و اگه مشکلی داشت نذاره بره سر میز مشتری!

**`CI` (Continuous Integration / یکپارچه‌سازی پیوسته)** دقیقاً همونه: با هر `push` و هر `PR`، سرورهای ابری به‌جای آدم‌ها میان **lint**، **build** و **test** رو اجرا می‌کنن تا کد خراب *قبل* از رسیدن به `main` لو بره، نه ساعت ۲ نصفه‌شب بعد از deploy!

```mermaid
flowchart LR
    A["push / PR"] --> B["GitHub Actions<br/>روی Runner ابری گیت‌هاب"]
    B --> C["Install deps"]
    C --> D["Lint"]
    D --> E["Build"]
    E --> F["Tests"]
    F -->|"✅ سبز"| G["Merge مجاز"]
    F -->|"❌ قرمز"| H["ادغام قفل — جلوی فاجعه گرفته شد!"]
    style G fill:#22c55e,color:#fff
    style H fill:#dc2626,color:#fff
```

توی فصل ۱۱ بخش **Checks** رو دیدی — اون دقیقاً خروجی همین CI هست!

> 🌐 **خبر خوب برای بچه‌های ایران:** GitHub Actions کاملاً روی سرورهای ابری خود گیت‌هاب (**`Runner`** / ماشین مجازی اجراکننده) اجرا می‌شه، پس اصلاً درگیر تحریم‌ها یا قطعی اینترنت داخلی تو نیست!

---

## ۱۵.۲ — اولین Workflow واقعی روی مخزنت

**GitHub Actions** موتور اتوماسیون گیت‌هابه. دستور کارهاش رو توی فایل‌های **YAML** داخل مسیر `.github/workflows/` می‌نویسی.

بیا یه فایل مدرن `.github/workflows/ci.yml` برای پروژه Node/Next.js بسازیم (سازگار با **`actions/checkout@v6`**، **`actions/setup-node@v5`** و **Node 24 LTS**):

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:                  # روی همه‌ی PRها اجرا شو

jobs:
  test:
    runs-on: ubuntu-latest       # ماشین مجازی تمیز برای هر اجرا
    steps:
      - uses: actions/checkout@v6       # کد مخزن رو بیار (نسخه‌های v5/v6 روی Node 24 runner اجرا می‌شن)

      - uses: actions/setup-node@v5
        with:
          node-version: 24              # Node 24 LTS
          cache: npm

      - run: npm ci                     # نصب دقیق و سریع از روی package-lock.json
      - run: npm run lint
      - run: npm run build
      - run: npm test
```

> 📌 **نکته نسخه‌بندی:** اکشن‌های رسمی گیت‌هاب مثل `actions/checkout@v5` و `@v6` روی **Node 24 runner** اجرا می‌شن و دیگه از Node 20 قدیمی‌تر دور می‌شن — بهتره پروژه‌های جدیدت رو همین مدلی بالا بیاری!

خط‌به‌خط بخون:

| بخش | معنی ساده |
|---|---|
| `name: CI` | اسم این پایپ‌لاین (توی تب Actions می‌بینیش) |
| `on: push / pull_request` | چه اتفاقی ماشه رو می‌کشه |
| `jobs` | هر job روی یه ماشین مجازی تازه و جدا اجرا می‌شه |
| `steps` | قدم‌های پشت سر هم؛ `uses:` یعنی اکشن آماده دیگران، `run:` یعنی دستور ترمینال |
| `actions/checkout@v6` | بدون این، ماشین خالیه و هیچ کدی نداره! |

حالا بفرستش بالا:

```bash
mkdir -p .github/workflows
# فایل ci.yml رو بساز، بعد:
git add .github && git commit -m "ci: add lint, build and test workflow"
git push
```

برو تب **Actions** مخزنت و اجرای زنده رو تماشا کن! از این لحظه به بعد توی هر PR بخش **Checks** سبز یا قرمز می‌شه.

> 💡 **نکته بازار کار:** «CI با GitHub Actions راه می‌ندازم» جمله‌ایه که توی مصاحبه خیلی وزن داره — و در واقعیت ۹۰٪ پروژه‌های وب فقط به همین ۱۲ خط YAML نیاز دارن!

---

## ۱۵.۳ — `Status Badge`: مدال سلامت بالای README

اون برچسب‌های رنگی کوچیک بالای README مخزن‌ها (مثل `passing` سبز رنگ):

```markdown
![CI](https://github.com/USER/REPO/actions/workflows/ci.yml/badge.svg)
```

توی تب Actions روی workflow خودت بزن → دکمه `...` → **Create status badge** → کد آماده رو کپی کن بالای README. یه نشان سبز یعنی «این پروژه زنده‌ست و صاحب داره!»

---

## ۱۵.۴ — `Dependabot`: ربات آپدیت‌کننده پکیج‌ها

پکیج‌های قدیمی یعنی حفره امنیتی. **`Dependabot`** (ربات خود گیت‌هاب) هفته‌ای یک بار میاد نسخه‌های جدید رو چک می‌کنه و برات خودکار PR باز می‌کنه. فایل `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: npm
    directory: "/"
    schedule:
      interval: weekly
  - package-ecosystem: github-actions
    directory: "/"
    schedule:
      interval: weekly
```

بعدش هر هفته PRهای تمیزی مثل `Bump next from 15.x to 15.y` می‌بینی. اگه Checks سبزه، با خیال راحت merge کن!

---

## ۱۵.۵ — `Signed Commits`: مهر اصالت روی کامیت‌هات

دیدی کنار بعضی کامیت‌ها یه نشان سبز **`Verified`** (تاییدشده) هست؟ چون اسم و ایمیل توی گیت رو هر کسی می‌تونه جعل کنه؛ ولی اگه با کلید SSH یا GPG امضا بزنی، گیت‌هاب مطمئن می‌شه اون کامیت واقعاً از سیستم خودت اومده!

ساده‌ترین راه مدرن (با همون کلید SSH فصل ۲):

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true

# حالا کلید عمومی رو یک بار توی گیت‌هاب ثبت کن:
# Settings → SSH and GPG keys → New SSH key → Key type: Signing Key
```

---

## ۱۵.۶ — ابزارهای مکمل توی اکوسیستم واقعی

| ابزار | چیه؟ | چرا به دردت می‌خوره؟ |
|---|---|---|
| **GitLens** | افزونه محبوب VS Code | تاریخچه، `blame` و گراف خفن مستقیم کنار خط کدت |
| **Husky + lint-staged** | هوک‌های JS/TS (فصل ۱۴) | قبل از هر کامیت، فایل‌های staged رو auto-fix می‌کنه |
| **`gh` CLI** | ترمینال رسمی گیت‌هاب | ساخت و merge کردن PR بدون دست زدن به مرورگر! |
| **Codespaces** | VS Code ابری متصل به مخزن | با یه کلیک روی سیستم دیگه هم کد بزنی |
| **Secret scanning / Push protection** | سپر امنیتی خود گیت‌هاب | اگه یه روز push با پیام secret رد شد، نفس راحت بکش — داره جانت رو نجات می‌ده! |

یه نمونه لذت‌بخش با **`gh` CLI**:

```bash
gh auth login                          # فقط یک بار
gh pr create --fill                    # عنوان و توضیح از کامیت‌ها
gh pr checks                           # وضعیت CI زنده
gh pr merge --squash --delete-branch   # ادغام + پاک کردن شاخه از ترمینال!
```

---

## ۱۵.۷ — چک‌لیست پروژه بالغ (از «کد تمرینی» تا «محصول مهندسی‌شده»)

- [ ] `README.md` مرتب (معرفی، نصب، اجرا، ساختار پوشه‌ها)
- [ ] Badgeهای CI و لایسنس
- [ ] `.gitignore` + `.env.example` (بدون مقدار واقعی)
- [ ] CI workflow سبز روی هر PR
- [ ] `Dependabot` روشن
- [ ] Release با تگ SemVer و یادداشت تغییرات (فصل ۹)
- [ ] قالب PR و Issue (`.github/pull_request_template.md` و `ISSUE_TEMPLATE`)
- [ ] کامیت‌های امضاشده (`Verified`)

این چک‌لیست رو روی پروژه‌های خودت پیاده‌سازی کن تا مخزن‌هات از حالت «کد ذخیره‌شده» تبدیل بشن به یک «کارنامه مهندسی واقعی» که هر تیمی از دیدنش کیف کنه!

---

## ✅ جمع‌بندی فصل

- `CI` با **GitHub Actions** روی سرور ابری خود گیت‌هاب اجرا می‌شه (تحت تاثیر تحریم محلی نیست!) و فایلش توی `.github/workflows/*.yml` می‌شینه.
- نسخه‌های مدرن: `actions/checkout@v6` (مبتنی بر Node 24 runner)، `actions/setup-node@v5` و **Node 24 LTS**.
- Badge نشونه‌ی زنده سلامت پروژه‌ست؛ `Dependabot` پکیج‌ها رو خودکار آپدیت می‌کنه؛ `Push protection` جلوی لو رفتن رمزها رو می‌گیره.
- `GitLens`، `gh` CLI و **Signed Commits** (`Verified`) ظاهر و سرعت کارت رو چند پله می‌برن بالا.

## 📝 تمرین فصل ۱۵

1. روی یکی از پروژه‌هات فایل `ci.yml` این فصل رو پیاده‌سازی و `push` کن. برو تب Actions — سبز شد؟ (اگه هنوز تست نداری، موقتاً خط `npm test` رو بردار و فقط `lint` و `build` رو نگه دار.)
2. Badge وضعیت CI رو بذار بالای `README.md`.
3. `dependabot.yml` رو اضافه کن و یه هفته بعد PRهای بازشده‌ش رو چک کن.
4. **`gh` CLI** رو نصب و `gh auth login` کن؛ یه PR رو کامل از ترمینال بساز و `squash merge` کن.
5. (اختیاری ⭐) امضای SSH کامیت‌ها رو روشن کن و اولین تیک سبز `Verified` رو توی گیت‌هاب ببین!

<details><summary>جواب‌ها (راهنمای عیب‌یابی سریع CI)</summary>

- **«nothing to run»:** مسیر فایل حتماً باید دقیقاً `.github/workflows/*.yml` باشه (با نقطه اول `.github`).
- **قرمز روی `npm ci`:** مطمئن شو فایل `package-lock.json` رو کامیت کردی.
- **قرمز روی `build`:** اول لوکال `npm run build` بزن؛ CI دقیقاً همون کار رو تکرار می‌کنه.
- لاگ هر step رو باز کن — ۹۰٪ خطاها کاملاً واضح و خودتوضیح هستن!
</details>

➡️ **فصل بعد:** [فصل ۱۶ — چیت‌شیت، گلاساری، اصطلاحات عامیانه و ۲۴ سوال مصاحبه](./16-cheatsheet.md)
