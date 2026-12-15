<p align="center"><img src="images/banniere.png" alt="Sitôt : sitôt dit, sitôt fait" width="100%"></p>

<p align="center">
  <a href="https://github.com/Dano7762/sitot/releases/latest"><img src="https://img.shields.io/github/v/release/Dano7762/sitot?label=derni%C3%A8re%20version&color=6750A4" alt="Dernière version"></a>
  <img src="https://img.shields.io/badge/Android-8.0%20et%20plus-3DDC84?logo=android&logoColor=white" alt="Android 8.0 et plus">
  <img src="https://img.shields.io/badge/langue-fran%C3%A7ais-blue" alt="En français">
</p>

# Sitôt

Quand le Bluetooth de la voiture se déconnecte, Sitôt note où vous êtes garé. Quand vous branchez votre casque, l'écran reste allumé. À 23 h, le téléphone passe en mode coucher.

Vous écrivez une phrase : « Quand… alors… ». Sitôt la fait tourner, même quand l'appli est fermée.

<p align="center"><a href="https://github.com/Dano7762/sitot/releases/latest"><b>Télécharger la dernière version (APK)</b></a></p>

## En images

<p align="center">
  <img src="images/galerie.png" width="30%" alt="La galerie de modèles prêts à l'emploi">
  <img src="images/editeur.png" width="30%" alt="Une automatisation se lit comme une phrase">
  <img src="images/fiabilite.png" width="30%" alt="Les réglages qui empêchent le téléphone de couper Sitôt">
</p>

À gauche, six modèles à ajouter en un geste. Au milieu, une automatisation : on la lit comme une phrase, et chaque mot en couleur se touche pour le changer. À droite, la liste des réglages à faire pour que le téléphone ne coupe pas Sitôt en arrière-plan.

## Ce que Sitôt sait faire

**Partir de quelque chose qui arrive.** Une heure, le lever du soleil, un Wi-Fi ou un appareil Bluetooth qui se connecte, le chargeur, la batterie qui baisse, une notification, une appli qui s'ouvre, l'écran qui se déverrouille. Ou plus simplement une tuile des réglages rapides, un widget, un raccourci sur l'écran d'accueil.

**Vérifier une condition si besoin.** Le jour, l'heure, un événement dans l'agenda, le niveau de batterie, le Wi-Fi en cours, le contenu d'une variable…

**Agir.** Programmer un réveil, régler la luminosité, la sonnerie ou le volume, activer Ne pas déranger, allumer la lampe torche, envoyer une notification, lire un texte à voix haute, appeler une adresse web, ouvrir une appli et toucher un bouton à votre place.

Il y a aussi des « si… sinon », des attentes, des variables et des calculs, pour ceux qui veulent aller plus loin.

## Guide et exemples

- [Le guide](aide/README.md) : comment une automatisation fonctionne, les conditions, les variables, le journal, l'import depuis MacroDroid.
- [Toutes les briques](aide/briques.md) : la liste complète des déclencheurs, conditions et actions.
- [Exemples](aide/exemples.md) : des automatisations toutes faites, expliquées pas à pas.

Les nouveautés de chaque version sont dans le [journal des versions](https://github.com/Dano7762/sitot/releases).

## Quand ça ne marche pas, Sitôt dit pourquoi

Chaque déclenchement est noté dans un journal. Si une automatisation n'a pas tourné, Sitôt explique la raison. La plupart du temps, c'est le téléphone qui a endormi l'appli pour économiser la batterie, et Sitôt ouvre directement le réglage à changer. Xiaomi, Samsung et les autres marques qui coupent les applis sont prévus.

## Installer

1. Ouvrez la [dernière version](https://github.com/Dano7762/sitot/releases/latest) depuis votre téléphone et touchez le fichier `.apk` en bas de la page.
2. Ouvrez le fichier téléchargé. Android demande d'autoriser l'installation depuis votre navigateur (Chrome, par exemple) : activez l'option, puis revenez en arrière.
3. Google Play Protect peut proposer d'analyser l'application. Acceptez l'analyse : Sitôt la passe sans problème.
4. Selon la marque du téléphone, une vérification de plus peut s'afficher, par exemple l'analyse de sécurité de Xiaomi. Laissez-la faire, puis confirmez l'installation.
5. Au premier lancement, Sitôt vous montre les réglages à faire. Ça prend une minute.

Ces avertissements sont normaux. Android les affiche pour toute application installée en dehors du Play Store, quelle qu'elle soit. Ils ne signalent pas un problème dans Sitôt.

Il faut Android 8.0 ou plus récent.

### Mises à jour

Sitôt vérifie une fois par jour s'il existe une nouvelle version ici. Si c'est le cas, une fenêtre affiche les nouveautés et un bouton pour la télécharger. Installez-la par-dessus l'ancienne : vos automatisations sont gardées.

## Vos données restent sur le téléphone

Pas de compte, pas de publicité, pas de statistiques envoyées. Sitôt ne contacte Internet que dans deux cas : quand une de vos automatisations fait une requête web, et une fois par jour pour demander à GitHub le numéro de la dernière version. Cette demande ne contient rien sur vous.

## Les autorisations demandées

Sitôt ne demande rien d'avance. Une autorisation n'est réclamée qu'au moment où vous ajoutez une automatisation qui en a besoin, et l'écran d'édition vous dit laquelle manque. Vous pouvez en refuser une : seules les automatisations qui s'en servent s'arrêtent.

| Autorisation | À quoi elle sert |
|---|---|
| Notifications | Afficher vos notifications, et celle qui garde Sitôt actif en arrière-plan |
| Alarmes et rappels | Déclencher à l'heure exacte (heure fixe, intervalle, lever et coucher du soleil) |
| Position (« toujours autoriser ») | Connaître le nom du Wi-Fi, noter une position, calculer l'heure du lever du soleil |
| Appareils à proximité (Bluetooth) | Savoir quel appareil Bluetooth se connecte ou se déconnecte |
| Agenda | Vérifier si un événement est en cours |
| Modifier les paramètres système | Régler la luminosité, la rotation de l'écran ou le délai de mise en veille |
| Accès « Ne pas déranger » | Activer ou couper le mode Ne pas déranger |
| Affichage par-dessus les autres applis | Ouvrir une appli, une page web ou un réveil alors que Sitôt est en arrière-plan |
| Accès aux notifications | Réagir à une notification reçue, ou en effacer |
| Service d'accessibilité | Toucher un bouton à votre place, savoir quelle appli s'ouvre (voir plus bas) |
| Ignorer l'optimisation de la batterie | Éviter que le téléphone n'endorme Sitôt |

Sitôt utilise aussi quelques autorisations qu'Android accorde sans rien demander : Internet (requêtes web de vos automatisations et vérification des mises à jour), état du réseau et du Wi-Fi, vibreur, redémarrage du téléphone (pour relancer vos automatisations), et la création de réveils dans l'appli Horloge.

Sitôt n'a accès ni à vos SMS, ni à vos appels, ni à vos contacts, ni à vos photos, ni au micro ou à l'appareil photo.

## Le service d'accessibilité

Le déclencheur « Une appli s'ouvre » et les actions « Toucher un texte à l'écran » et « Revenir à l'accueil » passent par le service d'accessibilité d'Android. Il ne sert qu'à ça, seulement quand une de vos automatisations le demande, et vous pouvez le couper quand vous voulez. Le reste de l'appli fonctionne sans.

Cette version se déclare aussi « outil d'accessibilité ». Depuis Android 17, certaines applis, comme Bien-être numérique, cachent leur écran aux autres applis d'automatisation. Grâce à ce réglage, Sitôt peut encore y toucher un bouton, par exemple pour lancer le mode coucher.

## Un problème, une idée ?

Ouvrez une [issue](https://github.com/Dano7762/sitot/issues) en décrivant ce que vous avez fait, ce qui s'est passé et le modèle de votre téléphone. Une capture de l'onglet Journal aide beaucoup.

---

Sitôt est développé en France. Le code source n'est pas publié ; ce dépôt sert à distribuer l'application. © 2026, tous droits réservés.
