# Toutes les briques

Une automatisation se construit avec trois sortes de briques : un déclencheur (« Quand… »), des conditions facultatives (« Si… ») et des actions (« Faire… »). Voici la liste complète, rangée comme dans l'appli. Les mots *[entre crochets]* sont les réglages à remplir.

Dans l'éditeur, la recherche trouve une brique par un mot (« batterie », « web », « variable »…). Le [guide](README.md) explique comment les assembler, et les [exemples](exemples.md) montrent des automatisations complètes.

Une condition s'ajoute avec l'action « Si… » (catégorie Logique). Le menu ⋮ d'une condition permet de l'inverser (NON), de relier les conditions par OU, ou de les mettre entre parenthèses.

## Déclencheurs (« Quand… »)


### Manuel

- Quand je partage un texte vers Sitôt (rangé dans *[variable]*)
- Quand je touche la tuile *[tuile]* des réglages rapides
- Quand je touche le bouton flottant *[texte]*
- Quand je touche le widget *[widget]* de l'écran d'accueil
- Quand je touche son raccourci sur l'écran d'accueil (bouton 📌 en haut)
- Quand je touche ▶ Lancer

### Heure et jours

- Quand il est *[heure]* *[jours]*
- Quand le soleil *[lever ou coucher]* (décalé de *[décalage en minutes (négatif = avant)]* minutes)
- Quand un événement de l'agenda *[agenda]* dont le titre *[recherche]* *[mots ou expression]* *[début ou fin]* (décalé de *[décalage en minutes (négatif = avant)]* minutes, titre rangé dans *[variable pour le titre de l'événement]*)
- Toutes les *[minutes]* minutes

### Notifications et web

- Quand une notification de *[application (vide = toutes)]* contient *[texte contenu (vide = n'importe lequel)]* (texte rangé dans *[variable pour le texte de la notification]*)

### Appareils et Bluetooth

- Quand la batterie passe *[sens]* *[pourcentage]* %
- Quand la connexion passe à *[connexion]*
- Quand le Bluetooth *[appareil bluetooth]* se *[état]* (nom rangé dans *[variable pour le nom de l'appareil]*)
- Quand le chargeur est *[état]*
- Quand le téléphone démarre
- Quand le Wi-Fi *[nom du wi-fi (vide = n'importe lequel)]* se *[état]* (nom rangé dans *[variable pour le nom du wi-fi]*)
- Quand un casque filaire est *[état]*
- Quand *[réglage]* *[état]*

### Écran et son

- Quand l'écran *[état]*
- Quand la musique *[état]*

### Interaction avec l'écran

- Quand l'application *[application]* est *[état]*
- Quand l'application *[application (vide = toutes)]* est *[événement]* (nom rangé dans *[variable pour le nom de l'app]*)

## Conditions (« Si… »)


### Heure et jours

- S'il fait *[jour ou nuit]*
- Si l'agenda *[agenda]* a *[jour]* un événement dont le titre *[recherche]* *[mots ou expression]*
- Si on est en *[mois (noms ou numéros)]*
- Si on est le *[jours (ex. 1, 15, dernier)]* du mois
- Si on est *[jours]* entre *[de]* et *[à]*

### Notifications et web

- Si une notification de *[application (vide = toutes)]* contenant *[texte contenu (vide = n'importe lequel)]* est affichée

### Logique

- Si la variable *[nom de la variable]* *[comparaison]* *[valeur]*
- Si *[automatisation]* a été lancée il y a *[plus ou moins]* *[minutes]* minutes
- Si *[première valeur]* *[comparaison]* *[seconde valeur]*

### Appareils et Bluetooth

- Si l'appareil Bluetooth *[appareil bluetooth]* est connecté
- Si la batterie est *[comparaison]* *[pourcentage]* %
- Si la connexion est *[connexion]*
- Si le chargeur est *[état]*
- Si le Wi-Fi *[nom du wi-fi (vide = n'importe lequel)]* est connecté
- Si un casque filaire est *[état]*
- Si *[réglage]* est *[état]*

### Écran et son

- Si de la musique *[état]*
- Si l'écran est *[état]*
- Si le mode Ne pas déranger est *[état]*
- Si le volume *[flux]* est *[comparaison]* *[pourcentage]* %

### Interaction avec l'écran

- Si je réponds Oui à la question *[question]* (dans les *[secondes]* s)
- Si l'application *[application]* est à l'écran

## Actions (« Faire… »)


### Heure et jours

- Ajouter *[titre]* à l'agenda *[agenda]* le *[jour (aujourd'hui, demain, dans 3 jours, 25/12/2026)]* à *[heure]* pendant *[durée en minutes]* minutes
- Mettre les événements de l'agenda *[agenda]* *[jour]* dans *[variable]*
- Programmer un réveil à *[heure]* dans l'Horloge (*[nom du réveil]*)

### Notifications et web

- Afficher la notification *[texte]* (en touchant : *[lien ouvert en touchant (vide = ouvrir sitôt)]*)
- Afficher le message bref *[texte]*
- Appeler le lien *[adresse (url)]* en arrière-plan, sans navigateur (*[méthode]*, contenu : *[contenu envoyé]*, en-têtes : *[en-têtes (une ligne « nom: valeur » par en-tête)]*) et ranger la réponse dans *[variable qui reçoit la réponse]*
- Copier *[texte]* dans le presse-papiers
- Effacer les notifications de *[application (vide = toutes)]*
- Lire à voix haute *[texte]*
- Ouvrir la page web *[adresse (url)]* dans le navigateur
- Partager le texte *[texte]*
- Répondre *[réponse]* à la dernière notification de *[application (vide = toutes)]*
- Toucher le bouton *[texte du bouton (vide = la notification elle-même)]* de la dernière notification de *[application (vide = toutes)]*
- Écrire un e-mail à *[destinataire (plusieurs : séparés par des virgules)]*, objet *[objet]*, message *[message]*

### Logique

- Attendre l'événement ci-dessous (au plus *[minutes]* minutes, puis *[si rien n'arrive]*)
- Attendre *[secondes]* secondes
- Calculer *[nom de la variable]* *[calcul]* *[valeur]*
- Lancer l'automatisation *[automatisation]*
- Lire *[chemin (ex. data.items.0.name)]* dans le JSON *[texte json]* et le ranger dans *[variable]*
- Mettre *[valeur]* dans la variable *[nom de la variable]*
- Si…
- Terminer cette automatisation ici
- Transformer *[texte]* : *[transformation]* (*[texte a (à chercher, ou début)]*, *[texte b (remplacement, ou fin)]*), résultat dans *[variable]*
- *[état]* l'automatisation *[automatisation]*
- Écrire *[texte]* dans le journal

### Appareils et Bluetooth

- Vibrer *[vibration]*
- *[état]* la lampe torche

### Lieux

- Enregistrer ma position dans la variable *[variable]*
- Ouvrir la position *[position (latitude,longitude ou variable)]* dans Maps

### Écran et son

- Allumer l'écran
- Jouer le son *[son]*
- Mettre l'écran en veille après *[délai]*
- Mettre la luminosité à *[niveau en % (ou « auto »)]* %
- Mettre le volume *[volume]* à *[niveau en % (ou + / − pour un cran)]*
- Musique : *[commande]*
- Passer le téléphone en *[mode]*
- *[état]* l'écran éveillé
- *[état]* la rotation automatique de l'écran
- *[état]* le mode Ne pas déranger

### Interaction avec l'écran

- Demander *[question]* avec les choix *[choix séparés par des virgules (vide = oui, non)]*, réponse dans *[variable]* (attendre *[secondes]* s)
- Ouvrir *[application ou écran]*
- Revenir à l'écran d'accueil
- Toucher « *[texte du bouton]* » à l'écran
