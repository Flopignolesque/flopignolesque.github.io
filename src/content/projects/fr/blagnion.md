---
title: Blagnion
tagline: L'appli Android qui regroupe notes, emploi du temps et mails de l'IUT de Blagnac.
kind: Projet perso
year: "2026"
tags: [Kotlin, Jetpack Compose, Android, Cloudflare Workers, GitHub Actions]
order: 2
featured: true
links:
  demo: "https://scodocprime-web.florian-taesch-wolffer-gaming.workers.dev"
  github: "https://github.com/Flopignolesque/Blagnion"
---

## Contexte

Pendant le BUT, les infos sont éparpillées : les notes sur ScoDoc, l'emploi du temps sur flopEDT, les cours sur Iris, les mails sur la messagerie de l'université. J'ai voulu tout réunir dans une seule appli, connectée avec les identifiants de l'ENT.

## Ce que j'ai fait

- **Appli Android** en Kotlin avec Jetpack Compose : moyennes générale et par UE, rang, détail des évaluations, absences, emploi du temps, mails et Iris.
- **Notifications** dès qu'une nouvelle note tombe, avec vérification périodique et heures calmes la nuit.
- **Simulateur de moyenne** calé sur le calcul de ScoDoc.
- **Version web installable** (pour iPhone), qui passe par des Workers Cloudflare.
- **Compilation automatique** de l'APK à chaque push avec GitHub Actions.

## Sécurité

- Sur Android, aucun serveur intermédiaire : l'appli parle directement aux services de l'université.
- Mot de passe chiffré en **AES-GCM** avec une clé du **Keystore Android**, qui ne quitte pas le matériel du téléphone.
- Sauvegarde cloud désactivée, **HTTPS obligatoire**, pages web cloisonnées, verrouillage biométrique en option.
- Code ouvert, sans aucune clé ni mot de passe dans le dépôt.

## Ce que j'ai appris

Manipuler les identifiants des autres impose de réfléchir à chaque endroit où ils passent et où ils sont stockés, et d'écrire noir sur blanc les risques qui restent.
