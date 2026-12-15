# Guide de Sitôt

Ce guide explique comment fonctionne Sitôt, avec des exemples à recopier.

- **Ce guide** : les notions de base, à lire une fois.
- [Toutes les briques](briques.md) : la liste complète des déclencheurs, conditions et actions.
- [Exemples](exemples.md) : des automatisations toutes faites, expliquées pas à pas.

## Une automatisation est une phrase

Chaque automatisation se lit comme une phrase en trois parties :

> **Quand** le Bluetooth *Voiture* se *déconnecte*,  
> **si** on est *en semaine*,  
> **faire** : enregistrer ma position dans la variable *PositionVoiture*.

- **Quand…** : ce qui lance l'automatisation (le « déclencheur »). Il en faut un.
- **Si…** : une vérification facultative. Si elle est fausse, la suite n'est pas faite.
- **Faire…** : les actions, faites dans l'ordre, de haut en bas.

Les mots en couleur sont des réglages : touchez-en un pour le changer. Un mot affiché « … » n'est pas encore rempli.

Pour créer une automatisation, touchez **＋** dans l'onglet *Mes autos*. Le bouton **▶ Tester** la lance tout de suite, sans attendre son déclencheur, et affiche le résultat de chaque action.

Pour changer l'ordre des actions, gardez le doigt appuyé sur un bloc, puis faites-le glisser vers le haut ou vers le bas. Le menu ⋮ d'un bloc propose aussi *Monter*, *Descendre* et *Supprimer*.

## Plusieurs « Quand »

Une automatisation peut partir de plusieurs événements : touchez **+ Ou quand…** sous le premier déclencheur. Un seul suffit à la lancer.

> **Quand** il est *07:00* *en semaine*  
> **ou quand** je touche la tuile *Réveil* des réglages rapides

## Les conditions : Si, Sinon, Sinon si

Une condition s'ajoute avec l'action **Si…** (catégorie *Logique*). Elle a deux branches : **Alors** (condition vraie) et **Sinon** (condition fausse). **＋ Sinon si…** ajoute d'autres cas, examinés dans l'ordre.

Plusieurs conditions dans un même « Si » sont reliées par **et** : il faut qu'elles soient toutes vraies. Le menu ⋮ d'une condition permet de :

- **Relier les conditions par OU** : une seule vraie suffit ;
- **Inverser (NON)** : « Si NON l'écran est allumé » est vrai quand l'écran est éteint ;
- **Mettre entre parenthèses**, pour mélanger « et » et « ou » : « Si on est en semaine **et** (le Wi-Fi *Bureau* est connecté **ou** l'agenda a un événement *Réunion*) ».

## Les variables

Une variable est une case qui garde un texte ou un nombre sous un nom, par exemple `PositionVoiture` ou `Compteur`. Le nom ne contient que des lettres, des chiffres et `_`, sans espace.

- **La remplir** : l'action « Mettre … dans la variable … », ou une action qui range son résultat dans une variable (position, réponse d'un site web, texte transformé, réponse à une question…).
- **S'en servir** : écrivez son nom entre accolades dans n'importe quel texte. `Garé à {PositionVoiture}` devient « Garé à 48.85,2.35 ».
- **La tester** : la condition « la variable … est égale à / contient / est plus grande que … ».
- **Compter** : l'action « Calculer *Compteur* plus *1* ».

Une variable inconnue reste écrite telle quelle : `{Inconnue}` s'affiche « {Inconnue} ».

### Variables propres à une automatisation, et variables communes

À partir de la version 0.2.6, une variable **appartient à son automatisation**. Deux automatisations qui utilisent chacune `{Notification}` ont chacune la leur et ne se gênent pas.

Pour que plusieurs automatisations se **partagent** une variable, créez-la dans l'onglet **Réglages → Variables communes** (touchez *Ajouter*). Elle est alors la même partout, et Sitôt la propose quand vous choisissez une variable. Supprimer une variable commune la rend de nouveau propre à chaque automatisation.

Exemple : « Où est ma voiture » enregistre la position dans `PositionVoiture`, et une autre automatisation, lancée par un widget, ouvre `{PositionVoiture}` dans Maps. `PositionVoiture` doit être une variable commune.

Lors du passage à la 0.2.6, les variables déjà enregistrées deviennent communes, de même que celles que plusieurs de vos automatisations se passent : rien ne change pour vous.

### Ce que les déclencheurs rangent dans une variable

Certains déclencheurs gardent ce qu'ils ont reçu, pour que les actions puissent s'en servir. Le nom de la variable se change en touchant le dernier mot de la phrase.

| Déclencheur | Ce qui est rangé | Variable par défaut |
|---|---|---|
| Quand une notification … | le texte de la notification | `{Notification}` |
| Quand le Wi-Fi … | le nom du réseau | `{Wifi}` |
| Quand le Bluetooth … | le nom de l'appareil | `{Bluetooth}` |
| Quand un événement de l'agenda … | le titre de l'événement | `{Evenement}` |
| Quand l'application … est installée … | le nom de l'application | `{App}` |
| Quand je partage un texte vers Sitôt | le texte partagé | `{TextePartage}` |

Exemple : « Quand le Bluetooth *Casque* se *connecte* → Afficher le message bref `Connecté à {Bluetooth}` ».

## Attendre, enchaîner, arrêter

- **Attendre … secondes** fait une pause avant l'action suivante.
- **Attendre l'événement ci-dessous** met l'automatisation en pause jusqu'à un déclencheur (par exemple « le chargeur est branché »), avec un délai maximal. Ensuite, elle continue ou s'arrête, selon votre choix.
- **Lancer l'automatisation …** exécute une autre automatisation, puis reprend.
- **Terminer cette automatisation ici** arrête tout de suite, utile dans une branche « Si ».
- **Activer / désactiver l'automatisation …** allume ou éteint une autre automatisation.

## Le journal

L'onglet **Journal** garde une ligne par exécution : ce qui l'a lancée, chaque action, et la raison d'un échec. L'action « Écrire … dans le journal » y ajoute votre propre texte, pratique pour suivre la valeur d'une variable.

Quand une automatisation ne se lance pas du tout, c'est presque toujours le téléphone qui a endormi Sitôt : l'onglet **Fiabilité** liste les réglages à faire.

## Sauvegarder, partager, importer

Dans l'onglet **Galerie** :

- **Exporter** enregistre toutes vos automatisations dans un fichier, à garder ou à envoyer.
- **Importer** relit un tel fichier, par exemple sur un nouveau téléphone. Les automatisations importées arrivent éteintes : vérifiez-les, puis allumez-les.
- **Importer** accepte aussi les macros **MacroDroid** (fichiers `.macro`, plusieurs à la fois). Ce qui n'a pas d'équivalent dans Sitôt est décrit en français à la fin, et signalé dans l'automatisation par une étape « ⚠ À refaire à la main ». Les variables globales de MacroDroid deviennent des variables communes.

La Galerie propose aussi des modèles prêts à l'emploi, à ajouter en un geste puis à adapter.

## Autorisations

Sitôt ne demande une autorisation qu'au moment où une brique en a besoin : un encadré orange dans l'éditeur indique laquelle manque, avec un bouton pour l'accorder. Le détail est dans le [README](../README.md#les-autorisations-demandées).
