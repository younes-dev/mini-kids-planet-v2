# MINI KIDS PLANET
## Dossier fonctionnel et processus métier
**Version :** 1.0 — **Date :** 25 décembre 2026  
**Objet :** expliquer le fonctionnement cible de la plateforme de gestion multi-boutiques.

---

## 1. Présentation générale

Mini Kids Planet est une plateforme destinée à piloter une activité de vente de vêtements et d’articles pour enfants à travers un stock central et plusieurs boutiques vendeuses. Elle doit être accessible depuis un navigateur sur ordinateur, tablette et téléphone.

La plateforme repose sur deux espaces :
- **Administration centrale** : gère le catalogue, les arrivages, le stock central, les vendeurs, les allocations, les ventes consolidées et les rapports.
- **Espace vendeur** : permet à chaque vendeur de consulter son stock attribué, enregistrer ses ventes physiques ou en ligne et suivre son activité.

L’objectif est d’avoir une source de vérité commune : les quantités reçues, transférées, vendues et disponibles doivent être traçables.

## 2. Acteurs et responsabilités

### Administrateur central
- Crée et désactive les comptes vendeurs.
- Crée les boutiques et attribue un responsable.
- Crée les produits et leurs variantes (taille, couleur, référence).
- Enregistre les arrivages fournisseurs.
- Contrôle le stock central.
- Transfère des quantités vers une boutique.
- Consulte toutes les ventes et tous les mouvements.
- Analyse les rapports consolidés.

### Vendeur
- Accède uniquement à sa boutique et à ses données autorisées.
- Consulte les produits qui lui ont été attribués.
- Consulte les quantités reçues, vendues et restantes.
- Enregistre une vente en boutique ou une vente en ligne.
- Consulte l’historique et ses rapports journaliers ou mensuels.

## 3. Processus métier de bout en bout

### Processus A — Référencement d’un produit
1. L’administrateur ouvre le catalogue.
2. Il crée la fiche produit : nom, référence/SKU, catégorie, description, prix de vente et statut.
3. Il ajoute les variantes pertinentes : taille et couleur.
4. Chaque combinaison vendable doit être identifiable sans ambiguïté (par exemple : T-shirt modèle A, taille 4 ans, couleur bleu).
5. Le produit devient disponible pour les arrivages et les allocations.

**Contrôle attendu :** empêcher les doublons de SKU et imposer les informations obligatoires.

### Processus B — Réception d’un arrivage
1. L’administrateur enregistre la réception.
2. Il renseigne le fournisseur, la date, la référence du document fournisseur et les articles reçus.
3. Il saisit les quantités par produit et variante.
4. Le système crée un mouvement de stock de type « Réception ».
5. Le stock central augmente des quantités réellement réceptionnées.

**Contrôles attendus :** quantité strictement positive, produit/variante existant, traçabilité de l’utilisateur et de la date. Une correction doit créer un mouvement d’ajustement justifié plutôt que modifier silencieusement l’historique.

### Processus C — Création d’une boutique et d’un vendeur
1. L’administrateur crée la boutique avec un nom et un statut.
2. Il crée ou rattache un compte utilisateur vendeur.
3. Il attribue le rôle « Vendeur » et associe le compte à une seule boutique, sauf règle métier contraire.
4. Le vendeur reçoit une procédure d’activation sécurisée.
5. À la connexion, il ne voit que les informations de sa boutique.

**Contrôle attendu :** un vendeur ne doit jamais pouvoir consulter ou modifier les données d’une autre boutique en changeant simplement un identifiant ou une URL.

### Processus D — Allocation du stock central vers une boutique
1. L’administrateur choisit la boutique destinataire.
2. Il sélectionne les produits et variantes.
3. Il saisit les quantités à transférer.
4. Le système vérifie que le stock central disponible est suffisant.
5. Il confirme le transfert.
6. Le stock central diminue et le stock attribué à la boutique augmente.
7. Un mouvement « Transfert sortant » et un mouvement « Transfert entrant » liés sont conservés.

**Règle essentielle :** une allocation ne doit pas créer de stock. Elle déplace une quantité du stock central vers le stock de la boutique. Le total physique global reste inchangé.

### Processus E — Enregistrement d’une vente
1. Le vendeur choisit le produit et la variante vendue.
2. Il indique la quantité, le prix réellement appliqué, la date/heure et le canal : physique ou en ligne.
3. Il peut renseigner une référence de commande ou un commentaire.
4. Le système vérifie que la quantité disponible dans sa boutique est suffisante.
5. Il enregistre la vente et son détail.
6. Le stock de la boutique diminue immédiatement.
7. La vente apparaît dans l’historique du vendeur et dans la vue consolidée de l’administrateur.

**Règles essentielles :**
- Interdire une vente supérieure au stock disponible.
- Une vente annulée ou retournée doit générer un mouvement inverse traçable.
- Conserver le prix réellement vendu afin de préserver l’historique même si le prix catalogue change plus tard.
- Enregistrer le canal de vente et l’utilisateur ayant effectué l’opération.

### Processus F — Consultation et pilotage
L’administrateur consulte :
- stock central disponible ;
- stock par boutique ;
- quantités reçues, transférées, vendues et retournées ;
- chiffre d’affaires par période, boutique, produit et canal ;
- historique des mouvements.

Le vendeur consulte uniquement ses indicateurs :
- stock attribué ;
- quantité vendue ;
- stock restant ;
- chiffre d’affaires ;
- ventes physiques et en ligne ;
- historique journalier et mensuel.

Les rapports doivent pouvoir être filtrés par période et exportés (CSV/Excel) dans la version cible.

## 4. Règles de calcul du stock

Pour chaque produit et variante :

**Stock central disponible** = réceptions + retours vers le central + ajustements positifs − transferts sortants − ajustements négatifs.

**Stock boutique disponible** = transferts entrants + retours clients remis en stock + ajustements positifs − ventes − transferts retour − ajustements négatifs.

**Stock global** = stock central disponible + somme des stocks boutiques disponibles.

Une allocation est un transfert interne : elle ne modifie pas le stock global. Les ventes diminuent le stock global. Les quantités réservées pour des commandes en ligne devront être distinguées du stock disponible si une fonctionnalité de panier/commande est ajoutée.

## 5. Données principales à gérer

| Entité | Informations principales |
|---|---|
| Utilisateur | Identifiant, nom, email, rôle, statut |
| Boutique | Nom, responsable, statut |
| Produit | SKU, nom, catégorie, description, prix catalogue, statut |
| Variante | Produit, taille, couleur, SKU variante |
| Fournisseur | Nom, coordonnées, référence |
| Arrivage | Fournisseur, date, référence, lignes reçues |
| Ligne d’arrivage | Variante, quantité, coût éventuel |
| Transfert | Boutique source/destination, date, statut, auteur |
| Ligne de transfert | Variante, quantité |
| Vente | Boutique, date, canal, référence commande, vendeur |
| Ligne de vente | Variante, quantité, prix unitaire, remise éventuelle |
| Mouvement de stock | Type, origine, destination, quantité, date, auteur, motif |

Les mouvements de stock constituent le journal d’audit. Les quantités affichées doivent pouvoir être recalculées à partir de ces mouvements.

## 6. Écrans fonctionnels prévus

### Administration
1. Connexion.
2. Tableau de bord général.
3. Catalogue produits et variantes.
4. Enregistrement des arrivages.
5. Stock central.
6. Gestion des boutiques et comptes vendeurs.
7. Allocation/transfert de stock.
8. Historique global des ventes.
9. Historique des mouvements de stock.
10. Rapports et exports.

### Espace vendeur
1. Connexion.
2. Tableau de bord boutique.
3. Catalogue attribué et stock disponible.
4. Saisie d’une vente.
5. Historique des ventes.
6. Rapports journaliers et mensuels.

## 7. Sécurité et accès

La version de production doit prévoir :
- authentification réelle avec mots de passe hachés et politique de réinitialisation ;
- contrôle d’accès par rôle (administrateur, vendeur) ;
- cloisonnement strict des données par boutique ;
- validation côté serveur de chaque opération ;
- journalisation des actions sensibles ;
- HTTPS, sauvegardes et procédure de restauration ;
- protection contre les doubles soumissions de vente et les mises à jour concurrentes du stock.

Les identifiants de démonstration éventuellement fournis avec un prototype ne sont pas des identifiants de production et ne doivent jamais être réutilisés.

## 8. État du prototype fourni

Le prototype front-end livré séparément sert à illustrer les écrans et le parcours. Il utilise le stockage local du navigateur. Il ne constitue pas encore une application multi-utilisateur réellement partagée.

Fonctions de démonstration présentes :
- simulation de connexion administrateur et vendeurs ;
- tableaux de bord ;
- formulaire d’arrivage ;
- catalogue et ajout de produit ;
- formulaire d’allocation ;
- création de boutique/vendeur à titre de démonstration ;
- saisie et historique de ventes ;
- interface responsive.

**Limites importantes du prototype :**
- aucune base de données centrale ni synchronisation entre appareils ;
- authentification et autorisations non sécurisées ;
- les ventes ne décrémentent pas encore correctement le stock ;
- les allocations ne décrémentent pas encore le stock central ;
- les comptes vendeurs ajoutés ne sont pas encore de vrais comptes activables ;
- les variantes tailles/couleurs, contrôles anti-survente et journal complet ne sont pas finalisés ;
- pas encore de vitrine e-commerce publique, panier, paiement, livraison ou gestion des retours complète.

Il faut donc considérer ce prototype comme une maquette fonctionnelle de démonstration, et non comme un outil prêt pour les opérations commerciales réelles.

## 9. Plan de réalisation recommandé

### Phase 1 — Socle fiable
- Choisir la technologie backend et la base de données.
- Mettre en place l’authentification et les rôles.
- Créer le modèle produit/variante/boutique.
- Implémenter le journal des mouvements de stock.
- Ajouter les tests automatisés des calculs et des droits d’accès.

### Phase 2 — Opérations quotidiennes
- Réceptions.
- Transferts centraux vers boutiques.
- Ventes physiques et en ligne enregistrées par les vendeurs.
- Retours, annulations et ajustements.
- Historique et rapports filtrables.

### Phase 3 — E-commerce et exploitation
- Vitrine en ligne, panier et commandes.
- Réservation de stock, paiement et livraison selon les besoins.
- Notifications de seuil de stock.
- Exports, sauvegardes, supervision et audit.
- Tests de charge et recette utilisateur.

## 10. Scénario complet illustratif

Un arrivage de 50 unités d’un modèle est enregistré au stock central. L’administrateur transfère 15 unités à la Boutique A et 10 unités à la Boutique B. Le stock central restant est de 25 unités. La Boutique A vend 3 unités : son stock devient 12. La Boutique B vend 2 unités : son stock devient 8. Le stock global restant est alors de 45 unités : 25 au central, 12 dans la Boutique A et 8 dans la Boutique B.

Ce scénario illustre le principe central : chaque réception, transfert, vente, retour ou ajustement doit produire un mouvement traçable et les quantités ne doivent jamais être modifiées sans historique.

## 11. Glossaire

- **SKU** : référence unique d’un produit ou d’une variante.
- **Variante** : déclinaison d’un produit, par exemple taille et couleur.
- **Stock central** : stock conservé par l’administration avant transfert.
- **Stock boutique** : quantité attribuée à une boutique et encore disponible.
- **Allocation / transfert** : déplacement de stock d’un emplacement vers un autre.
- **Canal de vente** : origine de la vente, par exemple physique ou en ligne.
- **Journal de stock** : historique immuable des mouvements affectant les quantités.
- **MVP** : première version limitée mais réellement exploitable et testée.

---
**Document de référence fonctionnel — Mini Kids Planet**  
Les règles détaillées (retours, remises, taxes, commandes en ligne, plusieurs entrepôts, devise et facturation) devront être validées avec le propriétaire métier avant le développement de production.
