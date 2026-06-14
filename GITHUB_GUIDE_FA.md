# مرحله ۲: آپلود کامل به GitHub

## ۲.۱ | ایجاد GitHub Account

### مرحله اول: ثبت‌نام

1. **برو به:** https://github.com
2. **کلیک کن روی:** "Sign up"
3. **ایمیل وارد کن:** ایمیل فعال خود (example@gmail.com)
4. **Password وارد کن:** رمز قوی (حداقل 8 کاراکتر)
5. **Username وارد کن:** نامی که می‌خوای (مثل: `username-video`)
   - ✅ فقط حروف، اعداد و خط تیره
   - ✅ بدون فاصله
   - ✅ مثال: `ali-developer` یا `video-studio`

6. **Newsletter:** (اختیاری) چک کن یا نچک
7. **کلیک:** "Create account"

### تأیید ایمیل

1. **ایمیلت رو بررسی کن**
2. **Email verification code رو جاپی کن**
3. یا **GitHub verification email رو باز کن**
4. **Link رو کلیک کن**

✅ **اکنون GitHub Account داری!**

---

## ۲.۲ | ایجاد Repository

### مرحله اول: جدید Repository

1. **وارد GitHub شو** (اگر logout شدی)
2. **صفحه اول > "+" > "New repository"**
3. یا برو: https://github.com/new

### تنظیمات Repository

```
┌─────────────────────────────────────┐
│ Repository name                     │
│ video-to-website                    │ ← دقیق این نام
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ Description (optional)              │
│ وبسایت انیمیشن‌دار با GSAP و Canvas │ ← اختیاری
└─────────────────────────────────────┘

☑ Public    ← مهم: Public انتخاب کن
○ Private

☑ Add a README file
☑ Add .gitignore
☑ Choose a license → MIT
```

**سپس: "Create repository" کلیک کن**

✅ **Repository ساخته شد!**

---

## ۲.۳ | آپلود فایل‌ها (روش سهل - Web)

### بهترین روش برای مبتدی‌ها:

#### مرحله اول: فایل‌ها رو آماده کن

```
d:\web\video-to-website\
├── index.html ✅ الزامی
├── js\
│   └── app.js ✅ الزامی
├── frames\ (اگر ویدیو دارید)
└── README.md (اختیاری)
```

#### مرحله دوم: GitHub وارد شو

1. **Repository صفحه‌ات رو باز کن:**
   - `https://github.com/YOUR-USERNAME/video-to-website`

2. **"Add file" کلیک کن**
3. **"Upload files" کلیک کن**

#### مرحله سوم: فایل‌ها آپلود کن

**روش ۱: Drag & Drop (ساده‌ترین)**
```
1. index.html رو بکش و اینجا بیندازش
2. js/app.js رو بکش و اینجا بیندازش
3. (فایل‌های دیگه رو اضافه کن)
```

**روش ۲: "choose your files"**
```
1. "choose your files" کلیک کن
2. فایل‌ها رو انتخاب کن
3. Open کلیک کن
```

#### مرحله چهارم: Commit کن

```
Commit message:
┌─────────────────────────────────┐
│ Add video-to-website project    │
└─────────────────────────────────┘

☑ Commit directly to main branch
```

**"Commit changes" کلیک کن**

✅ **فایل‌ها آپلود شدند!**

---

## ۲.۴ | اگر فایل‌های Nested داری

اگر `js/app.js` مثل داری:

### روش ۱: ساختار درست

```
1. GitHub page رو باز کن
2. "Add file" > "Create new file"
3. نام بنویس: "js/app.js"
4. کپی/پیست کن محتوا
5. Commit کن
```

### روش ۲: Folder Upload (اگر Git داری)

```bash
# Terminal رو باز کن
cd d:\web\video-to-website

# Git initialize کن
git init

# Add تمام فایل‌ها
git add .

# Commit
git commit -m "Initial commit: Add video-to-website project"

# Remote اضافه کن
git remote add origin https://github.com/YOUR-USERNAME/video-to-website.git

# Push کن
git branch -M main
git push -u origin main
```

---

## ۲.۵ | تأیید موفقیت

پس از آپلود:

1. **Repository صفحه‌ات رو ببین:**
   - `https://github.com/YOUR-USERNAME/video-to-website`

2. **فایل‌ها نمایش داده شده باشند:**
   ```
   ✅ index.html
   ✅ js/ (folder)
       └── app.js
   ✅ README.md
   ```

3. **"Code" کلیک کن - URL کپی کن:**
   ```
   https://github.com/YOUR-USERNAME/video-to-website.git
   ```

✅ **آماده برای Netlify Deploy!**

---

## ۲.۶ | خطاها و حل‌ها

### مشکل: "Repository already exists"
✅ **حل:** نام Repository رو عوض کن یا Repository قدیمی رو حذف کن

### مشکل: فایل‌ها نمایش داده نشدند
✅ **حل:** صفحه رو **Refresh** کن (F5)

### مشکل: ".git" فایل نمایش داده نشد
✅ **درست است!** - GitHub خودکار .git رو مخفی می‌کند

### مشکل: Repository private است
✅ **حل:** Settings > Change visibility > Public

---

## ۲.۷ | خلاصه سریع

| # | کار | نتیجه |
|---|------|-------|
| 1 | Sign up github.com | ✅ Account |
| 2 | New repository | ✅ Repository |
| 3 | Add files > Upload | ✅ Uploaded |
| 4 | Commit changes | ✅ Committed |
| 5 | Copy git URL | ✅ Ready |

**زمان کل: ۱۰-۱۵ دقیقه**

---

## ۲.۸ | مثال واقعی

```
Username: ali-coder
Repository: video-to-website
GitHub URL: https://github.com/ali-coder/video-to-website

عکس‌ها:
1. index.html (اصلی)
2. js/app.js (کد GSAP)
3. README.md (توضیح)
```

---

## اگر سوال داری:

❓ **Username-ام چی بشه؟**
→ هر نام درست است (بدون فاصله)

❓ **Repository private بسازم؟**
→ نه! باید Public باشد برای Netlify

❓ **License چیه؟**
→ MIT = همه می‌تونند استفاده کنند (خوب برای portfolio)

❓ **README الزامی است؟**
→ نه، اما خوب است یک توضیح کوتاه بنویسی

---

✅ **آماده‌ای برای مرحلهٔ ۳ (Netlify Deploy)**

