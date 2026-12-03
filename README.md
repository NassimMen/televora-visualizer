# ⚡ TELEVORA Visualizer — L’Internet & la Fibre expliqués en 3D

Application web interactive créée pour le **Défi TELEVORA** de la **Nuit de l’Info 2026**.
Elle rend le matériel télécom (box fibre, passerelle pro, routeur 5G) compréhensible pour tout le monde : on saisit une référence produit, on ouvre la box en 3D, et on **voit** la vitesse d’Internet sous forme d’impulsions lumineuses.

Style **Comic-Book / Pop-Tech** : bordures d’encre, ombres décalées, bulles de BD.

---

## ✨ Fonctionnalités

| Fonction | Description |
|---|---|
| 🔎 **Recherche par référence** | Saisie avec autocomplétion, bouton « ANALYSER ! », 4 produits sélectionnables en un clic |
| 🧊 **Modèles 3D procéduraux** | Tour, rack, boîtier de poche et box compacte, générés en code (aucun fichier `.glb`) avec contours « encre » |
| 💥 **Vue éclatée 3D** | Coque, carte mère, processeur, backup 4G/5G, module optique et antennes s’écartent en douceur |
| 🧩 **Inspecteur de pièces** | Clic sur une pièce (dans la liste ou dans la scène 3D) : surbrillance, caméra qui se rapproche, bulle d’explication en français simple avec ligne de repère |
| ⚡ **Impulsions de débit** | Capsules lumineuses dans des câbles de fibre : vitesse, densité et taille proportionnelles au débit du produit |
| 🚀 **Test débit visuel** | 4 usages lourds activables (4K, cloud gaming, téléchargement, visio pro), jauge de charge, chronomètre pour un fichier de 50 Go, alerte « POW ! SATURATION ! » avec suggestion de montée en gamme |
| 📺 **Appareils connectés 3D** | TV 4K, manette, serveur cloud et ordinateur portable s’animent quand leur usage est actif et tremblent avec `⚠️ LAG !` en cas de surcharge |
| 🎥 **Mode Démo Vidéo** | Séquence automatique de 30 s en 4 étapes (Problème → Solution → Technologie → Puissance maximale) avec bandeau et minuteur, pour filmer le spot |
| 🎬 **Spot vidéo 30 s** | Fenêtre de lecture 16:9 avec sous-titres, et un repli proposant la démo automatique si la vidéo est absente |

### Produits inclus

| Référence | Produit | Débit ↓ / ↑ | Ping |
|---|---|---|---|
| `TVR-FREE-PRO` | Freebox Pro Fibre 8 Gb/s | 8 000 / 8 000 Mbps | 2 ms |
| `TVR-FIBRE-MAX` | TELEVORA Box Fibre Ultra | 2 000 / 1 000 Mbps | 4 ms |
| `TVR-5G-NOMAD` | Forfait & Pocket 5G Turbo | 800 / 150 Mbps | 14 ms |
| `TVR-START-BOX` | Box Internet Essentiel | 100 / 20 Mbps | 22 ms |

---

## 🛠️ Technologies

- **HTML / CSS / JavaScript** dans un seul fichier, sans étape de build
- **[Three.js](https://threejs.org/) r128** et `OrbitControls`, inclus localement dans `vendor/` (aucun CDN, fonctionne hors ligne)

---

## 🚀 Lancer le projet

1. Ouvrez `index.html` directement dans un navigateur, ou servez le dossier :

```bash
# avec Python
python -m http.server 8080

# ou avec Node
npx serve .
```

2. Rendez-vous sur `http://localhost:8080`.

### Ajouter le spot vidéo

Déposez votre fichier à cet emplacement :

```
televora-promo-30s.mp4     (à la racine, à côté de index.html)
```

Format conseillé : MP4 (H.264), 1920×1080, 30 s. Tant que le fichier est absent, la fenêtre vidéo propose de lancer la démo automatique.

> Astuce : pour produire la vidéo, lancez **🎥 MODE DÉMO VIDÉO** et enregistrez l’écran en 1080p.

---

## 📁 Structure

```
.
├── index.html                  # Toute l’application (HTML + CSS + JS)
├── vendor/
│   ├── three.min.js            # Three.js r128
│   └── OrbitControls.js
├── televora-promo-30s.mp4      # Spot vidéo (à ajouter)
├── netlify.toml · vercel.json  # Configuration d’hébergement
├── .github/workflows/pages.yml # Déploiement GitHub Pages
└── README.md
```

---

## 🔧 Personnalisation

Tout se règle en haut du script, dans `index.html` :

- **Produits** : tableau `P` (référence, nom, prix, débits, latence, type de matériel, composants)
- **Usages lourds** : tableau `H` (nom, débit requis en Mbps, icône)
- **Storyboard du spot** : tableau `SB`
- **Étapes de la démo** : fonction `demoStep()`
- **Couleurs** : variables CSS `:root` (`--bl`, `--co`, `--cy`, `--ye`, `--ink`)

Types de matériel disponibles : `tower-router`, `rack-gateway`, `pocket-5g`, `compact-box` (dimensions dans `DIMS`).

---

## 🎮 Utilisation rapide

1. Choisissez un produit (ou tapez une référence puis **ANALYSER !**).
2. Cliquez **💥 VUE ÉCLATÉE 3D**, puis une pièce pour lire son rôle.
3. Dans **🚀 D**, activez des usages jusqu’à saturer la box et observez les impulsions passer au rouge.
4. Lancez **🎥 MODE DÉMO VIDÉO** pour la présentation automatique (`Échap` ou **✕ QUITTER LA DÉMO** pour sortir).

---

## 🌍 Déploiement

Site 100 % statique : aucun build, aucune variable d’environnement. Tous les chemins sont relatifs, il fonctionne aussi dans un sous-dossier (ex. `https://equipe.github.io/televora/`).

- **Netlify (le plus rapide)** : glissez-déposez le dossier sur <https://app.netlify.com/drop>.
- **GitHub Pages** : poussez sur `main`, puis *Settings → Pages → Source : GitHub Actions* (le workflow fourni déploie automatiquement).
- **Vercel** : `npx vercel --prod` depuis le dossier.

Avant de déployer, ajoutez `televora-promo-30s.mp4` à la racine (taille de l’archive de rendu : 10 Mo maximum).

---

## ⚠️ Remarques

- Les prix et caractéristiques sont fournis à titre de démonstration pour le défi.
- Le rendu 3D nécessite un navigateur compatible WebGL.

---

## 📜 Crédits

Projet réalisé pour la **Nuit de l’Info 2026 — Défi TELEVORA**.
