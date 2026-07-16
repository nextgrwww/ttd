
# 📋 E‑Ink Smart Dashboard

A minimalist, self‑contained HTML dashboard that mimics the look and feel of an e‑ink display.  
It helps you manage your daily tasks and appointments with a clean, distraction‑free interface — all data stays in your browser’s local storage.

![Dashboard preview](screenshot.png)  
*(Add a screenshot of the dashboard for a quick visual.)*

---

## ✨ Features

- **Tasks** – Add, check off, or delete to‑do items.  
  Remaining task count updates automatically.
- **Appointments** – Store events with a title and time (auto‑formatted to 12‑hour display).
- **Live Clock** – Shows the current time in the status bar.
- **Local Persistence** – All data is saved in your browser’s `localStorage` – no server required.
- **Import / Export** – Backup or migrate your data with a single click (JSON format).
- **E‑Ink Aesthetic** – Designed with a soft paper‑like background, subtle borders, and a device bezel.

---

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/eink-dashboard.git
   cd eink-dashboard
   ```

2. **Open `index.html`**  
   Just double‑click the file, or serve it with any static server (e.g., VS Code Live Server).

3. **Start using the dashboard**  
   - Add tasks and appointments directly in the interface.
   - Changes are saved automatically.

---

## 💾 Data Storage & Backup

- **Saved automatically** in your browser’s `localStorage` under the key `smart-dashboard-data`.
- **Export** – Click *Export Data* to download a `dashboard-backup.json` file.
- **Import** – Click *Import Data* and select a previously exported JSON file to restore your dashboard state.

---

## 🔧 Customisation

All styles are defined in the `<style>` block at the top of the HTML.  
You can easily tweak colours, fonts, or the device bezel appearance by modifying the CSS variables:

```css
:root {
  --bg-color: #f4f5f5;
  --text-main: #111111;
  --text-muted: #6b7280;
  --border-color: #d1d5db;
  --bezel: #0a0a0a;
  --accent: #2563eb;
}
```

---

## 📜 Version History

- **Current version** – Non‑password protected (reverted from an earlier encrypted variant to resolve bugs and simplify the user experience).
- Previous attempts included a password‑protected mode, but it was removed due to stability issues.

---

## 🤝 Contributing

Contributions are welcome! If you have ideas for improvements or find a bug, please open an issue or submit a pull request.

---

## 📄 License

This project is open‑source and available under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements

Built with plain HTML, CSS, and JavaScript – no external libraries, frameworks, or dependencies.  
Inspired by the calm, focused aesthetic of e‑ink displays.
