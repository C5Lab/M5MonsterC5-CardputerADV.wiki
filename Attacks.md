## [Deauthentication](https://github.com/C5Lab/M5MonsterC5-CardputerADV/wiki/wiki/Attacks-Deauth)

## [Evil Twin](https://github.com/C5Lab/M5MonsterC5-CardputerADV/wiki/wiki/Attacks-EvilTwin)
# 🟧 **Evil Twin Attack** 🟧

### Why do you need this?

Some good long passwords are really hard to crack by just a brute force. It’s way more effective to make network owner think the router does not work because it needs upgrade and convince him to enter the password on your own page. 

This attack will attack original network and create a new network with the same name as attacked one. When owner connects, will be prompted to enter a password to upgrade router.

Extra feature: If the owner reboots the router frustrated by the deauth attacks, it may start on different channel. Therefore networks are scanned every few minutes to detect if channel has been changed.  

---

**Quick start:**
<img width="1817" height="1082" alt="ADV_Evil_Twin" src="https://github.com/user-attachments/assets/ea8917bb-1570-4f4f-af23-4531b8dca61d" />

---

**How it works:**

- User will run Scan Networks 
- Next, user will select networks
— Order is important, the first network gives name to the Evil Twin, other selected networks are just deauthenticated 
- New clone network is created, its SSID is based on the first selected network with invisible character appended to avoid IPhone SSIDs names grouping 
- When a victim connects to the Evil Twin cloned network, will be redirected to a captive portal using SD HTML file which typically looks like a Router Upgrade page asking for password.
- Entered password will be captured and validated (this stops deauth process for a few seconds and tries to connect to the original network). 
- In case of successful connection: deauth stops, credentials are logged to a file on SD card(`EVILTWIN.TXT`) and presented on flipper screen.

---

**CLI Workflow:**

1. `scan_networks`
2. `select_networks 1 2`
3. `list_sd`
4. `select_html 1`
5. `start_evil_twin`

> 🌐 Passwords are saved to SD card for future infiltration.

---


## [Phishing Portal](https://github.com/C5Lab/M5MonsterC5-CardputerADV/wiki/wiki/Attacks-Phishing)

## [WPA3 SAE Overflow](https://github.com/C5Lab/M5MonsterC5-CardputerADV/wiki/wiki/Attacks-WPA3)

## [Wardriving](https://github.com/C5Lab/M5MonsterC5-CardputerADV/wiki/wiki/Attacks-Wardriving)

## [Sniffer](https://github.com/C5Lab/M5MonsterC5-CardputerADV/wiki/wiki/Attacks-Sniffer)

## [Blackout / SnifferDog](https://github.com/C5Lab/M5MonsterC5-CardputerADV/wiki/wiki/Attacks-Blackout)

## [Karma Attack](https://github.com/C5Lab/M5MonsterC5-CardputerADV/wiki/wiki/Attacks-Karma)