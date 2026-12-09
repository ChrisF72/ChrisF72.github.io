---
title: Politique de confidentialité — Carnet de musculation
---

# Politique de confidentialité — Carnet de musculation

*Dernière mise à jour : 9 décembre 2026, version 1.18*

*Publiée à l'adresse :* <https://chrisf72.github.io/confidentialite.html>

## En une phrase

Cette application ne collecte rien. Vos données d'entraînement restent sur votre
téléphone, et la seule copie qui peut en sortir est celle que vous demandez
vous-même, vers votre propre Google Drive. Si vous l'activez, elle lit aussi
quelques données de votre montre et de votre téléphone, et en garde un résumé sur le
téléphone ; ce résumé suit vos séances dans votre sauvegarde Google Drive. L'éditeur n'en
reçoit jamais rien.

## Qui édite cette application

Carnet de musculation est une application personnelle, distribuée en test fermé.
Elle n'a pas de serveur et pas de modèle économique. Son site : <https://chrisf72.github.io/>.

Contact : martymacfly19551985@gmail.com

## Ce que l'application enregistre sur votre téléphone

Tout ce qui suit vit dans le stockage privé de l'application, sur votre appareil,
et n'est lisible par aucune autre application :

- vos séances, séries, charges, répétitions, durées et temps de repos ;
- vos programmes d'entraînement ;
- les réglages que vous mémorisez pour chaque machine ;
- les photos que vous prenez d'une machine ou d'un poste, et la photo de compte
  que vous choisissez ;
- vos préférences d'affichage.

## Ce que l'application ne collecte pas

- **Aucune donnée de santé saisie.** Pas de ressenti, pas de
  douleur, pas de tonus du jour, pas de poids saisi, aucune photo de corps.
  Les seules données de santé que l'application voit sont celles de votre montre,
  décrites ci-dessous : elle les lit et en garde un résumé, sur votre téléphone et
  dans votre propre Google Drive seulement.
- **Aucune donnée de localisation.**
- **Aucune statistique d'usage.** Pas d'outil de mesure d'audience, pas de rapport
  de plantage automatique, pas de traqueur.
- **Aucune publicité**, et donc aucun identifiant publicitaire.

## Le compte Google — facultatif

L'application fonctionne intégralement sans compte. Si vous choisissez de vous
connecter :

- l'identifiant de votre compte Google est enregistré **sur votre téléphone**,
  uniquement pour savoir quel compte est connecté ;
- il n'est transmis à personne d'autre que Google, qui vous authentifie ;
- vous déconnecter efface cette référence et **ne supprime aucune séance**.

## La sauvegarde Google Drive — facultative

Si vous l'activez, l'application dépose une copie de vos données d'entraînement
dans le **dossier privé de l'application** de votre propre Google Drive.

- L'autorisation demandée est `drive.appdata`, et aucune autre. Elle ne donne accès
  qu'à ce dossier réservé à cette application : ni à vos fichiers, ni à vos photos,
  ni au reste de votre Drive.
- Ce dossier vous appartient. L'éditeur de l'application n'y a aucun accès, ne
  reçoit aucune copie, et n'héberge rien.
- Les échanges avec Google Drive se font en HTTPS.

## La montre, via Health Connect — facultative

Coupée par défaut. Si vous activez « Utiliser une montre » dans les réglages et
que vous l'autorisez dans Health Connect, l'application **lit**, sur votre
téléphone, les données écrites par **Garmin Connect**, parmi celles que vous
choisissez de partager dans Health Connect :

- les séances d'exercice et leur durée ;
- les calories actives et les calories totales ;
- le rythme cardiaque, et le rythme cardiaque au repos ;
- le sommeil ;
- les pas, la distance, la vitesse, le dénivelé et les étages montés ;
- le poids et la masse grasse.

À quoi elles servent : afficher, dans la fiche d'une séance, ce que la montre a
mesuré pendant cette séance (calories, rythme cardiaque et temps par zone,
distance et vitesse en cardio), et tracer dans les statistiques des courbes sur
vos dernières séances et sur vos 30 derniers jours (rythme au repos, sommeil,
pas, poids, masse grasse). Rien d'autre : aucun objectif, aucune recommandation
médicale.

**La marche (depuis la version 1.13).** Pour l'écran « Marche », l'application lit
aussi les pas, la distance et les calories actives de chaque jour écrits par
**votre téléphone** (par exemple Google Fit, Samsung Health ou le compteur de pas
d'Android), en plus de ceux de la montre. Health Connect fusionne ces sources selon
l'ordre de priorité que vous choisissez, sans les additionner. Chaque chiffre est
présenté avec sa source (« selon ta montre », « selon ton téléphone »). Les mêmes
garanties s'appliquent : lecture seule, rien n'est envoyé à l'éditeur.

- **Lecture seule** : l'application n'écrit rien dans Health Connect.
- **Un résumé est gardé (depuis la version 1.14)** : pour chaque séance, les chiffres
  affichés dans sa fiche (calories, rythme cardiaque et zones, distance, vitesse,
  dénivelé, étages, pas) ; pour chaque jour, les pas, la distance, les calories
  actives et leur source, le rythme au repos, la durée de sommeil, le poids et la
  masse grasse. Jamais le détail seconde par seconde. Ce résumé est enregistré dans
  le stockage privé de l'application et, si vous avez activé la sauvegarde, dans
  votre sauvegarde Google Drive, pour que vos statistiques survivent à un changement
  de téléphone. Il disparaît avec l'application et se supprime avec vos sauvegardes
  (voir « Comment supprimer vos données »).
- **Rien n'est envoyé à l'éditeur** : elles ne quittent votre téléphone que vers votre propre
  sauvegarde Google Drive, et l'éditeur n'y
  a jamais accès. Elles ne sont ni vendues, ni partagées, ni utilisées pour de la
  publicité.
- Vous pouvez retirer l'autorisation à tout moment dans Health Connect, ou couper
  l'option dans les réglages : l'application cesse aussitôt de les lire.

L'utilisation des données reçues de Health Connect respecte la politique
d'autorisations de Health Connect, y compris ses exigences d'usage limité.

## Permissions demandées

| Permission | Pourquoi |
|---|---|
| Internet | uniquement pour la connexion Google et la sauvegarde Drive |
| Health Connect, en lecture : séances d'exercice, calories actives et totales, rythme cardiaque et au repos, sommeil, pas, distance, vitesse, dénivelé, étages, poids, masse grasse | facultative — afficher les chiffres de votre montre pour chaque séance et en courbes. Un résumé est gardé sur le téléphone et dans votre sauvegarde Drive ; rien n'est envoyé à l'éditeur. |
| Appareil photo | facultative — pour photographier une machine ou un poste. Les photos restent sur le téléphone. |

L'application ne demande aucun accès à vos contacts, à votre position, à vos SMS,
ni à votre galerie.

## Combien de temps vos données sont conservées

Sur votre téléphone : tant que l'application est installée.

Dans votre Drive : selon la règle de conservation de l'application — les dix
dernières sauvegardes, une par jour sur trente jours, une par mois sur douze mois.
Vous restez libre de les supprimer à tout moment.

## Comment supprimer vos données

- **Sur le téléphone** : désinstallez l'application. Les données locales
  disparaissent avec elle.
- **Dans votre Drive** : rendez-vous sur drive.google.com, puis
  *Paramètres → Gérer les applications*, et supprimez les données cachées de
  l'application. Vous pouvez aussi y révoquer son accès.

Aucune demande n'a besoin de nous être adressée : vous n'avez pas à passer par
l'éditeur, parce que l'éditeur ne détient rien.

## Vos droits

Le RGPD vous donne un droit d'accès, de rectification, d'effacement et de
portabilité. Ici, ces droits s'exercent directement dans l'application : vos
données y sont consultables, modifiables, effaçables, et exportables en CSV comme
en PDF depuis l'écran d'export.

## Modifications de cette politique

Toute modification sera publiée à cette adresse, avec sa date. Si un changement
touchait à ce qui est collecté, il serait annoncé dans l'application avant d'entrer
en vigueur.
