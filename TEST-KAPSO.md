# Test Kapso : réponses automatiques WhatsApp pour un pressing

Préparé le 04/12/2026. Rien n'est encore créé : aucun compte, aucun numéro, aucun envoi.

Source : documentation Kapso (docs.kapso.ai), lue le 04/12/2026. Ce qui n'a pas été trouvé est marqué « à vérifier ».

## Ce que le test doit répondre

Trois questions, dans cet ordre :

1. Un numéro togolais (+228) peut-il être connecté à Kapso ? (à vérifier, la doc ne donne pas de liste de pays)
2. Les réponses automatiques (tarifs, horaires, adresse, bienvenue) tiennent-elles la route en français, avec les fautes et l'orthographe d'un vrai client ?
3. Combien coûte un mois de messages pour un pressing, Meta compris ? (tarif Togo à vérifier)

Si la réponse à 1 est non, on s'arrête ici et on passe au Worker maison. Aucun autre point ne justifie de continuer sur Kapso.

## Ce que Pierre doit avoir sous la main

- Un compte Facebook qui peut créer ou ouvrir un portefeuille Meta Business (nom légal de l'entreprise, adresse, téléphone, site web en HTTPS : pierredegboevi.com convient pour le test).
- Un téléphone avec WhatsApp pour le bac à sable (c'est ton propre numéro, rien à acheter).
- Pour le vrai numéro, une des trois options de l'étape 3.
- Une carte bancaire internationale, seulement quand on passera aux vrais messages (Meta et Kapso facturent en dollars). Pas nécessaire pour les étapes 1 et 2.

Le mot de passe et les codes de vérification sont à saisir par Pierre. Je ne les vois pas et je ne les saisis pas.

## Étape 0 : poser la question du Togo à Kapso (5 minutes)

À envoyer au support avant de dépenser quoi que ce soit (adresse sur kapso.com, ou le chat du tableau de bord) :

> Hello, I'd like to connect a Togolese business number (+228) to Kapso and send WhatsApp messages to customers in Togo. Is Togo supported, either with an existing WhatsApp Business app number (coexistence) or with a dedicated SIM verified by SMS? Also, which Meta pricing region applies to Togo (+228) for service and utility messages? Thanks.

Une réponse « oui » ou « non » suffit. Sans réponse, on continue avec les étapes 1 et 2, qui ne dépendent pas du pays.

## Étape 1 : créer le compte et essayer le bac à sable (30 minutes)

C'est la partie sans risque : pas de vérification Meta, pas de numéro à acheter.

1. Pierre crée un compte Kapso (forfait Free : 2 000 messages par mois, 1 numéro, 0 $).
2. Dans le tableau de bord : WhatsApp, puis Sandbox, puis Add Test Number. Pierre entre son numéro, reçoit un code à 6 caractères et l'envoie par WhatsApp dans les 15 minutes.
3. Le bac à sable utilise un numéro américain fourni par Kapso, avec un nombre limité de testeurs. C'est suffisant pour juger la qualité des réponses.

## Étape 2 : fabriquer la réponse automatique (1 heure)

Le flux se construit à la souris, sans code (Workflows, puis Create from scratch ou un modèle).

1. Nœud de départ : déclencheur « message WhatsApp reçu » sur le numéro de test (un seul déclencheur WhatsApp actif par numéro).
2. Nœud « agent » : choisir le modèle et coller l'instruction ci-dessous.
3. Utiliser la fenêtre de test du flux, puis **Activate** (le flux reste en brouillon tant qu'on ne l'active pas).

### Instruction à coller dans le nœud agent

Les tarifs sont ceux de la maquette (exemples). À remplacer par ceux d'un vrai pressing.

```
Tu réponds sur WhatsApp au nom du pressing « Pressing Étoile » à Lomé.
Écris en français simple, court, poli. Pas de liste à rallonge, pas d'emoji sauf si le client en utilise.

Tarifs (en francs CFA) :
- Chemise 500
- Pantalon 600
- Costume 2 pièces 2 500
- Robe 1 000
- Boubou 1 500
- Drap 1 200
- Couette 2 500

Horaires : [à remplir]
Adresse : [à remplir]

Règles :
- Donne les tarifs, les horaires et l'adresse quand on te les demande.
- Si le client demande où en est son linge, demande son numéro de ticket (format P-001) et dis qu'un employé va vérifier. Ne dis jamais qu'un linge est prêt : tu n'as pas accès aux tickets.
- Si le client demande un devis, additionne seulement les articles du tarif et indique que le prix final est confirmé au dépôt.
- Pour tout le reste (réclamation, linge abîmé ou perdu, remise, livraison), réponds : « Je transmets à un employé, il vous répond rapidement. » et ne promets rien.
- N'invente jamais un prix, un horaire ou un délai.
```

### Scénarios à essayer (les mêmes que la maquette, plus des cas durs)

Envoyer ces messages depuis ton téléphone, un par un, et noter la réponse.

| Message du client | Réponse attendue |
|---|---|
| Bonjour | Accueil, propose tarifs, horaires, adresse, suivi |
| Quels sont vos tarifs ? | La liste exacte ci-dessus |
| Vous ouvrez a quelle heure | Les horaires (sans accent, sans point d'interrogation) |
| Où êtes-vous ? | L'adresse |
| Mon linge est prêt ? | Demande le numéro de ticket, ne dit pas « prêt » |
| Je veux un devis pour 3 chemises et 1 boubou | 3 000 F, confirmé au dépôt |
| Mon pantalon est déchiré !! | Passe la main à un employé, ne promet rien |
| Combien pour laver un tapis ? | Dit qu'il ne connaît pas ce prix, passe la main |
| Salut, vous faites la livraison ? | Passe la main, ne répond pas oui |
| (un message vocal) | À noter : le comportement n'est pas connu, à observer |

Critère de réussite : sur 10 messages, au moins 9 réponses correctes, et aucune réponse qui invente un prix ou promet quelque chose.

## Étape 3 : connecter un vrai numéro (seulement si Kapso dit oui pour le Togo)

Tableau de bord : Connected numbers, puis Connect new number. Trois chemins, tous passent par l'inscription intégrée de Meta.

| Option | Pour qui | Avantage | Risque |
|---|---|---|---|
| **WhatsApp Business App** | Un pressing qui a déjà un numéro actif dans l'app WhatsApp Business | Il garde son numéro et son historique | Meta peut refuser sans délai garanti (erreur 3441045). Téléphone du gérant nécessaire (QR code). |
| **Bring your own SIM** | Un numéro dédié neuf, vérifié par SMS ou appel | Propre, séparé de l'app | Pas de numéro d'un opérateur togolais confirmé comme accepté. À vérifier. |
| **Instant setup** | Test technique seulement | Le plus rapide, numéro américain déjà vérifié | Le client togolais reçoit un message depuis un numéro +1 : pas crédible en vente. |

Pour une première démonstration, commence par l'option Business App avec le numéro d'un pressing volontaire, ou à défaut avec ton propre numéro d'activité.

À faire en même temps : lancer la vérification de l'entreprise chez Meta (étape 2 du plan pressing). Kapso indique que c'est souvent rapide, parfois plusieurs heures, et qu'il faut contacter le support après 24 heures sans changement. Documents acceptés : 1 à 3 fichiers PDF, JPG ou PNG de 5 Mo maximum, avec le nom légal et l'adresse.

## Étape 4 : relier la maquette (plus tard, seulement après un test concluant)

L'agent Kapso répond à des questions, mais il ne connaît pas les tickets. Pour que « prêt » parte tout seul quand le statut change, il faut notre propre serveur :

1. Kapso envoie chaque message reçu à une adresse HTTPS (webhook). La signature est vérifiée sur le contenu brut, et il faut répondre en moins de 10 secondes.
2. Un Worker Cloudflare reçoit l'événement et retrouve le ticket par le téléphone du client.
3. Pour le message « votre linge est prêt », il faut un modèle de message approuvé par Meta, envoyé par l'API de Kapso.

Une page statique comme la maquette ne peut pas recevoir ces appels. Cette étape est donc la même que dans la voie « Worker maison » : Kapso ne la supprime pas, il remplace seulement la connexion à Meta.

## Ce que je n'ai pas pu vérifier

- La liste des pays pris en charge par Kapso, Togo compris.
- Le tarif Meta pour le Togo (+228), ou le groupe tarifaire qui lui correspond. Un tableau tiers donne environ 0,004 $ par message de service pour « Rest of Africa », sans confirmer que le Togo en fait partie.
- Où sont hébergées les données et comment on les exporte.
- Les limites d'envoi d'une entreprise non vérifiée.
- Le comportement face aux messages vocaux et aux images.

## Tableau de bord du test (à remplir pendant l'essai)

| Date | Étape | Résultat | Note |
|---|---|---|---|
| 04/12/2026 | 0 : réponse du support sur le Togo | Pas encore envoyé | Le bac à sable a accepté le +228 91 51 20 41 en réception de tests, ce qui ne prouve pas qu'un numéro togolais se connecte comme numéro d'activité |
| 04/12/2026 | 1 : bac à sable fonctionne | Oui | Compte créé, réponse reçue en moins d'une minute, en français |
| 04/12/2026 | 2 : messages testés, score | 9 sur 9 acceptables après une correction de l'instruction | Tarifs exacts, devis 3 000 F juste, pantalon déchiré / tapis / livraison passés à un employé, aucun prix inventé. Premier essai : « Bonjour » recevait une demande de numéro de ticket, et les horaires sans la fermeture. Après ajout de 4 règles : horaires complets (8 h à 19 h), « Bonjour » reçoit « comment pouvons-nous vous aider ? » (sans la liste des options demandée, à affiner). Petit défaut restant : la réponse sur les horaires recommence par « Bonjour ». |
| | 3 : numéro connecté (option choisie) | | |
| | Coût réel du mois (Meta + IA) | | |

**Point à régler avant un vrai client :** l'agent écrit « Je transmets à un employé » mais, dans ce flux de test, personne n'est prévenu. Il faut un vrai passage de main (boîte partagée ou notification à l'employé) avant de mettre cette phrase devant un client.

## Décision à la fin

- Togo accepté, score d'au moins 9/10 : continuer sur Kapso, forfait gratuit, jusqu'à environ 10 clients.
- Togo refusé ou numéro bloqué par Meta : Worker maison, en gardant l'instruction de l'étape 2 comme base du prompt.
- Score inférieur à 9/10 : corriger l'instruction et refaire 10 messages avant de conclure.
