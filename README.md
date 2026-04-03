# 📱 DeviceX — iPhone System Info PWA

Безкоштовний хостинг на GitHub Pages + встановлення як додаток на iPhone.

## 🚀 Як захостити на GitHub Pages (безкоштовно)

1. Зайди на [github.com](https://github.com) і створи акаунт (якщо немає)
2. Натисни **New Repository** → назви наприклад `devicex`
3. Завантаж всі файли з цієї папки:
   - `index.html`
   - `manifest.json`
   - `icon-192.svg`
4. Зайди в **Settings → Pages**
5. Обери **Source: Deploy from a branch → main → / (root)**
6. Натисни **Save**
7. Через 1-2 хвилини твій сайт буде на: `https://YOUR_USERNAME.github.io/devicex/`

## 📲 Як додати на екран iPhone

1. Відкрий посилання в **Safari** (не Chrome!)
2. Натисни кнопку **Поділитись** (квадрат зі стрілкою вгору)
3. Прокрути вниз і натисни **"Додати на екран Домів"**
4. Натисни **Додати**
5. Готово! Тепер додаток відкривається як повноцінне iOS app 🎉

## ✨ Функції

- 📱 Device Info — модель, OS, RAM, CPU
- 🔋 Battery — рівень, зарядка, час
- 📶 Network — WiFi/4G тип, швидкість
- 🚀 Speed Test — download, upload, ping, jitter
- 🖥️ Display — роздільність, DPR, гамут
- ⚙️ More — WebGL, GPU, дозволи браузера
- 🌍 Двомовний: EN / УК
- 🌑 Чорний дизайн
- 📤 Share / Copy характеристики

## 🛠 Технічний стек

- Pure HTML + CSS + JS (без залежностей!)
- PWA (manifest + standalone mode)
- Battery API, Network Information API, WebGL
