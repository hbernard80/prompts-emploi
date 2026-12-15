# L'IA pour la recherche d'emploi > La lettre de motivation

![images/prompts-emploi-logo.png](images/prompts-emploi-logo.png)

## 1. Analyser l'offre avant d'écrire

```text
Analyse cette offre pour le poste de [poste] chez [entreprise]. Dégage les 3 besoins prioritaires, les attentes implicites et, pour chacun, la preuve la plus solide dans mon CV. Signale ce qui me manque.
Offre : [coller ou lien]
CV : [coller ou importer]
```

## 2. Rédiger la lettre

```text
Rédige une lettre de motivation de 250 mots maximum pour cette offre.
Structure : le besoin de l'entreprise, deux réalisations qui y répondent, ce que j'apporterai, une demande d'entretien.
Ton sobre et direct, sans formules toutes faites. 
N'invente rien : si une information manque, pose-moi la question.
Ma raison de postuler : [2 phrases avec tes mots]
Offre : [coller ou lien]
CV : [coller ou importer]
```

## 3. Traiter un point faible

```text
L'offre demande [compétence ou critère] que je n'ai pas entièrement.
Propose 2 ou 3 phrases honnêtes qui valorisent [expérience proche] et ma capacité à apprendre, sans m'excuser.
```

## 4. Imiter mon style

```text
Voici un texte que j'ai écrit : [coller].
Réécris la lettre avec mon vocabulaire et mon rythme de phrases, sans ajouter de faits.
```

## 5. Critique du recruteur

```text
Tu es le recruteur de cette offre et tu as reçu 200 candidatures.
Quelles phrases de ma lettre pourraient figurer dans n'importe quelle candidature ?
Qu'est-ce qui manque pour me convoquer ? Propose les corrections.
Offre : [coller ou lien]
Lettre : [coller]
```

## 6. Version courte (formulaire ou e-mail)

```text
Condense cette lettre en un message de 80 mots, avec un objet d'e-mail précis. Garde la preuve la plus forte.
Lettre : [coller]
```

La raison de postuler (prompt 2) est ce qui distingue le plus une lettre : écris-la toi-même.

## 7. Scoring

### 7.a. Scoring rapide

```text
Analyse d'abord cette offre, puis compare-la à mon CV.

1. L'offre
- Le poste en 3 phrases, sans jargon
- Les exigences indispensables et les souhaitées
- Les attentes implicites (à présenter comme des hypothèses)
- Les infos manquantes ou floues (salaire, télétravail, contrat…)
- Les points de vigilance

2. Mon profil
- Score de matching sur 100
- Indique les points qui correspondent à mon profil, avec un pourcentage d'adéquation.
- Liste les compétences que je n'ai pas ou partiellement, avec un pourcentage.

3. Verdict : postuler ou non, et 3 questions à poser au recruteur.

Base-toi sur les textes fournis et n'invente rien.

OFFRE : [coller ou lien]
CV : [coller ou importer]
```

### 7.b. Scoring avancé

```text
Tu es un recruteur exigeant. Évalue l'adéquation de mon CV à cette offre. Base-toi uniquement sur ces deux documents : sans preuve écrite, pas de points.

1. Critères éliminatoires : liste-les et indique rempli / non rempli / incertain.

2. Score détaillé :
| Critère | Poids | Note /10 | Points | Preuve citée du CV | Écart | Action |
- Compétences techniques indispensables : 35
- Expérience (durée, contexte, niveau) : 25
- Missions et responsabilités : 15
- Compétences souhaitées : 10
- Formation et certifications : 5
- Savoir-être, avec exemples concrets : 5
- Modalités (lieu, télétravail, contrat) : 5
Points = note x poids / 10.

3. Score global sur 100 : la somme des points. Vérifie l'addition.
Un critère éliminatoire non rempli doit être signalé en tête, quel que soit le score.

4. Verdict : postuler tel quel, adapter d'abord, ou passer. Justifie en 2 phrases.

5. Les 3 modifications les plus rentables, avec le gain estimé.
N'ajoute aucune compétence ni expérience que je n'ai pas.

OFFRE : [coller ou lien]
CV : [coller ou importer]
```

## 8. Relance

```text
Sans réponse depuis 10 jours, rédige une relance courte qui apporte un élément nouveau.
Message initial : [coller]
```

## 9. Vérifications orthographiques

Pour une lettre de motivation comme pour tout autre document (CV, mail...), passez ce prompt :

```text
Recherche des fautes d'orthographe, de syntaxe ou de conjugaison éventuelles."
```
