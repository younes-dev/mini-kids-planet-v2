# Mini Kids Planet — prototype interactif

Prototype statique responsive pour explorer la boutique enfant, le pilotage central et les espaces des boutiques vendeuses.

## Ouvrir la démonstration

- Ouvrir `index.html` dans un navigateur, ou consulter GitHub Pages.
- La vitrine client est accessible par **Découvrir la boutique**.
- Les opérations métier se testent avec les profils ci-dessous.

| Profil | Mot de passe de démonstration |
| --- | --- |
| Administration centrale | `ADMIN2026` |
| Vendeur 1 | `V1-2026` |
| Vendeur 2 | `V2-2026` |

Le code de démonstration est prérempli dans le champ de connexion et s’adapte au profil choisi.

## Parcours inclus

- **Boutique client** : recherche et filtres, 200 SKU de démonstration, panier, commande et historique.
- **Administration** : arrivages et anomalies, affectation d’un arrivage complet ou sélection de produits et quantités, référent par arrivage, transferts en transit, catalogue, vendeurs, ventes, retours, exports CSV et journal de mouvements.
- **Boutique vendeuse** : réception contradictoire, stock isolé par boutique, ventes, retours et rapports dépliables par mois, semaine, arrivage et variante.
- **Stock** : chaque variante possède un SKU. Une affectation sort le stock central et le place en transit; le vendeur ne le rend disponible qu’après réception. Une vente le décrémente. Un retour contrôlé peut le réintégrer.
- **Persistance** : les changements sont stockés dans `localStorage`. Le bouton « Réinitialiser » restaure les exemples sur cet appareil.

Les photos sont chargées depuis des URL publiques Unsplash. Le prototype ne télécharge pas ces images dans le dépôt.

## Données d’exemple

Le lot `ARR-2026-012` montre 248 unités attendues, 245 physiquement reçues, 244 acceptées, 3 manquantes et 1 abîmée. Le transfert `TRF-2026-088` vers Vendeur 1 illustre les unités reçues, les ventes FIFO et les retours remis en stock. Ces chiffres sont des exemples pour parcourir les écrans.

## Limites avant un usage réel

Cette version est un prototype front-end. Les comptes et les modifications existent dans le navigateur courant et ne se synchronisent pas entre utilisateurs. Le mot de passe de démonstration n’est pas une protection de production. GitHub Pages ne fournit pas de base de données ou d’authentification serveur.

Avant d’y confier des données clients ou d’ouvrir un vrai accès vendeur, relier l’interface à une API et une base partagées, mettre en place une authentification sécurisée, les permissions côté serveur, les paiements et les règles de livraison. Ne pas utiliser les comptes de démonstration pour protéger des données réelles.

