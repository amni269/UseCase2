# UseCase2_Amni Ayouba Mhoma
Microfinance

1️⃣ Situation actuelle

L’institution de microfinance utilise plusieurs systèmes 
(ouverture de comptes, crédits, recouvrement, reporting) 
qui fonctionnent de manière indépendante.
Chaque système possède son propre identifiant 
client et les données sont stockées séparément, 
sans communication standardisée. Un même client peut 
donc avoir plusieurs identifiants et une vision fragmentée.

2️⃣ Problèmes
	•	Doublons clients
	•	Incohérences des données
	•	Mauvais suivi des crédits
	•	Reporting peu fiable
	•	Risques réglementaires

3️⃣ Master Data
	•	Identifiant client
	•	Nom et prénom
	•	Date de naissance
	•	Numéro de pièce d’identité
	•	Agence
 Ce sont des données communes et 
stables utilisées par tous les systèmes.

4️⃣ SSOT

Le référentiel client central est la Single Source of Truth. 
Il est le seul autorisé à créer et modifier les données clients.
Les autres systèmes consultent uniquement ces données.

5️⃣ Solution d’harmonisation

Un identifiant client unique est créé dans un référentiel central.
Une API permet aux systèmes (crédit, recouvrement, reporting) 
d’accéder aux mêmes données client de façon harmonisée.

6️⃣ Rôle de l’API

L’API permet à tous les systèmes d’utiliser 
les mêmes informations client sans créer de doublons et sans incohérences.

7️⃣ Bénéfices
	•	Vision client unique
	•	Données fiables
	•	Meilleur reporting
	•	Réduction des erreurs
	•	Conformité réglementaire
