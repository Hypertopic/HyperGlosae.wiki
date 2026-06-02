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

### Amélioration de la clarté du lien d'une glose à une autre

Contexte : On souhaite lié une glose à notre glose ouverte. On clique sur le bouton de lien afin d'utiliser un document existant en tant que glose. 


<img width="557" height="541" alt="image" src="https://github.com/user-attachments/assets/3ff250c9-39bd-4bae-8cab-2a614c0b434b" />

*Capture d'écran initiale*

Problèmes initiaux : On observe que seul le titre de la glose est affichée. De fait, deux gloses ayant le même nom ne peuvent pas être différenciées. 

Solution : On a choisi d'ajouter certaines méta-données de la glose pour les rendre facilement différenciables. On a choisi d'ajouter *isPartOf* (groupe de la glose), *authors* (le/les auteurs) ainsi que *date* (date de création). 


<img width="557" height="831" alt="image" src="https://github.com/user-attachments/assets/0c3164dd-9380-485d-957f-0b011659d504" />

*Capture d'écran de résultat*

### Amélioration de la création de passage sur une vidéo

### Amélioration de la taille de la zone d'édition pour qu'elle s'ajuste à l'espace disponible

### Récupération des méta-données d'une vidéo YouTube

## Rétrospective


