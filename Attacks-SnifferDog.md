# 🐕 **Sniffer Dog Attack** 🐕

### Why do you need this?
Sniffer Dog is a stealthier alternative to blackout. Instead of attacking the network, it **hunts active clients** and selectively disrupts them.

---

**Quick start:**
<img alt="ADV_SnifferDog" src="https://github.com/user-attachments/assets/c3247ad1-36eb-40cf-8a24-5e0b90d029fd" />


---

### How it works:

- Attacker passively listens to traffic between APs and client devices  
- When client activity is detected, the device is identified  
- Targeted deauthentication frames are sent only to that client  
- Network remains mostly stable, creating confusion on the client side  

---

### CLI Workflow:

1. `start_sniffer_dog`

> 🐾 Sniffer Dog creates uncertainty — devices fail while the network looks healthy.