# CLIMAFRIC — Site vitrine

Site multipage responsive pour une entreprise active dans la climatisation et le froid industriel.

## Pages
- `index.html` : accueil, domaines, méthode et appel à l'action
- `about.html` : présentation, activité et priorités
- `services.html` : climatisation, froid industriel, chambres froides, ventilation, maintenance, étude
- `realisations.html` : galerie conceptuelle des domaines d'application
- `contact.html` : formulaire frontend avec validation

## Lancer le site
1. Extraire l'archive.
2. Ouvrir le dossier dans Visual Studio Code.
3. Installer l'extension Live Server.
4. Clic droit sur `index.html` → Open with Live Server.

Ou depuis le dossier :
```bash
python -m http.server 5500
```
Puis ouvrir http://localhost:5500

## Technologies
- HTML5 / CSS3 / JavaScript ES6
- GSAP + ScrollTrigger
- Lenis
- Google Fonts (Manrope, DM Mono)

## À valider avant publication
Les informations initialement fournies identifient uniquement l'entreprise « Climafric » et son activité « Climatisation, froid industriel ». Les textes de présentation et les services détaillés sont des propositions de contenu générique du secteur, pas des faits vérifiés sur l'entreprise. Confirmer le périmètre réel des prestations, références, certifications, équipe, coordonnées, zone d'intervention et photos avant mise en ligne.
Le formulaire est une démonstration frontend : aucune donnée n'est envoyée. Il faut le connecter à une API ou un service de formulaires pour recevoir les demandes.
Les visuels de la page Réalisations sont des créations CSS illustratives, pas des photos de chantiers.
Les bibliothèques et polices CDN nécessitent une connexion Internet.
