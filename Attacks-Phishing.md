# 🟧 **Portal** 🟧

This feature allows you to quickly set up a new Wifi network by entering its name, for example 'Free Airline Wifi'. When user connects, phishing portal is presented from HTML file asking to log in using for example FB credentials. These are logged into PORTAL.TXT file on sd card and presented on CardputerADV screen.

You can use our predefined .html [Portal Collection](https://github.com/D3h420/Evil-Portals-Collection)

---

**Quick start:**
<img width="1817" height="1082" alt="ADV_Portal" src="https://github.com/user-attachments/assets/40dd0402-76f0-4aa8-9199-6d7539fa430d" />

---

**How it works:**

Operator enters SSID name and selects HTML file. When victim connects, operator will see entered credentials on the flipper screen and these will be logged on SD card as well.

---

**CLI Workflow:**

1. `list_sd`
2. `select_html`
3. `start_portal`

> 🌐 Passwords are saved to SD card for future infiltration.

---
