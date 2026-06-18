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

### Fonctionnalités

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

### Import des images avec caractères spéciaux

Après le travail sur le [ticket #360](https://github.com/Hypertopic/HyperGlosae/issues/360), les images importées peuvent avoir un "#" dans leur noms. Cela est dû au fait que le logiciel les transforme de la bonne manière pour qu'ils soit possible de créer une référence dans la base de données. 

***Avant***

<img width="561" height="336" alt="image" src="https://github.com/user-attachments/assets/4bfc23fb-56a9-419a-ae20-eecabc46ae02" />
<img width="557" height="267" alt="image" src="https://github.com/user-attachments/assets/70380903-8b55-4c1a-9761-6ccbc185db22" />

***Après***

https://github.com/user-attachments/assets/8a5dfcb4-fc4e-431e-a07a-37c4c6368a85

### Extensions de fichiers limitées

Nous avons implémenté un filtre dans le sélecteur de fichier qui limite le choix de l'utilisateur aux images. Si toutefois l'utilisateur contourne ce filtre, nous avons également ajouté une vérification dans l'application qui renvoie une erreur si le fichier n'est pas de l'un des formats supportés.

***Avant***

<img width="577" height="339" alt="Image" src="https://github.com/user-attachments/assets/8bd0176d-eb7c-47ff-aeac-98a8855eb092" />
<img width="574" height="336" alt="Image" src="https://github.com/user-attachments/assets/08faaa78-b5c3-4426-8d5e-9e21e0f4cad9" />

***Après***

https://github.com/user-attachments/assets/e39914ef-e0ed-45ed-8c9c-a656f1471ce5

### Gestion des documents vides

Désormais, lorsqu'un utilisateur enregistre une glose vide, une série de caractères par défaut est saisie automatiquement.

***Avant***

https://github.com/user-attachments/assets/7497fd8a-9b5d-4d8e-8799-3770e54e3f72

***Après***

https://github.com/user-attachments/assets/1884f3c0-d5ee-4540-b5a7-b5aecec88571

### Clarté de la fermeture d'une zone de texte

Nous avons ajouté un bouton de sauvegarde apparaissant sous la zone de texte permettant de quitter le mode édition. Cela simplifie le geste pour les utilisateurs moins expérimentés.

***Nouvelle version***

https://github.com/user-attachments/assets/cea8f950-657f-4cb9-95d2-06888b6a9716

### Suppression des doublons dans la liste de documents

Nous avons corrigé la fonction qui récupère les documents afin de filtrer les doublons par identifiant unique. Un document à la fois rédigé et mis en favori par le même utilisateur n'apparaît désormais qu'une seule fois dans la liste.

***Nouvelle version***

https://github.com/user-attachments/assets/0d80037e-f14c-419c-a905-419a874d93e4


## Rétrospective : 
Après avoir analysé le graphique du "time to market" des différentes améliorations, nous avons identifié des points d'attentions qu'il aurait fallu détecter dans le cadre de la conception de tickets respectant la méthode agile. 

Tout d'abord, nous aurions dû mieux définir la priorisation des tickets au début du semestre afin que les premiers tickets traités soient les moins exigeants en terme de difficulté. En effet, sans le savoir, le premier fix pris en charge par la moitié de notre groupe de projet s'est avéré être plus exigeant que la majorité des autres tickets à traiter. Cela a entraîné des blocages dans la chaîne d'avancement des autres tickets, qui ne pouvaient pas être traités tant que le premier n'était pas finalisé. 

Cet évènement a donc provoqué un retard sur une multitude d'autres fix et improvement étant restés dans la section "A faire".

Autrement, notre organisation était satisfaisant : Les tâches étaient bien réparties et les avancements de chacuns étaient bien documentés.