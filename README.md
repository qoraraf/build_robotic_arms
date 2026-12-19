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

The lessons draw on Matt Eaton’s *Make: Robotic Arms*. See the [author's companion repository](https://github.com/ACBRrobotics/Make_Robotic_Arms). The course does not distribute the book.

Three.js and Lucide notices are included in the module files. The embedded Noto Kufi Arabic font is distributed under the SIL Open Font License 1.1, included in each HTML file.
