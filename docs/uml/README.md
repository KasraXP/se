# طراحی FindIt | سامانه اشیای گمشدهٔ دانشگاه
[سند مبنا](../../SRS_README.md) · نمودارها مطابق نیازمندی‌های نسخه 0.1 سند SRS تنظیم شده‌اند. شناسه‌ها (UR/FR/BR/NFR/C/A) به همان سند ارجاع دارند. نام متدها و مسیرها پیشنهادی‌اند و مسیرهای سرویس زیر /api قرار دارند. در تمام عملیات خصوصی نقش و تطابق هویت با مسیر بررسی شود و در خطا وضعیت قبلی حفظ شود.
برای بازتولید از ریشه مخزن با PlantUML 1.2025.4 دستور `plantuml -tsvg docs/uml/*/*.puml` را اجرا کنید (بدون Graphviz نیز کار می‌کند؛ PlantUML از چیدمان داخلی خود استفاده می‌کند).

## 01-use-case

نمودار | مبنا | فایل
---|---|---
[UC-01 · Overview](01-use-case/UC-01.svg) | 4.1 / 4.2 / 4.3 | [PlantUML](01-use-case/UC-01.puml)
[UC-02 · Registered user](01-use-case/UC-02.svg) | 6.2.2 | [PlantUML](01-use-case/UC-02.puml)
[UC-03 · Guest](01-use-case/UC-03.svg) | 6.2.3 | [PlantUML](01-use-case/UC-03.puml)
[UC-04 · Admin](01-use-case/UC-04.svg) | 6.2.4 | [PlantUML](01-use-case/UC-04.puml)
[UC-05 · Ownership claim](01-use-case/UC-05.svg) | 4.1 / BR-3..7 | [PlantUML](01-use-case/UC-05.puml)

## 02-class

نمودار | مبنا | فایل
---|---|---
[CD-01 · Domain](02-class/CD-01.svg) | 6.4.3 / BR-3,6,7 | [PlantUML](02-class/CD-01.puml)
[CD-02 · Accounts](02-class/CD-02.svg) | A-3 / FR-1.1 / NFR-SEC2,3 | [PlantUML](02-class/CD-02.puml)
[CD-03 · Reports, claims and handover](02-class/CD-03.svg) | 6.2.2 / FR-3.5.1 / BR-1..7,10,11 | [PlantUML](02-class/CD-03.puml)
[CD-04 · Services](02-class/CD-04.svg) | 6.2 / BR-1..11 | [PlantUML](02-class/CD-04.puml)
[CD-05 · Storage](02-class/CD-05.svg) | 6.4.3 / FR-0.1 / NFR-R2 | [PlantUML](02-class/CD-05.puml)
[CD-06 · Statistics and matches](02-class/CD-06.svg) | FR-1.7.1 / FR-2.4.1 / FR-3.7.1 | [PlantUML](02-class/CD-06.puml)
[CD-07 · REST projections](02-class/CD-07.svg) | 6.4.1 / BR-4 / UR-4.5 | [PlantUML](02-class/CD-07.puml)

## 03-sequence

نمودار | مبنا | فایل
---|---|---
[SD-01 · Registration](03-sequence/SD-01.svg) | FR-1.1 | [PlantUML](03-sequence/SD-01.puml)
[SD-02 · Login](03-sequence/SD-02.svg) | FR-1.2 / FR-3.1 | [PlantUML](03-sequence/SD-02.puml)
[SD-03 · Lost report](03-sequence/SD-03.svg) | FR-1.3 / BR-1,2 | [PlantUML](03-sequence/SD-03.puml)
[SD-04 · Found report](03-sequence/SD-04.svg) | FR-1.4 / BR-1,2 | [PlantUML](03-sequence/SD-04.puml)
[SD-05 · Edit or cancel own report](03-sequence/SD-05.svg) | FR-1.5 / BR-11 | [PlantUML](03-sequence/SD-05.puml)
[SD-06 · Search found items](03-sequence/SD-06.svg) | FR-1.6 / FR-2.2 | [PlantUML](03-sequence/SD-06.puml)
[SD-07 · Suggested matches](03-sequence/SD-07.svg) | FR-1.7 / BR-9 | [PlantUML](03-sequence/SD-07.puml)
[SD-08 · Submit ownership claim](03-sequence/SD-08.svg) | FR-1.8 / BR-10 | [PlantUML](03-sequence/SD-08.puml)
[SD-09 · Track own reports and claims](03-sequence/SD-09.svg) | FR-1.9 / BR-4 | [PlantUML](03-sequence/SD-09.puml)
[SD-10 · Finder decides claim](03-sequence/SD-10.svg) | FR-1.11 / BR-3,4,5 | [PlantUML](03-sequence/SD-10.puml)
[SD-11 · Guest browse](03-sequence/SD-11.svg) | FR-2.1 / FR-2.2 / BR-4 | [PlantUML](03-sequence/SD-11.puml)
[SD-12 · Admin review reports](03-sequence/SD-12.svg) | FR-3.2 | [PlantUML](03-sequence/SD-12.puml)
[SD-13 · Moderate report](03-sequence/SD-13.svg) | FR-3.3 | [PlantUML](03-sequence/SD-13.puml)
[SD-14 · Admin decides disputed claim](03-sequence/SD-14.svg) | FR-3.4 / BR-3,5 | [PlantUML](03-sequence/SD-14.puml)
[SD-15 · Record handover](03-sequence/SD-15.svg) | FR-3.5 / BR-6,7 | [PlantUML](03-sequence/SD-15.puml)
[SD-16 · Manage categories and locations](03-sequence/SD-16.svg) | FR-3.6 / BR-8 | [PlantUML](03-sequence/SD-16.puml)
[SD-17 · Persistence](03-sequence/SD-17.svg) | FR-0.1 / NFR-R1,2 | [PlantUML](03-sequence/SD-17.puml)

## 04-activity

نمودار | مبنا | فایل
---|---|---
[AD-01 · Registration](04-activity/AD-01.svg) | FR-1.1 | [PlantUML](04-activity/AD-01.puml)
[AD-02 · Login](04-activity/AD-02.svg) | FR-1.2 / FR-3.1 | [PlantUML](04-activity/AD-02.puml)
[AD-03 · Report validation](04-activity/AD-03.svg) | FR-1.3 / FR-1.4 / BR-1,2 | [PlantUML](04-activity/AD-03.puml)
[AD-04 · Search](04-activity/AD-04.svg) | FR-1.6 / FR-2.2 | [PlantUML](04-activity/AD-04.puml)
[AD-05 · Suggested matches](04-activity/AD-05.svg) | FR-1.7 / BR-9 | [PlantUML](04-activity/AD-05.puml)
[AD-06 · Submit claim](04-activity/AD-06.svg) | FR-1.8 / BR-3,10 | [PlantUML](04-activity/AD-06.puml)
[AD-07 · Claim decision](04-activity/AD-07.svg) | FR-1.11 / FR-3.4 / BR-3,4,5 | [PlantUML](04-activity/AD-07.puml)
[AD-08 · Handover](04-activity/AD-08.svg) | FR-3.5 / BR-6,7 | [PlantUML](04-activity/AD-08.puml)
[AD-09 · Admin statistics](04-activity/AD-09.svg) | FR-2.4 / FR-3.7 / BR-6 | [PlantUML](04-activity/AD-09.puml)

## 05-state-machine

نمودار | مبنا | فایل
---|---|---
[SM-01 · User account](05-state-machine/SM-01.svg) | FR-3.8.1 / UR-3.8 | [PlantUML](05-state-machine/SM-01.puml)
[SM-02 · Found item](05-state-machine/SM-02.svg) | 6.2 / BR-3,6 | [PlantUML](05-state-machine/SM-02.puml)
[SM-03 · Lost report](05-state-machine/SM-03.svg) | 6.2 / BR-6,7,11 | [PlantUML](05-state-machine/SM-03.puml)
[SM-04 · Claim lifecycle](05-state-machine/SM-04.svg) | FR-1.8 / BR-3,5,10 | [PlantUML](05-state-machine/SM-04.puml)

## 06-component

نمودار | مبنا | فایل
---|---|---
[CO-01 · Components](06-component/CO-01.svg) | 6.2 / NFR-M1 | [PlantUML](06-component/CO-01.puml)

## 07-package

نمودار | مبنا | فایل
---|---|---
[PK-01 · Packages](07-package/PK-01.svg) | 6.2 / NFR-M1 | [PlantUML](07-package/PK-01.puml)

## 08-deployment

نمودار | مبنا | فایل
---|---|---
[DP-01 · Deployment](08-deployment/DP-01.svg) | C-1 / C-2 | [PlantUML](08-deployment/DP-01.puml)
