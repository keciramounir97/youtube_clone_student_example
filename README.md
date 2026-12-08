# YouTube Clone — exemple étudiant

Une reproduction statique de la page d’accueil de YouTube, réalisée en **HTML et CSS**. Le projet sert d’exercice pour découvrir la mise en page, les composants d’interface et le responsive design.

> Ce projet est une maquette pédagogique non officielle. Il n’est ni affilié à YouTube ni destiné à reproduire ses fonctionnalités réelles.

## Aperçu

La page présente une interface inspirée d’un fil de vidéos : une barre supérieure, une navigation latérale, des filtres par catégorie et une grille de recommandations.

## Fonctionnalités et éléments d’interface

- **En-tête fixe** avec bouton de menu, logo, champ de recherche, bouton de création, notifications et avatar.
- **Barre latérale** avec liens de navigation regroupés par sections.
- **Filtres de catégories** affichés au-dessus des vidéos.
- **Cartes vidéo** comprenant une miniature, une durée, un titre, le nom de la chaîne et des informations de visionnage.
- **Mise en page adaptative** grâce aux media queries CSS : la grille et la navigation s’ajustent selon la largeur de l’écran.
- **Éléments d’accessibilité de base**, notamment des libellés `aria-label` et des textes alternatifs pour les images.

## Technologies

- HTML5
- CSS3 (Flexbox, Grid et media queries)
- Miniatures chargées depuis Unsplash

## Lancer le projet

1. Clonez le dépôt :

	```bash
	git clone <URL-du-depot>
	```

2. Ouvrez le dossier du projet.
3. Ouvrez `index.html` dans un navigateur. Aucun serveur ni outil de compilation n’est nécessaire.

Le fichier HTML référence `style.css` pour les styles. Vérifiez que ces deux fichiers se trouvent au même niveau dans le projet.

## Structure attendue

```text
youtube_clone_student_example/
├── index.html
├── style.css
└── README.md
```

## Responsive design

- Au-dessus de **1 200 px**, la navigation latérale est compacte et la grille affiche deux colonnes.
- Sous **700 px**, la navigation latérale est masquée, la recherche est réduite et les vidéos sont affichées sur une seule colonne.
- Au-dessus de **1 500 px**, la grille peut afficher quatre colonnes.

## Limites

Cette maquette est une interface statique : les boutons, filtres et liens ne fournissent pas les fonctionnalités d’un véritable service vidéo. Le formulaire de recherche empêche simplement le rechargement de la page. Les images nécessitent une connexion Internet.

## Licence

Aucune licence n’est spécifiée pour ce projet. Ajoutez un fichier `LICENSE` si vous souhaitez définir les conditions de réutilisation.
