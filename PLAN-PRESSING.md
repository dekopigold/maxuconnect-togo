# Plan du prototype : voie B, secteur pressing

Décidé le 24/11/2026 : Pierre construit sa propre version et commence par les pressings.

## Ce que le pressing fait aujourd'hui (à confirmer sur place)

Le client dépose son linge, le gérant note les articles sur un carnet ou un ticket, puis rappelle ou écrit sur WhatsApp quand c'est prêt. Les pertes viennent de là : ticket égaré, client qui demande « c'est prêt ? » trois fois, linge oublié.

## Ce que l'outil doit faire (première version)

1. **Dépôt** : créer un ticket avec numéro, nom et téléphone du client, liste des articles, prix, acompte, date de retrait promise.
2. **Suivi** : quatre statuts, *déposé, en cours, prêt, retiré*.
3. **Message automatique** : quand le statut passe à *prêt*, le client reçoit un message WhatsApp avec le numéro de ticket et le montant restant.
4. **Réponses automatiques** : tarifs, horaires, adresse, et « mon linge est-il prêt ? » (le client donne son numéro de ticket ou on le retrouve par son téléphone). Quand l'outil ne sait pas, il passe la main à un humain.
5. **Plusieurs collaborateurs** sur un seul numéro WhatsApp, avec le nom de celui qui a répondu.
6. **Tableau du jour** : linge à rendre aujourd'hui, retards, recette encaissée (Flooz, T-Money, espèces notés à la main au départ).

Hors première version : paiement en ligne intégré, livraison à domicile, plusieurs boutiques, facturation.

## Architecture

- PWA pour le gérant et les employés.
- Worker Cloudflare : webhook WhatsApp, API, envoi des messages.
- Base D1 : pressings, utilisateurs, clients, dépôts, articles, tarifs, messages.
- WhatsApp Business Platform (Cloud API) de Meta.
- Modèle d'IA pour les réponses automatiques, avec un plafond mensuel par pressing.

## Étapes

| # | Étape | Qui | Besoin de Meta ? |
|---|---|---|---|
| 1 | Parler à 2 ou 3 pressings de Lomé : carnet actuel, tarifs types, ce qui les gêne | Pierre | non |
| 2 | Lancer en parallèle la vérification de l'entreprise chez Meta et le choix du numéro dédié | Pierre | oui (délai) |
| 3 | Maquette PWA avec un WhatsApp simulé : dépôt, statuts, messages | Claude | non |
| 4 | Montrer la maquette aux pressings, ajuster | Pierre | non |
| 5 | Brancher la vraie API WhatsApp | Claude | oui |
| 6 | Réponses automatiques avec IA et passage de main | Claude | oui |
| 7 | Abonnement Flooz / T-Money, essai d'une semaine | Claude | non |

Les étapes 3 et 4 se font sans compte Meta : on peut avancer pendant l'attente de la vérification.

## Points à vérifier

- Les modèles de message (« votre linge est prêt ») doivent être approuvés par Meta, et chaque envoi hors fenêtre de 24 h est facturé. Je n'ai pas la grille de prix pour le Togo.
- Prix de l'abonnement à fixer après étape 1, en tenant compte du coût des messages et de l'IA.
- Nom du produit à choisir (pas MaxuConnect).
