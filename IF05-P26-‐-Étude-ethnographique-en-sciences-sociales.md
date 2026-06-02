[Skip to content](https://github.com/Hypertopic/HyperGlosae/wiki/IF05-P26-%E2%80%90-%C3%89tude-ethnographique-en-sciences-sociales/_edit#start-of-content)
[Hypertopic](https://github.com/Hypertopic)
[HyperGlosae](https://github.com/Hypertopic/HyperGlosae)
Repository navigation
[Code](https://github.com/Hypertopic/HyperGlosae)
Issues
17
 (17)
Pull requests
7
 (7)
[Discussions](https://github.com/Hypertopic/HyperGlosae/discussions)
[Actions](https://github.com/Hypertopic/HyperGlosae/actions)
[Projects](https://github.com/Hypertopic/HyperGlosae/projects)
[Wiki](https://github.com/Hypertopic/HyperGlosae/wiki)
Security
5
 (5)
[Insights](https://github.com/Hypertopic/HyperGlosae/pulse)
[Settings](https://github.com/Hypertopic/HyperGlosae/settings)
Editing IF05 P26 ‐ Étude ethnographique en sciences sociales
 
 
IF05 P26 ‐ Étude ethnographique en sciences sociales
Write
Preview
    Edit mode: 
Markdown
Someone has edited the wiki since you started. Please reload this page and re-apply your changes.
# Domaine fonctionnel : `Étude ethnographique en sciences sociales`

__Partie prenante principale (*main stakeholder*)__ :
`Christophe LEJEUNE (@christophe-lejeune)`

__Équipe fonctionnelle (*feature team*)__ : 
- `Nathan NICART (@nathanncrt)`
- `Dina LOUARN (@Dinalrn)`
- `Nicolas RANVOISY (@Nyrco)`
- `Pierre-Alexandre DESPAQUIS (@PA0Lbst)`
- `Emeline NEROT (@bleumms)`
- `Magdalena KHIAT (@magdalenakhiat)`



## An option to split the text into passages should be available during glose creation (fix-355) : 

Cette fonctionnalité permettrait de créer des gloses divisées en passages dès leur création, ce qui serait particulièrement utile. En effet, de nombreux étudiants oublient actuellement de structurer leur texte en passages distincts. En intégrant cette possibilité dès le départ, on limiterait ces oublis et on rendrait l’expérience utilisateur plus évidente. Il s’agit donc d’une fonctionnalité essentielle pour notre partie prenante pour limiter les oublies de ses étudiants.


*Avant nous*

Actuellement, il faut d’abord créer une glose puis la diviser en passages. L’expérience est donc longue, et la fonctionnalité n’est pas mise en avant. Elle n’est ni intuitive ni facile à trouver pour un utilisateur novice sur le site. (PLUS DECRIRE CE QUIL SE PASSE)

https://github.com/user-attachments/assets/5c4a0d16-83d8-4b6a-b58e-d27a6bb84107

*Après nous*



Ainsi, nous proposons de permettre à l’utilisateur de diviser son texte en passages dès la création de la glose, en cochant simplement une case clairement mise en avant. Cela permettrait d’éviter les oublis et de simplifier le processus de création. ( PLUS DECRIRE CE QUIL SE PASSE)

*(vidéo démo)*

## dc_title and dc_isPartOf may include colons (fix-312): 

Nous avons commencé à traiter ce ticket en amont du rendez-vous avec la partie prenante. Il s’agit d’un point essentiel pour garantir une véritable liberté d’édition pour tous les utilisateurs. En effet, lever cette contrainte améliore directement la qualité de l’expérience de saisie et permet une utilisation plus naturelle et conforme aux usages réels d’écriture.

*Avant nous*

Lorsque l’utilisateur essayait d’utiliser le caractère deux-points (“:”) dans les champs `dc_title` ou `dc_isPartOf`, cela ne fonctionnait pas correctement.
Dans ce cas , le titre était ignoré ou écrasé, le système revenait à la dernière valeur correctement enregistrée et l’utilisateur avait l’impression que sa modification n’était pas prise en compte.
Ce comportement limitait la liberté de saisie et pouvait créer de la confusion, notamment lors de la création de titres structurés (ex : chapitres, sous-parties, ouvrages académiques).

https://github.com/user-attachments/assets/64804e1a-a1f1-497e-bfd9-6fc5ac58b91b


*Après nous*

Nous avons corrigé ce comportement afin de permettre l’utilisation du caractère “:” dans les champs `dc_title` et `dc_isPartOf`.
Désormais, les titres sont correctement enregistrés même avec des deux-points et l’expérience utilisateur est plus fluide et cohérente avec les usages éditoriaux réels.
Cette évolution rend la saisie plus libre et supprime une contrainte technique inutile.



https://github.com/user-attachments/assets/c9387181-09ec-4b20-9e3e-57b805f1b214





## Parcours utilisateur (*user journey*)

### Déroulé du parcours:

1. Création de la retranscription d’un entretien 
2. Créer un document à partir de rien 
3. Assigner un type au document (Entretien)
4. Editer les métadonnée
5. Editer le contenu
6. Découper en paysage numérotés 
7. Se focaliser sur la glose  
8. Crée l’étiquetage de l’entretien 
9. Créer un document à partir d’une glose
10. Assigner un type au document (Analyse)
11. Editer les métadonnée 
12. Découper le passage numérotés
13. Commenter un fragment 
14. Créé le rapport 
15. Créer un document à partir d’une glose
16. Assigner un type au document (Rapport)
17. Editer les métadonnée 
18. Editer le contenu 


## Parcours utilisateurs typique : 

Voici le parcours utilisateur basique présenté : 

https://github.com/user-attachments/assets/34980335-57ae-4a45-bf12-5a5ba90be529


## Détails des fonctionnalités en vidéo  :

1. __Nom de la fonctionnalité `create_document`__ - **Création d'un document**

A votre arrivée sur Hyperglosae, il est possible de créer un nouveau document et d’ajouter du contenu. 

https://github.com/user-attachments/assets/99a5a6b8-4966-4d07-9540-e11a603a981b



2. **Nom de la fonctionnalité : `Focus on the document` - Se concentrer sur un document**  

L’option “Focus on this document” permet de se concentrer sur un document en affichant une page dédiée avec son contexte et les commentaires associés.

https://github.com/user-attachments/assets/ebd7e82b-6fe2-4c8b-a5ed-6ddd7579f060



3. **Nom de la fonctionnalité : `open_document` - Ouvrir un document** 

Il est possible d'ouvrir un document en cliquant dessus dans l’onglet “Mes documents”, soit au format de liste, soit au format d’un graphe.
 

https://github.com/user-attachments/assets/9631a864-64d3-4c36-8516-849d6d442aab



4. **Nom de la fonctionnalité : `edit metadata`- Editer la métadata** 

Cette fonctionnélité permet de préciser les documents en renseignant l’auteur, le titre du document, ou encore une date (liste non-exhaustive)

https://github.com/user-attachments/assets/69726153-2b59-4e93-8852-ecbbbc701e3f

5. **Nom de la fonctionnalité :  `edit_content`**

Voici comment modifier le contenu d’un document
 
https://github.com/user-attachments/assets/5be38be4-fb04-41b9-b8ba-323bb88ec83f


6.  **Nom de la fonctionnalité : `add_picture`**

Cette fonctionnalité nous permet d'ajouter une image à un document

https://github.com/user-attachments/assets/dacf8885-c734-4747-bbd5-8dd0049616bb


7.  **Nom de la fonctionnalité : `break_into_passages`**

Cette fonctionnalité permet de découper un document ligne par ligne afin de le commenter de manière plus précise.

https://github.com/user-attachments/assets/a2d89ee7-ac38-4c12-a2a9-907eafe62e7d

8. **Nom de la fonctionnalité :  `edit_passage`**

Permet de redéfinir les bornes d’un segment : modifier la position des numéros.

  > [!IMPORTANT] 
  > `Difficulté dans le parcours`


9. **Nom de la fonctionnalité :  `link document`**

Cette fonctionnalité permet de lier un document à son parent permettant de représenter une chaîne d’idées et de commenter des documents.

https://github.com/user-attachments/assets/cf8ab674-8057-4115-aa18-d4d9699f3e50

10.  **Nom de la fonctionnalité : `comment_fragment`**

Permet d’ajouter un commentaire attaché à un fragment précis du contenu (texte, document, etc.) afin de discuter ou annoter ce passage sans modifier l’original.

https://github.com/user-attachments/assets/0396154e-9701-4d58-9db1-5eaf5800c5c0


11.  **Nom de la fonctionnalité : `bookmark`**

Permet d’enregistrer un fragment ou une position dans un document pour y revenir rapidement plus tard.

https://github.com/user-attachments/assets/9be06f04-013a-4413-a232-c8cdb664d3d2


12.  **Nom de la fonctionnalité : `invite editor`**

Permet d’ajouter un autre utilisateur au projet ou au document afin qu’il puisse consulter, annoter ou modifier.

  > [!IMPORTANT] 
  > `Difficulté dans le parcours`

https://github.com/user-attachments/assets/7617ba86-6ee2-4569-802e-82e1ea8c7f27

A la suite de l'invitation, voici la vue de la personne invitée, elle peut donc accéder au document et le modifier ! 

https://github.com/user-attachments/assets/5bf44bb9-9d11-4ddb-a783-7a8716e06706

13.  **Nom de la fonctionnalité : `set licence`**

Permet de définir la licence du contenu (par exemple Creative Commons, MIT, etc.), ce qui précise les conditions d’utilisation, de partage ou de modification.

  https://github.com/user-attachments/assets/5c45c19c-7ba2-4872-a437-88dfaa0a3324


14.  **Nom de la fonctionnalité :  `show fragment`**

Affiche un fragment spécifique du document avec son contexte et ses métadonnées (annotations, commentaires, type, etc.).

  > [!IMPORTANT] 
  > `Difficulté dans le parcours`

## Point de Blocage : 


**1. Faciliter l'ajout de photo**

Actuellement ajouter une nouvelle photo est un réel jeu d'équilibre qui peut être très frustrant pour l'utilisateur.

https://github.com/user-attachments/assets/dacf8885-c734-4747-bbd5-8dd0049616bb 

 > Amélioration à faire :  Il serait important de rendre le bouton d'ajout de photo plus simple d'accès.

**2. Rendre les sessions utilisateur plus longue**

Actuellement, les utilisateurs sont trop rapidement déconnectées ce qui peut être assez genant lors de session de travail.

https://github.com/user-attachments/assets/72451fcd-face-4e2b-bb7a-730290c38775 

 > Amélioration à faire : Rendre les sessions utilisateurs plus longue.

**3. Bouton pour la création d'un document à partir de rien** 

Actuellement lorsque on appuient sur la box crée un nouveau document il faut cliquer exactement sur la flèche sinon cela ne fonctionne pas.

https://github.com/user-attachments/assets/13c79706-e168-4c28-8e5e-76eb7505a322

 > Amélioration à faire : Rendre tout la case cliquable.


**4.Bouton label/ type** 
Il a actuellement deux noms. 
Son icone ne correspond pas bien à son action. 

 

**5. Découper un document** 

Actuellement, le découpage numérote des passages vide.
Proposer de re faire un découpage comme pour les métadonnées car c'est trop oubliés par les étudiants. 


**6. Commenter un fragment** 
Il faut avoir un focus sur le document qu'on documente et ouvrir le document d'équitetage sinon ca ne marche pas.


## Possible améliorations à discuter avec le professionnel 

1. Retranscrire et numérotés automatiquement les audios  
2. Pouvoir ajouter plus de une photo 










Aucun fichier choisi
Attach files by dragging & dropping, selecting or pasting them.
Edit message
Write a small message here explaining this change. (Optional)
Footer
© 2026 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Security](https://github.com/security)
[Status](https://www.githubstatus.com/)
[Community](https://github.community/)
[Docs](https://docs.github.com/)
[Contact](https://support.github.com/?tags=dotcom-footer)
Manage cookies
Do not share my personal information