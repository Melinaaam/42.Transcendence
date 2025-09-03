# 42.Transcendence
_Projet réalisé par Sarah, Ismail, Saif, Stann et Melina_

Un projet de jeu de Pong multijoueur 3D en temps réel.

<p align="center">
  <a href="https://www.youtube.com/watch?v=BmifBTsAL2Q">
    <img src="https://img.youtube.com/vi/BmifBTsAL2Q/0.jpg" alt="Demo Video" width="600"/>
  </a>
</p>

## 🎮 Description

Transcendence est une application web complète qui permet de jouer au Pong en multijoueur avec :
- Interface 3D moderne
- Système d'authentification
- Chat en temps réel
- Tournois
- Monitoring avec Grafana et Prometheus

## 🏗️ Architecture

Le projet utilise une architecture microservices avec Docker :
- **Frontend** : Interface utilisateur (TypeScript + Vite)
- **Backend** : API REST et WebSocket (TypeScript + Node.js)
- **Nginx** : Serveur web et proxy inverse
- **Prometheus** : Collecte de métriques
- **Grafana** : Dashboards de monitoring

## 🚀 Installation et lancement

### Prérequis
- Docker
- Docker Compose

### Lancement du projet

1. **Clonez le repository :**
   ```bash
   git clone <url-du-repo>
   cd Transcandance
   ```

2. **Placez-vous dans le dossier infra :**
   ```bash
   cd infra
   ```

3. **Lancez tous les services :**
   ```bash
   docker compose up --build
   ```

4. **Accédez à l'application :**
   - Application principale : `https://localhost:8443`
   - Grafana : `https://localhost:8443/grafana/`
   - Prometheus : `https://localhost:8443/prometheus/`

### Commandes utiles

**Lancer en arrière-plan :**
```bash
docker compose up --build -d
```

**Arrêter les services :**
```bash
docker compose down
```

**Voir les logs :**
```bash
docker compose logs -f
```

**Voir les logs d'un service spécifique :**
```bash
docker compose logs -f [service_name]
```

**Redémarrer un service :**
```bash
docker compose restart [service_name]
```

**Reconstruire et relancer un service :**
```bash
docker compose up --build [service_name]
```

## 📁 Structure du projet

```
├── backend/          # API backend (TypeScript)
├── frontend/         # Interface utilisateur (TypeScript + Vite)
├── infra/           # Configuration Docker et infrastructure
│   ├── docker-compose.yml
│   ├── nginx/       # Configuration Nginx
│   ├── grafana/     # Dashboards Grafana
│   └── monitoring/  # Configuration Prometheus
└── README.md
```

## 🛠️ Développement

### Services disponibles

- **backend** : API REST et WebSocket sur le port configuré
- **frontend** : Application web
- **nginx** : Proxy inverse (port 8443)
- **prometheus** : Collecte de métriques
- **grafana** : Visualisation des métriques

### Variables d'environnement

Les fichiers `.env` dans les dossiers `backend/` et `frontend/` contiennent la configuration nécessaire.

## 🔧 Dépannage

### Problèmes courants

**Port déjà utilisé :**
```bash
docker compose down
# Attendre quelques secondes
docker compose up --build
```

**Problème de permissions :**
```bash
sudo docker compose up --build
```

**Nettoyer les containers :**
```bash
docker compose down --volumes --rmi all
docker compose up --build
```


