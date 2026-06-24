# LabCloud — Interface Web de Démonstration

> Hackathon GIT × Satom IT | 11–26 juin 2026

Interface web complète pour la plateforme de provisioning VM du Geneva Institute of Technology.

## 🚀 Déploiement GitHub Pages (2 minutes)

### Méthode 1 — GitHub Pages automatique

1. **Fork / upload** ce repo sur GitHub
2. Aller dans **Settings → Pages**
3. Source : **GitHub Actions**
4. Push sur `main` → déploiement automatique via le workflow CI/CD
5. URL : `https://<votre-org>.github.io/<repo>/`

### Méthode 2 — Local (immédiat)

```bash
# Ouvrir directement dans le navigateur
open index.html
# ou
python3 -m http.server 8080
# → http://localhost:8080
```

## 🎭 Comptes de démonstration

| Rôle | Email | Accès |
|------|-------|-------|
| 🎓 Étudiant | alice.martin@git.ch | Demande VM, suivi, SSH |
| 👨‍🏫 Formateur | pierre.dupont@git.ch | Session groupée N machines |
| 🛡️ Validateur | admin@git.ch | Approbations, monitoring, coûts |

## 🎯 Fonctionnalités couvertes

### Must (30% démo)
- [x] ✅ Authentification Office 365 OIDC simulée (3 rôles)
- [x] ✅ Catalogue 4 templates VM (Linux Admin, Dev Web, Data Science, DevOps)
- [x] ✅ Demande avec date de début ET date de fin obligatoires
- [x] ✅ Workflow validation : approbation → provisioning → notification
- [x] ✅ Rôle formateur : session groupée N machines avec coût total
- [x] ✅ Simulation provisioning OpenTofu + Ansible (timeline live)
- [x] ✅ Destruction automatique simulée (APScheduler)
- [x] ✅ Accès SSH par clé uniquement (terminal interactif)
- [x] ✅ Monitoring CPU/RAM/Disk par VM

### Should (20% coûts/sécu)
- [x] ✅ Dashboard coûts par classe en CHF (tarifs Infomaniak réels)
- [x] ✅ Économies extinction nuit/week-end affichées
- [x] ✅ Alertes VM inactive (CPU < 5%)
- [x] ✅ Notifications email simulées (approval, expiration J-2)
- [x] ✅ Grafana mockup avec métriques temps réel

### Architecture (20%)
- [x] ✅ 4 ADRs complètes (OpenTofu, FastAPI, APScheduler, Ansible Vault)
- [x] ✅ Runbook exploitation (4 procédures)
- [x] ✅ Stack technique documentée

## 🛠️ Stack technique

```
Frontend  : HTML5 + CSS3 + JavaScript vanilla (zéro dépendance)
Auth      : Simulation OIDC/PKCE Microsoft Entra ID
IaC       : OpenTofu (simulation timeline apply/destroy)
Monitoring: Grafana/Prometheus mockup avec métriques live
```

## 📁 Structure

```
/
├── index.html              ← Application complète (single-file)
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml      ← CI/CD GitHub Pages automatique
```

## 🎬 Scénario démo J26 (10 minutes)

1. **Login** → Choisir "Étudiant" → Dashboard
2. **Demande VM** → Template "Linux Admin" → Dates → Soumettre
3. **Logout** → Login "Validateur" → Approuver la demande
4. **Provisioning** → Voir la timeline OpenTofu + Ansible
5. **SSH** → Terminal interactif avec la VM
6. **Monitoring** → Dashboard Prometheus/Grafana
7. **Coûts** → CHF par classe, économies extinction nuit
8. **Architecture** → ADRs + Runbook

---

*Hackathon GIT × Satom IT & Learning Solutions — Wissem*
