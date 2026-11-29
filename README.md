# 🏥 HJ HOSPITALS : Site web de présentation d'un hôpital

Projet de **Programmation Web 1** : site vitrine de l'hôpital **HJ HOSPITALS**, situé à Kinshasa (RDC), réalisé en **HTML et CSS uniquement** (sans framework, sans JavaScript).


LIEN DU SITE:https://hj-hospital.netlify.app/
---

## 📋 Table des matières

1. [Présentation du projet](#-présentation-du-projet)
2. [Équipe](#-équipe)
3. [Fonctionnalités](#-fonctionnalités)
4. [Architecture du projet](#-architecture-du-projet)
5. [Technologies utilisées](#-technologies-utilisées)
6. [Charte graphique](#-charte-graphique)
7. [Installation et utilisation](#-installation-et-utilisation)
8. [Travail en groupe avec Git](#-travail-en-groupe-avec-git)
9. [Conventions de code](#-conventions-de-code)
10. [Informations de l'hôpital](#-informations-de-lhôpital)

---

## 🎯 Présentation du projet

Ce site permet aux patients et aux visiteurs de :

- découvrir l'hôpital, sa mission et ses valeurs ;
- consulter les services médicaux proposés ;
- rencontrer les médecins spécialistes ;
- connaître les horaires d'ouverture ;
- savoir comment accéder à l'établissement.

**Objectifs pédagogiques :**

- structurer un site multi-pages en HTML5 sémantique ;
- mettre en forme avec une feuille de style CSS unique ;
- créer un design responsive (ordinateur, tablette, téléphone) ;
- travailler en équipe avec Git et GitHub.

---

## 👥 Équipe

Projet réalisé par un groupe de **10 étudiants**.

| N° | Nom et prénom | Rôle / Pages réalisées |
|----|---------------|------------------------|
| 1  | [NTOTO THAMBA Junior et LUNGANGI AKOSALA Rachel]  | Chef de projet, `index.html` |
| 2  | [KONGOLO LUKUSA DESTINEE]  | `pages/presentation.html` |
| 3  | [BIYANGA MAKENDA Gloire]  | `pages/services.html` |
| 4  | [KALUMBA MUKEBA GLOIRE]  | `pages/specialistes.html` |
| 5  | [IYANZA MPATA Miradie]  | `pages/horaires.html` |
| 6  | [MAKELA EMMANUEL]  | `pages/acces.html` |
| 7  | [WEMBOSHI KATAKO Jean et KIPOY Obri-grace]  | `assets/css/style.css` (design général) |
| 8  | [MUTOMBO MBUYI Jascho]  | CSS responsive (tablette et téléphone) |
| 9  | [Par travail individuel]  | Images et ressources visuelles |
| 10 | [groupe]  | Tests, vérification et documentation |

---

## ✨ Fonctionnalités

| Page | Contenu |
|------|---------|
| **Accueil** (`index.html`) | Menu de navigation, bannière, message de bienvenue, rubriques |
| **Présentation** | Qui sommes-nous, mission, valeurs, histoire |
| **Services** | 8 services médicaux : consultations, hospitalisation, chirurgie, imagerie, laboratoire, pharmacie, maternité, urgences |
| **Spécialistes** | Cartes des médecins avec filtre par spécialité (CSS pur) |
| **Horaires** | Tableau des jours et heures d'ouverture |
| **Accès** | Adresse, moyens d'accès, informations pratiques |

Autres points :

- design **responsive** (3 tailles d'écran) ;
- navigation entre toutes les pages ;
- accessibilité : `lang="fr"`, textes alternatifs sur les images, focus visible, réduction des animations.

---

## 🗂️ Architecture du projet

```
hj-hospitals/
│
├── index.html                  # Page d'accueil
├── README.md                   # Documentation du projet
├── .gitignore                  # Fichiers ignorés par Git
│
├── pages/                      # Pages secondaires
│   ├── presentation.html       # Présentation de l'hôpital
│   ├── services.html           # Services médicaux
│   ├── specialistes.html       # Médecins spécialistes
│   ├── horaires.html           # Horaires d'ouverture
│   └── acces.html              # Accès et informations pratiques
│
├── assets/
│   └── css/
│       └── style.css           # Feuille de style unique du site
│
└── images/
    ├── hopital.jpg             # Image de l'hôpital
    ├── logo-hopital.png        # Logo
    ├── image5.jpg              # Image de bannière (spécialistes)
    ├── images_services/        # Photos des services
    │   ├── consultation.jpg
    │   ├── hospitalisation.jpg
    │   ├── chirurgie.jpg
    │   ├── imagerie.jpg
    │   ├── laboratoire.jpg
    │   ├── pharmacie.jpg
    │   ├── maternité.jpg
    │   └── urgence.jpg
    └── images_specialistes/    # Photos des médecins
        ├── medecin1.jpg
        ├── medecin2.jpg
        ├── medecin3.jpg
        ├── medecin4.jpg
        ├── medecin5.jpg
        └── medecin6.jpg


**Organisation de `style.css` :**

| Section | Contenu |
|---------|---------|
| 1 | Variables et identité visuelle |
| 2 | Configuration générale |
| 3 | En-tête et navigation |
| 4 | Boutons |
| 5 à 7 | Accueil : hero, bienvenue, rubriques |
| 8 à 9 | Pages secondaires et présentation |
| 10 | Services médicaux |
| 11 | Horaires |
| 12 à 13 | Contact et formulaires |
| 14 | Pied de page |
| 15 à 16 | Responsive tablettes et téléphones |
| 17 | Accessibilité |
| 18 | Page spécialistes |

---

## 🛠️ Technologies utilisées

- **HTML5** : structure et sémantique
- **CSS3** : mise en forme, variables CSS, Flexbox, Grid, media queries, `:has()` pour le filtre des spécialistes
- **Git et GitHub** : gestion de version et travail collaboratif
- **VS Code** : éditeur de code

Aucun framework, aucune bibliothèque, aucun JavaScript.

---

## 🎨 Charte graphique

| Couleur | Code | Utilisation |
|---------|------|-------------|
| Turquoise | `#087E8B` | Couleur principale, en-tête, titres secondaires |
| Bleu foncé | `#123B56` | Titres, pied de page |
| Vert | `#25A56A` | Accents, bordures, survol |
| Gris clair | `#F2F6F8` | Fond des pages |
| Blanc | `#FFFFFF` | Cartes et sections |
| Texte | `#444444` | Texte courant |

**Police :** police système (`system-ui`, Segoe UI, Roboto, Arial)

**Points de rupture responsive :**

- tablettes : `max-width: 992px`
- téléphones : `max-width: 600px`

---

## 🚀 Installation et utilisation

### Récupérer le projet

```bash
git clone https://github.com/Smithnt122/Application-de-gestion-d-une-h-pital-cas-HJ-
cd Application-de-gestion-d-une-h-pital-cas-HJ-
```

### Ouvrir le site

Aucune installation n'est nécessaire :

1. Ouvrir le dossier dans **VS Code**.
2. Double-cliquer sur `index.html`, ou faire un clic droit puis « Open with Live Server ».

---

## 🤝 Travail en groupe avec Git

### Règles de l'équipe

- **Branche principale main: Ne jamais travailler directement sur la branche `main`.**
- Chaque membre travaille sur **sa propre branche** et sur **ses propres fichiers**

Ensuite, créer une **Pull Request** sur GitHub. Et le chef de projet vérifie et fusionne dans `main`.


## 📐 Conventions de code

- **Indentation :** 4 espaces
- **Noms de fichiers :** minuscules, sans espaces ni accents (`specialistes.html`, pas `Spécialistes.html`)
- **Noms d'images :** une seule extension (`consultation.jpg`, pas `consultation.jpg.jpeg`)
- **Classes CSS :** minuscules, mots séparés par un tiret (`service-card`, `page-intro`)
- **Chemins :** relatifs, avec `../` pour remonter depuis le dossier `pages/`
- **Chaque page** contient `lang="fr"`, un `<title>` du type `Nom de la page | HJ HOSPITALS`, le lien vers `style.css`, le lien « Retour à l'accueil » et le même pied de page
- **Images :** toujours avec un attribut `alt`
- **Style :** pas de CSS dans les pages HTML ; tout se trouve dans `style.css`

---

## 📍 Informations de l'hôpital

- **Nom :** HJ HOSPITALS
- **Adresse :** Croisement TP-Funa, 1ère rue Limete Industriel, 22309 Bd Lumumba, Kinshasa, RDC
- **Téléphone :** 0815 586 560
- **Horaires :**
  - lundi au vendredi : 07h30 – 17h00
  - samedi : 08h00 – 12h00
  - urgences : 24h/24

---

## 📄Information du travail

Projet académique réalisé dans le cadre du cours de **Programmation Web 1**.
