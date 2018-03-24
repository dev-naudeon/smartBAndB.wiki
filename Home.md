# Vision du projet

## La problématique
Depuis une vingtaine d’année le tourisme rural se développe de façon très importante en France. De ce fait les structures d’hébergement de type chambres d’hôtes ou gîtes se multiplie dans les mêmes proportions.
Dans le même temps les application de gestion de ce type de structure se sont développées,  de nombreux propriétaires ont fait réaliser des sites internet et des annuaires spécialisés ont vus le jour. Mais l’ensemble des ces éléments ne sont généralement pas reliés les uns aux autres ce qui ne facilite ni le processus de réservation par un client, ni le travail du professionnel.

Le projet SmartB&B vise à développer un système de gestion des chambres, tables d’hôtes et de gîtes intégrant une application utilisé par le professionnel pour gérer sa structure et une application permettant aux clients de réserver, les deux étant liées et en lien avec les annuaires existants.

Le présent document présente la vison générale de l’application. Il sert d’introduction aux autres documents du projet. 

## Les parties prenantes

### Le client
Il s’agit de toutes personnes désirant louer un hébergement. 

### Le propriétaire
Il s’agit du propriétaire des hébergements.

## Les buts à atteindre

### Pour le client

**Louer un hébergement.**

Pour atteindre ce but le client à besoin de :
* Connaître les hébergement à louer et leurs disponibilités,
* Connaître les conditions de locations (tarifs, formalités),
* Contacter le propriétaire pour réserver le bien,
* Accomplir les formalités demandées,
* Suivre sa demande de location.

**Consommer des prestations complémentaires.**

Pour atteindre ce but le client à besoin de :
* Connaître les prestations complémentaires et leurs tarifs,
* Associer ces prestations complémentaires à une demande de réservation.

### Pour le propriétaire

**Louer ses hébergements**

Pour atteindre ce but le propriétaire à besoin de :
* Faire connaître les hébergements qu’il veut louer et leurs disponibilités,
* Fournir aux clients les conditions de locations (tarifs, formalités),
* Traiter les demandes des clients,
* Vérifier que les formalités demandées sont bien accomplies,
* Accueillir les clients le jour de leur arrivée,
* Facturer le séjour et les diverses prestations au client,
* Encaisser les règlements des clients.

**Vendre des prestations complémentaires**

Pour atteindre ce but le propriétaire à besoin de :
* Faire connaître les prestations complémentaires qu’il propose et leurs tarifs,
* Gérer les fournisseurs de ces prestations complémentaires le cas échéant,
* Gérer les stocks des produits associés à ces prestations complémentaires le cas échéant.

**Comptabiliser les différentes dépenses / recettes**

Pour atteindre ce but le propriétaire à besoin de :
* Ventiler les différents règlements reçus dans les bons comptes en traitant correctement les taxes légales et obligatoires (TVA le cas échéant et taxes de séjour).
* Enregistrer les factures des différents fournisseurs des prestations complémentaires ou des achats divers.

## Les besoins fonctionnels

### Au niveau des hébergements 

_ex-fonc-1 :_ Le système doit pouvoir gérer des hébergement de différents types (chambres d’hôtes, gîtes, ...)

_ex-fonc-2 :_ Le système doit pouvoir permettre de gérer différents type de tarification pour un hébergement (par nuité, par nombre de personnes, en fonction des périodes de l’année)

_ex-fonc-3 :_ Le système doit pouvoir permettre de gérer différents documents associés à un hébergement (descriptifs, photos, états de lieux, inventaires).

_ex-fonc-4 :_ Le système doit permettre de gérer la disponibilité des différents hébergements (réservés, en travaux, congés,...)

### Au niveau des prestations complémentaires

_ex-fonc-5 :_ Le système doit permettre de gérer des prestations complémentaires avec ou sans fournisseurs associés.

_ex-fonc-6 :_ Le système doit permettre de rattacher un ou plusieurs produits à une prestation complémentaire.

_ex-fonc-7 :_ Le système doit permettre de gérer les fournisseurs des produits.

_ex-fonc-8 :_ Le système doit permettre de gérer des stocks sur ces produits (entrés / sorties, inventaires).

### Au niveau des réservations

_ex-fonc-9 :_ Le système doit permettre la saisie des réservations soit par le propriétaire soit directement par le client en y intégrant le cas échéant directement des prestations complémentaires..

_ex-fonc-10 :_ Le système doit permettre d’indiquer les réservations en conflit (plusieurs réservations aux mêmes dates pour le même hébergement). 

_ex-fonc-11 :_ Le système doit permettre de refuser automatiquement une réservation si les dates saisies sont en conflit avec une période de travaux ou de congés du propriétaire ou si le client est classé comme refusé.

_ex-fonc-12 :_ Le système doit permettre de consulter les réservations selon différents critères.

_ex-fonc-13 :_ Le système doit permettre d’enregistrer des règlements d'arrhes ou d’acomptes sur une réservation.

_ex-fonc-14 :_ Le système doit permettre d’éditer et d’envoyer au client différents documents liés à une réservation (devis / facture pro-format, mail de confirmation avec le cas échéant le(s) descriptif(s) de(s) hébergement(s) loué(s), contrat de location, inventaire, mail de refus, relance pour arrhes ou acomptes, reçus des arrhes et acomptes).

_ex-fonc-15 :_ Le système doit permettre de facturer une réservation en ajoutant le cas échéant diverses prestations complémentaires.

_ex-fonc-16 :_ Le système doit permettre d’enregistrer le règlements des factures sur les réservations.
 
_ex-fonc-17 :_ Le système doit permettre d’annuler automatiquement les réservations pour lesquelles les arrhes ou acomptes n’ont pas été reçus en temps malgré les relances.

_ex-fonc-18 :_ Le système doit permettre de connaître les statistiques sur les différentes réservations et prestations vendues (nombre de nuités par périodes, chiffre d’affaire par période, taux de remplissage des différents hébergements par périodes,...)

### Au niveau de la comptabilisation des dépenses et des recettes

_ex-fonc-19 :_ Le système doit permettre de gérer soit une comptabilité de type dépense / recette soit une pré-comptabilité en partie double.

_ex-fonc-20 :_ Le système doit permettre le cas échéant de gérer plusieurs journaux et comptes. 

_ex-fonc-21 :_ Le système doit permettre de gérer ou non la TVA.

_ex-fonc-22 :_ Le système doit permettre l'exportation des différents journaux comptables sous différents formats.

_ex-fonc-23 :_ Le système doit permettre de gérer des exercices comptables (date de début et  de fin, gestion de la clôture)
