# 🌸 Portfolio — EL YAMANI Manal

> CV personnel interactif développé dans le cadre du module **Programmation Web 2** — Licence L2 Informatique, Université Cadi Ayyad.

🔗 **Live :** [https://melyamani9739-uca.github.io](https://melyamani9739-uca.github.io)

---

## 📌 Présentation

Ce portfolio est un CV personnel en ligne entièrement responsive, conçu et développé avec trois technologies complémentaires du développement web : HTML5/CSS3, jQuery et ReactJS.

---

## 🛠️ Technologies utilisées

| Technologie | Rôle |
|-------------|------|
| **HTML5 / CSS3** | Structure sémantique, Flexbox, CSS Grid, animations, responsive design |
| **jQuery 3.7** | Navbar au scroll, accordéon timeline, animation des barres de compétences, validation formulaire |
| **ReactJS 18** | Composants `<ProjectCard />`, `<Badge />`, `<ContactForm />` avec hooks |
| **GitHub Pages** | Hébergement et déploiement continu |

---

## 📂 Structure du projet

```
melyamani9739-uca.github.io/
│
├── index.html        # Fichier principal (HTML + CSS + jQuery + React en un seul fichier)
└── README.md         # Documentation du projet
```

---

## 📋 Sections du CV

- **Accueil** — Nom, titre, liens de contact, photo de profil et image de fond
- **À propos** — Biographie, centres d'intérêt
- **Compétences** — Barres animées (jQuery) pour les compétences techniques et les langues, tags pour les soft skills
- **Formation** — Timeline interactive avec accordéon jQuery (Bac, L1, L2)
- **Projets** — Cartes React (`<ProjectCard />`) : MakeFeel & DemonSlayer Game
- **Contact** — Formulaire React avec validation jQuery (champs vides, format email)

---

## ⚛️ Composants React

```jsx
<Badge text="ReactJS" />          // Tag technologie réutilisable
<ProjectCard                      // Carte projet avec hover et liens
  title="MakeFeel"
  description="..."
  technologies={['HTML5', 'CSS3']}
  githubUrl="https://github.com/..."
  demoUrl={null}
  emoji="🎁"
/>
<ContactForm />                   // Formulaire avec useState + validation
```

---

## 🚀 Déploiement sur GitHub Pages

### 1. Cloner / initialiser le dépôt

```bash
git init
git add .
git commit -m "init: portfolio EL YAMANI Manal"
git branch -M main
git remote add origin https://github.com/melyamani9739-uca/melyamani9739-uca.github.io.git
git push -u origin main
```

### 2. Activer GitHub Pages

1. Aller dans **Settings** du dépôt
2. Section **Pages** → Source : `main` branch, dossier `/root`
3. Sauvegarder

### 3. Accéder au portfolio

```
https://melyamani9739-uca.github.io
```

> ⏳ Le déploiement peut prendre quelques minutes après le premier push.

---

## 📱 Responsive Design

| Écran | Comportement |
|-------|-------------|
| **PC (> 900px)** | Hero 2 colonnes, texte à gauche, photo à droite |
| **Tablette (< 900px)** | Colonnes empilées, texte centré, photo 220×360px |
| **Mobile (< 600px)** | Navigation masquée, photo 180×300px, paddings réduits |

---

## 👩‍💻 Auteure

**EL YAMANI Manal** — Étudiante L2 Informatique  
📧 m.elyamani9739@uca.ac.ma  
🔗 [LinkedIn](https://www.linkedin.com/in/manal-el-yamani)  
🐙 [GitHub](https://github.com/melyamani9739-uca)

---

*Projet réalisé dans le cadre du module Programmation Web 2 — 2025/2026*
