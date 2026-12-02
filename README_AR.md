<div dir="rtl">

# Dev-Tlak Compiler Server

[![CI](https://github.com/Alqudimi/Dev-Tlak-Compiler-Server/actions/workflows/ci.yml/badge.svg)](https://github.com/Alqudimi/Dev-Tlak-Compiler-Server/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Alqudimi/Dev-Tlak-Compiler-Server/blob/main/LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![GitHub stars](https://img.shields.io/github/stars/Alqudimi/Dev-Tlak-Compiler-Server?style=social)](https://github.com/Alqudimi/Dev-Tlak-Compiler-Server/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/Alqudimi/Dev-Tlak-Compiler-Server)](https://github.com/Alqudimi/Dev-Tlak-Compiler-Server/issues)

**خادم المترجم المتكامل: حاويات ولوحة تحكم وتكامل GitHub**

Integrated compiler server with containers, dashboard, and GitHub integration

> بناء وصيانة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) — Alqudimi Technology · abodx1234freey@gmail.com

---

## جدول المحتويات

- [نظرة عامة](#نظرة-عامة)
- [الميزات الرئيسية](#الميزات-الرئيسية)
- [كيف يعمل](#كيف-يعمل)
- [البدء السريع](#البدء-السريع)
  - [المتطلبات](#المتطلبات)
  - [التثبيت](#التثبيت)
  - [الاستخدام](#الاستخدام)
- [بنية المشروع](#بنية-المشروع)
- [التوثيق](#التوثيق)
- [المساهمة](#المساهمة)
- [الأمان](#الأمان)
- [الترخيص](#الترخيص)
- [الدعم](#الدعم)

## نظرة عامة

خادم المترجم المتكامل: نظام شامل لتطوير وتنفيذ المشاريع البرمجية مع دعم الحاويات (Docker) والتكامل مع GitHub — Flask API + React compiler-dashboard + multi-language Dockerfiles.

**Dev-Tlak Compiler Server** أحد مشاريع مجموعة [Alqudimi](https://github.com/Alqudimi?tab=repositories) — ذكاء اصطناعي، معالجة لغة عربية، أدوات مطورين، وهندسة قائمة على الأدلة. هذا المستودع يخدم مجال **devtools** وهو من نوع **webapp**.

**التقنيات المستخدمة:** Flask · React · Docker · JWT auth · GitHub API

## الميزات الرئيسية

- تجميع وتشغيل مشاريع متعددة اللغات عبر خادم واحد
- بيئات تنفيذ بحاويات Docker لكل لغة
- لوحة مترجم React مع مصادقة JWT
- تكامل GitHub لسحب وبناء المستودعات
- دعم Socket.IO لمخرجات البناء الحية

## كيف يعمل

The Flask API accepts code/repo jobs, spins the right language container, streams build output over Socket.IO, and the dashboard manages jobs with JWT auth.

## البدء السريع

### المتطلبات

- بايثون 3.10 أو أحدث
- أداة pip (تأتي مع بايثون)

### التثبيت

```bash
pip install -r requirements.txt
cd compiler-dashboard && npm install
```

### الاستخدام

```bash
python app.py  # API server
npm start  # dashboard
```

## بنية المشروع

| المسار | الغرض |
|---|---|
| `src/` | Flask API |
| `compiler-dashboard/` | React dashboard |
| `dockerfiles/` | Per-language build images |
| `docs/` | Documentation |

## التوثيق

| المستند | اللغة | الغرض |
|---|---|---|
| [README_AR.md](README_AR.md) | العربية | هذا الملف — الدليل العربي الشامل |
| [README.md](README.md) | English | Project overview in English |
| [docs/GUIDE_AR.md](docs/GUIDE_AR.md) | العربية | الدليل الكامل خطوة بخطوة |
| [docs/GUIDE.md](docs/GUIDE.md) | English | Complete step-by-step guide |
| [docs/FAQ.md](docs/FAQ.md) | عربي + English | الأسئلة الشائعة |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | عربي + English | حل المشاكل الشائعة |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | English | تصميم النظام |
| [docs/SETUP.md](docs/SETUP.md) | English | التهيئة التفصيلية |
| [CONTRIBUTING.md](CONTRIBUTING.md) | English | دليل المساهمة |
| [SECURITY.md](SECURITY.md) | English | سياسة الأمان |

## المساهمة

المساهمات مرحب بها! اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) لمعرفة سير العمل والمعايير. نُقدّر بشكل خاص مساهمات التوثيق بالعربية والإنجليزية معاً.

1. اعمل Fork للمستودع
2. أنشئ فرعاً (`git checkout -b feature/amazing`)
3. ارفع تغييراتك (`git commit -m "إضافة: ميزة رائعة"`)
4. ادفع الفرع (`git push origin feature/amazing`)
5. افتح Pull Request

## الأمان

وجدت مشكلة أمنية؟ اقرأ [SECURITY.md](SECURITY.md) — أبلغ عنها بشكل خاص فقط، وليس عبر المشاكل العامة.

## الترخيص

مرخص بموجب **رخصة MIT** — راجع [LICENSE](LICENSE) للنص الكامل.

```
MIT License — Copyright (c) 2026 Abdulaziz Mohammed Alqudimi
```

## الدعم

- 📖 راجع [التوثيق](#التوثيق) و[الأسئلة الشائعة](docs/FAQ.md) أولاً
- 🐛 [افتح مشكلة](../../issues/new/choose) للأخطاء أو طلبات الميزات
- 📧 راسل المشرف: abodx1234freey@gmail.com
- ⭐ امنح المستودع نجمة إذا ساعدك

---

**[⬆ العودة للأعلى](#readme)**

صُنع بـ ❤️ بواسطة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) · [Alqudimi Technology](https://github.com/Alqudimi)

</div>
