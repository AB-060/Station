# ⛽ MaStation

> Système de gestion de stations-service — Application web PHP/MySQL multi-rôles

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![PHP](https://img.shields.io/badge/PHP-8.0+-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📋 Table des matières

- [Présentation](#-présentation)
- [Fonctionnalités](#-fonctionnalités)
- [Architecture](#-architecture)
- [Prérequis](#-prérequis)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Rôles & Accès](#-rôles--accès)
- [Structure des fichiers](#-structure-des-fichiers)
- [Base de données](#-base-de-données)
- [Technologies](#-technologies)
- [Captures d'écran](#-captures-décran)

---

## 🚀 Présentation

**MaStation** est une application web complète de gestion de stations-service développée en PHP/MySQL. Elle permet de gérer l'ensemble des opérations d'un réseau de stations-service : ventes de carburant, gestion des cuves, planning du personnel, suivi des interventions, statistiques et bien plus encore.

L'application est conçue pour être utilisée par plusieurs types d'utilisateurs avec des interfaces dédiées et des niveaux d'accès différents.

---

## ✨ Fonctionnalités

### 🔐 Authentification
- Connexion sécurisée avec sessions PHP
- Hachage des mots de passe (bcrypt)
- Redirection automatique selon le rôle
- Récupération de mot de passe

### 📊 Tableau de bord
- Vue d'ensemble des KPIs en temps réel
- Graphiques Chart.js (ventes, carburants, évolution)
- Carte interactive Leaflet des stations (OpenStreetMap)
- Alertes cuves et notifications

### ⛽ Gestion des carburants & cuves
- Suivi des niveaux de cuves en temps réel
- Alertes automatiques (seuil critique / alerte)
- Mouvements de carburant (entrées/sorties)
- Historique des ravitaillements

### 💰 Ventes & Paiements
- Enregistrement des ventes par employé
- Modes de paiement : espèce, carte, virement
- Historique paginé avec filtres
- Statistiques détaillées par période

### 👥 Gestion du personnel
- Gestion des employés par station
- Planning des shifts (matin/soir/nuit)
- Suivi des présences et retards
- Groupes de manœuvre

### 🔧 Interventions & Maintenance
- Déclaration d'interventions (panne, maintenance, nettoyage…)
- Suivi du statut (en attente → en cours → terminée)
- Priorités (normale, haute, urgente)
- Historique complet

### ⭐ Avis clients
- Système de notation 1-5 étoiles
- Commentaires par station
- Calcul de la note moyenne

### 📈 Statistiques
- CA par période (7j / 30j / 3 mois / 1 an)
- Volume vendu par carburant
- Évolution journalière
- Performance par employé

### 🏢 Portail Entreprise
- Gestion multi-stations
- Vue consolidée par entreprise
- Prix et tarification

---

## 🏗 Architecture

```
MaStation
├── Portail Admin      (/pages/)          → Gestion globale
├── Portail Gérant     (/enterprise/)     → Gestion station
├── Portail Gérant+    (/gerant/)         → Stats & opérationnel
├── Portail Employé    (/employe/)        → Tâches & planning
└── Portail Client     (/client/)         → Recherche & avis
```

### Pattern AJAX
Toutes les opérations CRUD utilisent le pattern suivant :
- `page.php` → interface utilisateur (PHP + HTML)
- `page_ajax.php` → traitement des requêtes (JSON)
- `fetch()` avec `credentials: 'include'` côté client

---

## 📦 Prérequis

| Composant | Version minimale |
|-----------|-----------------|
| PHP       | 8.0+            |
| MySQL     | 8.0+            |
| Apache    | 2.4+            |
| Navigateur| Chrome/Firefox/Edge récent |

Extensions PHP requises : `pdo`, `pdo_mysql`, `session`, `mbstring`

---

## 🛠 Installation

### 1. Cloner / Décompresser

```bash
# Décompresser l'archive
tar -xzf mastation.tar.gz -C /var/www/html/

# Ou cloner depuis Git
git clone https://github.com/votre-repo/mastation.git /var/www/html/mastation
```

### 2. Permissions

```bash
sudo chown -R www-data:www-data /var/www/html/mastation
sudo chmod -R 755 /var/www/html/mastation
sudo chmod -R 777 /var/www/html/mastation/assets
```

### 3. Base de données

```bash
# Créer la base de données
mysql -u root -p -e "CREATE DATABASE mastation CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

# Importer le schéma et les données
mysql -u root -p mastation < /var/www/html/mastation/config/mastation.sql
```

### 4. Configuration

```bash
# Copier et éditer la configuration
cp /var/www/html/mastation/config/database.php.example \
   /var/www/html/mastation/config/database.php
nano /var/www/html/mastation/config/database.php
```

### 5. Accéder à l'application

```
http://localhost/mastation/
```

---

## ⚙️ Configuration

Éditez `/var/www/html/mastation/config/database.php` :

```php
<?php
$host     = 'localhost';
$dbname   = 'mastation';
$username = 'root';
$password = 'votre_mot_de_passe';

try {
    $db = new PDO(
        "mysql:host=$host;dbname=$dbname;charset=utf8mb4",
        $username,
        $password,
        [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]
    );
} catch (PDOException $e) {
    die("Erreur connexion: " . $e->getMessage());
}
```

---

## 👤 Rôles & Accès

| Rôle         | Interface         | URL                          | Description                        |
|--------------|-------------------|------------------------------|------------------------------------|
| `admin`      | Portail Admin     | `/mastation/index.php`       | Accès complet à tout               |
| `enterprise` | Portail Entreprise| `/mastation/enterprise/`     | Gestion multi-stations entreprise  |
| `gerant`     | Portail Gérant    | `/mastation/gerant/`         | Gestion opérationnelle station     |
| `employe`    | Portail Employé   | `/mastation/employe/`        | Tâches, planning, présences        |
| `client`     | Portail Client    | `/mastation/client/`         | Recherche stations, avis           |

### Comptes de démonstration

| Email                      | Mot de passe  | Rôle         |
|----------------------------|---------------|--------------|
| `hadramihamoud34@gmail.com`| *(voir DB)*   | admin        |
| `enterprise@email.com`     | `A12z3e4r5t`  | enterprise   |
| `client@test.com`          | `password`    | client       |

> ⚠️ **Changez les mots de passe en production !**

---

## 📁 Structure des fichiers

```
mastation/
│
├── index.php                   # Point d'entrée admin
├── login.php                   # Page de connexion
├── logout.php                  # Déconnexion
├── register.php                # Inscription
├── forgot-password.php         # Récupération mot de passe
│
├── config/
│   ├── database.php            # Connexion PDO
│   └── mastation.sql           # Schéma + données initiales
│
├── includes/
│   └── functions.php           # Fonctions utilitaires
│
├── assets/
│   ├── css/style.css           # Styles globaux
│   └── js/main.js              # Scripts globaux
│
├── pages/                      # Portail Admin
│   ├── dashboard.php
│   ├── stations.php / stations_ajax.php
│   ├── carburants.php / carburants_ajax.php
│   ├── tanks.php / tanks_ajax.php
│   ├── prix.php / prix_ajax.php
│   ├── ventes.php / ventes_ajax.php
│   ├── paiements.php / paiements_ajax.php
│   ├── employes.php / employes_ajax.php
│   ├── planning.php / planning_ajax.php
│   ├── groupes.php / groupes_ajax.php
│   ├── avis.php / avis_ajax.php
│   ├── utilisateurs.php / utilisateurs_ajax.php
│   ├── entreprises.php / entreprises_ajax.php
│   ├── statistiques.php
│   └── parametres.php
│
├── enterprise/                 # Portail Entreprise
│   ├── index.php               # Layout principal
│   ├── dashboard.php
│   ├── stations.php / stations_ajax.php
│   ├── ventes.php / ventes_ajax.php
│   ├── employes.php / employes_ajax.php
│   └── ...                     # (mêmes pages que /pages/ sans utilisateurs)
│
├── gerant/                     # Portail Gérant opérationnel
│   ├── index.php
│   ├── ventes.php
│   ├── cuves.php
│   ├── pompes.php
│   ├── employes.php
│   ├── planning.php
│   ├── presences.php
│   ├── interventions.php
│   ├── alertes.php
│   ├── mouvements.php
│   ├── statistiques_ventes.php
│   └── ...
│
├── employe/                    # Portail Employé
│   ├── index.php
│   ├── taches.php
│   ├── planning.php
│   ├── instructions.php
│   ├── interventions.php
│   └── profil.php
│
└── client/                     # Portail Client
    ├── index.php
    ├── stations.php
    ├── avis.php
    ├── favoris.php
    ├── profil.php
    └── assets/
```

---

## 🗄 Base de données

### Tables principales

| Table                | Description                          |
|----------------------|--------------------------------------|
| `utilisateur`        | Comptes utilisateurs (tous rôles)    |
| `station`            | Stations-service                     |
| `entreprise`         | Entreprises propriétaires            |
| `employe`            | Employés liés aux stations           |
| `carburant`          | Types de carburants                  |
| `cuve`               | Cuves de stockage                    |
| `vente`              | Transactions de vente                |
| `paiement`           | Paiements associés aux ventes        |
| `prix`               | Historique des prix par station      |
| `mouvement_carburant`| Entrées/sorties cuves                |
| `alerte_cuve`        | Alertes niveau carburant             |
| `avis`               | Avis et notes clients                |
| `planning`           | Planning des employés                |
| `planing_manuve`     | Manœuvres par groupe                 |
| `groupe_manuve`      | Groupes de travail                   |
| `intervention`       | Interventions techniques             |
| `presence`           | Pointages des employés               |
| `notification`       | Notifications système                |

### Rôles ENUM (table utilisateur)

```sql
ENUM('admin', 'gerant', 'employe', 'client', 'enterprise')
```

### Ajouter la valeur `enterprise` si manquante

```sql
ALTER TABLE `utilisateur`
MODIFY COLUMN `role`
ENUM('admin','gerant','employe','client','enterprise')
NOT NULL DEFAULT 'client';
```

---

## 🔧 Technologies

### Backend
- **PHP 8.0+** — Logique serveur, sessions, PDO
- **MySQL 8.0** — Base de données relationnelle
- **PDO** — Couche d'abstraction base de données

### Frontend
- **HTML5 / CSS3** — Structure et styles
- **JavaScript ES6+** — Interactions, fetch AJAX
- **Chart.js 4.4** — Graphiques et visualisations
- **Leaflet 1.9** — Carte interactive (OpenStreetMap)
- **Font Awesome 6.4** — Icônes
- **SweetAlert2** — Alertes et confirmations
- **Google Fonts** — Typographie (Inter)

### Serveur
- **Apache 2.4** — Serveur web
- **LAMP Stack** — Linux + Apache + MySQL + PHP

---

## 🌐 API AJAX

Toutes les requêtes AJAX suivent ce format :

**Requête**
```javascript
const fd = new FormData();
fd.append('action', 'add|update|delete|get');
fd.append('champ', 'valeur');

fetch('page_ajax.php', {
    method: 'POST',
    body: fd,
    credentials: 'include'
});
```

**Réponse JSON**
```json
{
    "success": true,
    "message": "Opération réussie",
    "data": { ... }
}
```

---

## 🔒 Sécurité

- Mots de passe hashés avec `password_hash()` (bcrypt)
- Requêtes préparées PDO (protection injection SQL)
- Vérification de session sur chaque page
- Vérification du rôle sur chaque portail
- `htmlspecialchars()` sur toutes les sorties HTML
- Headers JSON stricts sur les endpoints AJAX

---

## 📝 Données de test

Pour importer des données de test réalistes (aujourd'hui + 30 jours) :

```bash
mysql -u root -p mastation < seed_30jours.sql
```

Contient : ~450 ventes, paiements, mouvements cuves, alertes, plannings, avis, prix.

---

## 👨‍💻 Développement

Développé dans le cadre d'un projet de gestion de stations-service en Mauritanie.

- **Localisation** : Nouakchott, Mauritanie 🇲🇷
- **Devise** : MRU (Ouguiya mauritanien)
- **Langue** : Français

---

## 📄 Licence

MIT License — Libre d'utilisation et de modification.

---

*MaStation — Gérez votre réseau de stations avec efficacité* ⛽