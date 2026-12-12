<div align="center">
  <img src="public/worswitcher_logo.png" alt="WorSwitcher Logo" width="110" />
  <h1>WorSwitcher</h1>
  <p><strong>Where your Physical makes Digital</strong></p>
  <p>
    An independent, free, and open-source <strong>Blackmagic ATEM-style Digital Video Switcher & Multi-Bus Routing Matrix</strong> built for churches, ministries, and live production teams.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Version-1.0.0-800020?style=for-the-badge" alt="Version 1.0.0" />
    <img src="https://img.shields.io/badge/Platform-Windows-09090B?style=for-the-badge&logo=windows" alt="Platform Windows" />
    <img src="https://img.shields.io/badge/License-Open%20Source-9F1239?style=for-the-badge" alt="Open Source" />
    <img src="https://img.shields.io/badge/Engine-Electron%20%2B%20WebGL-18181B?style=for-the-badge" alt="Electron + WebGL" />
  </p>
</div>

---

### 🎯 Why WorSwitcher?
Most church setups overload a single app with camera switching, lyrics projection, and RTMP livestreaming all at once—causing lag and operator confusion. **WorSwitcher** separates the workload like a real broadcast control room:
* **WorSwitcher** acts as your dedicated **Hardware-Style Video Switcher & Matrix Router**.
* **Presentation Apps** (ProPresenter, FreeShow, PowerPoint) feed into WorSwitcher via NDI, HDMI Capture, or Window Capture.
* **OBS Studio** pulls a clean, switched feed from WorSwitcher via **Dedicated NDI® Output** to handle RTMP livestream encoding.

---

### ✨ Core Features
* **🎛️ ATEM-Style Multi-Bus Routing Matrix:** Create, rename, and control multiple independent Output Buses (`Output 1`, `Output 2`, `Output 3...`) simultaneously—send cameras with lower-third lyrics to your livestream while sending clean camera feeds to stage screens.
* **🖥️ Zero-Lag Sources List & Dual-Monitor View:** Lightweight **Sources List** paired with two dedicated monitors (**PVW** in Green, **PGM** in Red) displaying the active Output Bus header so operators never get confused during live services.
* **📐 Camera Edit & PiP Compositor:** Layer secondary cameras, NDI streams, or window captures over any active camera with X/Y axis positioning, scaling, and one-click centering buttons.
* **🎨 WebGL GPU Signal & Keying Rack:** Real-time per-camera **Luma Key** (removes black backgrounds from lyrics), **Chroma Key**, **RGBY Color Balance**, Brightness, Contrast, and Noise/Grain controls.
* **📡 Multi-Destination Output Routing:** Assign each Output Bus independently to **Physical HDMI Screens**, **Borderless Pop-Out Windows**, or **Dedicated NDI® Streams**.
* **⏺️ Multi-Camera ISO Recording:** Record multiple switched outputs and raw camera sources simultaneously directly to local MP4/WebM files.
* **📱 Wireless Phone Remote Control:** Scan the built-in QR code and enter the 4-digit PIN to control camera switching and transitions from any smartphone over local Wi-Fi—no mobile app install required.

---

### 📥 Download & Install (Windows)
1. Go to the [**Releases**](https://github.com/zebbypogi/WorSwitcher/releases) page.
2. Download **`WorSwitcher Setup 1.0.0.exe`** under **Assets**.
3. Run the installer and follow the setup wizard *(if Windows SmartScreen appears, click **More info** → **Run anyway**)*.
4. Launch **WorSwitcher** from your Desktop shortcut. Built-in auto-updates will notify you whenever a new release is published!

---

### 🛠️ Run From Source (For Developers)
Want to customize or contribute to **WorSwitcher**?

```bash
# 1. Clone the repository
git clone [https://github.com/zebbypogi/WorSwitcher.git](https://github.com/zebbypogi/WorSwitcher.git)

# 2. Enter the project directory
cd WorSwitcher

# 3. Install dependencies
npm install

# 4. Run in development mode
npm run dev

# 5. Build standalone Windows .exe installer
npm run build
