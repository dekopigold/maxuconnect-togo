# MaxuConnect au Togo

Fiche d'idée du 24/11/2026. Rien n'est lancé.

## Le point de départ

MaxuConnect (maxuconnect.com) est un service sénégalais qui s'installe par-dessus WhatsApp Business. Le commerçant connecte son numéro, choisit son secteur, et l'application change ses écrans en conséquence.

| Secteur | Ce que l'outil gère |
|---|---|
| Restaurant, boutique, pharmacie | commandes reçues et suivies depuis les conversations |
| Pressing | dépôts de linge et suivi |
| Immobilier | catalogue des biens |
| Cabinet médical | rendez-vous selon les disponibilités |
| Tous | plusieurs collaborateurs sur un seul numéro, et un mode automatique qui répond puis rend la main |

Il y a une semaine d'essai gratuite et quatre vitrines par métier (boutiques, immobilier, restaurants, auto). Leur site n'a pas été ouvert : leurs prix, et la disponibilité du service au Togo, ne sont pas connus.

## Pourquoi ça peut marcher à Lomé

Les commerçants vendent déjà par WhatsApp, et les commandes se perdent dans les conversations. La base technique existe : ASSIMETO et CimentStock tournent avec un abonnement Flooz/T-Money sur Cloudflare Workers et D1.

## Voie A : utiliser ou revendre MaxuConnect

Écrire à l'équipe pour savoir :
- si le service fonctionne au Togo ;
- s'il existe un programme de revente ou de partenariat ;
- comment un client togolais pourrait payer (Flooz et T-Money ne sont sans doute pas prévus).

## Voie B : construire une version adaptée à Lomé

1. **WhatsApp** : l'API officielle WhatsApp Business Platform (Cloud API) de Meta. Il faut un compte Meta Business vérifié et un numéro dédié, qui ne doit pas rester dans l'application WhatsApp normale. Un intermédiaire (360dialog, Twilio) simplifie la mise en route mais coûte plus cher.
2. **Serveur** : un Worker Cloudflare reçoit les messages (webhook) et les range dans D1.
3. **Interface** : une PWA avec la liste des conversations, les commandes ou rendez-vous tirés des messages, et l'attribution à un collaborateur.
4. **Mode automatique** : un modèle d'IA répond à partir du catalogue et des horaires du client, et passe la main à un humain quand il n'est pas sûr.
5. **Un seul secteur au départ** : commerces ou restaurants, les plus simples à vendre.
6. **Abonnement** mensuel payé par Flooz ou T-Money, avec une semaine d'essai.

## À vérifier avant de promettre quoi que ce soit

- La grille de prix de Meta pour le Togo : les messages envoyés par l'entreprise hors de la fenêtre de 24 h sont facturés. Elle doit entrer dans le prix de l'abonnement.
- Le coût de l'API d'IA pour le mode automatique : prévoir un plafond de réponses par abonnement.
- Le délai de vérification de l'entreprise chez Meta : à lancer en premier.

## Suite envisagée

Sonder MaxuConnect (voie A) et prototyper en parallèle un seul secteur avec un outil maison (voie B). Si des commerçants de Lomé paient, étendre aux autres métiers.

## Maquette (étape 3 du plan)

Dossier `maquette/` : une PWA sans installation ni compte Meta. Elle simule le WhatsApp du client à côté de l'écran du gérant. Les données restent dans le navigateur.

```
python -m http.server 5183 --directory maquette
```

Puis ouvrir http://localhost:5183. Sur téléphone, le simulateur du client est l'onglet « Client ».

Ce que la maquette montre : dépôt avec ticket et acompte, statuts, message « prêt » envoyé au client, réponses automatiques par règles (tarifs, horaires, adresse, état du linge), passage à un employé quand la question est inconnue, deux employés sur un même numéro, recette du jour par moyen de paiement. Les réponses automatiques sont des règles fixes : l'IA viendra à l'étape 6.
