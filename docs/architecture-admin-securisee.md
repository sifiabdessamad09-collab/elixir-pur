# Architecture cible — administration Élixir Pur

Ce document prépare une future gestion réelle. Le prototype public `admin.html` reste une maquette et ne doit recevoir aucune donnée réelle.

## Composants

- **Interface privée** derrière authentification, hébergée séparément de la boutique statique ou protégée par une passerelle d’identité.
- **API serveur** pour produits, formats, prix, stock et commandes. Le navigateur ne décide jamais du prix final ni de la disponibilité.
- **Base de données** non versionnée dans Git; migrations versionnées sans données personnelles.
- **Stockage objet privé** pour documents/fichiers éventuels. Les médias publics doivent avoir des droits vérifiés et des métadonnées contrôlées.
- **Secrets** dans le gestionnaire de secrets du fournisseur, jamais dans HTML, JavaScript, dépôt ou logs.

## Contrôles requis

1. Authentification robuste (MFA recommandé), rôles minimaux et révocation de session.
2. Contrôle d’accès côté serveur à chaque route, protection CSRF pour les sessions, limitation de débit et journaux d’audit sans données sensibles.
3. Validation serveur des formats, montants entiers en MAD, règles de livraison, transitions de commande et stock; recalcul des totaux côté serveur.
4. HTTPS, cookies `HttpOnly`, `Secure`, `SameSite`, politique CSP et en-têtes de sécurité.
5. Données personnelles minimisées, politique de conservation/suppression, accès restreint et sauvegardes chiffrées.
6. Environnements de test avec données synthétiques; aucune exportation réelle dans le dépôt ni dans les pages publiques.
7. Tests d’autorisation, validation, concurrence de stock, sauvegarde/restauration et journalisation avant ouverture.

## Modèle de données proposé

`products`, `variants` (format, prix, statut), `inventory_events`, `orders`, `order_items`, `admin_users`, `audit_events`. Garder les coordonnées de commande dans le service privé uniquement, avec accès limité et durée de conservation définie. Ne pas copier les coordonnées WhatsApp dans GitHub Pages.

## Décision d’architecture à prendre avant implémentation

Choisir le fournisseur backend, la région d’hébergement, les rôles, le processus de commande et les règles légales de conservation. Le présent fichier est une proposition technique, pas un système opérationnel.
