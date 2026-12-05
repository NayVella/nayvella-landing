# NayVella Landing production baseline

This repository root is the reference checkout for NayVella Landing. Read
[PRODUCTION.md](PRODUCTION.md) before changing any page or preparing a release.

- Before editing, check the working tree and compare the recorded deployment
  ID with the active production deployment in Cloudflare Pages. If they differ,
  identify and restore the current deployed source before using this checkout
  as a release baseline.
- Use the production source tree for updates. Treat `_site/` as generated build
  output, `output/` as local review material and `backups/` as recovery material.
- Build and test the reviewed source in a clean release directory. After an
  authorized production deploy, verify the public domain and record the new
  deployment ID and matching Git reference together.

## One local checkout per system

- Claude هو المسؤول الوحيد عن كود المواقع ونظام المحاسبة. Codex يعدّل الكود فقط بتكليف مكتوب من Claude أو المالك، ولا تعمل أداتان على النظام نفسه في الوقت نفسه. إلى أن تُراجع الصلاحيات ويحصل Claude على صلاحية الكتابة في GitHub والنشر في Cloudflare، ينفذ Codex ما يكتبه Claude من تعديلات ونشر.
- دور Codex: داعم ينفذ بتكليف مكتوب من Claude أو المالك.
- Keep one canonical local checkout per system under `~/MeridianGlow/Code`. Do not create manual copies such as `copy` or `final2`.
- سلسلة النشر: التغيير في فرع ← طلب دمج (PR) إلى `main` ← تحديد الالتزام (commit) المراد نشره ← موافقة المالك الصريحة على هذا الالتزام بعينه ← النشر ← وسم `production/YYYY-MM-DD` (وإن تكرر النشر في اليوم نفسه: `-2`، `-3`) ← التحقق من الموقع الحي ← تسجيل معرف الالتزام والوسم ونتيجة التحقق في تقرير التسليم. لا يُنشر أي التزام غير الذي وافق عليه المالك.
