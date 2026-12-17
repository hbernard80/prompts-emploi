# L'IA pour la recherche d'emploi > Automatiser la détection d'offres

![images/prompts-emploi-logo.png](images/prompts-emploi-logo.png)

L'IA générative que vous utilisez peut vous aider à trouver des offres à partir de sources différentes des jobboards habituels (sites d'entreprises, articles de presse etc.). Vous pouvez automatiser la recherche de ces offres en indiquant vos critères et en déterminant une fréquence d'exécution. L'IA va se charger de programmer une tâche planifiée.

Vous pouvez également lui suggérer des sources, par exemple le suivi de la page recrutement d'une entreprise pour être informé des nouvelles offres.

Dans le modèle de prompt suivant, ajustez la fréquence et/ou l'heure à vos besoins : quotidienne, tous les deux jours, certains jours uniquement ("le lundi et le jeudi" par exemple), hebdomadaire en précisant le jour ("chaque lundi" par exemple).

> ⚠️ Les tâches de planification peuvent requérir obligatoirement un abonnement payant selon les IA génératives.

```text
Chaque matin, recherche sur le web les nouvelles offres correspondant à mes critères.

Critères
- Postes : [développeur PHP/Symfony senior, lead développeur PHP]
- Contrat : [CDI]
- Lieu : [full remote en priorité, puis Amiens et Hauts-de-France]
- Salaire minimum : [montant]
- À exclure : [technos, secteurs, ESN…]

Méthode
- Offres publiées depuis moins de 48 h.
- Sources : France Travail, APEC, Welcome to the Jungle, HelloWork,
  sites carrières des entreprises.
- Ouvre chaque lien et vérifie que l'offre est en ligne.
- Regroupe les doublons.

Résultat (10 offres maximum, les meilleures d'abord)
| Score /100 | Poste | Entreprise | Lieu / télétravail | Salaire | Date | Lien |
Puis les 3 à traiter en priorité, avec une phrase chacune.

N'invente rien : écris « non précisé ».
S'il n'y a rien de nouveau, dis-le simplement.
Signale les sites inaccessibles.
Ne postule à rien et ne contacte personne.
```

L'IA va nommer la tâche planifiée, et vous pouvez la modifier (ajout/suppression de sources, modifications des critères, changement de la fréquence) à tout moment avec ce prompt :

```text
Apporte ces modifications à la tâche planifiée [libellé]. 

[INDIQUER LA/LES MODIFICATION(S) SOUHAITEE(S)]
```

## Claude

Si vous utilisez _Claude_, indiquez la commande `/schedule` au début de votre prompt de planification :

```text
/schedule Chaque matin, recherche sur le web... 
```

Vous pourrez ensuite modifier la tâche via l'interface (jours/heures, fréquence).
