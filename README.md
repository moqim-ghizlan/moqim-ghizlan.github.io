# Portfolio de Moqim GHIZLAN

Portfolio statique, responsive et multilingue, développé en **HTML, CSS et JavaScript**. Il présente un profil de **développeur Java / Full Stack** orienté back-end, API REST, Web Services, bases de données SQL et intégration d'applications.

## Fonctionnalités principales

### Multilingue (i18n)
- Détection automatique de la langue de l'appareil (`navigator.language`)
- Sauvegarde de la langue choisie dans `localStorage`
- Traductions dynamiques via `src/scripts/data.json`
- Support des langues : français, anglais, arabe, espagnol et allemand

### Thème clair / sombre
- Commutateur de thème intégré dans la navbar
- Transition fluide entre les deux modes
- Sauvegarde automatique du thème choisi

### Responsive & mobile-friendly
- Menu hamburger animé
- Navigation fluide sur mobile, tablette et desktop
- Gestion du RTL pour l'arabe

## Structure du projet

- `index.html` : structure du portfolio
- `src/scripts/data.json` : contenu multilingue
- `src/scripts/i18n.js` : chargement et application des traductions
- `src/scripts/script.js` : interactions de navigation, thème et menu
- `src/styles/` : styles du site
- `ghizlan_moqim_cv.pdf` : CV téléchargeable
