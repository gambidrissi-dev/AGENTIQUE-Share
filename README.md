# Agentique

Un atelier macOS pour travailler avec Claude, GPT et des modèles locaux. Organisez vos conversations par projet, modifiez un document à côté du fil et retrouvez les versions précédentes. Le terminal reste accessible depuis l’accueil.

**[Télécharger la dernière version](https://github.com/gambidrissi-dev/AGENTIQUE-Share/releases/latest/download/Agentique.zip)** · macOS 13 ou ultérieur · Intel et Apple Silicon

## Mise à jour

Quand la recherche automatique est activée, Agentique propose les nouvelles versions via [Sparkle](https://sparkle-project.org) et le [flux de mise à jour](appcast.xml). Chaque archive de l’application est signée. Selon les réglages du Mac, une confirmation peut être demandée pour l’installation.

## iCloud et partage

À partir de la 3.8, **Réglages → iCloud → Mes Mac** permet de synchroniser les projets, conversations, créations et profils via iCloud Drive. Activez cette option sur chaque Mac avec le même compte Apple. Avant activation, faites un clic droit sur les projets à exclure et cochez **Sur ce Mac uniquement**. Les fichiers des projets et les références restent locaux. Dès qu’une source est jointe, le fil est exclu des prochains transferts iCloud et du partage collectif. Les anciennes copies restent en place.

Depuis la 4.15, Agentique garde aussi sur ce Mac une copie de vos conversations par jour d’usage, dix au maximum. Si leur fichier s’abîme, un bouton reprend la dernière copie lisible.

Gardez le dossier **Agentique personnel** privé. Pour partager une copie indépendante, utilisez **Avec le collectif** et un dossier iCloud Drive distinct réservé aux personnes invitées.

## Moteurs

Pour utiliser le mode local, installez Ollama et un modèle sur la machine. Claude et GPT utilisent les outils en ligne de commande et les comptes configurés sur ce Mac. Dans une nouvelle conversation, le contremaître choisit le moteur, le profil et les sources à chaque demande et affiche ses raisons. Hub, Studio, Atelier et Média sont réservés aux modèles locaux ; Claude et GPT peuvent lire le Wiki, Trame et GitHub.

[Découvrir les autres applications et Vitrine](https://collectifcobalt.eu/apps/)

## Sources

Agentique est un fork non officiel de [Zentty](https://github.com/dedene/zentty), distribué sous GPL-3.0. Chaque [version publiée](https://github.com/gambidrissi-dev/AGENTIQUE-Share/releases) inclut l’archive des sources correspondantes, nommée `Agentique-<version>-source.tar.gz`.
