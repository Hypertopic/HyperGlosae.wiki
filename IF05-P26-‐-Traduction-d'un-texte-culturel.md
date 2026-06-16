# Domaine fonctionnel : `Traduction d'un texte culturel`

__Partie prenante principale (*main stakeholder*)__ :
`Philippe LACOUR (@philacour)`

__Équipe fonctionnelle (*feature team*)__ : 
- `Morgane VIALA (@Lysakolie)`
- `Arthur DE PETIGNY SAINT ROMAIN (@ragxorus)`
- `Gabriel DOSNE (@gd-utt)`
- `Mathys LEMORT (@Mathys-Lemort)`
- `Flavien VIDAL (@Flavien-Vidal)`
- `Florian PANCHOT (@panchotf)`

## Cadrage du projet
La partie prenante travaille dans la traduction de textes culturels. Utilisant actuellement l'outil Traduxio dans son quotidien, il a vu en Hyperglosae le potentiel de remplacer à terme cet outil afin de lui permettre d'accéder à certaines fonctionnalités non disponibles dans Traduxio. 

## Parcours utilisateur (*user journey*)
### Parcours par actions qui ont un sens métier
#### 1. Création d'une version originale

https://github.com/user-attachments/assets/86fbf019-6e0a-4c2b-9f8e-e7d6c327fa0e

#### 2. Création d'une traduction


https://github.com/user-attachments/assets/b9c80e79-236a-4096-a1cd-025cbf33bc57


#### 3. Consultation d'un texte traduit

https://github.com/user-attachments/assets/c4c65d4e-2d95-4fad-acf9-2847ff4073a4


### Parcours par fonctionnalité

1. `create_document`

https://github.com/user-attachments/assets/af306378-b5df-4d0f-85f1-d14467c81e7c



  > [!IMPORTANT] 
  > `Difficulté dans le parcours : Bouton ajouter toujours en bas de page. Seulement le + est cliquable. Pour donner un nom au document il faut cliquer sur les métadonnées. Il n'y a pas de bouton de validation de création. Il faut cliquer sur le logo pour retourner à l'accueil.`
2. `open_document`

https://github.com/user-attachments/assets/fd9a62be-d27e-4396-8361-21e8c4983239



  > [!IMPORTANT] 
  > `Difficulté dans le parcours : Il faut cliquer sur l'icone pour ouvrir le document, les autres zones ne marchent pas. Ouvrir un document dans la vision graph demande un clic de précision sur le nom du document.`
3. `edit_content`

https://github.com/user-attachments/assets/b45c4953-cfa5-4e2e-b570-e7270a2c1076

  > [!IMPORTANT] 
  > `Difficulté dans le parcours`
  > Aucune

4. `edit_metadata`

https://github.com/user-attachments/assets/b8859ffa-9d85-4ea4-8282-bfe21efc11fd


  > [!IMPORTANT] 
  > `Difficulté dans le parcours`
  > Si on cherche la fonctionnalité, ce n'est pas évident de la trouver par soi-même. Il semble possible de modifier à souhait mais toute suppression ne fonctionne pas, et ce sans retour utilisateur ce qui est déroutant. Il pourrait être intéressant de pouvoir set up le titre de la glose à son ouverture.

5. `Segmentation d'un document en passages`

a. `Numérotation automatique`

https://github.com/user-attachments/assets/256bae8d-c4cc-4201-bb86-7ea98eec20d5

b. `Numérotation manuelle`

https://github.com/user-attachments/assets/3506d80a-f24b-4d43-bb92-5a9be44fb3d5


  > [!IMPORTANT] 
  > Quand il y a un saut de ligne entre deux paragraphes, le numérotage automatique comptabilise la ligne vide comme un passage.

6. `Modification d'un passage`

https://github.com/user-attachments/assets/ee5944df-2757-4721-9ec0-67b809199731

  > [!IMPORTANT] 
  > `Il est impossible de supprimer ou d'ajouter des passages.`

7. `link_document`

https://github.com/user-attachments/assets/5644688f-3541-4155-a339-550fe4a913db

  > [!IMPORTANT] 
  > `Difficulté dans le parcours`
  > Aucune difficulté particulière

8. `focus_on_document`

https://github.com/user-attachments/assets/149f9f55-21fc-49a2-9cdf-076c4a14f7e1

  > [!IMPORTANT] 
  > `Difficulté dans le parcours`
  > Le bouton "open document" n'est pas clair sur ce qu'il fait, peut-être que "expand document" serait mieux ?
  > Le bouton "focus document" utilise une icône de marque-page, il n'est donc pas simple de comprendre ce qu'il fait avant d'avoir cliqué dessus.

9. `set_type`

https://github.com/user-attachments/assets/133496d3-10a2-438b-914d-c563e529d1c7

  > [!IMPORTANT] 
  > `Difficulté dans le parcours`
  > Si on focus le document qui vient de recevoir un nouveau type, le type ne s'affiche pas avant d'avoir rafraîchit la page

10. `set_license`

https://github.com/user-attachments/assets/6adf7026-1e45-4f5a-94b6-2842942a38af



  > [!IMPORTANT] 
  > `Difficulté dans le parcours`
  >Pas de difficulté particulières
11. `invite editor`

https://github.com/user-attachments/assets/3622405e-caa3-4e39-917d-86ead62058a4


  > [!IMPORTANT] 
  > `Difficulté dans le parcours`
  > Pas de difficulté particulières
12. `open_uri`

https://github.com/user-attachments/assets/2506e829-487a-4426-8440-dd96e4be2c11


  > [!IMPORTANT] 
  > `Difficulté dans le parcours`
  > Pas de difficulté particulières

13. `comment_fragment`

  > [!IMPORTANT] 
  > `Difficulté dans le parcours`
  > Le bouton pour commenter un fragment n'a pas une assez grande zone d'activation, il est donc compliqué d'appuyer dessus. La fonctionnalité de commentaire est peut être un peu trop dur à accéder puisqu'il faut de nombreuses étapes. Le formatage du commentaire est inconsistant. En ajoutant des sauts de lignes à différents endroits et des crochet n'importe ou, tout peux devenir des commentaires.

14. `delete_reference`

https://github.com/user-attachments/assets/23f16d3b-4324-4a53-afdc-a2579edaca01

  > [!IMPORTANT] 
  > `Difficulté dans le parcours`
  > Aucune

15. `bookmark`

https://github.com/user-attachments/assets/821d7f1a-1973-4422-8470-43062be2fb91

  > [!IMPORTANT] 
  > `Difficulté dans le parcours`
  > Aucune

### Points de friction
#### Points de friction par actions 
Création d'une version originale : pas de points de friction spécifiques

Création d'une traduction : Le mot adaptation n'est pas très intuitif.

Consultation d'un texte traduit : 
- La fonctionnalité est peu compréhensible : on doit créer l'adaptation à partir du fichier d'origine en la liant en tant qu'hexaple. 
- La présentation est un peu brouillon : 
  - On ne différencie pas bien les deux documents et leurs paragraphes
  - Déplacer ou replier les traductions pourrait être pratique
  - Besoin de gagner de la place : la numérotation prend beaucoup de place, besoin de mise en plein écran du texte : la boite à outils à droite devrait pouvoir être rangée.

#### Points de friction divers 
- Lors de la numérotation les lignes vides sont comptabilisées, ce qui crée des paragraphes vides.
- Impossibilité de créer ou de supprimer des paragraphes numérotés une fois les passages créés.
- L'édition des métadonnées n'est pas assez guidée pour un utilisateur non développeur.
- Lorsqu'on revenait à l'accueil depuis une glose, le titre de l'onglet n'était pas mis à jour.
- Les gloses de la page d'accueil ne sont ni triables ni filtrables.

### Propositions d'améliorations validées
#### Corrections
Le titre de la page doit être mis à jour lorsque l'utilisateur revient à la bibliothèque.

La division en passages numérotés doit préserver les paragraphes Markdown.

Le menu contextuel situé à côté d’un passage pendant son édition doit rester ouvert lorsque la souris n’est pas sur le passage.

#### Améliorations
Les gloses dans l’hexapla doivent être mieux séparées visuellement.

Créer un document sous forme de glose regroupant plusieurs documents.

Le titre de chaque glose composant un hexapla doit être affiché.

La fusion des documents doit s’effectuer via l’écran de sélection du document.

Les gloses affichées dans la bibliothèque doivent pouvoir être triées selon plusieurs filtres.

Les métadonnées devraient être modifiables via un formulaire plutôt que dans un champ de texte libre.

En mode édition, le formulaire de métadonnées devrait s'ouvrir automatiquement afin d'éviter que des fichiers ne soient filtrés en raison de métadonnées vides.

#### Fonctionnalités 
L'utilisateur doit pouvoir réduire les éléments superflus sur le côté lorsqu’il se trouve dans une glose.

L’utilisateur doit pouvoir masquer les gloses lorsqu’il se concentre sur une hexapla.

Ajouter des passages lors de l'édition du document.

Supprimer des passages lors de l'édition du document.

La vue en liste des documents devrait permettre le tri et le filtrage.

## Améliorations réalisées

- Le titre de la page doit être mis à jour lorsque l'utilisateur revient à la bibliothèque

Avant : 

Après :

https://github.com/user-attachments/assets/1fe5ea4b-a963-4660-a5e1-21920eccf1d5


- La division en passages numérotés doit préserver les paragraphes Markdown

Avant : 

Après :


- Les gloses dans l’hexapla doivent être mieux séparées visuellement

Avant : 

Après :


- Créer un document sous forme de glose regroupant plusieurs documents

Avant : 

Après :

https://github.com/user-attachments/assets/7f383408-b3d9-4392-b162-84f649c96273




- Le titre de chaque glose composant un hexapla doit être affiché

Avant : 

Après :


## Rétrospective
<img alt="TimeToMarket" src="https://github.com/user-attachments/assets/eb9f2930-0470-4914-9230-e2bf06bcae61" />

### Constats visuels

- Un délai d'intégration majeur : La phase d'intégration (en jaune) occupe une proportion très importante du Time To Market, atteignant parfois une durée équivalente à celle du développement lui-même.
- Un démarrage plus lent : Les premières tâches (les correctifs) ont nécessité un temps de traitement global plus long que les améliorations réalisées en fin de projet.

### Rétrospective : Axes d'amélioration

Pour optimiser l'organisation d'un futur projet similaire, voici les actions que nous mettrions en place :
- Anticiper la prise en main technique : La lenteur des premières tâches étant liée à la découverte de l'environnement technique, l'organisation d'une démonstration ou d'un atelier collectif dès le lancement permettrait à l'équipe d'être opérationnelle plus rapidement.
- Compenser l'espacement des séances de travail : Le format hebdomadaire du projet a allongé les délais d'intégration (attendre une semaine pour corriger une erreur) et généré un temps de "remise en route" à chaque séance. Pour fluidifier le processus, nous instaurerions des revues de code asynchrones entre les cours et une documentation stricte pour reprendre le travail immédiatement.
- Appliquer la bonne répartition des rôles dès le départ : L'organisation initiale en groupes de trois s'est révélée peu optimale. En fin de projet, nous avons trouvé une dynamique très efficace en divisant l'équipe ainsi : deux personnes sur les tests/scénarios et quatre au développement. Ce modèle serait déployé dès le premier jour pour éviter les goulots d'étranglement.
