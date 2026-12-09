# SPECTRA | سبيكترا

**Private face search for your photos and videos, on Windows. Offline: nothing leaves your PC.**
**بحث خاص بالوجوه في صورك وفيديوهاتك على ويندوز. بدون إنترنت: مفيش حاجة بتخرج من جهازك.**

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

# 🇪🇬 العربية

## نظرة عامة

سبيكترا بيفهرس فولدرات الصور والفيديو اللي تختارها، ويلاقي الوشوش فيها، ويخليك تدوّر على أشخاص معيّنين بلحد عشر صور
مرجعية لكل شخص. في الفيديو بيوريك اللحظات اللي الشخص ظاهر فيها. وكمان بيلاقي المناظر الطبيعية (بناس أو من غير)
والصور اللي أغلبها كلام (سكرين شوتس، بوستات، إعلانات، مستندات) عشان تنضّفها مرة واحدة. كله شغال على جهازك: لا حساب،
لا سحابة، لا رفع.

## المميزات

- **بحث بالوش:** لحد 10 صور مرجعية لكل شخص، والنتايج مرتبة «مؤكد» و«ضعيف».
- **الفيديو:** MP4 وMOV وMKV وAVI؛ فريم كل ثانيتين + كل تغيير مشهد؛ «شغّل عند 0:42» يفتح اللحظة.
- **المناظر الطبيعية:** أي منظر، أو فيه ناس، أو من غير ناس.
- **صور الكلام:** لاقي السكرين شوتس والمستندات وابعتها لسلة المحذوفات مرة واحدة.
- **عمليات ملفات آمنة:** نسخ ونقل وتصدير وإعادة تسمية، كل واحدة بمعاينة وسجل. الأصول عمرها ما بتتعدّل.
- **السجل والنسخ الاحتياطي:** كل بحث بيتحفظ؛ انسخ ورجّع الأشخاص والإعدادات.
- **كارت الشاشة أو المعالج:** DirectML على أي كارت DirectX 12، ورجوع تلقائي للمعالج بنفس النتايج.
- **عربي وإنجليزي:** واجهة عربي كاملة من اليمين للشمال، والتبديل فوري.

## الخصوصية

كل النماذج شغالة على جهازك. مفيش معالجة سحابية، ولا API للوشوش، ولا تتبّع، ولا فحص تحديثات. الاستخدام العادي مش
محتاج إنترنت. الحذف دايماً بيروح سلة المحذوفات.

## الإتاحة

سبيكترا مشروع خاص؛ الكود والمثبّت مش منشورين. لطلب عرض تجريبي افتح
[issue](https://github.com/mohamedalfarrag/spectra/issues/new?title=Demo%20request).

---

© 2026 Mohamed Farrag. All rights reserved. · © 2026 محمد فراج. جميع الحقوق محفوظة.
