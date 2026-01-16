# 🟪 **SAE Overflow Attack** 🟪

### Why do you need this?
WPA3 is considered secure, but flawed implementations of the SAE (Dragonfly) handshake can still be abused. This attack targets vulnerable devices by triggering memory handling errors during authentication.

---

**Quick start:**
<img alt="ADV_SEA_Overflow" src="https://github.com/user-attachments/assets/0b603d25-5d6f-4add-9b1b-8ed3cc8c242a" />

---

### How it works:

- Attacker scans for WPA3-SAE enabled networks  
- Crafted SAE authentication frames are sent to the access point  
- Vulnerable implementations may mishandle commit/confirm messages  
- This can lead to crashes, denial of service, or undefined behavior  
- In some cases, the network becomes temporarily unusable for clients  

---

### CLI Workflow:

1. `scan_networks`
2. `select_network 1`
3. `set_attack sae_overflow`

> 🧠 SAE Overflow is based on implementation flaws, not cryptographic weakness.