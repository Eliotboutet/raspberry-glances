# 🧠 glances-docker-pi

Surveille ton **Raspberry Pi** facilement depuis ton navigateur grâce à **[Glances](https://github.com/nicolargo/glances)**, un outil de monitoring système complet et léger.  
Ce projet déploie Glances via **Docker**, avec une configuration propre, sécurisée et versionnable.

---

## 🚀 Fonctionnalités

- 📊 Monitoring en temps réel : CPU, RAM, température, disques, réseau, processus…
- 🌐 Interface Web accessible sur ton réseau local (`http://192.168.1.x:61208`)
- 🔒 Accès privé possible via [Tailscale](https://tailscale.com) (aucun port ouvert)
- 🐳 Déploiement simple avec Docker ou Docker Compose
- 🧩 Lecture seule du système (montages `/proc` et `/sys`), pas de `--privileged`
- 💾 Configuration versionnable (idéal pour homelab)

---

## 🧰 Prérequis

- Un Raspberry Pi (ou toute machine Linux)
- Docker et Docker Compose installés  
  👉 [`curl -fsSL https://get.docker.com | sh`](https://get.docker.com)
- Accès SSH ou local au Pi

---

## ⚙️ Installation

Clone le dépôt :
```bash
git clone https://github.com/<ton-utilisateur>/glances-docker-pi.git
cd glances-docker-pi

