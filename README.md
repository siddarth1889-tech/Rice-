# FCI Rice Inspector — Android starter project

## What is included
- Native Android Java app (Android Studio project)
- English / Hindi UI toggle
- Raw and parboiled rice selection
- Existing procurement broken limits: raw 25%, parboiled 16%
- Improved broken limits: raw 10%, parboiled 5%
- 20 g default sample and weight-based calculations
- Small broken recorded as a subset of total broken (1% cap)
- Fragments shorter than 1/8 kernel length recorded separately as organic foreign matter
- Camera capture for sample evidence (camera thumbnail only)
- Shareable text inspection report

## Important limitation
This is a first functional prototype, not an officially approved FCI/QMS application. The camera currently captures an evidence photo; it does **not** perform automatic grain segmentation or AI classification. A photo-only system cannot determine weight reliably. For an operational AI feature, collect labelled rice images paired with laboratory/balance weights and validate the model against the FCI method. Keep all official acceptance decisions based on the applicable circular, representative sampling, and approved testing method.

## Build an APK
1. Install Android Studio (latest stable) on a computer.
2. Open this project folder (`FCI_Rice_Inspector`) in Android Studio.
3. Allow Gradle sync; use JDK 17 and Android SDK platform 35.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio will produce `app-debug.apk` under `app/build/outputs/apk/debug/`.
6. Transfer the APK to the Android phone, allow installation from that source, and install.

No Android SDK/Gradle build environment was available in the creation environment, so an APK binary is not included in this ZIP.

## Calculation
Broken % = (total broken weight / representative sample weight) × 100.
Small broken % = (small broken weight / representative sample weight) × 100.
Small broken must be entered as a subset of total broken, not added a second time.
The current code flags the selected broken limit and the 1% small-broken cap only. It does not calculate an overall quality acceptance decision.

## FCI references used for initial rule set
- FCI Quality Control Manual, 27-06-2024: https://www.fciqms.in/dfpd/assets/images/pdf/Quality_Contol_Manual_27.06.2024.pdf
- FCI uniform specifications / KMS 2023-24: https://fci.gov.in/admin/storage/ckeditor/Uniform_specification_KMS_2023-24_1708340121.pdf
- PIB improved rice announcement, 02-07-2026: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2280307&lang=2&reg=48
- PIB/DFPD review and rollout update: https://www.pib.gov.in/PressReleaseIframePage.aspx?PRID=2305725&lang=2&reg=48

Before deployment, replace hard-coded limits with a versioned specification table tied to the exact KMS, procurement/distribution stage, grade, and applicable FCI/DFPD circular/SOP.
