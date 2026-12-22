# Robotic Arms Lab

[Open the course in English](https://qoraraf.github.io/build_robotic_arms/?lang=en) · [افتح الدورة بالعربية](https://qoraraf.github.io/build_robotic_arms/?lang=ar)

A bilingual Arduino course from Creativity Oasis. The outline lists all ten modules. Modules 1–3 contain eight interactive projects in total, with simulations, wiring diagrams, code and challenges. Modules 4–10 are planned.

- [Servo motor basics](module-01.html) covers positioning, push buttons and a potentiometer.
- [Two-link robotic arm](module-02.html) covers assembly, alignment and independent control of two joints.
- [2D inverse kinematics](module-03.html) uses XY targets, two 100 mm links and a live angle calculation. FindAngles prints the result. AimAtPoint checks the example travel limits before commanding D3 and D5.

## Run the course

Serve these files together at the root of a static website, or open index.html after extracting the complete folder. No build or package installation is needed. Each page embeds its own assets. WebGL enables the 3D lab. The lessons include an alternative view for browsers without WebGL.

On GitHub Pages, use the main branch and the repository root as the publishing source. Links are relative and work under a project subpath. To open an Arabic project directly, use module-02.html?lang=ar&project=2.

Progress is stored in the current browser on the current device. Local file storage may vary by browser. There is no sign-in, analytics, or server storing student data.

## Teaching

Each module suggests a 90-minute session. Simulations model ideal movement. The downloadable sketches require an instructor to verify the hardware, wiring, power supply and servo travel before use. The sketches have not been verified on a physical arm.

## Credits



# Robotic Arms Lab · مختبر الأذرع الروبوتية

**Creativity Oasis · واحة الابتكار**  
**10 modules · 29 projects** · **10 وحدات · 29 مشروعًا**

[Open the lab in English](https://qoraraf.github.io/build_robotic_arms/?lang=en) · [افتح المختبر بالعربية](https://qoraraf.github.io/build_robotic_arms/?lang=ar)

Start with a single servo, then teach a robotic arm to reach a point, trace a cube and move an object between two locations. You can complete all 29 projects in a browser without an Arduino board.

ابدأ بمحرّك سيرفو واحد، ثم برمج ذراعًا روبوتية لتصل إلى نقطة محدّدة، وتتتبّع أضلاع مكعّب، وتنقل قطعة من مكان إلى آخر. يمكنك تنفيذ المشاريع الـ29 في المتصفّح دون الحاجة إلى لوحة أردوينو.

## First project · مشروعك الأول

**English**

1. Open [Make a servo move](https://qoraraf.github.io/build_robotic_arms/module-01.html?lang=en&project=1). In **Learn**, predict where the servo will stop.
2. In **Code**, change an angle and run the simulation. Change only the delay next. Which setting changes where the arm stops?
3. In **Challenge**, complete the activity and answer the question correctly to record your progress.

**العربية**

1. افتح مشروع [حرّك محرّك السيرفو](https://qoraraf.github.io/build_robotic_arms/module-01.html?lang=ar&project=1). في تبويب **تعلّم**، توقّع أين سيتوقّف المحرّك.
2. في **البرمجة**، عدّل إحدى الزوايا وشغّل المحاكاة. ثم غيّر زمن الانتظار وحده. أيّ إعداد يغيّر موضع التوقّف؟
3. في **التحدّي**، أنجز النشاط وأجب عن السؤال بشكل صحيح ليُسجَّل تقدّمك.

## Course outline · خطّة الدورة

| # | English | العربية | Projects · المشاريع |
|:--:|:--|--:|:--:|
| 01 | [Servo motor basics](https://qoraraf.github.io/build_robotic_arms/module-01.html?lang=en) | [أساسيات محرّك السيرفو](https://qoraraf.github.io/build_robotic_arms/module-01.html?lang=ar) | 3 |
| 02 | [Two degrees of freedom](https://qoraraf.github.io/build_robotic_arms/module-02.html?lang=en) | [درجتا الحرية](https://qoraraf.github.io/build_robotic_arms/module-02.html?lang=ar) | 3 |
| 03 | [2D inverse kinematics](https://qoraraf.github.io/build_robotic_arms/module-03.html?lang=en) | [الحركيات العكسية ثنائية الأبعاد](https://qoraraf.github.io/build_robotic_arms/module-03.html?lang=ar) | 2 |
| 04 | [More links, more precision](https://qoraraf.github.io/build_robotic_arms/module-04.html?lang=en) | [وصلات أكثر، دقّة أعلى](https://qoraraf.github.io/build_robotic_arms/module-04.html?lang=ar) | 4 |
| 05 | [Joystick control](https://qoraraf.github.io/build_robotic_arms/module-05.html?lang=en) | [التحكّم بعصا التوجيه](https://qoraraf.github.io/build_robotic_arms/module-05.html?lang=ar) | 2 |
| 06 | [Intermediate inverse kinematics](https://qoraraf.github.io/build_robotic_arms/module-06.html?lang=en) | [الحركيات العكسية المتوسّطة](https://qoraraf.github.io/build_robotic_arms/module-06.html?lang=ar) | 4 |
| 07 | [3D robotic arms](https://qoraraf.github.io/build_robotic_arms/module-07.html?lang=en) | [الأذرع الروبوتية ثلاثية الأبعاد](https://qoraraf.github.io/build_robotic_arms/module-07.html?lang=ar) | 2 |
| 08 | [Rotary encoder control](https://qoraraf.github.io/build_robotic_arms/module-08.html?lang=en) | [التحكّم بالمشفّر الدوّار](https://qoraraf.github.io/build_robotic_arms/module-08.html?lang=ar) | 2 |
| 09 | [3D inverse kinematics](https://qoraraf.github.io/build_robotic_arms/module-09.html?lang=en) | [الحركيات العكسية ثلاثية الأبعاد](https://qoraraf.github.io/build_robotic_arms/module-09.html?lang=ar) | 4 |
| 10 | [Advanced engineering](https://qoraraf.github.io/build_robotic_arms/module-10.html?lang=en) | [الهندسة المتقدّمة](https://qoraraf.github.io/build_robotic_arms/module-10.html?lang=ar) | 3 |

**Try a 3D challenge.** [Trace all twelve cube edges](https://qoraraf.github.io/build_robotic_arms/module-09.html?lang=en&project=3) and count how many edges the arm travels twice to return to its starting point.

**جرّب تحدّيًا ثلاثي الأبعاد.** [تتبّع أضلاع المكعّب الاثني عشر](https://qoraraf.github.io/build_robotic_arms/module-09.html?lang=ar&project=3) واحسب عدد الأضلاع التي تمرّ بها الذراع مرتين لتعود إلى نقطة البداية.

## Using the lab · استخدام المختبر

- **Navigation.** Use **Previous**, **Outline** and **Next** to move between modules in your chosen language. Progress is saved in the current browser when local storage is available.
- **Teaching.** Each module includes an instructor guide and a build guide. You can copy the Arduino sketch or download it as an `.ino` file. In Modules 3 and 7–10, the sketches print results to the Serial Monitor at 9600 baud without driving motors.
- **Local use.** Keep `index.html` and `module-01.html` through `module-10.html` together. Open `index.html` in a browser with JavaScript enabled. No build step is required.

- **التنقّل.** استخدم **السابق** و**الخطة** و**التالي** للتنقّل بين الوحدات بلغتك المختارة. يحفظ المتصفّح تقدّمك عند إتاحة التخزين المحلي.
- **للمدرّبين.** تضمّ كل وحدة دليلًا للمدرّب ودليلًا للتركيب. يمكنك نسخ برنامج الأردوينو أو تنزيله بصيغة `.ino`. في الوحدة 3 والوحدات من 7 إلى 10، تعرض البرامج النتائج على المراقب التسلسلي بسرعة 9600 بود دون تشغيل المحرّكات.
- **التشغيل المحلي.** ضع ملف `index.html` وملفات الوحدات من `module-01.html` إلى `module-10.html` في مجلّد واحد. افتح `index.html` في متصفّح يدعم JavaScript. لا تحتاج إلى تثبيت أي برامج إضافية.

## Credits · المراجع والأدوات

The lessons draw on Matt Eaton’s *Make: Robotic Arms*. The lab loads [Three.js](https://threejs.org/) for 3D models and [Noto Kufi Arabic](https://fonts.google.com/noto/specimen/Noto+Kufi+Arabic) for text. If Three.js or WebGL is unavailable, the lab switches to a 2D view.

تستند الدروس إلى كتاب *Make: Robotic Arms* لمات إيتون. يستخدم المختبر مكتبة Three.js للنماذج ثلاثية الأبعاد وخط Noto Kufi Arabic للنصوص. عند تعذّر تحميل المكتبة أو تشغيل WebGL، ينتقل المختبر إلى العرض ثنائي الأبعاد.

The lessons draw on Matt Eaton’s *Make: Robotic Arms*. See the [author's companion repository](https://github.com/ACBRrobotics/Make_Robotic_Arms). The course does not distribute the book.

Three.js and Lucide notices are included in the module files. The embedded Noto Kufi Arabic font is distributed under the SIL Open Font License 1.1, included in each HTML file.
