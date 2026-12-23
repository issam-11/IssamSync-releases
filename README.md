# IssamSync — Releases

Official update channel for **IssamSync**, a panel for Adobe Premiere Pro that syncs multi-camera video with audio from separate recorders (weddings and events). Analysis runs locally on the editor's computer; no media is ever uploaded.

![IssamSync panel (illustration with sample data)](IssamSync-preview.svg)

## What is in this repository

Only two things are published here, in each Release:

- the signed update package (`IssamSync_vX.Y.Z.zip`)
- `latest.json`, a small signed file that tells the panel which version is newest

The panel checks `latest.json` about every 12 hours. It installs an update only if the signature, size and checksum all match, and it keeps a backup so it can roll back if the update fails. Source code, license keys and customer data are never stored here.

## نبذة بالعربية

هذا المستودع هو قناة تحديثات **IssamSync** (إضافة لبرنامج Premiere Pro لمزامنة كاميرات الفيديو مع تسجيل الصوت المنفصل). يحتوي فقط على حزمة التحديث الموقّعة وملف `latest.json`. يتحقق البرنامج من التوقيع قبل التثبيت، ولا يُرفع أي فيديو أو صوت من جهاز المصوّر.
