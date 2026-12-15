# L'IA pour la recherche d'emploi > Automatiser la détection d'offres

![images/prompts-emploi-logo.png](images/prompts-emploi-logo.png)

> ⚠️ Les tâches de planification peuvent requérir obligatoirement un abonnement payant selon les IA génératives.

```text
Chaque matin*, recherche sur le web les nouvelles offres correspondant à mes critères.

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

Ajustez la fréquence et/ou l'heure à vos besoins : quotidienne, tous les deux jours, certains jours uniquement ("le lundi et le jeudi" par exemple), hebdomadaire en précisant le jour ("chaque lundi" par exemple).
