# ⬛ **Blackout Attack** ⬛

### Why do you need this?
Blackout is designed for maximum disruption. It continuously deauthenticates **all detected networks**, effectively creating a full Wi-Fi blackout in the area.

---

**Quick start:**
<img width="1821" height="456" alt="ADV_Blackout" src="https://github.com/user-attachments/assets/9609b4ca-dac1-418e-85b2-2d161826f656" />

---

### How it works:

- Attacker scans for all nearby Wi-Fi networks  
- Continuous deauthentication frames are sent to every detected network  
- Periodic re-scan is triggered every 5 minutes  
- Newly discovered networks are automatically added to the attack  
- Area-wide Wi-Fi outage is maintained  

---

### CLI Workflow:

1. `start_blackout`

> 💥 Blackout attacks the **environment**, not individual devices.