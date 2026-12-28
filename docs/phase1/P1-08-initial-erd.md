# طراحی اولیه مدل داده و نمودار ERD سامانه LMS (P1-08)

- پروژه: سامانه مدیریت یادگیری — گروه ۵
- فاز: اول (تحلیل و طراحی)
- مسئول: میلاد رستمی
- بازبین: محمد شریفی طهرانی
- نسخه: 0.1 — پیش‌نویس اولیه برای هماهنگی و بازبینی
- تاریخ: ۷ دی ۱۴۰۵
- کارت مرتبط: [Issue #8](https://github.com/AyehSaberi84/SD-LMS-Group5/issues/8)

## ۱. هدف و شیوه گردآوری نیازمندی‌ها

این مدل منطقی، موجودیت‌ها، ویژگی‌ها، کلیدها، روابط و محدودیت‌های اصلی سامانه مدیریت یادگیری را مشخص می‌کند. مدل مستقل از فناوری پایگاه داده است و هدف آن آماده کردن مبنای طراحی وایرفریم، معماری و نهایی‌سازی مدل در کارت P1-18 است؛ نه پیاده‌سازی پایگاه داده.

| محور | منشأ نیازمندی | نیاز داده‌ای مدل‌شده |
|---|---|---|
| حساب، نقش و دسترسی | صورت پروژه ۲.۱؛ P1-01 و P1-06؛ پاسخ‌های ۱ و ۲ ذی‌نفع | حساب فعال/غیرفعال، نقش سراسری، اطلاعات پروفایل، مالکیت درس و حفظ سوابق |
| درس و عضویت | صورت پروژه ۲.۲ و ۲.۳؛ P1-02 و P1-07؛ پاسخ‌های ۳ تا ۶ | وضعیت درس، روش عضویت، وضعیت و تاریخچه عضویت، تاریخ و سابقه درخواست |
| محتوا و انتشار | صورت پروژه ۲.۴، ۲.۶ و ۲.۸؛ P1-04 و P1-09؛ پاسخ‌های ۱۰، ۱۱ و ۱۳ | بخش مرتب، متن، فایل آموزشی، اعلان درسی، وضعیت نمایش و زمان انتشار |
| تکلیف و پاسخ | صورت پروژه ۲.۵؛ مستند P1-03؛ پاسخ‌های ۷ تا ۱۰ | تکلیف، محدودیت فایل، پاسخ جاری، چند فایل و زمان دریافت سرور |
| نمره و جست‌وجو | صورت پروژه ۲.۵ و ۲.۷؛ P1-05؛ پاسخ‌های ۶، ۸، ۹ و ۱۲ | نمره مستقل از پاسخ، نوع نمره، نیاز به بازبینی، نمره نهایی، داده‌های قابل جست‌وجو با رعایت مجوز |
| اطلاع‌رسانی | صورت پروژه ۲.۸؛ P1-10؛ پاسخ‌های ۵، ۸ و ۱۲ | گیرنده، رویداد مرجع، زمان، وضعیت مشاهده و امکان تجمیع اعلان تغییر نمره |

**وضعیت هماهنگی:** توضیحات کارت‌های ۱ تا ۱۰ و مستند ثبت‌شده P1-03 بررسی شده‌اند. در زمان تهیه این نسخه، خروجی مستقل سایر اعضا در شاخه اصلی مخزن یافت نشد؛ بنابراین این مدل براساس صورت پروژه، پاسخ‌های ذی‌نفع و توضیحات کارت‌ها تهیه شده و دریافت مستندات تکمیلی و تأیید نیازهای داده‌ای از اعضا هنوز لازم است. به‌ویژه چرخه عضویت با محمد، دسترسی با فاطیما، وضعیت انتشار با صبا و قواعد نمره و اعلان با آیه هماهنگ شود.

## ۲. نمودار ERD اولیه

این مدل شامل ۱۵ موجودیت و ۲۳ رابطه کلید خارجی است. PK کلید اصلی، FK کلید خارجی، UK کلید یکتا و optional نشان‌دهنده ویژگی اختیاری است. شناسه‌ها و نوع داده‌ها در سطح منطقی هستند و نوع فیزیکی آن‌ها در مرحله انتخاب فناوری مشخص می‌شود.

نسخه تصویری خوانا: [P1-08-initial-erd.png](./P1-08-initial-erd.png)

کد نمودار نیز برای ویرایش و نمایش مستقیم در GitHub در ادامه آمده است.

```mermaid
erDiagram
    USER_ACCOUNT ||..o{ COURSE : teaches
    COURSE ||..o{ ENROLLMENT : has
    USER_ACCOUNT ||..o{ ENROLLMENT : joins
    ENROLLMENT ||..|{ ENROLLMENT_EVENT : history
    USER_ACCOUNT |o..o{ ENROLLMENT_EVENT : actor
    COURSE ||..o{ SECTION : contains
    SECTION ||..o{ EDUCATIONAL_FILE : materials
    COURSE ||..o{ ASSIGNMENT : has
    ASSIGNMENT ||--o{ ASSIGNMENT_FORMAT : permits
    FILE_FORMAT ||--o{ ASSIGNMENT_FORMAT : selected
    ASSIGNMENT ||..o{ SUBMISSION : receives
    ENROLLMENT ||..o{ SUBMISSION : submits
    SUBMISSION ||..o{ SUBMISSION_FILE : attachments
    FILE_FORMAT ||..o{ SUBMISSION_FILE : types
    ASSIGNMENT ||..o{ ASSIGNMENT_GRADE : scores
    ENROLLMENT ||..o{ ASSIGNMENT_GRADE : earns
    ENROLLMENT ||--o| FINAL_GRADE : final_result
    COURSE ||..o{ ANNOUNCEMENT : announces
    USER_ACCOUNT ||..o{ NOTIFICATION : recipient
    COURSE ||..o{ NOTIFICATION : context
    ENROLLMENT |o..o{ NOTIFICATION : enrollment_event
    ASSIGNMENT_GRADE |o..o{ NOTIFICATION : grade_event
    ANNOUNCEMENT |o..o{ NOTIFICATION : announcement_event
    USER_ACCOUNT {
        id user_id PK
        string email UK
        string password_hash
        string display_name
        string avatar_key "optional"
        text bio "optional"
        enum system_role
        boolean is_active
        datetime created_at
    }
    COURSE {
        id course_id PK
        id teacher_id FK
        string title
        text description
        enum enrollment_mode
        enum status
        datetime created_at
        datetime closed_at "optional"
    }
    ENROLLMENT {
        id enrollment_id PK
        id course_id FK
        id user_id FK
        enum status
        datetime created_at
        datetime updated_at
    }
    ENROLLMENT_EVENT {
        id event_id PK
        id enrollment_id FK
        id actor_user_id FK "optional"
        enum from_status "optional"
        enum to_status
        datetime occurred_at
    }
    SECTION {
        id section_id PK
        id course_id FK
        string title
        text body
        int position
        enum visibility_state
        datetime scheduled_at "optional"
        datetime published_at "optional"
    }
    EDUCATIONAL_FILE {
        id educational_file_id PK
        id section_id FK
        string file_name
        string storage_key
        string mime_type
        long size_bytes
    }
    ASSIGNMENT {
        id assignment_id PK
        id course_id FK
        string title
        text description
        datetime deadline
        decimal max_grade
        int max_files
        enum publication_state
        datetime scheduled_at "optional"
        datetime published_at "optional"
    }
    FILE_FORMAT {
        id format_id PK
        string extension UK
        string mime_type
    }
    ASSIGNMENT_FORMAT {
        id assignment_id PK, FK
        id format_id PK, FK
    }
    SUBMISSION {
        id submission_id PK
        id assignment_id FK
        id enrollment_id FK
        text answer_text "optional"
        int revision_no
        datetime first_received_at
        datetime received_at
    }
    SUBMISSION_FILE {
        id submission_file_id PK
        id submission_id FK
        id format_id FK
        string file_name
        string storage_key
        long size_bytes
    }
    ASSIGNMENT_GRADE {
        id grade_id PK
        id assignment_id FK
        id enrollment_id FK
        decimal score
        text feedback "optional"
        enum grade_origin
        int graded_revision_no "optional"
        boolean needs_review
        datetime graded_at
    }
    FINAL_GRADE {
        id enrollment_id PK, FK
        decimal score
        datetime graded_at
    }
    ANNOUNCEMENT {
        id announcement_id PK
        id course_id FK
        text body
        datetime created_at
    }
    NOTIFICATION {
        id notification_id PK
        id recipient_user_id FK
        id course_id FK
        id enrollment_id FK "optional"
        id grade_id FK "optional"
        id announcement_id FK "optional"
        enum kind
        string aggregation_key "optional"
        datetime created_at
        datetime updated_at
        datetime read_at "optional"
    }
```

## ۳. فرهنگ داده (Data Dictionary)

### ۳.۱. حساب کاربران، درس و عضویت

| موجودیت | ویژگی‌های کلیدی و معنا |
|---|---|
| USER_ACCOUNT | user_id شناسه؛ email ایمیل یکتا و غیرقابل نمایش به سایر کاربران؛ password_hash مقدار هش گذرواژه؛ display_name نام؛ avatar_key مرجع تصویر؛ bio معرفی؛ system_role نقش؛ is_active وضعیت فعال؛ created_at زمان ایجاد حساب. |
| COURSE | course_id شناسه درس؛ teacher_id مرجع حساب مالک درس؛ title عنوان؛ description توضیح؛ enrollment_mode روش عضویت؛ status وضعیت باز/بسته؛ created_at زمان ایجاد؛ closed_at زمان بسته شدن در صورت وجود. |
| ENROLLMENT | enrollment_id شناسه پایدار ارتباط کاربر و درس؛ course_id و user_id مراجع درس و کاربر؛ status وضعیت فعلی عضویت؛ created_at زمان اولین ایجاد؛ updated_at آخرین تغییر وضعیت. |
| ENROLLMENT_EVENT | event_id شناسه رخداد عضویت؛ enrollment_id مرجع رکورد عضویت؛ actor_user_id مرجع عامل تغییر (اختیاری برای رویداد خودکار)؛ from_status و to_status وضعیت پیشین و جدید؛ occurred_at زمان تغییر. |

طرح پیشنهادی نقش‌ها: system_role یکی از STUDENT، TEACHER و ADMIN است و هنگام ثبت‌نام STUDENT است. مدرس همچنان می‌تواند از طریق ENROLLMENT در درس دیگر دانشجو باشد. بنابراین نقش سراسری از عضویت درس جدا است. لغو نقش تدریس یا غیرفعال‌سازی حساب، شناسه کاربر و مالکیت درس را تغییر یا حذف نمی‌کند.

### ۳.۲. محتوای درس

| موجودیت | ویژگی‌های کلیدی و معنا |
|---|---|
| SECTION | section_id شناسه بخش؛ course_id درس؛ title عنوان؛ body متن آموزشی؛ position ترتیب در درس؛ visibility_state وضعیت دسترسی؛ scheduled_at زمان انتشار برنامه‌ریزی‌شده؛ published_at زمان انتشار واقعی. |
| EDUCATIONAL_FILE | educational_file_id شناسه؛ section_id بخش مرتبط؛ file_name نام؛ storage_key مرجع ذخیره فایل؛ mime_type نوع فایل؛ size_bytes حجم برحسب بایت. |

فایل آموزشی و فایل پاسخ در دو موجودیت مستقل‌اند تا محدودیت ۰ تا ۱۰ فایل و ۵۰ مگابایت که مخصوص پاسخ تکلیف است، به فایل آموزشی تسری پیدا نکند. انتخاب روش ذخیره فایل یا پوشه واقعی از موضوعات معماری است.

### ۳.۳. تکلیف، پاسخ و فرمت فایل

| موجودیت | ویژگی‌های کلیدی و معنا |
|---|---|
| ASSIGNMENT | assignment_id شناسه تکلیف؛ course_id درس؛ title و description؛ deadline مهلت تحویل؛ max_grade سقف نمره (پیش‌فرض ۱۰۰)؛ max_files تعداد مجاز؛ publication_state وضعیت انتشار؛ scheduled_at زمان برنامه‌ریزی؛ published_at زمان انتشار واقعی. |
| FILE_FORMAT | format_id شناسه؛ extension پسوند شناخته‌شده یکتا؛ mime_type نوع محتوا. این جدول فهرست مجاز سیستم را نگه می‌دارد. |
| ASSIGNMENT_FORMAT | زوج assignment_id و format_id به‌عنوان کلید اصلی مرکب؛ فرمت‌های مجاز هر تکلیف. |
| SUBMISSION | submission_id شناسه پاسخ جاری؛ assignment_id تکلیف؛ enrollment_id عضویت دانشجو؛ answer_text متن اختیاری؛ revision_no شمارنده نسخه پاسخ؛ first_received_at زمان اولین دریافت معتبر و received_at زمان دریافت آخرین نسخه معتبر توسط سرور. |
| SUBMISSION_FILE | submission_file_id شناسه؛ submission_id پاسخ؛ format_id فرمت؛ file_name نام؛ storage_key مرجع فایل؛ size_bytes حجم فایل. |

دانشجو در هر تکلیف حداکثر یک پاسخ جاری دارد. هر پاسخ می‌تواند صفر تا تعداد مجاز فایل داشته باشد. تغییر پاسخ معتبر شمارنده revision_no را افزایش می‌دهد. نگهداری تاریخچه کامل نسخه‌های فایل و متن الزام تأییدشده نیست؛ در مدل اولیه فقط نسخه جاری و شماره نسخه‌ای که نمره بر آن ثبت شده، مشخص می‌شود.

### ۳.۴. نمرات

| موجودیت | ویژگی‌های کلیدی و معنا |
|---|---|
| ASSIGNMENT_GRADE | grade_id شناسه نمره؛ assignment_id تکلیف؛ enrollment_id عضویت دانشجو؛ score نمره؛ feedback بازخورد؛ grade_origin منشأ نمره (ASSESSED یا NO_SUBMISSION)؛ graded_revision_no شماره نسخه تصحیح‌شده (اختیاری در نبود پاسخ)؛ needs_review وضعیت نیازمند بازبینی؛ graded_at زمان آخرین ثبت یا بازبینی نمره. |
| FINAL_GRADE | enrollment_id کلید اصلی و خارجی؛ score نمره نهایی از ۲۰؛ graded_at زمان ثبت یا تغییر آن. |

**دلیل جدا بودن نمره از پاسخ:** کلید منطقی نمره زوج تکلیف و عضویت است، نه شناسه پاسخ. در نتیجه ثبت نمره برای دانشجویی که هیچ پاسخی ندارد ممکن است. ارتباط اختیاری نمره با پاسخ بر مبنای زوج مشترک assignment_id و enrollment_id به دست می‌آید؛ نمره FK اجباری به SUBMISSION ندارد. نمره حاصل از عدم ارسال با grade_origin=NO_SUBMISSION و score=0 از صفر حاصل از تصحیح متمایز است.

### ۳.۵. اعلان درسی و اطلاع‌رسانی

| موجودیت | ویژگی‌های کلیدی و معنا |
|---|---|
| ANNOUNCEMENT | announcement_id شناسه اعلان درسی؛ course_id درس؛ body متن؛ created_at زمان انتشار. |
| NOTIFICATION | notification_id شناسه اطلاع‌رسانی کاربر؛ recipient_user_id گیرنده؛ course_id درس؛ enrollment_id یا grade_id یا announcement_id مرجع اختیاری رویداد؛ kind نوع اطلاع‌رسانی؛ aggregation_key کلید پیشنهادی تجمیع؛ created_at اولین ثبت؛ updated_at آخرین تغییر؛ read_at زمان مشاهده. |

ANNOUNCEMENT محتوایی است که مدرس برای درس می‌گذارد، درحالی‌که NOTIFICATION اطلاع‌رسانی مخصوص یک گیرنده است. با جدا بودن این دو، امکان ذخیره اطلاع‌رسانی برای پذیرش عضویت، درخواست بازبینی و تغییر نمره فراهم می‌شود. در مدل اولیه، بسته به kind فقط یک مرجع رویداد از بین سه FK اختیاری انتخاب می‌شود؛ جزئیات انواع و نحوه تجمیع با P1-10 هماهنگ می‌شود.

## ۴. روابط، کاردینالیتی و کلیدهای خارجی

در جدول زیر «تعداد والد برای هر فرزند» بیان می‌کند هر رکورد فرزند به چند رکورد والد وابسته است و «تعداد فرزند برای هر والد» تعداد رکوردهای فرزند قابل ارتباط را بیان می‌کند.
| والد | فرزند و FK | والد برای هر فرزند | فرزند برای هر والد |
|---|---|---|---|
| USER_ACCOUNT | COURSE.teacher_id | 1 | 0..N |
| COURSE | ENROLLMENT.course_id | 1 | 0..N |
| USER_ACCOUNT | ENROLLMENT.user_id | 1 | 0..N |
| ENROLLMENT | ENROLLMENT_EVENT.enrollment_id | 1 | 1..N |
| USER_ACCOUNT | ENROLLMENT_EVENT.actor_user_id | 0..1 | 0..N |
| COURSE | SECTION.course_id | 1 | 0..N |
| SECTION | EDUCATIONAL_FILE.section_id | 1 | 0..N |
| COURSE | ASSIGNMENT.course_id | 1 | 0..N |
| ASSIGNMENT | ASSIGNMENT_FORMAT.assignment_id | 1 | 0..N |
| FILE_FORMAT | ASSIGNMENT_FORMAT.format_id | 1 | 0..N |
| ASSIGNMENT | SUBMISSION.assignment_id | 1 | 0..N |
| ENROLLMENT | SUBMISSION.enrollment_id | 1 | 0..N |
| SUBMISSION | SUBMISSION_FILE.submission_id | 1 | 0..N |
| FILE_FORMAT | SUBMISSION_FILE.format_id | 1 | 0..N |
| ASSIGNMENT | ASSIGNMENT_GRADE.assignment_id | 1 | 0..N |
| ENROLLMENT | ASSIGNMENT_GRADE.enrollment_id | 1 | 0..N |
| ENROLLMENT | FINAL_GRADE.enrollment_id | 1 | 0..1 |
| COURSE | ANNOUNCEMENT.course_id | 1 | 0..N |
| USER_ACCOUNT | NOTIFICATION.recipient_user_id | 1 | 0..N |
| COURSE | NOTIFICATION.course_id | 1 | 0..N |
| ENROLLMENT | NOTIFICATION.enrollment_id | 0..1 | 0..N |
| ASSIGNMENT_GRADE | NOTIFICATION.grade_id | 0..1 | 0..N |
| ANNOUNCEMENT | NOTIFICATION.announcement_id | 0..1 | 0..N |

نکته: 0..N به معنی تعداد نامحدود در سطح کاردینالیتی رابطه است، نه نبود محدودیت کسب‌وکار. برای مثال، SUBMISSION_FILE نسبت به SUBMISSION رابطه یک‌به‌چند دارد ولی سقف واقعی تابع max_files و سقف ۱۰ است.

## ۵. محدودیت‌های اصلی و قواعد یکپارچگی

| شناسه | قاعده منطقی |
|---|---|
| C-01 | email یکتا؛ پروفایل قابل مشاهده برای افراد مجاز، اما ایمیل و هش گذرواژه خصوصی‌اند. حساب غیرفعال نمی‌تواند دسترسی معتبر داشته باشد و درخواست بعدی به سرور باید وضعیت حساب را کنترل کند. |
| C-02 | COURSE.teacher_id به حساب مالک موجود اشاره می‌کند. شرط نقش TEACHER و فعال بودن هنگام مدیریت کنترل می‌شود؛ لغو نقش، FK درس‌های قبلی را نامعتبر نمی‌کند و مدیریت آن‌ها فقط خواندنی است. |
| C-03 | UNIQUE(course_id, user_id) در ENROLLMENT؛ هر کاربر برای هر درس یک رکورد پایدار دارد. وضعیت ENROLLMENT با آخرین ENROLLMENT_EVENT سازگار است و تغییر وضعیت همراه ثبت رخداد انجام می‌شود. |
| C-04 | روش عضویت آزاد یا تأییدی است؛ تغییر از تأییدی به آزاد در درس باز، درخواست‌های PENDING را به ACTIVE تبدیل و برای افراد اطلاع‌رسانی می‌کند. ورود جدید در درس بسته مجاز نیست. |
| C-05 | ترک درس یا حذف عضو باعث حذف رکورد عضویت، پاسخ‌ها، نمرات و تاریخچه نمی‌شود. دسترسی به محتوای درس قطع می‌شود، اما نمرات قبلی شخص مطابق قواعد دسترسی همچنان قابل مشاهده‌اند. |
| C-06 | position در هر درس ترتیب بخش‌ها را تعیین می‌کند (پیشنهاد: UNIQUE(course_id, position)). تغییر محتوای درس، اعلان تازه و تغییر مهلت در درس بسته ممنوع است. |
| C-07 | max_files عدد صحیح بین ۰ تا ۱۰ است. ASSIGNMENT_FORMAT کلید مرکب assignment_id و format_id دارد و فرمت تکراری مجاز نیست. |
| C-08 | UNIQUE(assignment_id, enrollment_id) در SUBMISSION و ASSIGNMENT_GRADE؛ درس assignment_id باید با درس enrollment_id یکسان باشد. این شرط بین موجودیت‌ها کنترل می‌شود. نمره/پاسخ تنها برای فردی که عضویت معتبر فعلی یا سابق دارد نگه داشته می‌شود. |
| C-09 | هر فایل پاسخ دارای فرمت مجاز همان تکلیف و حجم معتبر است؛ تعداد فایل‌های نسخه جاری از max_files بیشتر نیست و مجموع حجم حداکثر ۵۰ مگابایت است. با تعداد صفر، هیچ فایل پاسخی پذیرفته نمی‌شود. |
| C-10 | زمان دریافت کامل پاسخ توسط سرور، نه ساعت دستگاه یا شروع بارگذاری، معیار مهلت است. ثبت و اصلاح پاسخ فقط برای عضو فعال، حساب فعال، درس باز و تکلیف قابل مشاهده قبل از مهلت مجاز است. |
| C-11 | ثبت یا اصلاح پاسخ و تغییر فایل‌های آن باید یکپارچه باشد (پیشنهاد طراحی: تراکنش داده و جایگزینی تنها پس از اعتبارسنجی). در صورت خطا، آخرین پاسخ معتبر حفظ شود. |
| C-12 | سقف پیش‌فرض نمره تکلیف ۱۰۰ و قابل تغییر است. محدوده نمره هر تکلیف از صفر تا سقف تعیین‌شده در نظر گرفته می‌شود. در صورت نبود پاسخ، ثبت صفر با grade_origin=NO_SUBMISSION ممکن است. |
| C-13 | پس از اصلاح معتبر پاسخ نمره‌دار، score و feedback قبلی حفظ می‌شوند؛ revision_no پاسخ افزایش می‌یابد، needs_review فعال و اعلان بازبینی مدرس ایجاد می‌شود؛ graded_revision_no تا بازبینی جدید ثابت می‌ماند. |
| C-14 | با ثبت نمره و بازبینی پاسخ جدید توسط مدرس، نمره و graded_revision_no به‌روز و needs_review غیرفعال می‌شود. ویرایش نمره برخلاف تغییر محتوا، در درس بسته برای مدرس مجاز امکان‌پذیر است. |
| C-15 | FINAL_GRADE حداکثر یک ردیف برای هر عضویت دارد و score از صفر تا ۲۰ است؛ فرمول تبدیل نمرات تکلیف به نمره نهایی هنوز مشخص نشده است. |
| C-16 | در حالت HIDDEN، فایل و متن بخش حذف نمی‌شوند. پنهان‌سازی بعد از زمان‌بندی، زمان‌بندی فعال را لغو می‌کند؛ تعیین زمان انتشار بعد از مخفی‌سازی، بخش را به SCHEDULED می‌برد. هر دو حالت پیام هشدار دارند. |
| C-17 | بخش یا تکلیف زمان‌دار پیش از انتشار برای دانشجو قابل مشاهده نیست؛ رسیدن موعد در درس بسته انتشار جدید ایجاد نمی‌کند. انتشار در درس باز مستقل از آنلاین بودن مدرس است. |
| C-18 | اطلاع‌رسانی برای گیرنده مجاز و در محدوده همان درس ذخیره می‌شود. مرجع رویداد و گیرنده باید با نوع رویداد و درس سازگار باشند. اعلان‌های آفلاین باقی می‌مانند. |
| C-19 | برای قابلیت امتیازی، اطلاعات جدید کاربران واردشده بدون Refresh دستی حداکثر در ۷ ثانیه نمایش داده شوند. برای چند تغییر نمره در بازه تجمیع، آخرین نمره و تنها یک اطلاع‌رسانی نمایش داده می‌شود. aggregation_key و updated_at داده‌های لازم برای این طراحی را فراهم می‌کنند؛ الگوریتم دقیق در P1-10/معماری تعیین می‌شود. |
| C-20 | جست‌وجو فقط روی عنوان درس‌ها و عنوان تکالیف و متن اعلان‌های مجاز صورت می‌گیرد. فیلتر عضویت، وضعیت حساب و دسترسی به محتوای منتشرشده باید پیش از ارائه نتیجه اعمال شود؛ برای جست‌وجو جدول مستقل لازم نیست. |

**محدوده اجرای قیود:** یکتایی و مراجع خارجی با پایگاه داده قابل تضمین‌اند. کنترل نقش و عضویت، زمان دریافت، سقف مجموع حجم، انتشار و تحویل اعلان از قواعد کسب‌وکار و نیازمند کنترل سرویس نیز هستند. ایجاد ERD به‌تنهایی تضمین‌کننده اجرای این رفتارها نیست.

## ۶. چرخه وضعیت و چند سناریوی مرزی

### عضویت

وضعیت‌های پیشنهادی ENROLLMENT عبارت‌اند از PENDING، ACTIVE، REJECTED، REMOVED و LEFT. در عضویت آزادِ درس باز، وضعیت اولیه ACTIVE است. در نوع تأییدی وضعیت اولیه PENDING است و سپس به ACTIVE یا REJECTED تغییر می‌کند. عضو فعال در صورت خروج داوطلبانه LEFT و در صورت حذف توسط مدرس REMOVED می‌شود. درخواست مجدد پس از رد یا خروج با استفاده از همان شناسه عضویت و ثبت رخداد جدید قابل انجام است. حد دقیق جلوگیری از اسپم هنوز تعیین نشده؛ occurred_at در تاریخچه امکان اعمال این قاعده را فراهم می‌کند.

### پاسخ و نمره

| سناریو | داده و رفتار مورد انتظار |
|---|---|
| دانشجو پاسخی نفرستاده و مدرس صفر ثبت می‌کند. | رکورد ASSIGNMENT_GRADE با score=0 و grade_origin=NO_SUBMISSION وجود دارد؛ SUBMISSION وجود ندارد. |
| دانشجو پس از تصحیح، پاسخ معتبر را به‌موقع عوض می‌کند. | شماره نسخه پاسخ افزایش می‌یابد، نمره قبلی از بین نمی‌رود، needs_review=true و اعلان برای مدرس ثبت می‌شود. |
| دانشجو برای بار دوم تلاش می‌کند پاسخ جداگانه بسازد. | یکتایی زوج تکلیف و عضویت پاسخ جاری دوم را منع می‌کند؛ عملیات مجاز، اصلاح پاسخ جاری است. |
| پاسخ شامل بیش از تعداد مجاز یا مجموع بیش از ۵۰ مگابایت است. | ثبت نسخه نامعتبر رد می‌شود؛ داده معتبر قبلی حفظ می‌شود (پیشنهاد اجرایی). |
| کاربر از درس خارج و دوباره عضو می‌شود. | شناسه ENROLLMENT ثابت می‌ماند؛ تاریخچه وضعیت جدید ثبت می‌شود؛ سوابق قبلی پاک نمی‌شوند. |
| درس بسته است اما موعد انتشار فرا می‌رسد. | انتشار جدید انجام نمی‌شود؛ محتوا و اعلان‌های قبلی و نمرات مطابق مجوز باقی می‌مانند. |

## ۷. موارد باز برای هماهنگی با گروه

این مدل پیش‌نویس است و موارد زیر نباید به‌عنوان پاسخ قطعی ذی‌نفع در نظر گرفته شوند:

1. دریافت نیازمندی‌های داده‌ای تکمیلی و مستندهای کارت‌های ۱، ۲، ۴، ۵، ۶، ۷، ۹ و ۱۰ و تأیید مدل با مسئولان آن‌ها.
2. امکان فعال‌سازی مجدد حساب یا بازکردن مجدد درس پس از بسته شدن.
3. فهرست دقیق فرمت‌های فایل، نحوه محاسبه ۵۰ مگابایت و شرایط دقیق لحظه برابری زمان با مهلت.
4. زمان/سقف ارسال درخواست عضویت مجدد برای جلوگیری از اسپم.
5. روش محاسبه نمره نهایی و رفتار تغییر سقف نمره تکلیف پس از نمره‌دهی.
6. وضعیت صفر عدم ارسال در صورت ارسال پاسخ معتبر بعد از ثبت آن ولی پیش از پایان مهلت.
7. سیاست دقیق بازه تجمیع تغییر نمره، مدیریت نشست و سازوکار به‌روزرسانی با حداکثر تأخیر ۷ ثانیه؛ در معماری و P1-10 هماهنگ شوند.
8. تعیین کلیدهای فیزیکی، ایندکس‌ها، سیاست حذف داده و قیود اجرایی کامل در کارت P1-18. شرط حفظ سوابق تأیید شده است؛ جزئیات اجرا هنوز تصمیم طراحی است.

## ۸. ردیابی چک‌لیست کارت P1-08

| ردیف | موضوع کارت | محل پوشش / وضعیت |
|---|---|---|
| ۱ | دریافت نیازمندی‌های داده‌ای اعضا | بخش ۱ و ۷؛ توضیحات کارت‌ها استخراج شده، تأیید مستقیم و دریافت مستندهای سایر اعضا باقی مانده است. |
| ۲ | شناسایی موجودیت‌های اصلی | بخش ۲ و ۳؛ ۱۵ موجودیت |
| ۳ | تعیین ویژگی‌های موجودیت‌ها | بخش ۲ و ۳؛ فرهنگ داده |
| ۴ | مشخص کردن روابط و کاردینالیتی | بخش ۲ و ۴؛ ۲۳ رابطه |
| ۵ | کاربران، نقش و وضعیت حساب | بخش ۳.۱؛ C-01 و C-02 |
| ۶ | درس و وضعیت عضویت | بخش ۳.۱، C-03 تا C-05 و بخش ۶ |
| ۷ | محتوا، بخش و فایل آموزشی | بخش ۳.۲ و C-06 |
| ۸ | تکلیف و محدودیت فایل | بخش ۳.۳ و C-07 تا C-10 |
| ۹ | چند فایل برای پاسخ | SUBMISSION_FILE، بخش ۳.۳ و C-09 |
| ۱۰ | نمره تکلیف و نمره نهایی | بخش ۳.۴ و C-12 تا C-15 |
| ۱۱ | ثبت صفر بدون پاسخ | بخش ۳.۴ و ۶ |
| ۱۲ | نیاز به بازبینی نمره | needs_review، graded_revision_no و C-13/C-14 |
| ۱۳ | اعلان‌ها و زمان انتشار | بخش ۳.۲، ۳.۳، ۳.۵ و C-16 تا C-19 |
| ۱۴ | یکپارچگی داده‌های پاسخ تکلیف | C-08 تا C-11 و بخش ۶ |
| ۱۵ | رسم و ثبت نسخه اولیه در مخزن | نمودار و مستند حاضر تهیه شده‌اند؛ ثبت واقعی در GitHub و سپس بازبینی لازم است. |

## ۹. منابع و وابستگی‌ها

- صورت پروژه درس تحلیل و طراحی سیستم‌ها، پاییز ۱۴۰۵، فایل SD-Project-F2026.pdf، صفحات ۳ تا ۶.
- پاسخ‌های ذی‌نفع گروه ۵ در تاریخ ۳ دی ۱۴۰۵، پرسش‌های ۱ تا ۱۳.
- [مستند P1-03](./P1-03-assignment-requirements.md).
- [P1-01](https://github.com/AyehSaberi84/SD-LMS-Group5/issues/1)، [P1-02](https://github.com/AyehSaberi84/SD-LMS-Group5/issues/2)، [P1-04](https://github.com/AyehSaberi84/SD-LMS-Group5/issues/4)، [P1-05](https://github.com/AyehSaberi84/SD-LMS-Group5/issues/5)، [P1-06](https://github.com/AyehSaberi84/SD-LMS-Group5/issues/6)، [P1-07](https://github.com/AyehSaberi84/SD-LMS-Group5/issues/7)، [P1-09](https://github.com/AyehSaberi84/SD-LMS-Group5/issues/9)، [P1-10](https://github.com/AyehSaberi84/SD-LMS-Group5/issues/10).
- [P1-18](https://github.com/AyehSaberi84/SD-LMS-Group5/issues/18) برای نهایی‌سازی قیود و مدل پس از بازبینی.
