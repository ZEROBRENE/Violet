VIOLET

Your desktop. Reimagined.

A futuristic purple-themed Windows desktop customization by ZEROBRENE.

VIOLET transforms the traditional Windows desktop into a clean, modern interface featuring custom Rainmeter widgets, an interactive application launcher, a purple aesthetic and translucent UI elements.

Preview


<img width="1366" height="768" alt="love" src="https://github.com/user-attachments/assets/cd66ffc6-d5c5-422d-b615-1703ba04e057" />


Features


- Custom Interface: A futuristic desktop layout with a distinctive purple aesthetic.
- Interactive App Launcher: Search, launch and organize your applications.
- Custom Clock: Minimal clock with a soft purple appearance.
- Top Navigation Bar: A clean desktop navigation interface.
- Live Visualizer: Audio-reactive desktop visualizer.
- Custom Desktop Frame: A distinctive framed desktop layout.
- Purple Wallpaper: Darkened and purple-graded wallpaper.
- Transparent Taskbar: A cleaner Windows taskbar appearance.
- Explorer Customization: Additional visual effects for File Explorer.
- Power Controls: Convenient lock, sleep, shutdown and restart controls.

Requirements

- Windows 10 or 11
- PowerShell.
- Administrator privileges.
- Internet connection for downloading dependencies.

Installation

Step 1 — Download VIOLET

Download "purple-desktop-complete.ps1" from this repository and save it in your Downloads folder.

Step 2 — Add your wallpaper

Save your preferred wallpaper in your Downloads folder with this exact filename:

"cooll.png"

Step 3 — Run VIOLET

Open PowerShell as Administrator and paste the following command:

$d=(New-Object -ComObject Shell.Application).NameSpace('shell:Downloads').Self.Path; Set-ExecutionPolicy -Scope Process Bypass -Force; Unblock-File "$d\purple-desktop-complete.ps1"; & "$d\purple-desktop-complete.ps1"

Follow the instructions displayed by the installer.

Dependencies

VIOLET uses third-party software and components, including:

- Rainmeter
- TranslucentTB
- TaskbarX
- ExplorerBlurMica
- Poppins font
- DarkContextMenu

These components are subject to their respective licenses and terms.

Important Notes

- The installer requires administrator privileges.
- A system restore point is attempted before customization.
- Windows Explorer may restart during installation.
- Some optional components may require manual installation if automatic installation fails.
- Back up important data and review the script before running it.
- The current release is intended for Windows 10. Windows 11 compatibility is not yet confirmed.

Credits

Created and maintained by ZEROBRENE.

Inspired by the desktop customization community. Third-party software and assets belong to their respective creators.

Support the Project

If you like VIOLET, consider giving the repository a ⭐ Star on GitHub.


Sharing your customized desktop setups is always appreciated!


---


VIOLET — Your desktop. Reimagined.
