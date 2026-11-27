# Cahier des charges — Logiciel de stock et facturation hors ligne

**Document à transmettre à Claude ou à un développeur**  
Version : adaptée à Windows 10, au français, à l’arabe et au dinar algérien  
Nom provisoire du logiciel : à choisir

---

## 1. Message au développeur

Je souhaite développer une application compatible avec Windows 10 pour la gestion de stock, la facturation et le suivi des clients, destinée aux commerçants, grossistes et distributeurs en Algérie. Elle doit aussi convenir à une petite entreprise qui fabrique des pièces et souhaite enregistrer simplement les pièces terminées dans son stock.

Je prends les fonctionnalités présentées sur le site Flux Stock comme référence. Je veux mon propre logiciel, avec mon propre nom et ma propre identité visuelle. Le texte fourni sur le site décrit certaines fonctions sans préciser toutes leurs règles : les détails ci-dessous sont donc des **choix proposés pour mon projet**, et non des affirmations sur le fonctionnement interne de Flux Stock.

Je veux une application **simple à utiliser**, même par une personne qui n'a pas de compétences informatiques. L'utilisateur doit pouvoir gérer ses produits, vendre, imprimer une facture et savoir ce que ses clients lui doivent.

Le projet comprend l'application de gestion elle-même. Un site public de vente du logiciel peut être développé séparément : il ne fait pas partie de cette fiche.

---

## 2. Objectif général et périmètre

Le logiciel doit permettre de :

1. Créer une fiche pour chaque produit ou pièce.
2. Connaître la quantité disponible et sa valeur estimée.
3. Ajouter des produits achetés ou des pièces produites.
4. Créer des devis, des factures et des bons de livraison.
5. Enregistrer les ventes et les achats.
6. Gérer les clients et les fournisseurs.
7. Enregistrer les paiements complets ou partiels.
8. Suivre les montants dus par chaque client et les échéances.
9. Consulter le chiffre d'affaires, les encaissements et la marge brute estimée.
10. Imprimer des documents et sauvegarder les données.

**Public visé :** commerces de gros, distributeurs et petits fabricants de pièces.  
**Devise unique :** dinar algérien (code DZD), affiché en DA ou DZD selon le réglage. Tous les prix, factures, paiements et rapports utilisent cette devise.  
**Langues :** français et arabe.  
**Connexion :** utilisation quotidienne entièrement hors ligne.  
**Installation :** application sur un seul PC Windows 10 par licence, selon le modèle proposé ci-dessous.

La première version doit rester simple : il ne s'agit pas d'une caisse de supermarché ni d'un ERP industriel. Le lecteur de code-barres, la fabrication avancée, les achats en ligne, les SMS, les intégrations bancaires et le multi-magasin ne sont pas nécessaires dans la première version.

---

## 3. Interface et navigation

### 3.1 Principes

- Interface claire, moderne, sobre et lisible sur un écran d'ordinateur classique.
- Menu latéral avec des noms simples et des icônes compréhensibles.
- Tableaux avec recherche rapide, filtres, tri et pagination si nécessaire.
- Boutons visibles : **Ajouter**, **Modifier**, **Enregistrer**, **Imprimer** et **Exporter**.
- Textes d'erreur clairs, sans messages techniques.
- Demande de confirmation avant une opération importante, comme l'annulation d'une facture ou la restauration d'une sauvegarde.
- Affichage correct sur des écrans de petite taille, sans obliger à installer une application mobile.
- Les couleurs, le nom et le logo du logiciel doivent être modifiables.

### 3.2 Menu proposé

1. Tableau de bord
2. Produits et stock
3. Clients
4. Fournisseurs
5. Ventes et devis
6. Achats
7. Créances et paiements
8. Rapports
9. Paramètres

L'application doit permettre de passer du français à l'arabe et de l'arabe au français sans perdre de données. La direction de l'interface arabe doit être de droite à gauche. Les documents imprimés doivent pouvoir être choisis en français ou en arabe. Le changement de langue ne modifie ni la devise DZD ni les données enregistrées.

---

## 4. Tableau de bord

À l'ouverture, afficher une vue d'ensemble avec une période sélectionnable : aujourd'hui, semaine, mois, année ou dates personnalisées.

### Indicateurs principaux

- Chiffre d'affaires des ventes confirmées, hors taxes, après remises et avoirs de la période.
- Montant effectivement encaissé pendant la période.
- Créances clients encore à encaisser à la date consultée.
- Nombre de factures confirmées.
- Marge brute estimée sur les ventes de la période.
- Nombre de produits sous leur seuil de stock.
- Progression vers un objectif mensuel de chiffre d'affaires défini par le propriétaire.

### Sections d'analyse proposées

1. **Ventes :** chiffre d'affaires, évolution et nombre de factures.
2. **Encaissements :** paiements reçus et répartition par mode de paiement.
3. **Stock :** valeur estimée, ruptures et produits à commander.
4. **Marge :** marge brute estimée par produit et sur la période.
5. **Clients :** créances en retard et meilleurs clients selon le chiffre d'affaires.

Un encaissement n'est pas forcément une vente du jour : une facture créée en novembre peut être payée en décembre. Les deux indicateurs doivent donc utiliser leurs propres dates.

### Exemple

Une facture de **10 000 DA** est créée aujourd'hui. Le client paie **4 000 DA** immédiatement et paiera le reste plus tard :

- Vente enregistrée : 10 000 DA, en supposant zéro taxe pour cet exemple.
- Encaissement du jour : 4 000 DA.
- Montant restant dû : 6 000 DA.

Les marges sont masquées pour un employé si le propriétaire a désactivé ce droit.

---

## 5. Gestion des produits et des pièces

### 5.1 Fiche produit

Pour chaque produit, enregistrer :

- Référence unique et nom du produit.
- Catégorie et description facultatives.
- Unité de vente : pièce par défaut ; d'autres unités peuvent être ajoutées si nécessaire.
- Prix d'achat ou coût unitaire estimé hors taxes.
- Prix de vente hors taxes pour chaque catégorie de clients.
- Quantité initiale et seuil minimum d'alerte.
- Taux de TVA applicable, configurable.
- Fournisseur principal facultatif.
- État : actif ou archivé.

Le commerçant peut rechercher un produit par son nom ou sa référence, consulter son historique, modifier ses informations ou l'archiver. Une fiche déjà utilisée dans des documents ne doit pas être supprimée avec son historique.

### 5.2 Vue de la liste

Afficher au minimum : référence, nom, catégorie, quantité disponible, seuil, prix d'achat, prix de vente, marge estimée et état du stock. Les données sensibles suivent les droits de l'utilisateur.

### 5.3 Prix d'achat et marge

La marge brute estimée correspond au prix de vente hors taxes après remise, moins le coût de stock attribué au produit vendu. Elle ne représente pas le bénéfice net : le logiciel ne déduit pas automatiquement les salaires, le loyer ou les autres charges.

**Exemple :** une pièce coûte 500 DA HT et est vendue 1 000 DA HT. Pour 4 pièces vendues sans remise, la marge brute estimée est de **2 000 DA HT**.

---

## 6. Gestion du stock

### 6.1 Quantités et mouvements

Chaque mouvement doit indiquer le produit, la quantité, le type de mouvement, la date, l'utilisateur, la référence du document lié et, si nécessaire, un commentaire.

Types de mouvements :

- Entrée initiale de stock.
- Entrée après confirmation d'un achat.
- Entrée manuelle de pièces terminées après production.
- Sortie après confirmation d'une facture de vente.
- Entrée après retour client validé.
- Sortie après retour fournisseur validé.
- Ajustement d'inventaire, avec motif obligatoire.

Une opération commerciale et son mouvement de stock doivent être enregistrés ensemble. Si une étape échoue, aucune partie de l'opération ne doit rester enregistrée seule.

### 6.2 Règles

- Une facture ou un achat en brouillon ne modifie pas le stock.
- Une facture de vente confirmée diminue le stock **une seule fois**.
- Un bon de livraison généré depuis cette facture ne diminue pas le stock une deuxième fois.
- La vente d'une quantité supérieure au stock disponible est bloquée par défaut. Le propriétaire peut autoriser une exception dans les paramètres ; l'action doit être enregistrée dans le journal.
- Une alerte apparaît lorsque la quantité est inférieure ou égale au seuil défini.
- La quantité du produit et la liste de ses mouvements sont consultables à tout moment.

### 6.3 Inventaire physique

L'utilisateur doit pouvoir indiquer la quantité réellement comptée, voir l'écart avec le logiciel et valider un ajustement avec un motif. L'ancien mouvement et le nouveau stock restent traçables.

### 6.4 Valorisation

Utiliser un coût moyen pondéré mobile : le stock initial et chaque entrée précisent un coût unitaire ; le coût moyen est recalculé lors des entrées. Lors d'une vente, enregistrer le coût unitaire utilisé au moment de la confirmation pour conserver une marge historique stable. Un retour client utilise le coût enregistré sur la vente d'origine. Documenter le traitement des ajustements et des retours fournisseurs et tester les cas de stock nul ou de quantité insuffisante.

### Exemple

- Stock initial : 100 pièces.
- Vente confirmée : 20 pièces.
- Stock restant : **80 pièces**.
- Production enregistrée : 50 pièces.
- Nouveau stock : **130 pièces**.

### 6.5 Production simple

La première version ne doit pas gérer les machines, les ouvriers, les ordres de fabrication ou les nomenclatures de composants. Elle doit seulement permettre d'enregistrer une entrée « pièces produites » avec : produit, quantité, date, coût unitaire estimé et commentaire éventuel.

---

## 7. Clients

### 7.1 Fiche client

- Nom ou raison sociale.
- Téléphone, adresse et e-mail facultatifs.
- Identifiants administratifs ou fiscaux facultatifs et configurables selon les besoins.
- Catégorie de prix : détail, demi-gros, gros ou autre catégorie créée par le propriétaire.
- Plafond de crédit et délai de paiement, si utilisés.
- Remise ou prix particulier si nécessaire.
- Notes et statut actif ou archivé.

### 7.2 Historique client

Depuis la fiche d'un client, consulter :

- Ses devis et factures.
- Ses paiements et avoirs.
- Le montant total encore dû et les factures échues.
- Le relevé de compte imprimable pour une période.

Pour un client ayant déjà des documents, utiliser l'archivage au lieu d'une suppression qui casserait l'historique.

---

## 8. Fournisseurs et achats

### 8.1 Fiche fournisseur

Raison sociale, téléphone, adresse, e-mail facultatif, identifiants administratifs facultatifs, notes et état actif ou archivé.

### 8.2 Enregistrement d'un achat

1. Sélectionner le fournisseur et la date.
2. Ajouter les produits, quantités, prix d'achat HT et taux de taxe applicables.
3. Vérifier le total et enregistrer un brouillon.
4. Confirmer la réception : le stock augmente et le document devient traçable.
5. Enregistrer, si nécessaire, un ou plusieurs paiements au fournisseur et le reste à payer.

Prévoir la consultation des achats par fournisseur et par période, ainsi qu'un retour fournisseur lié à l'achat d'origine. Le retour confirmé ajuste le stock une seule fois et enregistre l'avoir ou le montant à récupérer, selon le cas.

Les documents d'achat et leurs paiements doivent conserver les montants validés à l'époque, même si les prix changent ensuite.

---

## 9. Ventes, devis, factures et livraison

### 9.1 Créer un devis

- Sélectionner un client ou en créer un.
- Ajouter les produits, les quantités, les prix et les remises autorisées.
- Afficher les montants HT, taxes éventuelles et total.
- Enregistrer, imprimer ou exporter le devis en PDF.
- Un devis ne modifie pas le stock et ne crée pas de créance.
- Convertir le devis en facture en conservant le lien entre les documents. Une conversion déjà effectuée ne doit pas créer une deuxième facture par erreur.

### 9.2 Créer une facture de vente

1. Sélectionner le client et la date.
2. Ajouter les produits et les quantités.
3. Appliquer le prix correspondant au client et, si applicable, la remise par quantité.
4. Afficher sous-total HT, remises, TVA, timbre si applicable et total à payer.
5. Vérifier les quantités et le plafond de crédit.
6. Enregistrer en brouillon ou confirmer la facture.
7. À la confirmation : numéroter le document, créer les mouvements de stock et enregistrer le montant dû.
8. Ajouter un paiement immédiat ou laisser une partie ou la totalité à payer plus tard.
9. Imprimer ou exporter en PDF.

**Statuts proposés :** brouillon, confirmée, partiellement payée, payée et annulée ou corrigée selon la procédure retenue.

### 9.3 Numérotation et corrections

- Prévoir une numérotation paramétrable et unique pour chaque type de document.
- Un document confirmé ne doit pas être supprimé silencieusement ou modifié sans trace.
- Corriger une vente confirmée par une procédure d'annulation ou d'avoir liée à la facture d'origine, avec motif et historique ; adapter cette procédure après vérification des obligations locales.
- Une correction ne doit pas rendre possible un double remboursement ou une double remise en stock.

### 9.4 Bons de livraison

Dans la première version, générer un bon de livraison à partir d'une facture confirmée, avec client, date, produits et quantités. Il est imprimable sans prix si souhaité. Le bon ne crée aucun mouvement de stock supplémentaire.

La création d'un bon de livraison avant la facture ou la gestion de livraisons partielles sont des extensions à définir séparément.

### 9.5 Avoirs et retours clients

Un retour doit être relié à une facture et à ses lignes. Il peut être partiel. L'utilisateur choisit si les pièces retournées sont remises dans le stock, par exemple si elles sont en bon état. Le logiciel vérifie que la quantité retournée ne dépasse pas la quantité vendue non encore retournée.

L'avoir réduit le montant restant dû ; si la facture est déjà payée, le propriétaire enregistre séparément le remboursement ou le crédit client. Afficher clairement l'opération choisie et conserver l'historique.

---

## 10. Prix par catégorie et remises

Le propriétaire peut créer des catégories comme **détail**, **demi-gros**, **gros** ou **VIP**, puis affecter chaque client à l'une de ces catégories.

Chaque produit peut avoir un prix par catégorie. Prévoir aussi :

- Un prix particulier pour un client et un produit.
- Des remises par quantité, définies par le propriétaire.
- Un historique des prix appliqués sur les factures déjà confirmées.

### Règle de priorité proposée

1. Utiliser le prix particulier du client s'il existe ; sinon, utiliser le prix de sa catégorie.
2. Appliquer ensuite une remise par quantité si elle est activée pour ce produit et ce client.
3. Afficher clairement toute remise et le prix final avant confirmation.
4. Autoriser les modifications manuelles de prix seulement aux rôles disposant du droit correspondant.

### Exemple

Pour une pièce, le prix est de **1 000 DA** en détail et **800 DA** en gros. Un client classé « gros » voit le prix de **800 DA**. S'il possède un prix particulier de **750 DA**, ce prix particulier est utilisé ; une éventuelle remise par quantité est ensuite appliquée uniquement si elle est activée.

---

## 11. Paiements, créances et recouvrement

### 11.1 Paiements clients

Pouvoir enregistrer sur chaque facture : date, montant, mode de paiement, référence facultative et commentaire. Prévoir notamment espèces, virement, carte et autre moyen configurable. Plusieurs paiements partiels peuvent être affectés à une facture.

Afficher : total de la facture, montant payé et montant restant. Une même somme ne doit jamais être affectée deux fois. La correction d'un paiement doit être tracée.

### 11.2 Suivi des créances

Pour chaque client :

- Montant total restant dû.
- Factures non payées et dates d'échéance.
- Paiements déjà reçus.
- Retards de paiement.
- Relevé de compte imprimable.

### 11.3 Balance âgée

Afficher séparément les factures non échues puis les montants en retard : **1–30 jours, 31–60 jours, 61–90 jours et plus de 90 jours**, selon la date d'échéance. Les avoirs et paiements associés doivent être pris en compte ; afficher séparément les éventuels crédits clients non utilisés.

### 11.4 Plafond de crédit

Le propriétaire peut fixer un plafond et un délai de paiement par client. Si une nouvelle facture à crédit dépasse le plafond, le logiciel affiche un avertissement ; selon le paramétrage, il bloque la confirmation ou exige l'autorisation du propriétaire. La vérification tient compte du montant qui resterait réellement dû après le paiement immédiat saisi.

---

## 12. TVA, droit de timbre et documents

Les taux de TVA, les mentions, les conditions d'application et le calcul du droit de timbre doivent être **configurables**. Le logiciel doit afficher distinctement le HT, les remises, la TVA, le timbre éventuellement applicable et le total. Les montants validés sont conservés dans chaque facture, même si les paramètres changent plus tard.

Ne pas inventer des taux ou règles fiscales. Faire vérifier les mentions obligatoires, les calculs, les arrondis, les conditions d'application du timbre et les procédures d'avoir ou d'annulation par un professionnel compétent en Algérie avant utilisation réelle. Ne pas présenter le logiciel comme « conforme » tant que cette vérification n'est pas faite.

### Impression et export

- Factures, devis, avoirs, bons de livraison et relevés en A4 ou A5.
- Tickets thermiques 80 mm et 58 mm lorsque l'imprimante compatible est correctement installée sous Windows.
- Aperçu avant impression et export PDF.
- Logo, coordonnées de l'entreprise et champs fiscaux paramétrables.
- Choix du français ou de l'arabe sur le document, avec affichage correct de l'arabe, des chiffres et de la devise DZD ou DA.
- Date au format configurable, par défaut JJ/MM/AAAA.

Les tickets ne remplacent pas nécessairement une facture complète : les documents et mentions à fournir doivent être vérifiés selon l'usage.

---

## 13. Rapports et exports

Filtres par période et, selon le rapport, par client, fournisseur ou produit.

Rapports souhaités :

- Ventes et chiffre d'affaires.
- Encaissements par période et moyen de paiement.
- Factures impayées ou en retard.
- Achats et paiements fournisseurs.
- Stock actuel, produits en rupture et valeur estimée.
- Historique des mouvements d'un produit.
- Produits les plus vendus et principaux clients.
- Marge brute estimée par vente ou produit.

Exporter les produits et les rapports en CSV, et les documents en PDF. Prévoir l'import de produits par CSV avec un modèle téléchargeable, aperçu avant import, validation des champs, gestion claire des doublons et rapport d'erreurs. L'import doit gérer les caractères arabes en UTF-8 et ne pas écraser les données sans choix explicite.

---

## 14. Utilisateurs, sécurité et données

### 14.1 Rôles

**Propriétaire :** accès complet, paramètres, utilisateurs, prix d'achat, marges, sauvegardes et licence.

**Employé :** accès aux opérations autorisées par le propriétaire, par exemple produits, clients et ventes. Les coûts et marges peuvent être masqués. Les actions sensibles, comme la modification des prix ou l'annulation d'une vente, nécessitent une autorisation adaptée.

Chaque utilisateur possède un compte local et un mot de passe. Les mots de passe ne doivent pas être stockés en clair. La première installation permet au propriétaire de créer son accès.

### 14.2 Journal d'activité

Enregistrer les opérations importantes : connexion, création ou modification d'une fiche, confirmation ou correction d'un document, ajustement de stock, paiement, changement des paramètres et restauration. Chaque entrée précise l'utilisateur, la date et le type d'action.

### 14.3 Protection

La base doit être chiffrée au repos avec une solution reconnue et compatible avec les Windows ciblés. Les secrets ne doivent pas être écrits en clair dans le code source ou dans un fichier facilement accessible. Documenter la gestion des clés, la récupération autorisée et le transfert des sauvegardes vers un nouveau PC.

Le masquage des marges dans l'interface ne doit pas être présenté comme une protection absolue contre une personne qui contrôle complètement l'ordinateur. Le chiffrement protège les données selon la façon dont les clés et les accès sont gérés.

---

## 15. Sauvegardes et récupération

### Fonctions demandées

- Sauvegarde manuelle à tout moment.
- Sauvegardes automatiques quotidiennes, hebdomadaires ou mensuelles selon le choix du propriétaire.
- Destination choisie : disque local, autre disque ou clé USB.
- Possibilité de conserver plusieurs versions et de limiter leur nombre.
- Sauvegarde cohérente de la base et des informations nécessaires à la restauration.
- Protection des sauvegardes par chiffrement et mot de passe de récupération.
- Fonction de restauration avec avertissement et sauvegarde préalable de la base actuelle.
- Test de restauration sur le même PC et sur un autre PC compatible.

Une sauvegarde planifiée ne peut s'exécuter que si les conditions nécessaires sont réunies : PC allumé, destination disponible et service ou application configuré. Si elle a été manquée, informer le propriétaire et proposer de la lancer à la prochaine ouverture. Conseiller une copie sur un support séparé : une sauvegarde sur le même disque ne protège pas contre la perte de ce disque.

Si le mot de passe de récupération est perdu, expliquer clairement la limite de récupération. Une désinstallation ne doit jamais supprimer silencieusement la base et les sauvegardes.

---

## 16. Licence et installation hors ligne

Cette section propose un modèle proche de l'offre commerciale décrite. Si le logiciel est destiné uniquement à un usage personnel, ce module peut être désactivé.

### 16.1 Essai

- Essai gratuit de 7 jours sur le PC, avec les fonctionnalités activées.
- Aucun compte et aucune connexion Internet nécessaires.
- Les données créées pendant l'essai sont conservées après activation.
- Après la fin de l'essai, empêcher les nouvelles opérations commerciales mais conserver la consultation, l'export et la sauvegarde des données.

### 16.2 Activation proposée

- Une licence perpétuelle pour un PC, sans abonnement.
- Installation et activation possibles par fichier fourni sur clé USB ; la remise du fichier par un autre moyen reste possible.
- Après activation, fonctionnement sans Internet et sans obligation de laisser la clé USB branchée.
- La licence contient un identifiant, la version ou les droits concernés et l'identifiant de la machine. Elle est signée par le vendeur et vérifiée localement par l'application.
- L'outil de génération des licences et sa clé privée restent séparés de l'application distribuée aux clients.
- Prévoir une procédure documentée de réactivation ou de transfert lorsque le client change de PC, y compris par échange de fichier hors ligne.
- Une mise à jour ne doit pas supprimer la licence ou les données.

La durée de l'essai repose sur l'horloge locale : une application totalement hors ligne ne peut pas garantir une protection parfaite contre les changements d'heure ou les réinstallations. Prévoir un avertissement clair en cas d'anomalie, sans supprimer ni rendre irrécupérables les données du client.

### 16.3 Livraison

L'installateur doit inclure les dépendances nécessaires à une installation hors ligne, ou les fournir sur le même support avec une procédure claire. Prévoir un guide d'installation, d'activation, de sauvegarde et de mise à jour.

---

## 17. Choix techniques et contraintes de fonctionnement

### Proposition de départ

- Application Windows native en **C# et WinForms avec .NET Framework 4.8**, à confirmer après un prototype de compatibilité.
- Base locale **SQLite avec une solution de chiffrement compatible**, par exemple SQLCipher si son pilote, ses dépendances natives et sa licence conviennent au projet.
- Une base par installation ; aucun serveur cloud ni abonnement technique obligatoire pour utiliser le logiciel.
- Gestion des montants en unités entières de centimes ou avec des décimaux exacts, jamais avec des flottants binaires pour les calculs financiers. Règles d'arrondi documentées.
- Installation et utilisation en français et en arabe ; tous les prix et montants sont en dinars algériens (DZD) ; impressions PDF et papier disponibles hors ligne.

### Compatibilité Windows 10

Le système cible demandé est **Windows 10**. Prévoir un installateur et des dépendances compatibles avec les versions 32 et 64 bits, puis vérifier leur fonctionnement sur les deux architectures. L'application doit s'installer et fonctionner sans connexion Internet.

Tester sur Windows 10 le lancement du logiciel, la base chiffrée, les sauvegardes, la saisie et l'impression en français et en arabe, ainsi que l'affichage des montants en dinars algériens. Définir la mémoire et l'espace disque minimaux à partir de tests réels.

Référence technique : https://learn.microsoft.com/dotnet/framework/get-started/system-requirements

### Données et fiabilité

- Architecture simple séparant interface, règles métier et accès aux données.
- Opérations de vente, paiement, retour et stock réalisées dans des transactions fiables.
- Utiliser des requêtes paramétrées, valider les données saisies et limiter les droits de modification.
- Prévoir une migration de base pour chaque mise à jour et une sauvegarde avant migration.
- Ne transmettre aucune donnée commerciale vers Internet sans fonction explicite et accord de l'utilisateur.
- Vérifier les licences et possibilités de redistribution des bibliothèques et dépendances utilisées.

---

## 18. Parcours complet à tester

### Scénario 1 — Achat, vente et paiement

1. Créer le produit « Pièce A », coût 500 DA HT, prix de vente 1 000 DA HT et stock initial de 100 pièces.
2. Créer le client « Client A » avec un délai de paiement.
3. Créer une facture pour 10 pièces, sans taxe ni remise dans ce test : **10 000 DA**.
4. Confirmer la facture : le stock passe de 100 à **90 pièces**.
5. Enregistrer un paiement de **4 000 DA** : il reste **6 000 DA** à payer.
6. Imprimer la facture et son bon de livraison : le stock reste **90 pièces**.
7. Enregistrer le paiement du solde : la facture devient payée.
8. Vérifier que la marge brute estimée sur cette vente est de **5 000 DA HT**.

### Scénario 2 — Devis et retour

1. Créer un devis : le stock ne change pas.
2. Convertir le devis en facture et confirmer la facture : le stock baisse une seule fois.
3. Retourner une partie des pièces et créer l'avoir correspondant.
4. Vérifier le stock, le reste dû et l'historique sans double correction.

### Scénario 3 — Sauvegarde et changement de PC

1. Créer des produits, des ventes et des clients.
2. Effectuer une sauvegarde protégée sur clé USB.
3. Restaurer la sauvegarde sur un autre PC compatible.
4. Vérifier les données, les documents, les montants et les accès.
5. Effectuer la procédure de transfert de licence si le module de licence est activé.

### Scénario 4 — Fonctionnement hors ligne

1. Sur un PC Windows 10, déconnecter complètement Internet.
2. Installer l'application avec les dépendances fournies.
3. Créer une vente et imprimer une facture.
4. Fermer et rouvrir l'application : toutes les données sont toujours présentes.
5. Tester l'activation et la restauration sans connexion réseau.

### Scénario 5 — Arabe et impression

1. Passer l'interface en arabe et vérifier l'orientation droite à gauche.
2. Créer un client et un produit avec des noms arabes.
3. Produire une facture PDF en arabe et vérifier l'ordre des caractères, les chiffres et les montants.
4. Générer aussi la facture en français et vérifier que les montants restent en DZD ou DA.
5. Répéter avec une imprimante A4 et, si disponible, une imprimante thermique compatible.

---

## 19. Livrables attendus

1. Le **code source complet et modifiable**, avec les ressources nécessaires.
2. Un projet organisé, avec explications pour le compiler.
3. Un installateur compatible Windows 10, utilisable hors ligne, et la liste de ses dépendances.
4. La base de données et la documentation de son schéma.
5. Une notice utilisateur simple : produits, ventes, paiements, sauvegardes et restauration.
6. Une notice technique : installation, mises à jour, migration et dépannage.
7. Si le module est activé, la documentation et l'outil séparé pour créer et transférer les licences.
8. Un jeu de données de démonstration séparé des données réelles.
9. La liste des composants tiers et de leurs licences.
10. Les résultats des scénarios de test, en précisant les systèmes et imprimantes réellement utilisés.

---

## 20. Ordre de développement demandé

**Étape 1 — Prototype technique :** vérifier la compatibilité Windows 10, l'installation hors ligne, la base chiffrée, l'interface en français et en arabe, l'impression bilingue et les montants en DZD.

**Étape 2 — Version de base utilisable :** produits, stock, clients, fournisseurs, achats, factures, paiements, impression et sauvegarde/restauration.

**Étape 3 — Gestion commerciale :** devis, bons de livraison, avoirs, suivi des créances, prix par client, remises et rapports.

**Étape 4 — Finitions :** tableau de bord complet, interface bilingue finalisée, rôles détaillés, journal, import/export, licence et installation finale.

Avant de commencer chaque étape, expliquer les choix importants, les hypothèses et les limites. Développer des fonctions réelles et vérifiables, sans boutons factices ni données fictives présentées comme définitives. En cas d'ambiguïté fiscale ou commerciale, rendre le comportement configurable et signaler le point à valider.

---

## 21. Points à confirmer avant la version finale

- Nom, logo et couleurs du logiciel.
- Utilisation personnelle uniquement ou commercialisation auprès de plusieurs clients.
- Architecture et configuration du PC Windows 10 du client : 32 ou 64 bits, mémoire et espace disque disponibles.
- Utilisation d'une seule entreprise et d'un seul dépôt par installation, comme proposé dans cette fiche.
- Besoin éventuel de plusieurs PC en réseau local : ce point n'est pas inclus dans la version proposée.
- Mentions fiscales, modalités de TVA et de timbre, avec validation pour le cas réel.
- Choix du fonctionnement des avoirs, des remboursements et du dépassement de crédit.
- Besoin éventuel d'un bon de livraison avant facture ou de livraisons partielles.
- Durée de l'essai et conditions de transfert de la licence si le logiciel est commercialisé.
