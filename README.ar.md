<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo-dark.svg">
    <img src="assets/brand/logo-light.svg" alt="Linux of AI" width="360">
  </picture>
</h1>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <strong>العربية</strong>
</p>

<div dir="rtl">

<p align="center">
  <strong>بنية تحتية للذكاء الاصطناعي حرة ومفتوحة وقابلة للنقل.</strong><br>
  لتكون مغادرة أي مزوّد للذكاء الاصطناعي رخيصة وقابلة للإثبات.
</p>

> هذا المستند ملخص مترجم لملف [README](README.md) الإنجليزي، والنسخة الإنجليزية هي المرجع عند أي اختلاف. آخر مزامنة: 2026-12-21. نرحب بتحسينات المتحدثين الأصليين.

> **مشروع مستقل.** Linux of AI مشروع مستقل مفتوح المصدر، و**ليس تابعًا لمؤسسة Linux Foundation ولا معتمدًا أو مدعومًا منها**. "Linux of AI" اسم وصفي لمنظومة مفتوحة وقابلة للنقل من البنية التحتية للذكاء الاصطناعي، وهو ليس نظام تشغيل ولا نواة.

## نظرة عامة

المزوّدون هم حيث **تعمل** الأشياء، ومستودع Git الخاص بك هو حيث **تُعرَّف**. يتكون Linux of AI من ثماني حزم Python، يمكن استخدام كل منها وحدها، لبناء أنظمة ذكاء اصطناعي قابلة للفحص ومحكومة وقابلة للقياس وقابلة للاستبدال وغير محبوسة لدى مزوّد واحد.

### الحزم

| المشروع | الحزمة (أحدث إصدار على PyPI) | الدور |
|---|---|---|
| [AgentForge](https://github.com/sekacorn/AgentForge) | [![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/) | تنسيق متعدد الوكلاء: توجيه النماذج، والميزانيات، وأدوات في بيئة معزولة، وذاكرة قابلة للنقل، وموصلات MCP |
| [AgentPolicyPack](https://github.com/sekacorn/AgentPolicyPack) | [![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/) | سياسات مكتوبة كشيفرة، حتمية وبرفض افتراضي (fail-closed)، لإجراءات الوكلاء |
| [AIAuditLog](https://github.com/sekacorn/AIAuditLog) | [![aiauditlog](https://img.shields.io/pypi/v/aiauditlog.svg?label=aiauditlog)](https://pypi.org/project/aiauditlog/) | أحداث تدقيق كاشفة للتلاعب (JSON قانوني وفق RFC 8785، وسلاسل SHA-256) |
| [AIMeter](https://github.com/sekacorn/AIMeter) | [![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/) | الاستخدام والتكلفة وتكلفة كل نتيجة ناجحة |
| [ModelSwapBench](https://github.com/sekacorn/ModelSwapBench) | [![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/) | قياسات استبدال النماذج وتقارير الخروج من المزوّد |
| [OpenOntologyLite](https://github.com/sekacorn/OpenOntologyLite) | [![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/) | معنى أعمال قابل للنقل، مع تصدير JSON-LD (OpenOntologyLite envelope) |
| [PrivateAIStack](https://github.com/sekacorn/PrivateAIStack) | [![privateaistack](https://img.shields.io/pypi/v/privateaistack.svg?label=privateaistack)](https://pypi.org/project/privateaistack/) | نشر محلي أولًا: Ollama، وRAG مع PostgreSQL، ومراجعة شيفرة محكومة |
| [AI Infrastructure Suite](https://github.com/sekacorn/AI-Infrastructure-Suite) | [![ai-infrastructure-suite](https://img.shields.io/pypi/v/ai-infrastructure-suite.svg?label=ai-infrastructure-suite)](https://pypi.org/project/ai-infrastructure-suite/) | مُثبِّت واحد، وتشخيصات، وتقرير الخروج من المزوّد |

كل الحزم في مرحلة تجريبية (Beta)، ومرخّصة بـ Apache-2.0، وتعمل دون اتصال افتراضيًا، وتدعم Python من 3.11 إلى 3.13.

### تقرير الخروج من المزوّد: 12 محورًا

يقيّم `ai-suite exit-report` صعوبة مغادرة مزوّد ما عبر اثني عشر محورًا، لكل منها درجة من 0 (الأكثر قابلية للنقل) إلى 100 (الأكثر ارتباطًا، أو بلا أدلة):

السياسات `policies` · الموجّهات `prompts` · التضمينات `embeddings` · الضبط الدقيق `fine_tunes` · الذاكرة `memory` · سجل التدقيق `audit_history` · سجل التكاليف `cost_history` · موصلات الأدوات `tool_connectors` · الهويات `identities` · الأنطولوجيا `ontology` · الشروط التعاقدية `contract_terms` · مزوّدو النماذج `model_providers`

يوضّح كل صف الفحوص التي أعاد الماسح تشغيلها بنفسه، والادعاءات التي بقيت مجرد إفادة مُصرَّح بها من المشغّل (attested). لا تشغّل المجموعة أي نموذج أبدًا. يُتحقَّق من عمليات الاستعادة مقابل ملفات تعريف محاكاة حتمية غير متصلة، لا مقابل استعادة حقيقية لدى مزوّد؛ والشروط التعاقدية دائمًا attested، والأدلة المُصرَّح بها فقط لا تحصل أبدًا على الدرجة 0. راجع [توثيق التقرير](https://github.com/sekacorn/AI-Infrastructure-Suite/blob/main/docs/exit-report.md) (بالإنجليزية).

### ما قدّمته كل مرحلة

| المرحلة | ما قدّمته |
|---|---|
| 0 | تدقيق لدرجة الارتباط في كل حزمة وفق المحاور الاثني عشر، إضافة إلى دليل سريع للخروج من المزوّد. |
| 1 | `ai-suite exit-report`: تقرير أدلة غير متصل، بمخططات ذات إصدار وادعاءات مربوطة بالبصمات. |
| 2 | [عرض الاستعادة بثلاثة ملفات تعريف](examples/restore-demo/): بوابات المحتوى والسلوك وإعادة التصدير مُتحقَّق منها مقابل محاكيات غير متصلة تحاكي شكل كل مزوّد (provider-shaped offline fakes)، بما في ذلك ترحيل متسلسل. ليست استعادة حقيقية لدى مزوّد. |
| 3a | كشف الارتباط في التضمينات (`embedding-portability.v1`)، بتقييم مبني على النص المصدر المحفوظ وبصمات المتجهات. |
| 3b | إعادة التضمين بنماذج مدمجة، والمقارنة عبر **توافق الجوار** (neighborhood agreement، لا جودة البحث) مقابل عتبات يحددها المشغّل. |
| مزوّدو النماذج | المعيار 2: محور `model_providers` مبني على قائمة المزوّدين وأدلة قياس لبدائل مُختبرة (`swap-evidence`). |
| 4a | ذاكرة وكلاء قابلة للنقل (`agent-memory.v1`): تصدير واستيراد وحجر ومراجعة في AgentForge، وتصدير في PrivateAIStack، وتقييم في المجموعة. |
| 4b | موصلات أدوات MCP: موافقة مبنية على بصمة التعريف، ودفاع ضد "rug pulls" (استبدال تعريف الأداة بصمت)، وأدوات Forge مقدَّمة بقواعد منع افتراضي، وملف `tool-inventory.v1` تعلن فيه كل أداة الخلفية التي تعتمد عليها (الخلفية الحصرية لدى مزوّد تحصل على 75 أو 100). |

## بدء سريع

أنشئ مساحة عمل كاملة للخروج من المزوّد، دون اتصال:

</div>

```bash
python scripts/create_vendor_exit_project.py my-ai-exit-check
cd my-ai-exit-check
python run.py
```

<div dir="rtl">

يستخدم بيانات وهمية حتمية، ولا يحتاج إلا إلى مكتبة Python القياسية، ولا يستدعي أي واجهة برمجية خارجية. راجع [دليل Quickstart Kit](docs/quickstart-kit.md) (بالإنجليزية).

## التثبيت

</div>

```bash
pip install agentforge-oss
pip install privateaistack
pip install modelswapbench
pip install openontologylite
pip install agentpolicypack
pip install aiauditlog
pip install aimeter-oss
pip install ai-infrastructure-suite
```

<div dir="rtl">

توفّر `ai-infrastructure-suite` المُثبِّت `ai-suite` وتشخيصات التوافق. ويبقى كل مشروع قابلًا للتثبيت والاستخدام وحده.

## ما ليس عليه المشروع

Linux of AI ليس نموذجًا تأسيسيًا، ولا خدمة ذكاء اصطناعي مستضافة، ولا شهادة امتثال تنظيمي، ولا ضمانًا قانونيًا. ولا يغني عن المراجعة البشرية في سير العمل عالي المخاطر، ولا يثبت أن ترحيل نموذج آمن تلقائيًا.

## لمزيد من المعلومات (بالإنجليزية)

- [المنظومة في لمحة](README.md#ecosystem-at-a-glance): بطاقة لكل حزمة. درجات القدرات قراءة نوعية للتوثيق المنشور، وليست قياسًا مُنفَّذًا ولا شهادة امتثال.
- [الرسالة](README.md#the-mission)، و[المشكلة](README.md#the-problem)، و[البنية](README.md#architecture)
- [دليل Start Here](docs/start-here.md) و[عرض الخروج من المزوّد](examples/vendor-exit-demo/)
- [وثائق التصميم](docs/)

## الأمان

التنبيهات الأمنية المنشورة:

| المشروع | التنبيه | الإصدارات المتأثرة | أُصلح في |
|---|---|---|---|
| AgentForge | [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5): كان يمكن أن تتسرب بيانات الاعتماد في رسائل الاستثناءات وآثار الأخطاء والسجلات | `agentforge-oss <= 0.5.5` | `0.5.6` |
| ModelSwapBench | [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5): كانت بيانات الاعتماد في `base_url` الخاص بالنموذج تُكتب في مخرجات التشغيل والسجلات | `modelswapbench <= 0.1.0b4` | `0.1.0b5` |
| PrivateAIStack | [GHSA-mhfj-hqw5-84h5](https://github.com/sekacorn/PrivateAIStack/security/advisories/GHSA-mhfj-hqw5-84h5): كانت إعدادات URL تقبل بيانات اعتماد قد تظهر في سجلات INFO | `privateaistack <= 0.2.0b2` | `0.2.0b3` |

للإبلاغ عن ثغرة، استخدم **Report a vulnerability** في تبويب Security للمستودع المعني (الإبلاغ الخاص عن الثغرات في GitHub)، ولا تفتح issue علنيًا. راجع [SECURITY.md](SECURITY.md).

## الترخيص

كل مشاريع منظومة Linux of AI مرخّصة بموجب **Apache License 2.0**، ما لم يذكر المستودع صراحةً غير ذلك.

</div>
