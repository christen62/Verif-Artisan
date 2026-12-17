# Vérif'Artisan

Vérifiez l'attestation d'assurance décennale de votre artisan avant de signer le devis.

**Utiliser l'application : https://christen62.github.io/Verif-Artisan/**

## Fonctionnalités

La vérification se fait en quelques étapes et contrôle :

- la validité du SIRET indiqué sur l'attestation, avec un lien vers l'[Annuaire des Entreprises](https://annuaire-entreprises.data.gouv.fr)
- la correspondance entre le SIRET du devis et celui de l'attestation
- la présence des mentions attendues sur l'attestation
- la période de validité par rapport à la date de début du chantier
- la couverture des travaux prévus par les activités garanties

Elle invite aussi à vérifier l'assureur sur [REGAFI](https://www.regafi.fr) et à le contacter pour confirmation. Les chantiers vérifiés peuvent être enregistrés, modifiés et supprimés.

## Vie privée

- Aucun compte, aucun serveur applicatif.
- Les chantiers sont enregistrés dans le navigateur (`localStorage`), sur votre appareil uniquement.
- La photo de l'attestation n'est ni envoyée ni enregistrée.
- Seule ressource externe chargée : les polices Google Fonts.

## Avertissement

L'application contrôle la cohérence des informations que vous saisissez. **Elle ne prouve pas que l'artisan est assuré** : seul l'assureur peut le confirmer. Elle ne constitue pas un conseil juridique.

## Technique

HTML, CSS et JavaScript, sans framework, sans dépendance à installer et sans étape de build.

Pour la lancer en local, ouvrez `index.html` dans un navigateur.
