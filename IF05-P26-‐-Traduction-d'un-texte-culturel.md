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

https://github.com/user-attachments/assets/3822ad06-e963-4a03-a70f-1b13a5613e0a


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
Le titre de la page doit être mis à jour lorsque l'utilisateur revient à la bibliothèque. (voir [#174](https://github.com/orgs/Hypertopic/projects/70/views/1?pane=issue&itemId=168678981&issue=Hypertopic%7CHyperGlosae%7C174).)

La division en passages numérotés doit préserver les paragraphes Markdown. (voir [#367](https://github.com/Hypertopic/HyperGlosae/issues/367#issue-4126314360).)

Le menu contextuel situé à côté d’un passage pendant son édition doit rester ouvert lorsque la souris n’est pas sur le passage. (voir [#374](https://github.com/orgs/Hypertopic/projects/70/views/1?pane=issue&itemId=166370439&issue=Hypertopic%7CHyperGlosae%7C374).)

#### Améliorations
Les gloses dans l’hexapla doivent être mieux séparées visuellement.

<img width="374" height="245" alt="584916351-4534e05d-8a78-4172-ae88-cf13b6a1d90f" src="https://github.com/user-attachments/assets/0ecb9064-2301-4f57-9b36-f9069e3e062c" />

Créer un document sous forme de glose regroupant plusieurs documents.

<img width="374" height="auto" alt="571448366-b859dde5-1a69-453a-bb51-bfaf230e9cf0" src="https://github.com/user-attachments/assets/c0e0a514-7efd-49fe-8166-5150af03b5be" />

<img width="374" height="auto" alt="571448368-8fde2ebd-553d-439c-8189-95a89a6f13e1" src="https://github.com/user-attachments/assets/1f25ca6b-fc98-46c3-b5b5-9b036c720152" />

Le titre de chaque glose composant un hexapla doit être affiché.

<img width="374" height="auto" alt="591087782-d6ea8924-5e35-46ee-8e53-711e111a30b1" src="https://github.com/user-attachments/assets/2e775cfe-6858-45a5-a5a9-2d1abf72f4d5" />

La fusion des documents doit s’effectuer via l’écran de sélection du document.

<img width="374" height="auto" alt="571849791-65682968-d714-48d6-b6f4-2a2b83b27812" src="https://github.com/user-attachments/assets/6c7150be-9729-410e-b136-526c05828cdf" />

Les gloses affichées dans la bibliothèque doivent pouvoir être triées selon plusieurs filtres.

<img width="374" height="auto" alt="571850312-6b7c445e-f93d-4c33-bcbd-637c5b532725" src="https://github.com/user-attachments/assets/5a3f1566-06a9-4dc0-ad82-816523ccf126" />

Les métadonnées devraient être modifiables via un formulaire plutôt que dans un champ de texte libre.

<img width="374" height="auto" alt="564949215-24fb1177-0b8e-407e-b271-c68120bf38c3" src="https://github.com/user-attachments/assets/90d50bb9-d9f8-4949-958f-05b0db480e87" />

En mode édition, le formulaire de métadonnées devrait s'ouvrir automatiquement afin d'éviter que des fichiers ne soient filtrés en raison de métadonnées vides.

<img width="374" height="auto" alt="564950050-ff91f422-4ffc-464e-9e03-fe45a966045d" src="https://github.com/user-attachments/assets/c1969abd-7a52-441a-adcf-2f24d25a72f2" />

#### Fonctionnalités 
L'utilisateur doit pouvoir réduire les éléments superflus sur le côté lorsqu’il se trouve dans une glose.

<img width="374" height="auto" alt="584915837-445fb58f-1c4c-4885-915d-4f8ac22ec90b" src="https://github.com/user-attachments/assets/c329f2b9-ae8e-4c74-835c-4bf3fd725660" />

<img width="374" height="auto" alt="584915861-fb54e38b-3bcb-493c-92f3-14534b11613b" src="https://github.com/user-attachments/assets/36cc6caa-bc55-4113-ade8-fe0d9e6b598d" />

L’utilisateur doit pouvoir masquer les gloses lorsqu’il se concentre sur une hexapla.

<img width="374" height="auto" alt="584916697-815997ea-0d60-4283-ac23-4362302dcc0c" src="https://github.com/user-attachments/assets/9075efbf-3716-4d65-b006-2efb951743fe" />

Ajouter des passages lors de l'édition du document.

<img width="374" height="auto" alt="564933891-42bb5c11-452a-4c40-b035-0071fe2e2e9b" src="https://github.com/user-attachments/assets/e638c52a-c542-4367-b062-e3dfa13dddca" />

Supprimer des passages lors de l'édition du document.

<img width="374" height="auto" alt="571846788-107ea232-e644-410d-b7ca-8015bd50ee0c" src="https://github.com/user-attachments/assets/777d7238-aaa3-415a-af21-05a5a3b20eda" />

La vue en liste des documents devrait permettre le tri et le filtrage. (voir [#356](https://github.com/orgs/Hypertopic/projects/70/views/1?pane=issue&itemId=170967375&issue=Hypertopic%7CHyperGlosae%7C356).)

## Améliorations réalisées

- Le titre de la page doit être mis à jour lorsque l'utilisateur revient à la bibliothèque

Avant : Le nom de l'onglet conserve le titre de la dernière glose consultée après un retour à l'accueil.

Après :

https://github.com/user-attachments/assets/1fe5ea4b-a963-4660-a5e1-21920eccf1d5


- La division en passages numérotés doit préserver les paragraphes Markdown

Avant : Lorsqu'une ligne était vide, elle était comptée comme paragraphe. Egalement, quand on faisait un simple retour à la ligne, cette nouvelle ligne était considérée comme un paragraphe. On voulait que le fonctionnement soit comme en Markdown : qu'un saut de ligne crée un nouveau paragraphe.

Après :

https://github.com/user-attachments/assets/2da3ad8a-4c96-420c-87b4-b355084793f2


- Les gloses dans l’hexapla doivent être mieux séparées visuellement

Avant : 

<img width="434" height="277" alt="1531_Cypress_s7lXD9YE1J" src="https://github.com/user-attachments/assets/1eb7a0cb-acd1-4ccc-a18f-8991c6f27f78" />


Après :

<img width="431" height="273" alt="1532_Cypress_B7TI3IEwZd" src="https://github.com/user-attachments/assets/1f0a2b6c-98e7-4a71-8243-40789e3dfa99" />



- Créer un document sous forme de glose regroupant plusieurs documents

Avant : Aucun moyen de le faire directement. Nécessite une liaison manuelle de plusieurs documents un par un.

Après :

https://github.com/user-attachments/assets/7f383408-b3d9-4392-b162-84f649c96273




- Le titre de chaque glose composant un hexapla doit être affiché

Avant : 

<img width="434" height="277" alt="1531_Cypress_s7lXD9YE1J" src="https://github.com/user-attachments/assets/7a73c1f4-aa87-4038-b869-9c53dfdfdaea" />


Après :

<img width="425" height="323" alt="1529_Cypress_D2ylzUZV0K" src="https://github.com/user-attachments/assets/0e6d3dce-6752-4e9c-8e04-bce8b89fb7b7" />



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
