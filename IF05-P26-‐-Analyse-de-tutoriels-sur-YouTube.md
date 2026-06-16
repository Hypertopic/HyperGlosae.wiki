# Domaine fonctionnel : `Analyse de tutoriels sur YouTube`

__Partie prenante principale (*main stakeholder*)__ :
`Aristide Doucet`

__Équipe fonctionnelle (*feature team*)__ : 
- `Côme Peyrelongue (@Come-Peyrelongue)`
- `Sacha Himber (@sachaS456)`
- `Nourhane Boudaoud (@NourhaneBoudaoud)`
- `Enzo Mougin (@LeMouj)`
- `Zheng Qi (@ZHENG-Qi625)`
- `LI Zhenpeng (@LZPxka⚠️)`  

## Cadrage du projet

L'objectif du projet est d'améliorer l'expérience d'analyse de vidéo sur Hyperglosae. 
En discutant avec notre partie prenante, nous avons remarqué qu'elle n'analysait pas réellement la vidéo en elle-même mais plutôt ses commentaires. En apprenant cela, nous avons pris en compte certaines de ces idées mais nous sommes restés dans le cadre de l'analyse vidéo.


## Parcours utilisateur (*user journey*)

1. `Création d'un document et ajout d'une vidéo`
  
https://github.com/user-attachments/assets/9b9395ce-45ac-4533-b879-366880e6af44

  > [!IMPORTANT] 
  > `Difficulté dans l'ajout d'une vidéo.`

2. `Création d'un glose et fragmentation de la vidéo avec un commentaire`

https://github.com/user-attachments/assets/5ee0ac7b-c32b-4fa4-bc78-1e34a6237e02

  > [!IMPORTANT] 
  > `Difficulté dans le séquençage de la vidéo.`

## Points d'améliorations

- Ajout d'un bouton/option pour ajouter une vidéo.
- Ajout d'un bouton/option pour faciliter le séquençage d'une vidéo.
- Ajout d'une identification pour les vidéos dans les commentaires (Objectif : commenter plusieurs vidéos présentent sur une page).
- Ajout d'une option pour ouvrir les gloses parentes pour pouvoir rédiger sans faire d'aller-retour. Exemple ci-dessous : 

https://github.com/user-attachments/assets/a9991116-1a1d-49c1-868b-41d81588642f

## Améliorations réalisées 

### Amélioration de l'insertion d'une vidéo

Contexte : L'ajout d'une vidéo constitue la première étape du parcours utilisateur pour l'analyse d'un tutoriel YouTube. Lors des échanges avec la partie prenante et des tests utilisateurs, nous avons constaté que cette étape était difficile à comprendre et ralentissait la prise en main de l'outil.

Problèmes initiaux : L'insertion d'une vidéo nécessitait l'utilisation d'une syntaxe Markdown spécifique :

```markdown
![link](YouTubeVideoLink)
```

Cette syntaxe était peu intuitive et obligeait l'utilisateur à connaître la structure exacte attendue. Les erreurs de saisie étaient fréquentes et représentaient un frein important, notamment pour les utilisateurs non familiers avec Markdown.

Solution : Nous avons simplifié l'insertion des médias en permettant à l'utilisateur de coller directement l'URL de la vidéo dans le document.

Par exemple, l'utilisateur peut désormais saisir uniquement :

```text
https://www.youtube.com/watch?v=XXXXXXXXXXX
```

L'application détecte automatiquement le lien YouTube et transforme celui-ci en contenu vidéo intégré, sans manipulation supplémentaire.

Cette amélioration réduit la charge cognitive liée à l'apprentissage de la syntaxe Markdown et fluidifie le parcours de création d'un document.

<img width="678" height="388" alt="image" src="https://github.com/user-attachments/assets/346bf756-0209-4196-9459-a8fc23dfcc79" />

[*Screencast : Simplified.Media.Insertion.mp4*
](https://github.com/user-attachments/assets/721c318e-860f-45f8-9701-3fe980edb4bc)

### Amélioration de la clarté du lien d'une glose à une autre

Contexte : On souhaite lié une glose à notre glose ouverte. On clique sur le bouton de lien afin d'utiliser un document existant en tant que glose. 


<img width="557" height="541" alt="image" src="https://github.com/user-attachments/assets/3ff250c9-39bd-4bae-8cab-2a614c0b434b" />

*Capture d'écran initiale*

Problèmes initiaux : On observe que seul le titre de la glose est affichée. De fait, deux gloses ayant le même nom ne peuvent pas être différenciées. 

Solution : On a choisi d'ajouter certaines méta-données de la glose pour les rendre facilement différenciables. On a choisi d'ajouter *isPartOf* (groupe de la glose), *authors* (le/les auteurs) ainsi que *date* (date de création). 


<img width="557" height="831" alt="image" src="https://github.com/user-attachments/assets/0c3164dd-9380-485d-957f-0b011659d504" />

*Capture d'écran de résultat*

### Amélioration de la création de passage sur une vidéo

L'insertion des timecodes se fait via markdown. Cette approche fonctionne bien mais c'est peu intuitif pour les utilisateurs.

Nous avons fait le choix d'ajouter un bouton qui définit la séquence selon la lecture de la vidéo puis on ré appuis une seconde fois pour terminer la séquence.

https://github.com/user-attachments/assets/53bbfec5-7d06-4176-bdd5-14dd1ee7ec91

Nous avons corrigé également un problème que quand il y avait 2 vidéo dans la glose le tous les times code redirigeait à la première vidéo qui s'affichait au lieu de leur vidéo ciblé. 

https://github.com/user-attachments/assets/5a80119a-5ff2-4582-8ca9-131225e79f23


### Amélioration de la taille de la zone d'édition pour qu'elle s'ajuste à l'espace disponible

Contexte : L'analyse d'une vidéo implique la rédaction de commentaires et de gloses parfois longs et détaillés. L'espace disponible pour l'édition joue donc un rôle important dans le confort d'utilisation.

Problèmes initiaux : La zone d'édition possédait une taille fixe qui n'exploitait pas correctement l'espace disponible à l'écran. Selon la taille de la fenêtre ou la disposition des panneaux, l'utilisateur devait fréquemment faire défiler la page, ce qui nuisait à la lisibilité et à la fluidité de rédaction.

Solution : Nous avons mis en place un redimensionnement dynamique de la zone d'édition afin qu'elle s'adapte automatiquement à l'espace disponible. La hauteur du composant est désormais calculée en fonction de la taille de la fenêtre et des éléments d'interface environnants.

Cette approche améliore le confort de rédaction, réduit les défilements inutiles et permet à l'utilisateur de conserver simultanément une vue sur la vidéo, les gloses et la zone de saisie.

[Capture d'écran avant/après à insérer.
](https://github.com/user-attachments/assets/0b2cca38-8198-46bf-918c-aae6b1ee9a6c)

### Récupération des méta-données d'une vidéo YouTube

## Rétrospective

En analysant le graphique du time to market des différentes améliorations, on remarque que les premiers tickets ont pris plus de temps à être livrés, notamment car nous étions encore en phase de découverte du projet (prise en main du code, compréhension de l’architecture, outils).

Ensuite, le temps de traitement a diminué, car nous étions plus à l’aise et mieux organisés. Cependant, on observe aussi une légère augmentation en fin de projet, liée à la pression de la deadline et à la volonté de terminer plusieurs tickets rapidement.

Si c’était à refaire, nous améliorerions l’organisation dès le début en clarifiant mieux les responsabilités, en découpant davantage les tâches et en capitalisant plus tôt sur les connaissances acquises pour éviter la phase de lenteur initiale.