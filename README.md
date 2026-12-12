<div align="center">
  <img src="public/worswitcher_logo.png" alt="WorSwitcher Logo" width="110" />
  <h1>WorSwitcher</h1>
  <p><strong>Where your Physical makes Digital</strong></p>
  <p>
    An independent, free <strong>Blackmagic ATEM-style Digital Video Switcher & Multi-Bus Routing Matrix</strong> built for churches, ministries, and live production teams.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Version-1.0.0-800020?style=for-the-badge&logo=semver&logoColor=white" alt="Version 1.0.0" />
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-09090B?style=for-the-badge&logo=windows11&logoColor=white" alt="Platform Windows" />
    <img src="https://img.shields.io/badge/Price-Free%20for%20Ministries-9F1239?style=for-the-badge&logo=heart&logoColor=white" alt="Free for Ministries" />
    <img src="https://img.shields.io/badge/Engine-WebGL%20Hardware%20Accelerated-18181B?style=for-the-badge&logo=webgl&logoColor=white" alt="WebGL Engine" />
  </p>
</div>

---

### Why WorSwitcher?
Most church setups overload a single application with camera switching, lyrics projection, and RTMP livestreaming simultaneously—causing GPU lag and operator confusion. **WorSwitcher** separates the workload like a dedicated broadcast control room:
* **WorSwitcher** acts as your standalone **Hardware-Style Video Switcher & Matrix Router**.
* **Presentation Software** (ProPresenter, FreeShow, PowerPoint) feeds into WorSwitcher via NDI, HDMI Capture, or Window Capture.
* **OBS Studio** pulls a clean, switched feed from WorSwitcher via **Dedicated NDI® Output** to handle RTMP livestream encoding.

---

### Core Features
* **ATEM-Style Multi-Bus Routing Matrix:** Create, rename, and control multiple independent Output Buses (`Output 1`, `Output 2`, `Output 3...`) simultaneously—send cameras with lower-third lyrics to your livestream while routing clean camera feeds to stage displays.
* **Zero-Lag Sources List & Dual-Monitor View:** Lightweight **Sources List** paired with two dedicated monitors (**PVW** in Green, **PGM** in Red) displaying the active Output Bus header so operators never lose track during live services.
* **Camera Edit & PiP Compositor:** Layer secondary cameras, NDI streams, or window captures over any active camera with X/Y axis positioning, scaling, and one-click alignment controls.
* **WebGL GPU Signal & Keying Rack:** Real-time per-camera **Luma Key** (removes black backgrounds from lyrics), **Chroma Key**, **RGBY Color Balance**, Brightness, Contrast, and Noise/Grain adjustments.
* **Multi-Destination Output Routing:** Assign each Output Bus independently to **Physical HDMI Screens**, **Borderless Pop-Out Windows**, or **Dedicated NDI® Streams**.
* **Multi-Camera ISO Recording:** Record multiple switched outputs and raw camera sources simultaneously directly to local MP4/WebM files.
* **Wireless Phone Remote Control:** Scan the built-in QR code and enter the 4-digit PIN to control camera switching and transitions from any smartphone over local Wi-Fi—no mobile app installation required.

---

### Option 1: Quick Terminal Install (Windows PowerShell)
Open **Windows Terminal** or **PowerShell** (`Win + X` → **Terminal**) and paste this command to automatically download and launch the latest **WorSwitcher** installer:

```powershell
irm [https://github.com/zebbypogi/WorSwitcher/releases/latest/download/WorSwitcher.Setup.1.0.0.exe](https://github.com/zebbypogi/WorSwitcher/releases/latest/download/WorSwitcher.Setup.1.0.0.exe) -OutFile "$env:TEMP\WorSwitcherSetup.exe"; Start-Process "$env:TEMP\WorSwitcherSetup.exe"
