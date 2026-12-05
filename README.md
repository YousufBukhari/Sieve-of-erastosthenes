# ✨ Sieve of Eratosthenes, drawn in light

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Canvas](https://img.shields.io/badge/Canvas-2D-8A2BE2?style=flat)
![Web Audio](https://img.shields.io/badge/Web%20Audio-API-f2c46b?style=flat)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen?style=flat)

An interactive visualization of the oldest known method for finding prime numbers. Every number from 0 to n sits on a glowing line. Each prime sends out a wave that loops over and under the line in arcs exactly p wide, landing on 2p, 3p, 4p … and crossing each one off. The numbers no wave ever touches are the primes.

🔗 **Live demo:** [https://yousufbukhari.github.io/Sieve-of-erastosthenes/](https://yousufbukhari.github.io/Sieve-of-erastosthenes/)

## 🌟 Features

- 🎛️ **Two modes**
  - 🌊 **Together**: the camera starts close on 0 to 7 and slowly pulls back. Primes light up one at a time as they come into view, and many waves flow at once.
  - 🔢 **One by one**: the true sieve order. The smallest number still standing is prime, its wave runs, and then the next survivor goes.
- ♾️ **Any n**: pick 30, 60, 100 or 200, or type any number. Large values (1,000 to 10,000) turn into dense golden lace.
- 🎵 **Harmonic-series sound**: each prime plays its own harmonic of a low drone. 2 is the octave, 3 the fifth, 5 a pure third and 7 the blue seventh, and bigger primes drift into stranger notes between the keys. When a wave lands on a number that's already crossed off, it plays a chord made of that number's prime factors.
- 🎬 **Film mode**: the page fades to black and the animation takes over the screen.
- 💫 **Details**
  - 🌉 Twin primes get a violet bridge between them.
  - 🌫️ Crossed-off numbers fade away.
  - 🔔 A roll call of every prime plays at the end.
  - 👆 Hover or tap any number to see what happened to it.

## 🧮 How the sieve works

1. ✍️ Write down every whole number from 2 up to n.
2. 🔍 The smallest number not yet struck out is prime.
3. ❌ Strike out every multiple of it. That is one wave.
4. 🔁 Repeat with the next survivor.

✅ Whatever is never struck out is prime.

📜 The method is credited to **Eratosthenes of Cyrene** (c. 276 – c. 194 BCE), who ran the Library of Alexandria. It comes down to us through Nicomachus of Gerasa's *Introduction to Arithmetic* (around 100 CE).

## 🚀 Run it

📄 It's a single self-contained `index.html` with no build step and no dependencies.

- 💻 **Locally:** open it in any modern browser.
- 🌐 **GitHub Pages:** **Settings → Pages → Deploy from branch → `main` / root**

🔤 The only outside request is for the Google Fonts typefaces; if that fails, the page falls back to built-in fonts.

## 🛠️ Built with

- 🖼️ HTML Canvas
- 🔊 Web Audio API
- ⚡ Plain JavaScript

## 👤 Author

**Yousuf Ali**

[![GitHub](https://img.shields.io/badge/GitHub-YousufBukhari-181717?style=flat&logo=github&logoColor=white)](https://github.com/YousufBukhari)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yousuf%20Ali-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yousuf-ali-b95986182)
