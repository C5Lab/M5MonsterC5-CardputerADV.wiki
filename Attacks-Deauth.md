# 🟥 **Deauthentication Attack** 🟥

### Why do you need this?
Deauth forces clients to disconnect from a Wi-Fi network. It’s commonly used to disrupt connections or trigger reconnection attempts for further attacks.

---

**Quick start:**
<img alt="ADV_Deauth" src="https://github.com/user-attachments/assets/743c3ed1-03f9-43d8-8cc6-4174c9deb606" />

---

### How it works:

- Attacker scans for nearby Wi-Fi networks and connected clients  
- Deauthentication frames are sent to selected clients or the entire network  
- Victims are repeatedly disconnected from the access point  
- Clients try to reconnect, causing service disruption or enabling follow-up attacks  

---

### CLI Workflow:

1. `scan_networks`
2. `select_network 1`
3. `start_deauth`

> 📶 Deauth exploits unprotected management frames in Wi-Fi (802.11), making it simple but effective.