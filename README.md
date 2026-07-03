# Mission Emploi 🎲

Jeu de société pédagogique sur les **techniques de recherche d'emploi**, version numérique jouable dans le navigateur.

- **Public :** personnes allophones (niveau A2–B1) ou éloignées de l'emploi
- **Joueurs :** 2 à 6, sur un seul écran (idéal en vidéoprojection)
- **But :** lancer le dé, avancer dans la spirale, répondre aux questions et atteindre le premier le trophée au centre
- **Règle de l'erreur :** une mauvaise réponse renvoie le pion à la case d'avant le lancer du dé
- **8 thèmes :** l'offre d'emploi · compétences & soft skills · le CV · la lettre de motivation · l'entretien d'embauche · le contrat de travail · le bulletin de salaire · la rupture du contrat

## Jouer

Ouvrez simplement `index.html` dans un navigateur. Aucune installation, aucune connexion requise (le fichier est autonome).

## Mettre en ligne avec GitHub Pages (méthode recommandée)

Ce dépôt contient déjà un workflow (`.github/workflows/deploy.yml`) qui publie le
site automatiquement. Il suffit de dire à GitHub d'utiliser GitHub Actions :

1. Déposez **tous** ces fichiers dans le dépôt, en gardant le dossier
   `.github/workflows/` (c'est lui qui fait le déploiement).
2. Dans le dépôt : **Settings → Pages**.
3. **Source :** choisissez **« GitHub Actions »** (et non « Deploy from a branch »).
4. C'est tout : à chaque envoi sur `main`, le site se publie. Suivez l'avancement
   dans l'onglet **Actions**. Une fois le run vert, le jeu est en ligne à :
   `https://<votre-nom>.github.io/<nom-du-depot>/`

> Astuce : si un run échoue, ouvrez-le dans **Actions** et lisez la ligne rouge du
> log — elle donne la cause exacte.

## Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | Le jeu complet, autonome (à ouvrir ou héberger tel quel) |
| `.github/workflows/deploy.yml` | Publication automatique sur GitHub Pages |
| `.nojekyll` | Sert les fichiers tels quels (sans traitement Jekyll) |
| `README.md` | Ce fichier |
| `LICENSE` | Licence MIT |

## Animer une partie

Le jeu se joue **à l'oral** : le joueur répond, puis l'animateur clique sur **✔ Juste** ou **✖ Faux**. Le bouton « Voir la réponse » affiche la réponse attendue pour aider l'animateur. Acceptez toute réponse proche et juste — le but est de comprendre, pas de piéger.
