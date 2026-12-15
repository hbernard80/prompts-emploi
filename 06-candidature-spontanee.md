# L'IA pour la recherche d'emploi > La candidature spontanée

![images/prompts-emploi-logo.png](images/prompts-emploi-logo.png)

> ⚠️ Ces prompts demandent une IA avec recherche web, sans quoi elle risque d'inventer des entreprises ou des offres.

## 1. Définir sa cible

```text
À partir de mon CV, propose 5 types d'employeurs (secteur, taille, type d'activité) où mon profil répond à un besoin réel, avec les intitulés de poste à rechercher.
CV : [coller ou importer]
```

## 2. Trouver des entreprises

```text
Recherche des entreprises à [domaine/critères] susceptibles d'employer au poste de [intitulé métier/domaine] à [ville/périmètre géographique]. Regarde les offres actuelles ou passées récemment (jusqu'à un an). 
Recherche des indices susceptibles de nécessiter des embauches à court terme (stratégie, investissements, levée de fonds etc.)   
Tableau : nom, activité, source (lien), date.
Écris « non vérifié » quand tu n'as pas de preuve.
```

## 3. Identifier des offres, automatiser la recherche

```text
Trouve les offres [postes/métiers] publiées depuis moins de 15 jours, répondant à [ces critères]*. Vérifie que chaque offre est toujours publiée. Si l'offre est publiée sur plusieurs sources, compare les indications données. 
Donne : entreprise, contrat, télétravail réel, salaire s'il est affiché, lien.
Montre ce qui matche avec mes critères. 
Indique pourquoi tu as éliminé certaines offres (critère).
Indique si je dois postuler ou non. 
```

> * Critères : rémunération minimale, lieu/distance maximum en kilomètres, télétravail etc. Donnez éventuellement une pondération à chaque critère (requis, facultatif)

## 4. Trier les offres

```text
Note ces offres sur 10 selon mes critères : [contrat], [lieu], [salaire minimum], [technos].
Signale les critères éliminatoires et les incohérences.
Offres : [coller]
```

## 5. Étudier une entreprise

```text
Résume l'activité, les actualités récentes, les technologies et les recrutements de [entreprise].
Quelle est son marché et sa stratégie ? Quelles perspectives de développement ?
Quelles sont ses valeurs ?   
Déduis 2 à 4 besoins probables, en distinguant faits sourcés et hypothèses.
```

## 6. Trouver des contacts

> ⚠️ Ce prompt, à utiliser avec la recherche web, se limite aux coordonnées professionnelles publiées. Vérifiez chaque nom et fonction avant d'écrire, car ces informations changent vite.

```text
Je prépare une candidature pour un poste de [poste] chez [entreprise], à [ville]. Recherche les interlocuteurs utiles : recrutement/RH et responsables opérationnels
(DSI, CTO, responsable développement, chef d'équipe). 

Tableau : nom | fonction | e-mail professionnel | téléphone professionnel |
source (lien) | date de l'information | fiabilité.

Règles :
- Sources publiques professionnelles : site de l'entreprise, offres d'emploi,
  communiqués, conférences, profils professionnels.
- N'invente aucun e-mail ni numéro : écris « non trouvé ».
- Si tu déduis un format d'e-mail, marque-le « supposé, non vérifié ».
- Aucune coordonnée personnelle.
- Sans contact nominatif, donne le standard, l'adresse RH générique ou le formulaire.

Termine par le contact à privilégier et pourquoi.
```

## 7. Candidature spontanée

```text
Rédige un e-mail de 120 mots à [fonction du destinataire] chez [entreprise] : un fait précis sur elle, un besoin probable, une réalisation qui y répond, une proposition d'échange de 20 minutes.
```
