<div>
  <h1 align="center"><a href="https://dogg-e.com/">Dogg-E 🐕</a></h1>
 
</div>

<hr />

<!-- prettier-ignore-start -->

<!-- prettier-ignore-end -->

# DOGGE API DOC

## `POST` IP_ADDR:PORT/`register`

Pour l'inscription d'un nouveau utilsateur

| Options requises | Exemple         |
| ---------------- | --------------- |
| username         | `'Toto'`        |
| password         | `"123Toto"`     |
| email            | `toto@toto.com` |

Valeur de retour :

- 200 -> Si le compte à bien été creer
- 400 -> Si il y a un mauvais format d'email, de mot de passe
- 400 -> Si l'email ou le nom d'utilisateur est déjà utilisé

## `POST` IP_ADDR:PORT/`login`

Pour la connexion de utilsateur

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'Toto'`    |
| password         | `"123Toto"` |

Valeur de retour :

- 200 -> Si le compte à reussi a se connecter
- 201 -> Si l'utilisateur est deja connecté
- 400 -> Si le compte est inexistant

## `POST` IP_ADDR:PORT/`logout`

Pour la deconnexion de utilsateur

| Options requises | Exemple  |
| ---------------- | -------- |
| username         | `'Toto'` |

Valeur de retour :

- 200 -> Si le compte à reussi a se deconnecter
- 400 -> Si probleme lors de la deconnexion

## `PUT` IP_ADDR:PORT/`editPassword`

Pour la mofification du mot de passe utilisateur

| Options requises | Exemple      |
| ---------------- | ------------ |
| username         | `'Toto'`     |
| password         | `"123Toto"`  |
| newPassword      | `"1234Toto"` |

Valeur de retour :

- 200 -> Si la modification a reussi
- 400 -> Si le mot de passe est incorrect
- 400 -> Si le format du mot de passe est incorrect

## `PUT` IP_ADDR:PORT/`editUsername`

Pour la mofification du nom utilisateur

| Options requises | Exemple      |
| ---------------- | ------------ |
| username         | `'Toto'`     |
| password         | `"1234Toto"` |
| newUsername      | `"TotoRPZ"`  |

Valeur de retour :

- 200 -> Si la modification a reussi
- 400 -> Si le mot de passe est incorrect
- 400 -> Si le nom d'utilisateur est deja utilisé

## `POST` IP_ADDR:PORT/`ForgotPassword`

Pour la génération d'un nouveau mot de passe

| Options requises | Exemple           |
| ---------------- | ----------------- |
| email            | `'toto@toto.com'` |

Valeur de retour :

- 200 -> Si le nouveau mot de passe à été generé
- 400 -> Si il y a eu un probleme lors de la création du mot de passe

## `DELETE` IP_ADDR:PORT/`delProfile`

Pour la génération d'un nouveau mot de passe

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'TotoRPZ'`    |
| password         | `'1234Soleil'` |

Valeur de retour :

- 200 -> Si la modification à été faite
- 400 -> Si le mot de passe est incorrect

## `PUT` IP_ADDR:PORT/`setAvatar`

Pour le stockage des informations de l'avatar

| Options requises | Exemple                  |
| ---------------- | ------------------------ |
| username         | `'TotoRPZ'`              |
| avatar           | `'H-C:1-M:1-B:1-T:1-P1'` |

Valeur de retour :

- 200 -> Si la modification à été faite
- 400 -> Si il y a eu un probleme lors du stockage de l'avatar

## `GET` IP_ADDR:PORT/`getAvatar`

Pour renvoyer les informations de l'avatar

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |

Valeur de retour :

- 200 -> Si la donnée a été renvoyer
- 400 -> Si il y a eu un probleme

## `DELETE` IP_ADDR:PORT/`delAvatar`

Pour supprimer les informations de l'avatar

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |

Valeur de retour :

- 200 -> Si l'avatar a été supprimé
- 400 -> Si il y a eu un probleme

## `POST` IP_ADDR:PORT/`createDog`

Pour la creation d'un nouveau chien

| Options requises | Exemple      |
| ---------------- | ------------ |
| username         | `'Toto'`     |
| name             | `Medor`      |
| race             | `shiba`      |
| size             | `69`         |
| weight           | `420`        |
| BirthDay         | `01/01/2000` |

Valeur de retour :

- 200 -> Si le chien à bien été creer
- 400 -> Si le chien est deja enregistré
- 400 -> Si l'utilisateur n'est pas connecté

## `PUT` IP_ADDR:PORT/`editNameDog`

Pour modifier le nom de l'avatar

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |
| lastNameDog      | `'Toutou'`  |
| newNameDog       | `'Médor'`   |

Valeur de retour :

- 200 -> Si le nom du chien a été édité
- 400 -> Si le chien est inexistant
- 400 -> Si le chien est deja enregistré

## `PUT` IP_ADDR:PORT/`editRaceDog`

Pour modifier la race de l'avatar

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |
| nameDog          | `'Médor'`   |
| newRace          | `'0'`       |

Valeur de retour :

- 200 -> Si la race du chien a été édité
- 400 -> Si le chien est inexistant
- 400 -> Si le chien est deja enregistré

## `PUT` IP_ADDR:PORT/`editSizeDog`

Pour modifier la taille de l'avatar

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |
| nameDog          | `'Médor'`   |
| newSize          | `'140'`     |

Valeur de retour :

- 200 -> Si la taille du chien a été édité
- 400 -> Si le chien est inexistant
- 400 -> Si le chien est deja enregistré

## `PUT` IP_ADDR:PORT/`editWeightDog`

Pour modifier le poid de l'avatar

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |
| nameDog          | `'Médor'`   |
| newWeight        | `'12'`      |

Valeur de retour :

- 200 -> Si le poid du chien a été édité
- 400 -> Si le chien est inexistant
- 400 -> Si le chien est deja enregistré

## `GET` IP_ADDR:PORT/`getProfile`

Pour avoir les information de l'utilisateur

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |

Valeur de retour :

- 200 -> Si les infos on bien été traité
- 400 -> Si l'utilisateur est deconnecté
- 400 -> Si le compte est inexistant

## `GET` IP_ADDR:PORT/`getDog`

Pour revoyer les innformation de vos chiens

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |

Valeur de retour :

- 200 -> Si les infos on bien été traité
- 400 -> Si l'utilisateur n'a pas de chien

## `GET` IP_ADDR:PORT/`getListRace`

Pour avoir la list de race

Valeur de retour :

- 200 -> Si la donnée a été renvoyer
- 400 -> Si il y a eu un probleme

## `GET` IP_ADDR:PORT/`getChallenges`

Pour revoyer les innformation d'un chien specific

| Options requises     | Exemple     |
| -------------------- | ----------- |
| username             | `'TotoRPZ'` |
| IdRace               | `0`         |
| IdRealisedChellenges | `1:2:`      |

IdRealisedChallenges = Optional

Valeur de retour :

- 200 -> Si les infos on bien été traité
- 400 -> Si la race du chien n'est pas enregistré dans la BDD

## `GET` IP_ADDR:PORT/`getUserPostProfile`

Pour renvoyer les innformation (username, avatar, friend, ) d'un user

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |
| userpost         | `tata`      |

Valeur de retour :

- 200 -> Si les infos on bien été traité
- 400 -> Si on ne peut pas recevoir les informations de l'username

## `POST` IP_ADDR:PORT/`AddFriend`

Pour ajouter un ami

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |
| friendName       | `tata`      |

Valeur de retour :

- 200 -> Si les infos on bien été traité
- 400 -> Si on ne peut pas ajouter un ami

## `POST` IP_ADDR:PORT/`CreatePost`

Pour ajouter un post

| Options requises | Exemple      |
| ---------------- | ------------ |
| username         | `'TotoRPZ'`  |
| avatar           | `H:0-C:1`    |
| image            | `vr45-grg45` |
| description      | `Best dog`   |

Valeur de retour :

- 200 -> Si les infos on bien été traité
- 400 -> Si on ne peut pas ajouter un ami

## `POST` IP_ADDR:PORT/`getAllPosts`

Pour recevoir la list des posts

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |

Valeur de retour :

- 200 -> Si les infos on bien été traité
- 400 -> Si on ne peut pas ajouter un ami

## `POST` IP_ADDR:PORT/`AddComment`

Pour ajouter un commentaire

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |
| postId           | `fr45fr54f` |
| comment          | `nice dog`  |

Valeur de retour :

- 200 -> Si les infos on bien été traité
- 400 -> Si on ne peut pas ajouter un ami

## `GET` IP_ADDR:PORT/`getComment`

Pour recevoir un commentaire

| Options requises | Exemple       |
| ---------------- | ------------- |
| username         | `'TotoRPZ'`   |
| commentUuid      | `111-222-333` |

Valeur de retour :

- 200 -> Si le commentaire a été envoyé
- 400 -> Si le commentaire est inexistant
- 400 -> Si l'utilisateur n'est pas connecté/enregistrer

## `GET` IP_ADDR:PORT/`getMessages`

Pour recevoir le message

| Options requises | Exemple      |
| ---------------- | ------------ |
| sender           | `'TotoRPZ'`  |
| recever          | `'TotoRPZ2'` |

Valeur de retour :

- 200 -> Si les messages ont été renvoyer
- 400 -> Si l'utilisateur n'est pas enregistrer

## `POST` IP_ADDR:PORT/`WriteMessage`

Pour envoyer un message

| Options requises | Exemple      |
| ---------------- | ------------ |
| sender           | `'TotoRPZ'`  |
| recever          | `'TotoRPZ2'` |
| date             | `'45454545'` |
| type             | `'0'`        |
| message          | `'Bonjour '` |
| avatar           | `'H-3:c-2' ` |

Valeur de retour :

- 200 -> Si le message a été envoyé
- 400 -> Si l'utilisateur n'est pas enregistrer

## `POST` IP_ADDR:PORT/`getFriendList`

Pour recevoir la list d'amie

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |

Valeur de retour :

- 200 -> La liste d'ami a bien été renvoyer
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter
- 400 -> Si l'utilisateur n'a pas d'amie

## `POST` IP_ADDR:PORT/`SuggestChallenge`

Pour suggerer un defis

| Options requises | Exemple                          |
| ---------------- | -------------------------------- |
| username         | `'TotoRPZ'`                      |
| challengeName    | `'Marche'`                       |
| descrition       | `'Marcher 500 M avec son chien'` |

Valeur de retour :

- 200 -> La l'nvoie a bien été effecter
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter

## `GET` IP_ADDR:PORT/`getSuggestedChallenges`

Pour suggerer un defis

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |

Valeur de retour :

- 200 -> La l'infos a bien été renvoyer
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter
- 400 -> Si l'utilisateur n'a pas de challenges suggerer

## `POST` IP_ADDR:PORT/`realisedChallenge`

Pour realiser un defis

| Options requises    | Exemple     |
| ------------------- | ----------- |
| username            | `'TotoRPZ'` |
| idRealisedChallenge | `'1'`       |

Valeur de retour :

- 200 -> La le defis a bien ete realiser
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter

## `POST` IP_ADDR:PORT/`addChallengesOpinion`

Pour ajouter un avis sur un challenges

| Options requises  | Exemple                    |
| ----------------- | -------------------------- |
| username          | `'TotoRPZ'`                |
| ChallengesOpinion | `'Trop dur ce challenges'` |
| idChallenge       | `'0'`                      |

Valeur de retour :

- 200 -> si l'avis a bien ete ajouter
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter

## `GET` IP_ADDR:PORT/`getChallengeOpinions`

Pour recevoir les avis d'un cahllenges

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |
| idChallenge      | `'0'`       |

Valeur de retour :

- 200 -> si l'avis a bien ete renvoyer
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter

## `DELET` IP_ADDR:PORT/`delFriends`

Pour supprimer un ami

| Options requises | Exemple     |
| ---------------- | ----------- |
| username         | `'TotoRPZ'` |

Valeur de retour :

- 200 -> si l'ami est supprimer
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter ou ne trouve pas l'ami

## `GET` IP_ADDR:PORT/`getBadge`

Pour recevoir tous badges de l'utilisateur

| Options requises | Exemple          |
| ---------------- | ---------------- |
| username         | `'DevAlexandre'` |

Valeur de retour :

- 200 -> si les badges ont bien ete renvoyer
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter / ou n'a pas de badge

## `GET` IP_ADDR:PORT/`getALLBadge`

Pour recevoir tous badges non obtenu par l'utilisateur

| Options requises | Exemple          |
| ---------------- | ---------------- |
| username         | `'DevAlexandre'` |

Valeur de retour :

- 200 -> si les badges non obtenu par l'utilisateur ont bien ete renvoyer
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter

## `DELETE` IP_ADDR:PORT/`delFavorisDog`

Supprimer race de chien en favoris

| Options requises | Exemple          |
| ---------------- | ---------------- |
| username         | `'DevAlexandre'` |
| ID               | `'10'`           |

Valeur de retour :

- 200 -> si la race de chien a pu être supprimé
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter / le chien n'existe pas

## `GET` IP_ADDR:PORT/`getFavorisDog`

Pour recevoir tous badges non obtenu par l'utilisateur

| Options requises | Exemple          |
| ---------------- | ---------------- |
| username         | `'DevAlexandre'` |

Valeur de retour :

- 200 -> si les races de chien en favoris sont bien renvoyer
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter

## `POST` IP_ADDR:PORT/`AddFavorisRace`

Pour recevoir tous badges non obtenu par l'utilisateur

| Options requises | Exemple             |
| ---------------- | ------------------- |
| username         | `'DevAlexandre'`    |
| ID               | `'12'`              |
| item             | `'berger allemand'` |

Valeur de retour :

- 200 -> si les races de chien a bien été rajouté en favoris
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter

## `DELETE` IP_ADDR:PORT/`delFriends`

Supprimer race de chien en favoris

| Options requises | Exemple          |
| ---------------- | ---------------- |
| username         | `'DevAlexandre'` |
| nameFriend       | `'DevOlivier'`   |

Valeur de retour :

- 200 -> si l' ami a pu être supprimé
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter / l'ami n'existe pas

## `GET` IP_ADDR:PORT/`getActivityInFavoris`

Pour recevoir toutes les activités en favoris de l'utilisateur

| Options requises | Exemple      |
| ---------------- | ------------ |
| username         | `'DevLucas'` |

Valeur de retour :

- 200 -> si les activités favoris par l'utilisateur ont bien ete renvoyer
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter

## `DELETE` IP_ADDR:PORT/`delActivityInFavoris`

Supprimer une activité des favoris

| Options requises  | Exemple      |
| ----------------- | ------------ |
| username          | `'DevLucas'` |
| activityFavorisId | `'0'`        |

Valeur de retour :

- 200 -> si l'activité a pu être retirer des favoris de l'utilisateur
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter / l'ami n'existe pas

## `POST` IP_ADDR:PORT/`addActivityInFavoris`

Pour ajouter une activité en favoris par l'utilisateur

| Options requises | Exemple      |
| ---------------- | ------------ |
| username         | `'DevLucas'` |
| categorie        | `'11:20'`    |
| activityId       | `'2'`        |

Valeur de retour :

- 200 -> si l'activité a bien été ajouter aux favoris de l'utilisateur
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter

## `POST` IP_ADDR:PORT/`createPostWithBadge`

Pour créer un post avec le badge obtenu par l'utilisateur

| Options requises | Exemple      |
| ---------------- | ------------ |
| username         | `'DevLucas'` |
| avatar           | `'H-3:c-2' ` |
| badgeId          | `'2'`        |

Valeur de retour :

- 200 -> si le post a bien été créé avec le badge
- 400 -> Si l'utilisateur n'est pas enregistrer / connecter

## `GET` IP_ADDR:PORT/`getPostsFromFavoritesDogs`

Pour avoir toutes les publications contenant les chien mis en favoris

| Options requises | Exemple        |
| ---------------- | -------------- |
| Username         | `'DevOlivier'` |
| IdFavoritesDogs  | `'1:2:4' `     |

Valeur de retour :

-200 -> si l'user recois bien les post
-400 -> si l'user n'a pas de chien


## `POST` IP_ADDR:PORT/`UpdateUserStatus`

Permet de changer le status de l'utilisateur

| Options requises | Exemple        |
| ---------------- | -------------- |
| Username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si l'user change bien son status
-400 -> si l'option requises son mauvaise

## `GET` IP_ADDR:PORT/`GetUserStatus`

Récupère le status de l'utilisateur

| Options requises | Exemple        |
| ---------------- | -------------- |
| Username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si on reçoit bien le status de l'utilisateur
-400 -> si l'option requises son mauvaise

## `GET` IP_ADDR:PORT/`GetAllDataUser`

Récupère toutes données de l'utilisateur

| Options requises | Exemple        |
| ---------------- | -------------- |
| Username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si on reçoit bien toutes les données de l'utilisateur
-400 -> si l'option requises son mauvaise

## `GET` IP_ADDR:PORT/`getdailyTips`

Renvoie une donnée de collection Tips random

| Options requises | Exemple        |
| ---------------- | -------------- |
| Username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si la donnée a bien été envoyé
-400 -> si l'option requises son mauvaise ou la collections Tips est vide ou inexistant

## `POST` IP_ADDR:PORT/`GetDogAlgo`

Renvoie une race de chien selon les choix de l'utilisateur

| Options requises | Exemple        |
| ---------------- | -------------- |
| Username         | `'DevOlivier'` |
| child            | `'Possible'`   |
| activities       | `'Moyen'`      |
| house            | `'Maison'`     |
| needPrice        | `'30'`         |
| cohabitationPet  | `'Possible'`   |
| price            | `'200'`        |
| size             | `'20'`         |

Valeur de retour :

-200 -> si l'utilisateur obtient un resultat
-400 -> si l'option requises son mauvaise ou la collection race est vide

## `POST` IP_ADDR:PORT/`CreateDogSignalement`

Crée un signalement quand l'utilisateur perd son chien

| Options requises | Exemple        |
| ---------------- | -------------- |
| Username         | `'DevOlivier'` |
| dogName          | `'Dogo'`       |
| size             | `'Moyen'`      |
| collar           | `'Oui'`        |
| location         | `'Saint-Denis'`|
| date             | `'28/07/2022'` |
| phoneNumber      | `'0692123445'` |
| email            | `'D@gmail.com'`|

Valeur de retour :

-200 -> si le signalement est bien créé
-400 -> si les options requises son mauvaises


## `GET` IP_ADDR:PORT/`GetAllSignalements`

Récupère tous les siagnalement de l'application

| Options requises | Exemple        |
| ---------------- | -------------- |
| Username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si tous les siagnalements sont bien récupérés
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`DeleteDog`

Supprime le chien de l'utilisateur

| Options requises | Exemple        |
| ---------------- | -------------- |
| Username         | `'DevOlivier'` |
| dogName          | `'Dogo'`       |

Valeur de retour :

-200 -> si le chien a bien été supprimé
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`createDogEvent`

Rajoute un évênement pour le chien

| Options requises | Exemple        |
| ---------------- | -------------- |
| Username         | `'DevOlivier'` |
| title            | `'RDV véto'`   |
| description      | `'vaccin'`     |
| dogsID           | `'1'`          |
| date             | `'28/07/2022'` |
| hour             | `'11:11'`      |

Valeur de retour :

-200 -> si l'évênement a bien été créé
-400 -> si les options requises son mauvaises

## `GET` IP_ADDR:PORT/`getOneDogEvent`

Récupère les évênement d'un chien

| Options requises | Exemple        |
| ---------------- | -------------- |
| Username         | `'DevOlivier'` |
| indexEvent       | `'1'`          |
| dogsID           | `'1'`          |

Valeur de retour :

-200 -> si l'évênement a bien été récupérer
-400 -> si les options requises son mauvaises

## `GET` IP_ADDR:PORT/`getAllDogEvent`

Récupère tous les évênements

| Options requises | Exemple        |
| ---------------- | -------------- |
| Username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si tous les évênements ont bien été récupérer
-400 -> si les options requises son mauvaises

## `GET` IP_ADDR:PORT/`GetMySignalements`

Récupère les signalements de l'utilisateur

| Options requises | Exemple        |
| ---------------- | -------------- |
| Username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si les signalementson bien été récupéré
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`ModifySignalement`

Modifier le signalement de l'utilisateur'

| Options requises | Exemple        |
| ---------------- | -------------- |
| Username         | `'DevOlivier'` |
| dogName          | `'Dogo'`       |
| size             | `'Moyen'`      |
| collar           | `'Oui'`        |
| location         | `'Saint-Denis'`|
| date             | `'28/07/2022'` |
| phoneNumber      | `'0692123445'` |
| email            | `'D@gmail.com'`|

Valeur de retour :

-200 -> si le signalement a bien été modifié
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`BirthDayNotification`

Notification pour l'anniversaire d'un des chiens de l'utilisateur

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si la notification a bien été créé
-400 -> si les options requises son mauvaises ou l'utilisateur n'a pas de chien


## `GET` IP_ADDR:PORT/`getSpecificDogTips`

L'utilisateur reçois des tips spécifique à son chien

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si le tips a bien été envoyé
-400 -> si les options requises son mauvaises

## `GET` IP_ADDR:PORT/`NotificationsOtherDog`

L'utilisateur reçois des tips général si la race de son chien n'est pas dans notre base de donnée

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si le tips a bien été envoyé
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`test`

L'utilisateur signal qu'il a retrouvé son chein

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si le signalement a bien été créé
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`getMySuggestedChallenges`

Récupère ses propre challenges suggéré par l'utilisateur

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si les challenge sont bien récupérés
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`getAllSuggestedChallenges`

Récupère tous les challenges suggéré par les utilisateurs

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si les challenge sont bien récupérés
-400 -> si les options requises son mauvaises

## `GET` IP_ADDR:PORT/`getDailyChallenge`

Envoie un défi à l'utilisateur

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si le défi est bien envoyer à l'utilisateur
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`ValidedChallenge`

L'utilisateur valide son défi

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si le défi a bien été validé par l'utilisateur
-400 -> si les options requises son mauvaises

## `DELETE` IP_ADDR:PORT/`delComment`

L'utilisateur valide son défi

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| commentDoc       | `'hello'`      |
| commentId        | `'1'`          |

Valeur de retour :

-200 -> si le défi a bien été validé par l'utilisateur
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`EditPost`

L'utilisateur pourra editer la description de son post

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| postId           | `'1'`          |
| description      | `'Hello world'`|

Valeur de retour :

-200 -> si la descrition du post est bien modifiée
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`EditComment`

L'utilisateur pourra editer son commentaire sur un post

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| commentDoc       | `'Hello world'`|
| commentId        | `'1'`          |
| newComment       | `'Hello there'`|

Valeur de retour :

-200 -> si le commentaire du post est bien modifiée
-400 -> si les options requises son mauvaises

## `GET` IP_ADDR:PORT/`getMyPosts`

L'utilisateur pourra voir ses posts

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si l'utilisateur récupère bien ses posts
-400 -> si les options requises son mauvaises

## `DELETE` IP_ADDR:PORT/`DeleteMyPost`

L'utilisateur supprime son post

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| postId           | `'1'`          |

Valeur de retour :

-200 -> si le post est bien supprimé
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`LikePost`

L'utilisateur like son post

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| postId           | `'1'`          |

Valeur de retour :

-200 -> si le post est bien liké
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`CreateUserSignalement`

L'utilisateur pour signaler un utilisateur

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| report           | `'racisme'`    |
| reportedUser     | `'Etienne'`    |

Valeur de retour :

-200 -> si le signalement est bien créé
-400 -> si les options requises son mauvaises

## `GET` IP_ADDR:PORT/`GetMyUserSignalements`

L'utilisateur voit ses signalements

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si les signalementssont bein récupérés
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`BlockUser`

L'utilisateur bloque un autre utilisateur

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| username         | `'Etienne'`    |

Valeur de retour :

-200 -> si l'utilisateur a bein été bloqué
-400 -> si les options requises son mauvaises

## `GET` IP_ADDR:PORT/`SignalementUserLoseDog`

L'utilisateur le signalements de perte de chien des autres utilisateurs

| Options requises | Exemple        |
| ---------------- | -------------- |
| sender           | `'DevOlivier'` |
| dogName          | `'Dogo'`    |

Valeur de retour :

-200 -> si l'utilisateur a bien récupéré les signalements
-400 -> si les options requises son mauvaises

## `GET` IP_ADDR:PORT/`GetUserBlocked`

L'utilisateur les utilisateur qu'il a bloqué

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si l'utilisateur a bien récupéré les utilisateurs qu'il a bloqué
-400 -> si les options requises son mauvaises

## `GET` IP_ADDR:PORT/`GetStatusNotifications`

L'utilisateur récupère son statut pour les notification

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si l'utilisateur a bien récupéré son statut de notification
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`UnBlockUser`

L'utilisateur débloque un utilisateur qu'il avait bloqué

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| blockUsername    | `'Etienne'`    |

Valeur de retour :

-200 -> si l'utilisateur est bien débloqué
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`AddPostSignalement`

L'utilisateur signal un post

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| postId           | `'1'`          |
| signalement      | `'racisme'`    |

Valeur de retour :

-200 -> si le signalement a bien été créé
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`AddCommentSignalement`

L'utilisateur signal un commentaire

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| commentDoc       | `'1'`          |
| commentId        | `'1'`          |
| signalement      | `'racisme'`    |

Valeur de retour :

-200 -> si le signalement a bien été créé
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`UploadVideo`

L'utilisateur upload une video

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| avatar           | `'1-1-1'`      |
| description      | `'Hello world'`|
| raceId           | `'1'`          |

Valeur de retour :

-200 -> si la vidéo a bien été publié
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`UploadImage`

L'utilisateur upload une image

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| avatar           | `'1-1-1'`      |
| description      | `'Hello world'`|
| raceId           | `'1'`          |

Valeur de retour :

-200 -> si l'image a bien été publié
-400 -> si les options requises son mauvaises


## `POST` IP_ADDR:PORT/`NotificationMessage`

L'utilisateur reçoit une notification quand il reçoit un message

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| sender           | `'Etienne'`    |
| object           | `'Hello world'`|

Valeur de retour :

-200 -> si la notification a bien été créé
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`NotificationPost`

L'utilisateur reçoit une notification quand son ami publie un post

| Options requises | Exemple        |
| ---------------- | -------------- |
| sender           | `'Etienne'`    |

Valeur de retour :

-200 -> si la notification a bien été créé
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`ChangeStateNotif`

L'utilisateur peut changer son statut de notification

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'Etienne'`    |

Valeur de retour :

-200 -> si le status de notification a été changé
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`ChangeStateNotifPostFriend`

L'utilisateur peut activer/désactiver la notification quand un ami publie un post

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| nameFriend       | `'Etienne'`    |

Valeur de retour :

-200 -> si le statut de notification a été changé pour son ami
-400 -> si les options requises son mauvaises

## `GET` IP_ADDR:PORT/`GetStatusNotificationContact`

L'utilisateur récupère tous ses amis qu'il a activé les notifications

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si l'utilisateur recupère la liste d'ami
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`RemoveNotifications`

L'utilisateur supprime une notification

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si la notification est bien supprimée
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`RemoveAllNotifications`

L'utilisateur supprime tous ses notifications

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si les notifications sont bien supprimées
-400 -> si les options requises son mauvaises

## `GET` IP_ADDR:PORT/`getGeolocalisation`

L'utilisateur récupère sa position

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si la position est bien récupérée
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`addGeolocalisation`

L'utilisateur rajoute sa position

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si la position est bien rajoutée
-400 -> si les options requises son mauvaises 

## `DELETE` IP_ADDR:PORT/`removeGeolocalisation`

L'utilisateur supprime sa position

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si la position est bien supprimée
-400 -> si les options requises son mauvaises ou l'utilisateur n'a pas d'adresse renseigné

## `GET` IP_ADDR:PORT/`getNotifications`

L'utilisateur récupère tous ses notifications

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si les notifications sont bien renvoyées à l'utilisateur 
-400 -> si les options requises son mauvaises ou l'utilisateur n'a pas de notification

## `GET` IP_ADDR:PORT/`GetLostDogsNearUserLocation`

L'utilisateur reçoit la positon de chien perdu proche de lui

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |

Valeur de retour :

-200 -> si il la requête fonctionne et renvoie un chien proche perdu proche de l'utilisateur
-400 -> si les options requises son mauvaises 

## `POST` IP_ADDR:PORT/`LikeUnLikeComment`

L'utilisateur like/unlike un commentaire

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| commentDoc       | `'0987654435'` |
| commentId        | `'1324509876'` |

Valeur de retour :

-200 -> si il la requête fonctionne le commentaire sera like/unlike
-400 -> si les options requises son mauvaises ou l'utilisateur n'est pas connecté 

## `POST` IP_ADDR:PORT/`CreateGroupeMessage`

L'utilisateur pourra créer des groupe de conversation

| Options requises | Exemple        |
| ---------------- | -------------- |
| groupUsers       | `'DevOlivier, DevAlex, DevGuillaume'` |
| groupName        | `'Fan de royal bourbon'` |
| groupCreator     | `'DevOlivier'` |
| creationDate     | `'24/12/2022'` |


Valeur de retour :

-200 -> si le groupe de message est bien créer
-400 -> si les options requises son mauvaises

## `POST` IP_ADDR:PORT/`CreateGroupeMessage`

L'utilisateur pourra créer des groupe de conversation

| Options requises | Exemple        |
| ---------------- | -------------- |
| groupUsers       | `'DevOlivier, DevAlex, DevGuillaume'` |
| groupName        | `'Fan de royal bourbon'` |
| groupCreator     | `'DevOlivier'` |
| creationDate     | `'24/12/2022'` |


Valeur de retour :

-200 -> si le groupe de message est bien créer
-400 -> si les options requises son mauvaises

## `DELETE` IP_ADDR:PORT/`DeleteGroupeMessage`

L'utilisateur pourra supprimer ses groupe de conversation

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| groupId          | `'1234567890'` |


Valeur de retour :

-200 -> si le groupe de message est bien supprimé
-400 -> si les options requises son mauvaises 

## `POST` IP_ADDR:PORT/`writeMessageGroupe`

L'utilisateur pourra envoyer des message dans le groupe de conversation

| Options requises | Exemple        |
| ---------------- | -------------- |
| sender           | `'DevOlivier'` |
| groupId          | `'1234567890'` |
| message          | `'hello world'`|
| avatar           | `''`           |
| hour             | `'12:33'`      |


Valeur de retour :

-200 -> si le groupe de message est bien envoyé
-400 -> si les options requises son mauvaises 

## `GET` IP_ADDR:PORT/`GetListMessageGroup`

L'utilisateur pourra recevoir des message dans le groupe de conversation

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |


Valeur de retour :

-200 -> si le groupe de message est bien récupéré
-400 -> si les options requises son mauvaises 

## `POST` IP_ADDR:PORT/`createReturnForm`

L'utilisateur pourra donner son avis de Dogg-E depuis l'application

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| answers          | `'{object}'`   |


Valeur de retour :

-200 -> si le le formulaire est bien envoyé
-400 -> si les options requises son mauvaises 

## `GET` IP_ADDR:PORT/`getQuestionsForm`

L'utilisateur pourra récupérer le questionnaire depuis l'application

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |


Valeur de retour :

-200 -> si le le formulaire est bien récupéré
-400 -> si les options requises son mauvaises 

## `POST` IP_ADDR:PORT/`ReportBugs`

L'utilisateur pourra reporter un bug rencontré dans l'application

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| BugsParts        | `'Communauté'` |
| BugsDescription  | `'On voit pas les photos'` |
| BugsRecurrence   | `'Souvent'` |
| PhoneBrand       | `'Galaxy S22'` |


Valeur de retour :

-200 -> si le bug est bien répertorier 
-400 -> si les options requises son mauvaises ou l'utilisateur n'est pas connecté

## `POST` IP_ADDR:PORT/`StoreMeasurementData`

On va venir récupérer des données sur l'utilisation de l'application les utilisateurs

| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| tracjTime        | `'{object}'` |


Valeur de retour :

-200 -> si on a bien récupérer les données 
-400 -> si les options requises son mauvaises


## `POST` IP_ADDR:PORT/`create-checkout-session`

L'utilisateur pourra payer la version premium de Dogg-E
| Options requises | Exemple        |
| ---------------- | -------------- |
| username         | `'DevOlivier'` |
| userEmail        | `'dev@dogge.fr'`|
| number           | `'12345678'`   |
| exp_month        | `'12'`         |
| exp_year         | `'23'`         |
| cvc              | `'067'`        |


Valeur de retour :

-200 -> si le payement a réussi
-400 -> si les options requises son mauvaises ou le payement n'est pas passé