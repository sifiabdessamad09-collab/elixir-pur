# Élixir Pur · Audit V2.1

Boutique vitrine statique. Les prix, formats, stocks et références affichés ne sont pas une confirmation commerciale et doivent être validés avant commande.

## Catalogue, médias et validations

Les 12 références ont maintenant un visuel de flacon associé à leur fiche. Les photos ont été reliées depuis les pages officielles des maisons; les fichiers Afnan et Kayali sont enregistrés dans `assets/images/`. Les autres images chargent depuis les CDN officiels. Sources et correspondances : [`assets/images/SOURCES.md`](assets/images/SOURCES.md). Un visuel générique local sert de secours si une source officielle ne répond pas.

Les notes de quelques références ont été réduites aux éléments retrouvés dans les pages officielles consultées. Les genres Homme/Mixte sont affichés uniquement pour les références vérifiées; les autres restent « À classer ». Disponibilité et stock restent à confirmer. Les prix existants sont conservés sans modification; des écarts relevés entre tarifs locaux et informations publiques nécessitent validation par le propriétaire.

Les packs Homme, Femme et Mixte sont des brouillons : composition, formats et prix sont explicitement « à valider » et l’ajout est désactivé jusqu’à réception de données approuvées.

## Panier et commande

Les articles sont indexés par `productId|format`, ce qui permet de garder deux formats du même parfum séparés. Le panier est local au navigateur. Le numéro WhatsApp configuré reste `212643880485`. Les frais configurés restent 30 DH et la livraison offerte dès 500 DH; ces conditions sont à confirmer commercialement.

## Prototype admin et architecture future

`admin.html` reste un prototype public sans authentification ni persistance; ses données d’exemple sont fictives. Ne pas y saisir de données réelles. Voir `docs/architecture-admin-securisee.md` pour l’architecture proposée avant toute gestion réelle.

## Publication

Toute modification du site publié nécessite une autorisation explicite du propriétaire.
