# Iranian Vehicle License Plate Recognition

[English](#english) | [فارسی](#فارسی)

## English

An educational computer vision and classical machine learning project for recognizing digits on Iranian license plates. Two Jupyter notebooks demonstrate the transition from isolated digit classification to experimental segmentation and annotation of a cropped plate.

### Versions
- [Basic](Processing_of_Iranian_Vehicle_License_Plates.ipynb): grayscale pixel features and logistic regression for digits 1–9.
- [Pro](Processing_of_Iranian_Vehicle_License_Plates_ProVersion.ipynb): vertical projection, width-based segmentation, digit classification and text overlay.
- [Original notebooks](original_notebooks/): untouched historical experiments.

### Dataset and method
3,101 labeled digit JPEGs in `pelak/1` through `pelak/9`, plus three original sample images. Grayscale images are resized to 8 × 32 and flattened into 256 features. A stratified split (seed 42) and a StandardScaler + LogisticRegression pipeline prevent fitting the scaler or classifier on test samples. The Pro notebook thresholds a blurred plate and counts dark pixels per column, segments contiguous runs by width, and classifies grayscale crops with the same feature extractor as training.

### Results (revised notebooks, executed locally)
| Version | Train | Test | Accuracy | Macro F1 (rounded) |
|---|---:|---:|---:|---:|
| Basic | 2790 | 311 | 90.03% | 0.90 |
| Pro | 2480 | 621 | 90.50% | 0.90 |

Different splits are not a controlled comparison. These are isolated digit metrics, not end-to-end plate recognition accuracy. Pro sample output: `1236511` (digit candidates only).

![Basic confusion matrix](assets/basic_confusion.png)

![Pro confusion matrix](assets/pro_confusion.png)

![Vertical projection](assets/pro_projection.png)

![Experimental annotation](assets/pro_candidates.png)

### Run locally
Use a Python 3.13 environment (tested with the package versions in requirements.txt). Open the notebooks from the repository root.

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# Linux/macOS: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter notebook
```

Run all cells in either root notebook independently. The notebook saves figures into `assets/`. The Pro demo uses `pelak.png`; other images are preserved but not automatically cropped or supported as full-scene inputs.

### Limitations and future work
No zero or Persian-letter classes, no vehicle-level detector, no perspective correction or robust rejection of non-digit segments. Thresholds are empirical. The dataset source/license and source-plate grouping were not supplied; random image-level splits can overestimate performance if related crops occur across splits. Future work: group-aware evaluation, better segmentation, expanded classes, CNN comparison and independent plate-level exact-match metrics. Deep learning is not implemented.

Before public release, confirm dataset/image publication rights and remove or mask identifiable plate imagery if permission is absent. No license is asserted for supplied data or code.

## فارسی

<div dir="rtl">

پروژه آموزشی بینایی ماشین و یادگیری ماشین کلاسیک برای تشخیص اعداد پلاک ایرانی، از طبقه‌بندی تصاویر تک‌عدد تا جداسازی و نمایش آزمایشی اعداد روی تصویر برش‌خورده پلاک.

### نسخه‌ها و روش اجرا
نسخه Basic تصاویر خاکستری را به اندازه ۸×۳۲ تغییر داده و به بردار ۲۵۶ ویژگی تبدیل می‌کند. نسخه Pro با محوشدگی، آستانه‌گذاری و شمارش پیکسل‌های تیره در ستون‌ها، نواحی کاندید کاراکتر را جدا می‌کند. هر دو از رگرسیون لجستیک و استانداردسازی ویژگی‌ها در Pipeline استفاده می‌کنند. این استانداردسازی و اصلاح تقسیم داده در بازبینی اضافه شده‌اند. نسخه‌های اولیه بدون تغییر در original_notebooks موجودند.

دیتاست ۳۱۰۱ تصویر اعداد ۱ تا ۹ دارد. دقت نسخه Basic روی ۳۱۱ تصویر آزمون ۹۰٫۰۳٪ و نسخه Pro روی ۶۲۱ تصویر آزمون ۹۰٫۵۰٪ است. به علت تفاوت مجموعه آزمون، این اعداد مقایسه مستقیم نیستند. خروجی آزمایشی تصویر نمونه 1236511 است، نه تشخیص کامل حروف و اعداد پلاک.

برای اجرا دستورات بخش انگلیسی را انجام دهید و از پوشه اصلی مخزن یکی از دو نوت‌بوک را Run All کنید. نمودارهای واقعی اجرا در بالا قرار دارند.

### محدودیت‌ها
کلاس صفر و حروف، تشخیص محل پلاک از تصویر خودرو، اصلاح پرسپکتیو و ارزیابی مستقل در سطح پلاک پیاده‌سازی نشده‌اند. آستانه‌ها تجربی‌اند و ممکن است حروف یا مرزها اشتباه شناسایی شوند. منبع و مجوز انتشار دیتاست و اطلاعات گروه‌بندی پلاک‌های مبدا مشخص نیست. پیش از عمومی کردن مخزن، مجوز انتشار داده‌ها و تصاویر را بررسی کنید. استفاده از CNN و ارزیابی گروهی از مسیرهای توسعه آینده است.

</div>

## Additional documentation
- [Debugging notes](docs/DEBUGGING.md)
- [Interview preparation (FA)](docs/INTERVIEW_FA.md)
- [Publishing guide and LinkedIn drafts](docs/PUBLISHING_FA.md)
