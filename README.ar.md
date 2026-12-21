# Forge (AgentForge)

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

**منصة مفتوحة المصدر لتنسيق وكلاء متعددين، مع ضبط التكلفة والأمان والحوكمة مدمجة فيها.**

> هذا المستند ملخص مترجم لملف [README](README.md) الإنجليزي، والنسخة الإنجليزية هي المرجع عند أي اختلاف. آخر مزامنة: 2026-12-21. نرحب بتحسينات المتحدثين الأصليين.

إصدار تجريبي (Beta) · Apache-2.0 · Python 3.11–3.13 · أحدث إصدار: [![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/)

## نظرة عامة

تتيح Forge بناء فرق من وكلاء الذكاء الاصطناعي وتشغيلها وتحسينها وحوكمتها: يقسّم مشرفٌ الهدف ويوزّعه على عمّال يعملون بالتوازي، بينما تُسجَّل التكاليف، وتُقيَّد الأدوات، ويبقى أثر تدقيق قابل للتحقق. اسم الحزمة على PyPI هو `agentforge-oss`، وتُستورد باسم `forge`. تعمل دون مفتاح API منذ البداية بفضل مزوّد حتمي غير متصل بالشبكة.

هذا المشروع جزء من منظومة [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) ويمكن استخدامه وحده. Linux of AI مشروع مستقل مفتوح المصدر، وليس تابعًا لمؤسسة Linux Foundation ولا معتمدًا أو مدعومًا منها.

## الميزات

- تنسيق متعدد الوكلاء (مشرف وعمّال بالتوازي) وتوجيه ذكي للنماذج (`cost_optimized` و`quality_first` و`balanced` و`fixed`)
- المزوّدون: Anthropic وOpenAI وAmazon Bedrock وOllama (بتفعيل صريح) ونقاط نهاية متوافقة مع OpenAI، ومزوّد حتمي غير متصل
- فحص الميزانية قبل التشغيل وحدود لكل خطوة، مع تتبع الرموز والتكلفة لكل تشغيل ونموذج ووكيل
- بيئة معزولة للأدوات (قوائم سماح ومنع، ومهل زمنية، ومنع الأدوات الخطرة افتراضيًا)، وتحكم بالوصول حسب الأدوار، وكشف إرشادي لحقن الأوامر، وحجب المعلومات الشخصية
- سجل تدقيق مسلسل بـ SHA-256 يكشف التلاعب (`forge audit`)، وحوكمة بالسياسات المكتوبة كشيفرة
- ذاكرة قابلة للنقل (`agent-memory.v1`): تصدير واستيراد وحجر ومراجعة
- موصلات أدوات MCP (الإضافة `[mcp]`): موافقة مبنية على بصمة تعريف الأداة، ودفاع ضد تبديل الأداة بعد الموافقة (rug pull)، وأدوات مقدَّمة بمنع افتراضي، والأمر `forge tools inventory`

## التثبيت

</div>

```bash
pip install agentforge-oss
pip install "agentforge-oss[anthropic,openai]"
pip install "agentforge-oss[mcp]"
```

<div dir="rtl">

## بدء سريع

</div>

```bash
forge run "Plan a product launch and calculate 15% of 3,400" --verbose
forge models
forge audit
forge memory export ./memory-export
forge mcp status
```

<div dir="rtl">

## القيود والحدود

- المزوّدون المستضافون (Anthropic وOpenAI وBedrock والمتوافقون مع OpenAI) مُتحقَّق منهم في CI مقابل محاكيات غير متصلة تحاكي شكل كل مزوّد (provider-shaped offline fakes)، وليس مقابل حسابات حقيقية أبدًا.
- توفّر Forge ضوابط على مستوى التطبيق، ولا تغني عن عزل نظام التشغيل عند تشغيل شيفرة غير موثوقة؛ شغّل هذه الأدوات في حاوية أو آلة افتراضية مصغّرة.
- إذا تشاركت عدة عمليات ملف تدقيق واحدًا، فتنسيق الكتابة مسؤولية المشغّل.
- إصدار تجريبي (Beta): قد تتغير الواجهة البرمجية قبل 1.0.

## الأمان

| التنبيه الأمني | الإصدارات المتأثرة | أُصلح في |
|---|---|---|
| [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5): كان يمكن أن تتسرب بيانات الاعتماد في رسائل الاستثناءات وآثار الأخطاء والسجلات عبر أخطاء المزوّد وعناوين الطلبات | `<= 0.5.5` | `0.5.6` |

للإبلاغ عن ثغرة، استخدم **Report a vulnerability** في تبويب Security (الإبلاغ الخاص عن الثغرات في GitHub)، ولا تفتح issue علنيًا. راجع [SECURITY.md](SECURITY.md).

## التوثيق الكامل (بالإنجليزية)

تجد الأوامر والإعدادات وواجهة البرمجة والقائمة الكاملة للقيود في ملف [README](README.md) الإنجليزي.

## الترخيص

يُوزَّع المشروع بموجب [Apache License 2.0](LICENSE).

</div>
