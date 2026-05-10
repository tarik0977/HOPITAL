# SIS Hôpital — Système d'Information de Santé Militaire
## Application Laravel 11

---

## Structure du projet

```
hopital-laravel/
├── app/
│   ├── Http/Controllers/
│   │   ├── DashboardController.php
│   │   ├── PatientController.php
│   │   ├── ConsultationController.php
│   │   └── ClinicalControllers.php   ← (Repos, Soin, Billet, Sigycop, Hospi, Exemption)
│   └── Models/
│       ├── Patient.php
│       ├── Consultation.php
│       └── ClinicalModels.php        ← (tous les modèles cliniques)
├── database/migrations/
│   ├── ..._create_patients_table.php
│   ├── ..._create_consultations_table.php
│   ├── ..._create_repos_medicaux_table.php
│   └── ..._create_clinical_tables.php
├── resources/views/
│   ├── layouts/app.blade.php
│   ├── dashboard/index.blade.php
│   ├── patients/          (index, create, edit, show, _form)
│   ├── consultations/     (index, create, show)
│   ├── repos/             (index, create, edit, show)
│   ├── soins/             (index, create, show)
│   ├── billets/           (index, create, show)
│   ├── sigycop/           (index, create, show)
│   ├── hospitalisations/  (index, create, show, sortie)
│   └── exemptions/        (index, create, show)
└── routes/web.php
```

---

## Tables de la base de données

| Table                  | Description                                      |
|------------------------|--------------------------------------------------|
| `patients`             | Carte d'identité patient (MLE, grade, unité…)   |
| `consultations`        | Consultation médicale → décision                 |
| `repos_medicaux`       | Repos médical (RM / PTC)                         |
| `soins`                | Salle de soins (injection, pansement, vaccin)    |
| `billets_consultation` | Billet de consultation externe                   |
| `sigycop`              | Évaluation SIGYCOP (aptitude militaire)          |
| `hospitalisations`     | Admission / sortie hospitalière                  |
| `exemptions`           | Exemption d'activité (sport, service…)           |

---

## Installation

### Prérequis
- PHP >= 8.2
- Composer
- MySQL / MariaDB (ou SQLite pour dev)
- Node.js & npm (optionnel, si vous ajoutez Vite)

### Étapes

```bash
# 1. Créer le projet Laravel
composer create-project laravel/laravel sis-hopital
cd sis-hopital

# 2. Copier les fichiers de ce projet dans le dossier
cp -r chemin/vers/hopital-laravel/* .

# 3. Configurer l'environnement
cp .env.example .env
php artisan key:generate

# 4. Configurer la base de données dans .env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=sis_hopital
DB_USERNAME=root
DB_PASSWORD=votre_mot_de_passe

# 5. Créer la base de données
mysql -u root -p -e "CREATE DATABASE sis_hopital CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

# 6. Exécuter les migrations
php artisan migrate

# 7. (Optionnel) Données de test
php artisan db:seed

# 8. Lancer le serveur de développement
php artisan serve
```

Accéder à l'application : **http://localhost:8000**

---

## Routes principales

| Méthode | URI                          | Action                      |
|---------|------------------------------|-----------------------------|
| GET     | `/`                          | Tableau de bord             |
| GET/POST| `/patients`                  | Liste / Créer patient       |
| GET     | `/patients/{id}`             | Fiche patient               |
| GET/POST| `/consultations`             | Liste / Nouvelle consult.   |
| GET/POST| `/repos`                     | Liste / Nouveau repos       |
| GET/POST| `/soins`                     | Liste / Nouveau soin        |
| GET/POST| `/billets`                   | Liste / Nouveau billet      |
| GET/POST| `/sigycop`                   | Liste / Nouvelle éval.      |
| GET/POST| `/hospitalisations`          | Liste / Admission           |
| POST    | `/hospitalisations/{id}`     | Enregistrer sortie          |
| GET/POST| `/exemptions`                | Liste / Nouvelle exemption  |

---

## Modèles et relations

```
Patient
  ├── hasMany → Consultation
  ├── hasMany → ReposMedical
  ├── hasMany → Soin
  ├── hasMany → BilletConsultation
  ├── hasMany → Sigycop
  ├── hasMany → Hospitalisation
  └── hasMany → Exemption

Consultation
  ├── belongsTo → Patient
  ├── hasOne → ReposMedical
  ├── hasOne → Soin
  ├── hasOne → BilletConsultation
  ├── hasOne → Sigycop
  ├── hasOne → Hospitalisation
  └── hasOne → Exemption
```

---

## Flux de prise en charge

```
Patient (Carte identité)
    └──→ Consultation (affection + décision)
              ├──→ Repos médical (RM ou PTC)
              ├──→ Salle de soins (injection / soins / vaccination)
              ├──→ Billet de consultation (hôpital externe)
              ├──→ SIGYCOP (aptitude S.I.G.Y.C.O.P)
              ├──→ Hospitalisation (admission + sortie)
              └──→ Exemption (sport / service / corvée…)
```

---

## Fonctionnalités

- ✅ CRUD complet pour chaque table
- ✅ Soft deletes sur toutes les tables
- ✅ Validation Laravel (FormRequest)
- ✅ Calcul automatique date de fin (repos, exemption)
- ✅ Calcul automatique durée d'hospitalisation
- ✅ Navigation contextuelle : après une consultation, redirection vers le formulaire de la décision
- ✅ Recherche patients par MLE / nom
- ✅ Pagination sur toutes les listes
- ✅ Interface Bootstrap 5 responsive avec sidebar

---

## Sécurité recommandée (production)

```bash
# Ajouter l'authentification Laravel Breeze
composer require laravel/breeze --dev
php artisan breeze:install blade
php artisan migrate

# Protéger les routes avec auth middleware dans web.php :
Route::middleware('auth')->group(function () {
    // toutes les routes ici
});
```

---

## Personnalisation

- Pour ajouter des **rôles** (médecin, infirmier, admin) → utiliser `spatie/laravel-permission`
- Pour générer des **PDF** (billet de consultation, repos médical) → utiliser `barryvdh/laravel-dompdf`
- Pour l'**export Excel** des listes → utiliser `maatwebsite/excel`

```bash
composer require barryvdh/laravel-dompdf
composer require maatwebsite/excel
composer require spatie/laravel-permission
```
