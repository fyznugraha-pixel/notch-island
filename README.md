<div align="center">

<img src="assets/hero.png" alt="Gili for Windows" width="100%" />

# Gili for Windows

A native C++ DirectComposition top-edge Notch, customizable Liquid Glass Taskbar, frameless Direct2D Desktop Widgets, and full-screen StandBy display in one lightweight Windows app.

[Download Installer (v5.4.1)](https://github.com/fyznugraha-pixel/notch-island/releases/latest) · [Release Notes](https://github.com/fyznugraha-pixel/notch-island/releases) · [Discord](https://discord.gg/RJuTNnGFzc) · [Instagram](https://instagram.com/faizngraha) · [Support on Saweria](https://saweria.co/payes)

</div>

---

Gili replaces a stack of single-purpose desktop utilities on Windows 10 and Windows 11. Built on an in-process **Native C++ Direct2D / DirectComposition UI engine** (`gili_ui.dll`, up to 144Hz), the Notch, Taskbar, system flyouts, 40 module popovers, and StandBy run with **zero WebView2 processes on startup** for low idle RAM and instant responsiveness. The core Notch experience is free, while the Gili Pro add-on unlocks the custom Taskbar, native Direct2D Desktop Widgets, and full-screen StandBy mode. Both English and Indonesian interfaces are built in.

## What's New in v5.4.x (`v5.4.1`)

- **Native C++ Zero-WebView2 Engine (`144Hz`):** Dynamic Notch (all 11 tabs, lyrics, Quick Todo, Quick Note, toasts), Gili Taskbar, all system flyouts, 40 module popovers, and StandBy run natively via Direct2D/DirectComposition. The Settings window opens on demand and releases memory automatically when idle.
- **Native Drag & Drop File Shelf on Notch:** Drag files or folders directly from File Explorer onto the Notch to auto-expand a compact drop zone, stash previews instantly, and drag them back out to WhatsApp, Discord, or other folders safely (copy/link semantics).
- **Clear Liquid Glass StandBy Navbar & Adaptive Contrast:** Transparent Liquid Glass top bar and page dots with automatic light/dark ink switching when the backdrop turns bright, narrow-screen compaction, and rock-solid auto-hide during live lyric changes.
- **Dynamic Auto-Layout Popovers & System Flyouts:** Variable-content module popovers (Mini Calendar with slider pagination and GPS-country holidays, Upcoming Events, Focus To-Do, scrollable 20-item Clipboard, Drop Zone, Sound Mixer, Audio Output, Storage, AI Quota) plus Tray, Volume, and Quick Settings flyouts automatically resize to fit content cleanly.
- **Celestial Prayer Tab & Hybrid Football Scoreboard:** The Notch Prayer tab matches the Adhan alert with a 3-tier celestial orbit stage, while the Desktop Football Scoreboard widget works out of the box via ESPN Public API (with optional BYOK providers) and favorite team pinning.
- **Seamless Upgrade Migration:** Automatic one-time migration carries over To-Dos, Notes, Clipboard, Hydration, Habits, Prayer preferences, File Shelf, and Pomodoro state from v5.3.x builds.

## The Notch (Free)

When idle at the screen edge, Gili sits as a compact bar with **7 selectable visual styles** (SF Duotone, Swiss Geometric, Luminous Jewels, Split-Wing, Pixel 8-Bit, Dot Matrix, and Inside-Icon) and 3 customizable slots filled from 14 live stats, or a blank minimal bar. Hover or click to expand it into Control Center, live media playback, and quick productivity tools without switching windows.

<table>
  <tr>
    <td width="50%">
      <img src="assets/notch-control-center.png" alt="Gili Control Center inside the Notch" />
      <p align="center"><strong>Control Center</strong><br />Toggle Wi-Fi, Bluetooth, hotspot, focus mode, screen brightness, master volume, and power actions from one panel.</p>
    </td>
    <td width="50%">
      <img src="assets/notch-media-lyrics.png" alt="Now Playing and synced lyrics inside the Notch" />
      <p align="center"><strong>Now Playing &amp; Synced Lyrics</strong><br />Follow word-by-word synced lyrics, adjust offset timing, seek tracks, or switch between compact, card, and lyric views.</p>
    </td>
  </tr>
</table>

The expanded Notch also includes AI Chat with clean Markdown formatting, Pomodoro timer, Quick To-Do & Quick Note cards, Clipboard history, Celestial Prayer schedule & Adhan alerts, and a native OLE Drag & Drop File Shelf for stashing files or screenshots temporarily. Choose solid black, translucent Liquid Glass, or clear styling, and switch between an edge-anchored notch or a floating pill.

## Custom Taskbar (Gili Pro)

Replace or supplement the default Windows taskbar with a **Floating**, **Anchored**, or **Full-Width** bar assembled from **40 iOS-style full-card modules** (with custom background color & adaptive contrast support) and 14 icon themes. In Full-Width mode, align content Left, Center, or Right across 3 zones, and let Gili automatically reserve the Windows AppBar work area when Auto-Hide is off so maximized windows stop cleanly at the bar edge.

<table>
  <tr>
    <td width="50%">
      <img src="assets/taskbar-volume-mixer.png" alt="Per-app Volume Mixer popover on the Gili Taskbar" />
      <p align="center"><strong>Per-App Volume Mixer</strong><br />Adjust master output, switch audio and microphone devices, and control individual app volumes with native app icons and auto-layout sizing.</p>
    </td>
    <td width="50%">
      <img src="assets/taskbar-clipboard.png" alt="Clipboard History popover on the Gili Taskbar" />
      <p align="center"><strong>Clipboard History &amp; Native Flyouts</strong><br />Scroll through up to 20 recent clipboard items alongside Liquid Glass Start, Search, Quick Settings, Mini Calendar, System Tray, and a realtime WASAPI audio spectrum.</p>
    </td>
  </tr>
</table>

When Gili Taskbar is turned off, Windows restores your previous taskbar auto-hide preference automatically.

## Frameless Desktop Widgets (Gili Pro)

Place up to **35 widget designs** across any monitor directly on your Windows wallpaper, styled with **18 handcrafted visual themes** (from Modern Glass and Cartoon Pop to Pixel 8-Bit, CRT Terminal, Paper Journal, Origami Fold, and Warm Woodcraft) and independent per-widget theme mixing. Rendered natively in Rust using Direct2D, widgets adapt their text contrast automatically between bright and dark wallpapers while keeping empty desktop areas click-through for native Windows right-click menus.

<p align="center">
  <img src="assets/desktop-widgets.png" alt="Frameless Direct2D desktop widgets on Windows wallpaper" width="100%" />
</p>

Available widgets cover multi-style clocks, full-month calendar with multi-day/recurring iCal sync (Google, Outlook, iCloud up to 120 days ahead) and selectable detail levels, grouped To-Do lists, direct-typing paper Sticky Notes, weather and AQI, hybrid Football Scoreboard, currency and gold rates, CPU/RAM/GPU performance, top processes, realtime WASAPI audio visualizer, Now Playing lyrics, Polaroid photo frames, daily prayer schedules, and hydration tracking.

## Full-Screen StandBy Mode (Gili Pro)

Turn an idle monitor or secondary display into a full-stage desk clock, live media and lyrics screen, weather and prayer board, or two-column widget dashboard, framed by a clear transparent Liquid Glass navbar that automatically adapts text contrast on light or dark backdrops.

<p align="center">
  <img src="assets/standby-mode.png" alt="Gili full-screen StandBy view with analog clock and calendar" width="100%" />
</p>

StandBy includes OLED burn-in pixel shifting, automatic red Night Mode, responsive narrow-screen HUD compaction, smooth native DirectComposition media and lyrics rendering, and Deep Eco screensaver dimming when your PC stays unattended.

## Free vs. Gili Pro

| Feature | Free | Gili Pro (One-Time Add-On) |
|---|---|---|
| Native C++ Top Notch, 7 Idle Styles &amp; Control Center | Included | Included |
| Media Mini Player, Synced Lyrics &amp; Share Card Studio | Included | Included |
| AI Chat, Pomodoro, Quick To-Do, Notes, Prayer, Clipboard &amp; Drag-and-Drop Shelf | Included | Included |
| Custom Liquid Glass Taskbar (Floating, Anchored, Full-Width 3-Zone, 40 modules, 14 themes) | - | Included |
| 35 Direct2D Desktop Widgets &amp; 18 Visual Themes (Per-Widget Mix) | - | Included |
| Full-Screen Native StandBy Mode &amp; Deep Eco | - | Included |

Gili Pro is available as a one-time purchase inside the app via Microsoft Store checkout or by redeeming a Microsoft Store product code at [redeem.microsoft.com](https://redeem.microsoft.com).

## Installation &amp; Updates

### Direct Windows Installer

Download the latest signed setup executable (`Gili_5.4.1_x64-setup.exe`) from the [Latest Release](https://github.com/fyznugraha-pixel/notch-island/releases/latest) page and run it. Future updates are delivered automatically inside Gili through the built-in updater backed by GitHub Releases.

### Microsoft Store

You can also install **Gili Notch** from the Microsoft Store app on Windows, where Store builds receive automatic updates through Microsoft Store.

### System Requirements

- Windows 10 (version 1809 / build 17763 or later) or Windows 11, 64-bit (`x64`)
- Direct3D 11 / DirectComposition compatible GPU
- Microsoft Edge WebView2 Runtime (used on demand only when opening the Settings window; pre-installed on Windows 11 and most Windows 10 PCs)

## Support &amp; Repository Note

This public repository distributes compiled Windows installers, release metadata (`latest.json`), and documentation. Application source code is maintained privately.

- Bug reports and feature requests: [GitHub Issues](https://github.com/fyznugraha-pixel/notch-island/issues)
- Community chat and support: [Discord](https://discord.gg/RJuTNnGFzc)
- Updates from the developer: [Instagram (@faizngraha)](https://instagram.com/faizngraha)
- Support development: [Saweria](https://saweria.co/payes)
