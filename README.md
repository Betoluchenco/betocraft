# BetoCraft · hardened Minecraft server (since 2021)

**Live:** [betocraft.betoluchenco.es](https://betocraft.betoluchenco.es/) · **Portfolio:** [betoluchenco.es/home/en](https://betoluchenco.es/home/en/)

> 🔒 Source code is private. This repository is a case study: what the product does and how it was built.

A private Minecraft Java 1.19.3 + Forge server I set up five years ago (2021), when I did not yet know what a Windows service or an NTFS permission was. It started as vanilla Magma on my own PC with home port forwarding, moved to Radmin VPN once I realised exposing the port was asking for trouble, and today it is an isolated Windows service under a dedicated unprivileged account, with auto-restart, a private whitelist, 100+ hand-picked mods and an active community. My first real project in production — where I learnt what hardening and defence in depth are, and why services never run as administrator. Not a paid project, but everything I know about sysadmin today started here.

| | | |
|---|---|---|
| ![Screenshot 1](img/01.webp) | ![Screenshot 2](img/02.webp) | ![Screenshot 3](img/03.webp) |

## Highlights

- **Isolated, unprivileged service** — Java does NOT run as admin. A dedicated unprivileged account + strict NTFS ACLs. If Magma has an RCE, the attacker cannot touch the rest of the server.
- **NSSM auto-restart 24/7** — Windows service with automatic start and restart within 5 s on exit. If it crashes it comes back on its own — no open windows, no Play.bat.
- **Whitelist + LoginSecurity** — Two layers of access: only listed nicknames get in, and each one needs a personal password (LoginSecurity 3.x).
- **Anti-grief with rollback** — CoreProtect logs every block placed or broken. If someone griefs, /co rollback restores the exact state. ajAntiXray blocks X-ray clients.
- **Network hardening** — Firewall with a dedicated rule, the provider's anti-DDoS protection and its own subdomain to connect.
- **100+ curated mods** — Hand-picked pack: Terralith (biomes), Dungeons Arise, Alex's Mobs, Simply Swords, Immersive Armors, Waystones, JEI, JourneyMap. No junk.

## Stack

Java 17 · Minecraft 1.19.3 · Forge · Magma · NSSM · Windows Server 2025 · LuckPerms · LoginSecurity · CoreProtect · Cloudflare DNS

<details>
<summary><strong>🇪🇸 Español</strong></summary>

Servidor privado de Minecraft con más de 100 mods, montado en 2021: servicio de Windows aislado y sin privilegios, reinicio automático, lista blanca con contraseña y anti-grief con rollback. Mi primer proyecto en producción.

El código es privado: este repositorio es la ficha del proyecto.
</details>

---
Built end to end by [Alberto](https://github.com/Betoluchenco) · [LinkedIn](https://www.linkedin.com/in/betoluchenco/)
