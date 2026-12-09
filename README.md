# SPECTRA | سبيكترا

**Private face search for your photos and videos, on Windows. Offline: nothing leaves your PC.**
**بحث خاص بالوجوه في صورك ومقاطع الفيديو على ويندوز. يعمل دون إنترنت: لا يغادر أي شيء جهازك.**

🌐 **Website:** https://mohamedalfarrag.github.io/spectra/

![SPECTRA search results](docs/img/results_en.png)

<sub>Screenshots use generated faces of people who do not exist.</sub>

---

# 🇬🇧 English

## Overview

SPECTRA indexes the photo and video folders you choose, finds the faces in them, and lets you search for specific
people using up to ten reference photos per person. In videos it shows the moments where the person appears. It also
finds landscapes (with or without people) and images that are mainly text (screenshots, posts, flyers, documents) so
you can clean them up in bulk. Everything runs on your own computer: no account, no cloud, no upload.

## Features

- **Face search:** up to 10 reference photos per person, results ranked Confident / Weak.
- **Videos:** MP4, MOV, MKV and AVI; one frame every 2 seconds plus every scene change; "Play at 0:42" opens the moment.
- **Landscapes:** any, with people, or with no people.
- **Text images:** find screenshots and documents and send them to the Recycle Bin in bulk.
- **Safe file actions:** copy, move, export, rename, each with a preview and an operation log. Originals are never modified.
- **History and backup:** every search is kept; back up and restore your people and settings.
- **GPU or CPU:** DirectML on any DirectX 12 GPU (NVIDIA, AMD, Intel), automatic CPU fallback with the same results.
- **English and Arabic:** full right-to-left Arabic interface, switch instantly.

## Privacy

All models run locally. No cloud inference, no face-recognition API, no telemetry, no update check. Normal use needs no
internet. Deleting always goes to the Windows Recycle Bin.

## Built with

Python 3.11 · PySide6 (Qt 6) · ONNX Runtime (DirectML) · OpenCV · CLIP · SQLite · FFmpeg · Inno Setup · pytest
(227 unit and UI tests, offline self-test of the installed build).

## Availability

SPECTRA is a private project. The source code and the installer are not published. For a demo, open an
[issue](https://github.com/mohamedalfarrag/spectra/issues/new?title=Demo%20request).

---

# العربية

## نظرة عامة

يفهرس سبيكترا مجلدات الصور والفيديو التي تختارها، ويتعرّف على الوجوه فيها، ويتيح لك البحث عن أشخاص بعينهم باستخدام
ما يصل إلى عشر صور مرجعية لكل شخص. وفي مقاطع الفيديو يحدد اللحظات التي يظهر فيها الشخص. كما يعثر على المناظر الطبيعية
(بوجود أشخاص أو بدونهم) وعلى الصور النصية (لقطات الشاشة والمنشورات والإعلانات والمستندات) لتنظيفها دفعة واحدة.
يعمل كل شيء على جهازك: لا حساب، ولا سحابة، ولا رفع لأي ملف.

## المميزات

- **البحث بالوجه:** حتى 10 صور مرجعية لكل شخص، والنتائج مرتّبة إلى تطابق مؤكد وضعيف.
- **الفيديو:** MP4 وMOV وMKV وAVI؛ إطار كل ثانيتين إضافة إلى كل تغيّر في المشهد؛ و«تشغيل عند 0:42» يفتح اللحظة مباشرة.
- **المناظر الطبيعية:** أي منظر، أو بوجود أشخاص، أو بدونهم.
- **الصور النصية:** اعثر على لقطات الشاشة والمستندات وانقلها إلى سلة المحذوفات دفعة واحدة.
- **عمليات ملفات آمنة:** نسخ ونقل وتصدير وإعادة تسمية، مع معاينة مسبقة وسجل لكل عملية. لا تتغير الملفات الأصلية أبداً.
- **السجل والنسخ الاحتياطي:** يُحفظ كل بحث، ويمكن نسخ الأشخاص والإعدادات احتياطياً واستعادتها.
- **كرت الشاشة أو المعالج:** DirectML على أي كرت يدعم DirectX 12، مع انتقال تلقائي إلى المعالج بالنتائج نفسها.
- **العربية والإنجليزية:** واجهة عربية كاملة من اليمين إلى اليسار، والتبديل فوري.

## الخصوصية

تعمل كل النماذج على جهازك. لا معالجة سحابية، ولا واجهات خارجية للتعرف على الوجوه، ولا تتبّع، ولا فحص للتحديثات.
لا يحتاج الاستخدام العادي إلى الإنترنت، والحذف يذهب دائماً إلى سلة المحذوفات.

## الإتاحة

سبيكترا مشروع خاص؛ الشيفرة المصدرية والمثبّت غير منشورين. لطلب عرض تجريبي افتح
[issue](https://github.com/mohamedalfarrag/spectra/issues/new?title=Demo%20request).

---

© 2026 Mohamed Farrag. All rights reserved. · © 2026 محمد فراج. جميع الحقوق محفوظة.
