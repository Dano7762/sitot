# Exemples

Chaque exemple est écrit comme dans l'éditeur. Les mots *en italique* sont les réglages à toucher pour les changer. Les notions utilisées sont expliquées dans le [guide](README.md).

## Où est ma voiture

Modèle de la Galerie, à compléter.

> **Quand** le Bluetooth *Voiture* se *déconnecte*  
> **Faire**  
> 1. Enregistrer ma position dans la variable *PositionVoiture*  
> 2. Afficher la notification *Voiture garée : touche pour la retrouver* (en touchant : *geo:0,0?q={PositionVoiture}*)

Touchez la notification : Maps s'ouvre sur l'endroit où vous vous êtes garé.

Pour retrouver la voiture plus tard, depuis un widget, créez `PositionVoiture` dans **Fiabilité → Variables communes**, puis une seconde automatisation :

> **Quand** je touche le widget *1* de l'écran d'accueil  
> **Faire** : Ouvrir la position *{PositionVoiture}* dans Maps

Sans la variable commune, la seconde automatisation ne verrait pas la position notée par la première.

## Lire à voix haute les messages d'une appli

> **Quand** une notification de *WhatsApp* contient *(vide)* (texte rangé dans *Notification*)  
> **Si** un casque filaire est *branché*  
> **Faire** : Lire à voix haute *{Notification}*

Le texte de la notification arrive dans `{Notification}` ; la condition évite de parler tout haut sans casque.

## Vibreur au bureau, sonnerie en partant

> **Quand** le Wi-Fi *Bureau* se *connecte*  
> **Faire** : Passer le téléphone en *vibreur*

> **Quand** le Wi-Fi *Bureau* se *déconnecte*  
> **Faire** : Passer le téléphone en *mode normal (sonnerie)*

Le modèle « Vibreur au travail » de la Galerie fait exactement cela.

## Savoir à quel Wi-Fi on vient de se connecter

> **Quand** le Wi-Fi *(vide = n'importe lequel)* se *connecte* (nom rangé dans *Wifi*)  
> **Faire** : Afficher le message bref *Connecté à {Wifi}*

Un « Si la variable *Wifi* est égale à *Maison* » permet ensuite de réagir différemment selon le réseau.

## Ne pas déranger pendant les réunions

> **Quand** un événement de l'agenda *Travail* dont le titre *contient l'un des mots* *Réunion* *commence* (décalé de *0* minutes, titre rangé dans *Evenement*)  
> **Faire**  
> 1. *Activer* le mode Ne pas déranger  
> 2. Afficher la notification *En réunion : {Evenement}*

> **Quand** un événement de l'agenda *Travail* dont le titre *contient l'un des mots* *Réunion* *se termine*  
> **Faire** : *Désactiver* le mode Ne pas déranger

## Réveil selon l'agenda

Modèle de la Galerie. Chaque soir, Sitôt regarde l'agenda du lendemain :

> **Quand** il est *21:00* *tous les jours*  
> **Si** l'agenda a *demain* un événement dont le titre contient *Travail*  
> **et** NON l'agenda a *demain* un événement dont le titre contient *Repos sup, Férié*  
> **Alors**  
> - **Si** l'agenda a *demain* un événement dont le titre contient *Aprem*  
>   - **Alors** : Programmer un réveil à *10:00* dans l'Horloge  
>   - **Sinon** : Programmer un réveil à *06:00* dans l'Horloge

Le « NON » s'obtient avec le menu ⋮ de la condition → *Inverser (NON)*.

## Compter

> **Quand** le chargeur est *branché*  
> **Faire**  
> 1. Calculer *Recharges* *plus* *1*  
> 2. Afficher le message bref *Recharge n° {Recharges}*

La variable `Recharges` est propre à cette automatisation et garde sa valeur d'une fois sur l'autre.

## Poser une question avant d'agir

> **Quand** il est *22:30* *tous les jours*  
> **Faire**  
> 1. Demander *Activer le mode silencieux ?* avec les choix *(vide = Oui, Non)*, réponse dans *Reponse* (attendre *30* s)  
> 2. **Si** la variable *Reponse* est égale à *Oui*  
>    - **Alors** : Passer le téléphone en *silencieux*

La condition « je réponds Oui à la question … » fait la même chose en une seule étape.

## Lire une information sur Internet

> **Quand** je touche ▶ Lancer  
> **Faire**  
> 1. Appeler le lien *https://api.exemple.fr/meteo* en arrière-plan (*GET*) et ranger la réponse dans *Page*  
> 2. Lire *temperature* dans le JSON *{Page}* et le ranger dans *Temperature*  
> 3. Afficher le message bref *Il fait {Temperature} °C*

## Mélanger « et » et « ou »

> **Si** on est *en semaine* entre *08:00* et *18:00*  
> **et** ( le Wi-Fi *Bureau* est connecté **ou** l'appareil Bluetooth *Voiture* est connecté )

Les parenthèses s'obtiennent avec le menu ⋮ d'une condition → *Mettre entre parenthèses*, puis *＋ Ajouter une condition dans les parenthèses*. Dans les parenthèses, le menu ⋮ propose *Relier les conditions par OU*.
