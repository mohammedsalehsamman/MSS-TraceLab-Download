# MSS TraceLab

**Follow every request. Understand every delay.** One request passes through several of your services, and it is slow? TraceLab receives OpenTelemetry data from the programs on your computer and shows where the time went, what failed and which data proves it.

![TraceLab opens a slow order and finds the step in the payment service that took 910 of 930 milliseconds](images/demo.gif)

[![Download for Windows](images/download.svg)](../../releases/latest)

Windows 11, 64-bit · Free · Works offline · English and Arabic · [Report a problem](#report-a-problem) · [العربية بالأسفل](#العربية)

## What it does

- **Shows where the time went.** Every step of a request is a bar on one time axis, with its own time, its details and its logs.
- **Draws your services.** The service map shows who calls whom, how often it fails and how long it takes. It is built only from data that your programs sent.
- **Points out problems.** 14 fixed rules find errors, slow steps, repeated database calls and more. Each finding opens the exact data behind it.
- **Compares before and after.** Record one session before a change and one after it, and see what became faster or slower.
- **Keeps logs and metrics together.** Jump from a log line to the step that wrote it, and back.

## Install

Download the file that ends in `Setup.exe` and open it. You don't need administrator rights, an account, or a separate .NET download.

**Windows may show a blue “Windows protected your PC” screen.** The file is not digitally signed yet, so Windows doesn't recognize the publisher. Download TraceLab only from this page and [check the file](#check-your-download). If it matches, choose **More info**, then **Run anyway**.

## Try the demo

1. Open **Demo Lab** and choose **Start demo**. Four small example programs start on your computer and send real data.
2. Under **Slow payment**, choose **Send request**.
3. Choose **Open trace** next to the new request. The step `authorize card (mock)` in the service `payment` took most of the time.

## Use it with your own program

1. Under **Projects & Sessions**, create a project and choose **Start capture**.
2. Open **Instrumentation**, select your framework and follow the steps. TraceLab changes nothing in your project.
3. Send a request to your program. It appears in the **Trace Explorer**.

If your program already uses OpenTelemetry, these lines in the PowerShell window that starts it are usually enough:

```powershell
$env:OTEL_SERVICE_NAME = "my-service"
$env:OTEL_EXPORTER_OTLP_PROTOCOL = "http/protobuf"
$env:OTEL_EXPORTER_OTLP_ENDPOINT = "http://127.0.0.1:4318"
```

Choose **Stop capture** when you are done. The data stays. Closing the window closes TraceLab completely, and it asks first if a capture is running.

## Screenshots

| Waterfall | Service map |
|---|---|
| ![All steps of a slow order on one time axis](images/waterfall.png) | ![Services with their calls, errors and durations](images/service-map.png) |
| **Findings** | **Compare sessions** |
| ![A finding with the data behind it and what to check next](images/findings.png) | ![The same request before and after a change](images/compare.png) |

## Which programs it works with

| Program | Support |
|---|---|
| ASP.NET Core | ✅ Guide in the app, tested |
| Node.js with Express, Next.js | ✅ Guide in the app, tested |
| Python with FastAPI or Django | ✅ Guide in the app, tested |
| PHP with Laravel | ⚠️ Guide in the app, not tested yet |
| Other programs with OpenTelemetry | ✅ If they send OTLP as HTTP with protobuf. For gRPC, turn it on in the project first. |
| Programs that send OTLP as JSON | ❌ No |

Two kinds of metrics are not supported: exponential histograms and summaries.

**This is the first version.** It was tested on Windows 11 with example programs. If something doesn't work with yours, please [report it](#report-a-problem).

## Privacy

- TraceLab needs no account and sends no usage data. It receives data only from programs on your computer, and only while a capture runs.
- It hides known forms of passwords, tokens and cookies before it saves anything. It can't recognize every secret, so read an export before you share it.
- It stores its data in `%LOCALAPPDATA%\MSS\TraceLab`. The data is not encrypted, so anyone who can use your Windows account can read it.
- It deletes data after 14 days by default. You can change this under **Data & Settings**.

## Check your download

Open PowerShell in your download folder and run:

```powershell
Get-FileHash .\MSS-TraceLab-*-Setup.exe
```

The value under **Hash** must match the SHA-256 value on the [release page](../../releases/latest). If it doesn't, delete the file and download it again.

## Report a problem

[Open a new issue](../../issues/new) and tell us which framework you used, what you clicked and the message TraceLab showed. You need a free GitHub account. Issues are public, so don't include passwords, private data or exported sessions.

## Uninstall

Open Windows **Settings → Apps → Installed apps**, find MSS TraceLab and choose **Uninstall**. It asks whether to remove your TraceLab data too. Your projects are never touched.

## License

TraceLab is free to use at home and at work. You may not copy it for others, upload it elsewhere, sell it or change it without written permission. To share it, send people the link to this page. The full terms are in the [license](LICENSE).

---

<div dir="rtl">

## العربية

**تتبّع كل طلب. وافهم كل تأخير.** طلب واحد يمر على عدة خدمات في مشروعك، وهو بطيء؟ يستقبل TraceLab بيانات OpenTelemetry من البرامج التي تعمل على جهازك، ويبيّن لك أين ذهب الوقت، وما الذي فشل، والبيانات التي تثبت ذلك.

[![تحميل لويندوز](images/download-ar.svg)](../../releases/latest)

ويندوز 11 (64 بت) · مجاني · يعمل بدون إنترنت · بالعربية والإنجليزية · [الإبلاغ عن مشكلة](#الإبلاغ-عن-مشكلة)

![خطوات طلب بطيء على محور زمني واحد بالعربية](images/waterfall-ar.png)

### ماذا يفعل؟

- **يبيّن أين ذهب الوقت.** كل خطوة في الطلب شريط على محور زمني واحد، مع وقتها الخاص وتفاصيلها وسجلاتها.
- **يرسم خدماتك.** توضّح خريطة الخدمات من يستدعي من، وكم مرة يفشل الاستدعاء، وكم يستغرق. تُبنى الخريطة فقط من البيانات التي أرسلتها برامجك.
- **يدلّك على المشاكل.** 14 قاعدة ثابتة تكشف الأخطاء والخطوات البطيئة وتكرار طلبات قاعدة البيانات وغيرها. كل نتيجة تفتح لك البيانات التي بُنيت عليها.
- **يقارن قبل وبعد.** سجّل جلسة قبل التعديل وجلسة بعده، وشاهد ما الذي صار أسرع أو أبطأ.
- **يجمع السجلات والمقاييس.** انتقل من سطر في السجل إلى الخطوة التي كتبته، وبالعكس.

### التثبيت

حمّل الملف الذي ينتهي اسمه بـ <span dir="ltr">`Setup.exe`</span> وافتحه. لا تحتاج إلى صلاحيات المسؤول ولا إلى حساب ولا إلى تحميل ‎.NET بشكل منفصل.

**قد يعرض ويندوز شاشة زرقاء بعنوان “Windows protected your PC”.** السبب أن الملف غير موقّع رقميًا بعد، فلا يتعرّف ويندوز على الناشر. حمّل البرنامج من هذه الصفحة فقط و[تحقّق من الملف](#التحقق-من-الملف). إذا تطابق، اختر **More info** ثم **Run anyway**.

### جرّب المثال

1. افتح **المختبر التجريبي** واختر **بدء العرض التجريبي**. تعمل أربعة برامج صغيرة على جهازك وترسل بيانات حقيقية.
2. تحت **دفع بطيء** اختر **إرسال طلب**.
3. اختر **فتح التتبّع** بجانب الطلب الجديد. ستجد أن الخطوة <span dir="ltr">`authorize card (mock)`</span> في الخدمة <span dir="ltr">`payment`</span> أخذت معظم الوقت.

### الاستخدام مع برنامجك

1. في **المشاريع والجلسات** أنشئ مشروعًا واختر **بدء الالتقاط**.
2. افتح **إعداد القياس** واختر إطار العمل واتبع الخطوات. لا يغيّر TraceLab شيئًا في مشروعك.
3. أرسل طلبًا إلى برنامجك، فيظهر في **مستكشف التتبّعات**.

إذا كان برنامجك يستخدم OpenTelemetry من قبل، تكفي غالبًا هذه الأسطر في نافذة PowerShell التي تشغّله منها:

</div>

```powershell
$env:OTEL_SERVICE_NAME = "my-service"
$env:OTEL_EXPORTER_OTLP_PROTOCOL = "http/protobuf"
$env:OTEL_EXPORTER_OTLP_ENDPOINT = "http://127.0.0.1:4318"
```

<div dir="rtl">

عندما تنتهي اختر **إيقاف الالتقاط**، وتبقى البيانات محفوظة. إغلاق النافذة يغلق البرنامج نهائيًا، ويسألك أولًا إذا كان الالتقاط يعمل.

### البرامج المدعومة

| البرنامج | الدعم |
|---|---|
| ASP.NET Core | ✅ له دليل داخل البرنامج، ومُجرَّب |
| Node.js مع Express، و Next.js | ✅ له دليل داخل البرنامج، ومُجرَّب |
| Python مع FastAPI أو Django | ✅ له دليل داخل البرنامج، ومُجرَّب |
| PHP مع Laravel | ⚠️ له دليل داخل البرنامج، ولم يُجرَّب بعد |
| برامج أخرى تستخدم OpenTelemetry | ✅ إذا كانت ترسل OTLP عبر HTTP بصيغة protobuf. أما gRPC ففعّله أولًا في المشروع. |
| برامج ترسل OTLP بصيغة JSON | ❌ لا |

هناك نوعان من المقاييس غير مدعومين: exponential histograms و summaries.

**هذا هو الإصدار الأول.** اختُبر على ويندوز 11 مع برامج تجريبية. إذا لم يعمل مع برنامجك، فنرجو [الإبلاغ عن ذلك](#الإبلاغ-عن-مشكلة).

### الخصوصية

- لا يحتاج البرنامج إلى حساب ولا يرسل بيانات استخدام. يستقبل البيانات من البرامج التي على جهازك فقط، وأثناء الالتقاط فقط.
- يخفي الأشكال المعروفة من كلمات المرور والرموز السرية وملفات تعريف الارتباط قبل أن يحفظ أي شيء. لا يمكنه التعرّف على كل الأسرار، فاقرأ الملف المصدَّر قبل مشاركته.
- يحفظ بياناته في <span dir="ltr">`%LOCALAPPDATA%\MSS\TraceLab`</span>. البيانات غير مشفّرة، فيستطيع قراءتها كل من يستخدم حسابك في ويندوز.
- يحذف البيانات بعد 14 يومًا تلقائيًا. يمكنك تغيير ذلك من **البيانات والإعدادات**.

### التحقق من الملف

افتح PowerShell في مجلد التحميل واكتب:

</div>

```powershell
Get-FileHash .\MSS-TraceLab-*-Setup.exe
```

<div dir="rtl">

يجب أن تطابق القيمة تحت **Hash** قيمة SHA-256 المكتوبة في [صفحة الإصدار](../../releases/latest). إذا لم تتطابق، احذف الملف وحمّله من جديد.

### الإبلاغ عن مشكلة

[افتح بلاغًا جديدًا](../../issues/new) واذكر إطار العمل الذي تستخدمه، وماذا ضغطت، والرسالة التي أظهرها TraceLab. تحتاج إلى حساب GitHub مجاني. البلاغات علنية، فلا تكتب فيها كلمات مرور أو بيانات خاصة ولا ترفق جلسات مصدَّرة.

### إلغاء التثبيت

من **إعدادات** ويندوز افتح **التطبيقات** ثم **التطبيقات المثبتة**، وابحث عن MSS TraceLab واختر **إلغاء التثبيت**. سيسألك إن كنت تريد حذف بيانات TraceLab أيضًا. لا تُمسّ مشاريعك أبدًا.

### الترخيص

استخدام TraceLab مجاني في المنزل والعمل. لا يُسمح بنسخه للآخرين أو رفعه في مكان آخر أو بيعه أو تعديله دون إذن خطي. لمشاركته، أرسل رابط هذه الصفحة. الشروط الكاملة بالإنجليزية في [ملف الترخيص](LICENSE).

</div>

---

© 2026 MSS. All rights reserved. [License](LICENSE) · [Third-party notices](THIRD-PARTY-NOTICES.md)
