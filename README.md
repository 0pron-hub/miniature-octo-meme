# NEXUS LAB
Developer: Hussein Haider Turki

## تشغيل على الموبايل (Android)
1. فك الـ ZIP، افتح `index.html` مباشرة بالمتصفح (كل شي يشتغل إلا تثبيت PWA).
2. للتثبيت كتطبيق: ارفع المجلد على استضافة HTTPS (GitHub Pages / Netlify / Cloudflare Pages)، افتح الرابط بـ Chrome ← ⋮ ← "تثبيت التطبيق". بعدها يشتغل بدون انترنت.
(Chrome لا يسجل Service Worker من ملف محلي file:// ، لازم رابط https أو localhost.)

## Run
`python3 -m http.server 8000` then open http://localhost:8000

## Files
index.html (app) · sw.js (offline cache) · manifest.webmanifest · icons

## Status
See the "Status/الحالة" tab inside the app. Not implemented yet: Cyber, Forensics, AI labs, file compare, 7Z, Capacitor APK project.
