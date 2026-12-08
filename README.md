<div dir="rtl" align="center">

<img src="assets/logo/opti-vision-animated.gif" width="112" alt="شعار OPTI VISION AI">

# OPTI VISION AI

### القياس البصري الذكي وتحليل وصفات النظر واختيار العدسات وتجربتها افتراضيًا

[العربية](README.md) · [English](README_EN.md)

<img src="assets/banners/opti-vision-hero.png" alt="التصور البصري للمشروع" width="100%">

</div>

> مشروع تخرج في التقنية الطبية يربط القياسات البصرية ووصفة النظر بقرارات أوضح عند اختيار العدسات والإطارات.

## اتجاه المنتج

يقدم OPTI VISION AI مسارًا إرشاديًا يبدأ بقياس PD وSegment Height، ثم مراجعة قيم SPH وCYL وAXIS وADD، ومقارنة معاملات انكسار العدسات، واستكشاف الإطارات، ومعاينة تجربة النظارات افتراضيًا.

الصور والواجهات داخل المستودع **تصورات تصميمية**. الاستدلال من الكاميرا، والتحقق السريري، وتفسير الوصفات فعليًا، وتجربة النظارات الحية ليست منفذة بعد.

<img src="assets/icons/report.gif" width="54" alt="أيقونة القسم">

## المجالات الرئيسية

- قياس المسافة بين الحدقتين وارتفاع القطعة.
- تحليل SPH وCYL وAXIS وADD لكل عين.
- توصية العدسات حسب معامل الانكسار والطلاءات والاستخدام.
- اقتراح الإطارات حسب شكل الوجه وهندسة الإطار.
- تصور تجربة النظارات الافتراضية بالاعتماد على معالم الوجه.
- إنشاء تقرير واضح لبيانات العميل والتوصيات.

![تصور القياسات البصرية](assets/illustrations/optical-measurements.png)

<img src="assets/icons/frames.gif" width="54" alt="أيقونة القسم">

## هوية الواجهة

![تصور لوحة التحكم](assets/screenshots/dashboard-concept.png)

تعتمد الهوية على الكحلي الطبي `#071A2B`، والسماوي `#58E6F2`، والبنفسجي البصري `#8F7CFF`، والنعناعي `#B8F28B`، ولمسة برتقالية `#FFB86B`. تستخدم الحركة لإظهار التركيز والتقدم وتغير الحالة فقط.

<img src="assets/icons/measurement.gif" width="54" alt="أيقونة القسم">

## بنية النظام

```mermaid
flowchart TD
  A[إدخال الكاميرا أو المستخدم] --> B[تهيئة الرؤية]
  B --> C[معالم الوجه]
  B --> D[القياس البصري]
  E[بيانات الوصفة] --> F[تحليل الوصفة]
  D --> G[ملف القياسات]
  F --> H[توصية العدسات]
  G --> H
  C --> I[مطابقة شكل الإطار]
  H --> J[تصور التجربة الافتراضية]
  I --> J
  J --> K[تقرير العميل]
```

المصدر القابل للتعديل: [`assets/diagrams/system-architecture.mmd`](assets/diagrams/system-architecture.mmd).

<img src="assets/icons/prescription.gif" width="54" alt="أيقونة القسم">

## القياسات والوصفة

تمثل PD المسافة بين الحدقتين، بينما يمثل Segment Height مرجع الارتفاع من قاعدة الإطار إلى مركز الحدقة. تعتمد القيم على طريقة القياس والإطار المختار.

يدعم النموذج المخطط قيم Sphere وCylinder وAxis وAddition، مع فصل العين اليمنى عن اليسرى، ثم عرض القيم بعد توحيدها قبل التوصية.

<img src="assets/icons/lens.gif" width="54" alt="أيقونة القسم">

## العدسات وتجربة النظارات

تجمع التوصية المستقبلية بين معامل الانكسار والسماكة والطلاءات وأبعاد الإطار والاستخدام. أما تجربة النظارات فتعتمد على معالم الوجه وهندسة الإطار لضبط موضع المعاينة.

![تصور تجربة النظارات](assets/illustrations/virtual-try-on.png)

<img src="assets/icons/measurement.gif" width="54" alt="أيقونة القسم">

## الرسوم المتحركة

![حركة المسح البصري](assets/animations/optical-scan.gif)

![حركة تدفق النظام](assets/animations/workflow-pulse.gif)

هذه الحركات خفيفة ومتوافقة مع README في GitHub، ولا تعتمد على JavaScript أو CSS داخل Markdown.

<img src="assets/icons/report.gif" width="54" alt="أيقونة القسم">

## رحلة المستخدم

<div align="center">

<img src="assets/diagrams/user-journey.png" alt="مخطط رحلة المستخدم في OPTI VISION AI" width="620">

</div>

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#071A2B","primaryColor":"#8F7CFF","primaryTextColor":"#FFFFFF","primaryBorderColor":"#58E6F2","lineColor":"#58E6F2","secondaryColor":"#B8F28B","tertiaryColor":"#FFB86B"}}}%%
flowchart TD
    A([بدء]) --> B[التقاط الوجه]
    B --> C[قياس PD و Segment Height]
    C --> D[إدخال وصفة النظر]
    D --> E[تحليل SPH / CYL / AXIS / ADD]
    E --> F[مقارنة العدسات]
    F --> G[اقتراح الإطارات]
    G --> H[تجربة افتراضية]
    H --> I([تقرير العميل])
```

المخطط ظاهر كصورة كبيرة لسهولة المشاهدة، ومصدره القابل للتعديل هو [`assets/diagrams/user-journey.mmd`](assets/diagrams/user-journey.mmd).

## التقنية والتنفيذ

<img src="assets/icons/prescription.gif" width="54" alt="أيقونة التعلم الآلي">

- **التعلم الآلي والرؤية الحاسوبية:** Python، مع مسار مخصص لمعالجة الصور وتحليل معالم الوجه والقياسات.
- **تطبيق التنفيذ:** Flutter لبناء تطبيق الهاتف والواجهات وتجربة المستخدم.
- **حدود المرحلة الحالية:** المستودع يحتوي الآن على التوثيق والتصورات البصرية. وحدات Python وتطبيق Flutter التنفيذية ستُبنى في المرحلة التالية، لذلك لا تعرض الواجهات الحالية كوظائف مكتملة.

المتطلبات الأولية لطبقة Python موجودة في [`requirements.txt`](requirements.txt)، ووصف حدود كل طبقة في [`docs/technology-stack.md`](docs/technology-stack.md).

## هيكل المستودع

```text
assets/       الشعار والصور والرسوم المتحركة ومصادر المخططات
docs/         وثائق المنتج والاتجاه التقني
ml/           طبقة التعلم الآلي المخطط تنفيذها بلغة Python
app/          تطبيق الهاتف المخطط تنفيذه باستخدام Flutter
src/          وحدات المجال المشتركة
tests/        مساحة الاختبارات المستقبلية
README.md    العرض العربي الافتراضي
README_EN.md العرض الإنجليزي
```

## التشغيل

```bash
git clone https://github.com/Afnnabdo101/opti-vision-ai.git
cd opti-vision-ai
```

هذه المرحلة مستودع توثيق وتصميم واجهة. التنفيذ المستهدف هو Python للتعلم الآلي وFlutter للتطبيق.

## الفريق والتواصل

مالك المشروع: [Afnan Labobo](https://github.com/Afnnabdo101)

## الرخصة

المشروع متاح بموجب [رخصة MIT](LICENSE).
