<!-- 13/12/2026 -->

# L'IA pour la recherche d'emploi > Le CV

![images/prompts-emploi-logo.png](images/prompts-emploi-logo.png)

> ⚠️ Avant de coller un CV dans une IA, il est nécessaire de l'anonymiser : retirez nom/prénom, adresse, numéro téléphone, noms de clients confidentiels s'il y en a. Relisez aussi chaque ligne : tout doit pouvoir être défendu en entretien.

Voici 6 prompts à enchaîner, en remplaçant les `[crochets]`.

## 1. Diagnostic

```text
Tu es un recruteur opérationnel/technique. Analyse mon CV pour le poste de [intitulé].
Donne 3 points forts, 5 faiblesses classées par gravité et la correction proposée pour chacune.
Sois franc.
CV : [coller ou importer]
```

## 2. Adaptation à une offre (ATS, les logiciels de tri de CV)

```text
Compare mon CV à cette offre.
Fais un tableau : exigence | preuve dans mon CV | présent, partiel ou absent.
Puis propose des reformulations avec les mots-clés de l'offre, uniquement si mon expérience les justifie.
Offre : [coller ou lien]
CV : [coller ou importer]
```

## 3. Réécriture des expériences

```text
Réécris cette expérience en 3 à 5 puces : verbe d'action + réalisation + technologie + résultat.
N'invente aucun chiffre ni aucune compétence.
S'il manque une information, pose-moi la question.
Expérience : [coller]
```

## 4. Accroche

```text
Rédige 3 accroches de 3 lignes maximum pour le poste de [poste] : une orientée expertise, une orientée leadership, une orientée résultats. Évite les formules creuses (« passionné », « dynamique »).
CV : [coller ou importer]
```

## 5. Condensation d'un long parcours

```text
Ramène ce CV à 2 pages. Détaille les expériences utiles pour [poste], résume les plus anciennes en une ligne et liste ce que tu supprimes, avec la raison.
CV : [coller ou importer]
```

## 6. Relecture critique

```text
Tu as 30 secondes pour trier ce CV pour [poste].
Que retiens-tu ? Qu'est-ce qui te ferait l'écarter ?
Quelles affirmations te semblent non prouvées ou gonflées ?
CV : [coller ou importer]
```
