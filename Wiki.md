# Project explained

🇫🇷 [Version française](Explication-du-projet) · 📊 [Interactive report](https://aishwaryamarkandu.github.io/credit-card-fraud-detection/)

This page answers three simple questions: what a false alarm costs, what the analysis is for, and who decides.

## Cost of a false alarm: no data, an assumption

The dataset contains no cost for a false alarm. For each payment it only gives the amount, the time, 28 anonymised pieces of information and the fraud / not fraud label.

- **Undetected fraud:** the cost is known, it is the amount of the payment.
- **False alarm:** the cost is an assumption. The starting value is €5, adjustable from €1 to €100 with the slider in the interactive report. It covers analyst time and customer annoyance.

## What the analysis is for

The analysis answers a management question: can a model spot fraud, and at what alert level should it be set to lose as little money as possible?

It tells us:

- whether the model is good enough to be useful: it catches about 3 frauds out of 4 (71 out of 95 on the test set);
- how many false alarms we must accept in return;
- that the right setting depends on the real cost of a check, which only the bank knows.

The model is the same in both cases below. Only the price of a check changes, and so does the alert level we accept.

| Cost of a false alarm | Frauds caught (out of 95) | False alarms |
| --- | --- | --- |
| €5 | 71 | 2 |
| €1 | 82 | 302 |

## Who decides, and who the analysis is for

In real life, the decision belongs to the bank (or a payment company), because only it knows the cost of a check and the alert level it can handle.

| Role | Who | What they do |
| --- | --- | --- |
| Decision-maker | Head of fraud prevention, with the bank's risk and operations teams | Chooses the alert level |
| Tool provider | Anti-fraud software vendor, if there is one | Supplies the tool, does not choose the alert level |
| Analyst | Aishwarya | Prepares the case: figures, trade-offs, limits |

The interactive report is written so that the decision-maker can follow it without being technical.

This is a demonstration project for a portfolio, not an assignment for a real bank: the data is public and the €5 cost is made up. The report says so: "a demonstration of method, not a promise of performance".

# Explication du projet

🇬🇧 [English version](Project-explained) · 📊 [Rapport interactif](https://aishwaryamarkandu.github.io/credit-card-fraud-detection/fr/)

Cette page répond à trois questions simples : que coûte une fausse alerte, à quoi sert l'analyse, et qui décide.

## Coût d'une fausse alerte : aucune donnée, une hypothèse

Le jeu de données ne contient aucun coût de fausse alerte. Il donne seulement, pour chaque paiement, le montant, le moment, 28 informations anonymisées et l'étiquette fraude ou non.

- **Fraude non détectée :** le coût est connu, c'est le montant du paiement.
- **Fausse alerte :** le coût est une hypothèse. La valeur de départ est 5 €, modifiable de 1 € à 100 € avec le curseur du rapport interactif. Elle couvre le temps d'analyse et le désagrément du client.

## À quoi sert l'analyse

L'analyse répond à une question de gestion : un modèle peut-il repérer la fraude, et à quel niveau d'alerte faut-il le régler pour perdre le moins d'argent ?

Elle permet de savoir :

- si le modèle est assez bon pour être utile : il détecte environ 3 fraudes sur 4 (71 sur 95 sur le jeu de test) ;
- combien de fausses alertes il faut accepter en échange ;
- que le bon réglage dépend du coût réel d'une vérification, que seule la banque connaît.

Le modèle est le même dans les deux cas ci-dessous. Seul le prix d'une vérification change, donc le niveau d'alerte accepté.

| Coût d'une fausse alerte | Fraudes détectées (sur 95) | Fausses alertes |
| --- | --- | --- |
| 5 € | 71 | 2 |
| 1 € | 82 | 302 |

## Qui décide, et à qui s'adresse l'analyse

Dans la réalité, la décision revient à la banque (ou à une société de paiement), car elle seule connaît le coût d'une vérification et le niveau d'alerte qu'elle peut traiter.

| Rôle | Qui | Ce qu'il fait |
| --- | --- | --- |
| Décideur | Responsable de la lutte contre la fraude, avec les risques et les opérations de la banque | Choisit le niveau d'alerte |
| Fournisseur d'outil | Éditeur de logiciel anti-fraude, s'il y en a un | Fournit l'outil, ne choisit pas le niveau d'alerte |
| Analyste | Aishwarya | Prépare le dossier : chiffres, compromis, limites |

Le rapport interactif est écrit pour que le décideur le comprenne sans être technique.

C'est un projet de démonstration pour un portfolio, pas une mission pour une vraie banque : les données sont publiques et le coût de 5 € est inventé. Le rapport le dit : « démonstration de méthode, pas promesse de performance ».

