<p align="center"><img src=".github/assets/readme-header.jpg" alt="thunderbird-system-tray-icon header" width="100%"></p>

# Close to Tray

When you close Thunderbird's main window, Thunderbird stays running and a system tray icon remains visible. Click the icon to hide the open window or show that same window again. Opening Thunderbird from the application menu or a pinned icon shows that window too. Quit from the tray menu, or with **File → Quit**.

This add-on runs on Linux with Thunderbird 128 through 158. The tray icon needs Python 3 with PyGObject (`gi`) and a StatusNotifier tray, such as KDE Plasma or Xfce.

## Install from a file

1. Download [`releases/close-to-tray-1.0.5.xpi`](releases/close-to-tray-1.0.5.xpi).
2. In Thunderbird, open the menu and choose **Add-ons and Themes**.
3. Click the gear icon and choose **Install Add-on From File…**.
4. Select the downloaded `.xpi` file.
5. When Thunderbird asks for access, choose **Add**.

The permission covers the whole application because the add-on has to intercept closing the main window.

## Install from add-on search

1. In Thunderbird, open the menu and choose **Add-ons and Themes**.
2. In the search field, type `Close to Tray` and press Enter.
3. Open the result for this add-on, by Ilya Devin, and choose **Add to Thunderbird**.
4. When Thunderbird asks for access, choose **Add**.

The catalog also lists **Close to Tray (for Windows)**. That is a separate add-on. This package is the Linux tray icon.

[![Give me a beer](https://img.shields.io/badge/Give%20me%20a%20beer-%F0%9F%8D%BA-FFDD00)](https://creotech.org/donate)
