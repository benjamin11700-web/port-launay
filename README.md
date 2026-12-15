# Port-Launay — maquette de refonte du site communal

Proposition de nouveau site pour la commune de Port-Launay (Finistère), réalisée par **BVCréasite**.

> Maquette non officielle, en attente de validation par la mairie. Les textes et photos proviennent du site actuel [port-launay.fr](https://www.port-launay.fr/).

## Voir la maquette

Ouvrir `index.html` dans un navigateur (Chrome, Edge ou Firefox).

## Contenu

- **Accueil** : vue animée de l'Aulne et du viaduc, scène du viaduc construit au défilement, présentation, frise historique, patrimoine, parcs, démarches en ligne, équipe municipale, horaires et contact.
- **Pages** : Histoire, Devoir de mémoire, Le port, École, Commerces, Associations, Infos pratiques, Grands projets, Actualités.

## Technique

- Un seul fichier HTML autonome (CSS et JavaScript intégrés).
- Animations : [GSAP](https://gsap.com/) et ScrollTrigger, intégrés au fichier.
- Les photos de l'accueil sont intégrées au fichier ; celles des pages secondaires sont encore chargées depuis port-launay.fr.
- Les animations se coupent si l'appareil est réglé pour réduire les animations.
