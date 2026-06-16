# Domaine fonctionnel : `Analyse d'une organisation et de ses métiers`

__Partie prenante principale (*main stakeholder*)__ :
Margaux Cœuret (@Mcoeuret)

__Équipe fonctionnelle (*feature team*)__ : 
- Lakhdar Berache (@aminssutt)
- Corentin Chartier (@CocoChart)
- Vanelle Fotso (@vanellefotso21-crypto)
- Othmane Houasli (@othmaneutt)
- Samella Leukouo (@Samellaperes)
- Enguerrand Lucat (@Engu-s)


## Cadrage du projet : 

Notre partie prenante se sent concernée par l'évolution d'Hyperglosae en raison de ses usages personnels et de ceux observés par les étudiants notamment au sein de l'UE IF14 ainsi que par des enseignants et chercheurs durant leurs usages professionnels.

Les activités de Hyperglosae sont très linéaires dans le cadre étudiant. En effet, dans la grande majorité du temps, l'étudiant crée une glose, la commente, l'analyse avant de concevoir un graph lui correspondant.

Cependant, un enseignant/chercheur utilisant ce logiciel va solliciter cette technologie de manière bien plus variée. En effet, rien n'empêche à un utilisateur de travailler de manière collaborative, d'avoir plusieurs chaînes de documents selon les choix d'analyses.

Ces comportements imposent donc l'utilisation d'une technologie proposant des fonctionnalités stables en toutes circonstances et anticipant des comportements atypiques.

## Parcours utilisateur :

https://github.com/user-attachments/assets/b9760dc6-a77b-40d6-a283-97e7c7636472

## Fonctionnalités

1. **Créer un document** (`create_document.feature`)

https://github.com/user-attachments/assets/48d2e95c-af85-4e0a-bdef-c65bdcddea6a

  > [!IMPORTANT] 
  > `Difficulté dans le parcours:`

2. **Edit metadata** (`[edit_metadata.feature]`)

https://github.com/user-attachments/assets/bbcb2db4-0991-47f9-995f-157d221f6b48

  > [!IMPORTANT] 
  > Difficulté à trouver l'option pour valider les modifications.

3. **Ouvrir le document** (`open_document.feature`)

https://github.com/user-attachments/assets/72ffd106-c43a-416b-82a3-c6b8491f82d8

  > [!IMPORTANT] 
  > `Difficulté dans le parcours`

4. **Rédiger un contenu** (`edit_content.feature`)

https://github.com/user-attachments/assets/959f446b-07b9-4db6-81e5-012a3a4eaaf3

  > [!IMPORTANT] 
  > Difficulté dans le parcours : Si on supprime les trois points prédéfinis, on ne peut plus rédiger de contenu.

Ticket : bug.

5. **Ajouter une image** (`[add_picture.feature]`)

https://github.com/user-attachments/assets/59ad363c-c230-4161-956f-f961653a523e


  > [!IMPORTANT] 
  > Difficultés dans le parcours :
- Il est impossible d'ajouter une image dans un document vide.
- Selon les dimensions de l'image, l'import peut échouer sans raison explicite.
- Lorsqu'une image trop lourde est importée, un lien est généré à la place de l'image, sans message d'erreur pour prévenir l'utilisateur.

6. **Découper en passages numérotés** (`break_into_passages`)

https://github.com/user-attachments/assets/8c00d562-53c1-456f-ad45-2c7dfd8add3b

  > [!IMPORTANT] 
  > Difficulté dans le parcours : Une glose n'est pas automatiquement découpée comme le texte original


7. **Etiqueter le texte** (`comment_fragment.feature`)

  https://github.com/user-attachments/assets/b79a1f84-4f74-4137-9acd-ba525e7887e8

  > [!IMPORTANT] 
  > Difficile de trouver l'option.
  Il faut fragmenter le texte original ET le commentaire.


8. **Lier un autre document** (`link_document.feature`)

https://github.com/user-attachments/assets/c4b9ae0f-119c-4d32-89f8-19349099e225

  > [!IMPORTANT] 
  > `Difficulté dans le parcours`

9. **Supprimer une référence** (`delete_reference.feature`)

https://github.com/user-attachments/assets/921c6330-e2ba-49cb-83c4-a52a76cbe353

  > [!IMPORTANT] 
  > `Difficulté dans le parcours`

## Points de friction dans le parcours : 

Parmi les différentes étapes du parcours, nous avons identifiés plusieurs points de frictions validés par la partie prenante.

Tout d'abord, plusieurs de ces problèmes étaient liés aux images ainsi qu'à leur affichage.
Le premier identifié était lié à l'utilisation du caractère spécial "#" dans le nom de l'image. Celui-ci empêchait son import correct dans la base de données d'Hyperglosae. Aussi, nous avons observé que le logiciel permettait l'import de fichiers ne correspondant pas à un format d'image acceptable, provoquant des problèmes d'affichages.

Ensuite, des problèmes plus isolés ont été recensés lors d'un parcours utilisateur quelconque.
Pour commencer, Hyperglosae ne permettait pas de sélectionner et modifier une glose, évènement assez récurrent lorsque l'on fait des couper-coller. De plus, notre partie prenante s'est alignée derrière un aspect visuel pour lequel bénéficierait la plateforme. Entre autres, lorsqu'un utilisateur edit du texte, il devrait avoir une option plus visible lui permettant de quitter et enregistrer sa glose active.

## Améliorations réalisées : 
(correction, amélioration ou nouvelle fonctionnalité) : en illustrant bien (avec des screenshots ou des screencasts) la différence entre avant et après avec des exemples de données en lien avec la situation d'usage ; doit être compréhensible par un non-développeur (ce qui ne vous empêche de faire un peu de pédagogie si vous êtes particulièrement fier d'une solution technique).

## Rétrospective : 
En analysant le graphique du "time to market" des différentes améliorations, identifiez ce que feriez différemment si c'était à refaire (problèmes d'organisation et solutions possibles). Ce sont autant de points d'attention pour vos futurs projets. 

Dans [l'espace de discussion](https://github.com/Hypertopic/HyperGlosae/discussions/categories/show-and-tell) :

## Écrivez un billet 
dans lequel, en une ou deux phrases, vous référencez votre compte rendu, vous invitez votre partie prenante et les personnes intéressées à le consulter et à laisser un commentaire.



