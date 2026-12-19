# M3rab.fixes — مستودع حزم معراب ستيم

مستودع عام لحزم التخطيات الموقّعة لتطبيق **معراب ستيم** (للعب الفردي/الأوفلاين فقط).

## البنية

- `catalog.json` — فهرس الحزم (`schema_version: 1`) ويحوي لكل لعبة: `appid`، `name`، `package`، `version`، `sha256`، `description`، `supported_builds`، `files`.
- `catalog.json.sig` — توقيع Ed25519 منفصل (128 حرفًا hex) على بايتات `catalog.json` الأصلية.
- `<AppID>.zip` — حزمة ملفات التخطي الخاصة باللعبة، ويجب أن تطابق بصمة SHA-256 الموجودة في الفهرس.

## التحقق

التطبيق يتحقق من التوقيع بالمفتاح العام المدمج:

```text
509c841a12b9bc0179c3fb77b4d01f82626cbf38b588e7fca818427b63ea0500
```

أي تعديل يدوي على `catalog.json` دون إعادة توقيعه بالمفتاح الخاص سيؤدي إلى رفض الفهرس بالكامل.

## النشر

يُدار المحتوى عبر `tools/cheat_publish.py` في مشروع التطبيق:

```powershell
python tools\cheat_publish.py add --appid <AppID> --name "<اسم اللعبة>" --version 1.0.0 --zip "<path>\<AppID>.zip" --builds "<buildid>"
python tools\cheat_publish.py publish
```

الحد الأقصى لحجم الحزمة 95MB (حد GitHub للرفع 100MB)، والتطبيق يحدّ التنزيل بـ128MB والملف الواحد بـ128MB. التعديلات موجّهة للعب الفردي/الأوفلاين فقط، ولا تُنشر ملفات اللعبة الكاملة أو أدوات تجاوز الحماية (Anti-Cheat/DRM).
