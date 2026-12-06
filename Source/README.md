# Mansur Kussan — Personal Portfolio

A responsive, multilingual (English / Russian / Kazakh) personal portfolio for the Software Engineering TSIS #01 assignment.

## Content
- Education: KBTU, Information Systems (2024 – present); Lyceum No. 11, Uralsk (graduated 2024)
- Selected courses: PP1 (C++), PP2 (Python), Calculus 1, Introduction to Oil and Gas, Russian
- Achievements: Regional Physics Olympiad 2022–2023 (3rd), NatRoboCom 3-time champion 2021–2023, Roboland 2023 international (1st)
- Extracurricular: FACES, BigCityLife
- Interests: programming, English, gaming, football, gym; plans: master's degree and internship
- Skills: Python, C++, HTML/CSS (learning); JavaScript, SQL, Git/GitHub, Node.js/NestJS, Cisco Packet Tracer (basic knowledge)
- Projects: Food Delivery System (public team repository linked), Iranian Customer Churn Prediction, Web Development Projects, Personal Portfolio Website
- Contact: email, GitHub, Telegram (no phone number, address or documents are published)

## Technologies
HTML5, CSS3, vanilla JavaScript. No frameworks, no build step, no external dependencies.

## Structure
- `index.html` — semantic page structure; text carries `data-i18n` keys
- `script.js` — translations (EN/RU/KK), language switching (incl. page title, meta description, image alt), theme toggle, mobile menu
- `style.css` — layout, dark/light themes, responsive rules
- `mansur-profile.jpeg` — profile photo (own photograph)

## Run locally
Open `index.html`, or run `python -m http.server 8000` in this folder and open http://localhost:8000.

## Deploy (InfinityFree)
Upload the contents of this folder into `htdocs` through File Manager, then open the HTTPS version of the subdomain.

## Languages
The selector in the header switches English, Russian and Kazakh. The choice is remembered in the browser (localStorage, wrapped in try/catch).
