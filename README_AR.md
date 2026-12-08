<div dir="rtl" align="center">

<img src="assets/logo/opti-vision-mark.svg" width="112" alt="شعار OPTI VISION AI">

# OPTI VISION AI

### القياس البصري الذكي وتحليل وصفات النظر واختيار العدسات وتجربتها افتراضيًا

[العربية](README.md) · [English](README_EN.md)

<img src="assets/banners/opti-vision-hero.png" alt="التصور البصري للمشروع" width="100%">

</div>

> مشروع تخرج في التقنية الطبية يربط القياسات البصرية ووصفة النظر بقرارات أوضح عند اختيار العدسات والإطارات.

## اتجاه المنتج

يقدم OPTI VISION AI مسارًا إرشاديًا يبدأ بقياس PD وSegment Height، ثم مراجعة قيم SPH وCYL وAXIS وADD، ومقارنة معاملات انكسار العدسات، واستكشاف الإطارات، ومعاينة تجربة النظارات افتراضيًا.

الصور والواجهات داخل المستودع **تصورات تصميمية**. الاستدلال من الكاميرا، والتحقق السريري، وتفسير الوصفات فعليًا، وتجربة النظارات الحية ليست منفذة بعد.

## المجالات الرئيسية

- قياس المسافة بين الحدقتين وارتفاع القطعة.
- تحليل SPH وCYL وAXIS وADD لكل عين.
- توصية العدسات حسب معامل الانكسار والطلاءات والاستخدام.
- اقتراح الإطارات حسب شكل الوجه وهندسة الإطار.
- تصور تجربة النظارات الافتراضية بالاعتماد على معالم الوجه.
- إنشاء تقرير واضح لبيانات العميل والتوصيات.

![تصور القياسات البصرية](assets/illustrations/optical-measurements.png)

## هوية الواجهة

![تصور لوحة التحكم](assets/screenshots/dashboard-concept.png)

تعتمد الهوية على الكحلي الطبي `#071A2B`، والسماوي `#58E6F2`، والبنفسجي البصري `#8F7CFF`، والنعناعي `#B8F28B`، ولمسة برتقالية `#FFB86B`. تستخدم الحركة لإظهار التركيز والتقدم وتغير الحالة فقط.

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

## القياسات والوصفة

تمثل PD المسافة بين الحدقتين، بينما يمثل Segment Height مرجع الارتفاع من قاعدة الإطار إلى مركز الحدقة. تعتمد القيم على طريقة القياس والإطار المختار.

يدعم النموذج المخطط قيم Sphere وCylinder وAxis وAddition، مع فصل العين اليمنى عن اليسرى، ثم عرض القيم بعد توحيدها قبل التوصية.

## العدسات وتجربة النظارات

تجمع التوصية المستقبلية بين معامل الانكسار والسماكة والطلاءات وأبعاد الإطار والاستخدام. أما تجربة النظارات فتعتمد على معالم الوجه وهندسة الإطار لضبط موضع المعاينة.

![تصور تجربة النظارات](assets/illustrations/virtual-try-on.png)

## الرسوم المتحركة

![حركة المسح البصري](assets/animations/optical-scan.gif)

![حركة تدفق النظام](assets/animations/workflow-pulse.gif)

هذه الحركات خفيفة ومتوافقة مع README في GitHub، ولا تعتمد على JavaScript أو CSS داخل Markdown.

## الأيقونات المتحركة

<div align="center">

<img src="assets/icons/measurement.gif" width="86" alt="أيقونة القياس"> <img src="assets/icons/prescription.gif" width="86" alt="أيقونة الوصفة"> <img src="assets/icons/lens.gif" width="86" alt="أيقونة العدسات"> <img src="assets/icons/frames.gif" width="86" alt="أيقونة الإطارات"> <img src="assets/icons/report.gif" width="86" alt="أيقونة التقرير">

</div>

المصادر الثابتة بصيغة SVG موجودة داخل [`assets/icons`](assets/icons/README.md).

## رحلة المستخدم

```mermaid
flowchart LR
    A([بدء]) --> B[التقاط الوجه]
    B --> C[قياس PD و Segment Height]
    C --> D[إدخال وصفة النظر]
    D --> E[تحليل SPH / CYL / AXIS / ADD]
    E --> F[مقارنة العدسات]
    F --> G[اقتراح الإطارات]
    G --> H[تجربة افتراضية]
    H --> I([تقرير العميل])

    classDef start fill:#58E6F2,stroke:#071A2B,color:#071A2B,stroke-width:2px;
    classDef measure fill:#8F7CFF,stroke:#071A2B,color:#fff,stroke-width:2px;
    classDef analyze fill:#B8F28B,stroke:#071A2B,color:#071A2B,stroke-width:2px;
    classDef choice fill:#FFB86B,stroke:#071A2B,color:#071A2B,stroke-width:2px;
    class A,I start;
    class B,C measure;
    class D,E analyze;
    class F,G,H choice;
```

المخطط أعلاه هو رسم سير عمل قابل للتعديل، وليس لقطة شاشة. مصدره: [`assets/diagrams/user-journey.mmd`](assets/diagrams/user-journey.mmd).

## هيكل المستودع

```text
assets/       الشعار والصور والرسوم المتحركة ومصادر المخططات
docs/         وثائق المنتج والاتجاه التقني
src/          مجلدات التنفيذ المخطط لها
tests/        مساحة الاختبارات المستقبلية
README.md     العرض الإنجليزي
README_AR.md  العرض العربي
```

## التشغيل

```bash
git clone https://github.com/Afnnabdo101/opti-vision-ai.git
cd opti-vision-ai
```

هذه المرحلة مستودع توثيق وتصميم واجهة.

## الفريق والتواصل

مالك المشروع: [Afnan Labobo](https://github.com/Afnnabdo101)

## الرخصة

المشروع متاح بموجب [رخصة MIT](LICENSE).
