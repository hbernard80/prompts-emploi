# L'IA pour la recherche d'emploi > Les prompts

![images/prompts-emploi-logo.png](images/prompts-emploi-logo.png)

## 1. Qu'est-ce qu'un prompt ?

Un prompt est l'instruction donnée à une IA générative. Plus elle est claire, plus la réponse a de chances d'être utile.

Un bon prompt précise en général :

- **le contexte** : la situation, le public visé ;
- **la tâche** : ce que l'IA doit faire ;
- **les contraintes** : longueur, ton, ce qu'il faut éviter ;
- **le format** : liste, tableau, e-mail, etc.

| Prompt vague | Prompt précis |
| --- | --- |
| Parle-moi du télétravail. | Je prépare une réunion d'équipe. Résume en 5 points les avantages et les limites du télétravail pour une petite entreprise. |

## 2. Améliorer un prompt pas à pas

Partons d'un prompt vague et ajoutons un élément à la fois.

### 2.a. Version 0 : la demande brute

```text
Parle-moi du télétravail.
```

*Problème :* l'IA ne sait ni pourquoi, ni pour qui. La réponse sera générale.

### 2.b. Version 1 : ajouter la tâche

```text
Résume les avantages et les limites du télétravail.
```

*Gain :* l'angle est fixé.

### 2.c. Version 2 : ajouter le contexte

```text
Je dirige une équipe de 8 personnes dans une petite entreprise et je prépare
une réunion sur le passage à 2 jours de télétravail par semaine.
Résume les avantages et les limites de ce projet.
```

*Gain :* la réponse porte sur la situation réelle.

### 2.d. Version 3 : ajouter les contraintes et le format

```text
Je dirige une équipe de 8 personnes dans une petite entreprise et je prépare
une réunion sur le passage à 2 jours de télétravail par semaine.
Résume les avantages et les limites de ce projet.
Format : un tableau de 5 lignes maximum (point, avantage, risque, solution).
Ton neutre, sans jargon. N'invente pas de chiffres.
```

*Gain :* la réponse est directement utilisable.

### 2.e. Version 4 : ajuster après lecture

On poursuit la conversation au lieu de repartir de zéro :

```text
Développe le risque d'isolement et propose 3 actions concrètes, peu coûteuses.
```

### 2.f. Version 5 : demander un livrable

Joindre d'abord le fichier du logo, puis écrire :

```text
À partir de nos échanges, produis une présentation de type PowerPoint, à projeter. Structure : 6 diapositives maximum (titre, contexte, avantages, risques, actions proposées, décision attendue), une idée par diapositive. Charte graphique professionnelle : fond noir, texte blanc, une seule couleur d'accent, police sans empattement, 24 points minimum, contraste élevé pour rester lisible en projection.
Logo de l'entreprise (fichier joint) en haut à gauche de chaque diapositive : adapte sa taille au format des diapositives, sans le déformer, et sans qu'il recouvre le contenu.
Livre un fichier .pptx.
```

- *Gain :* on passe d'un texte à un support prêt à retravailler, avec un rendu décrit précisément.
- *À vérifier :* tous les outils ne savent pas créer un fichier. Contrôler la lisibilité du logo sur fond noir (une version claire peut être nécessaire) et relire chaque diapositive.

On peut aussi demander à l'IA : « Avant de répondre, pose-moi les questions qui te manquent. »

Il est rare d'obtenir le bon résultat du premier coup : on lit la réponse, on précise, on recommence. Inutile pour autant d'allonger sans raison : chaque ajout doit apporter une information utile.

## 3. Tokens et crédits

Un modèle de langage ne lit pas des mots mais des tokens : des morceaux de texte (un mot, une partie de mot, un signe de ponctuation). Un mot courant peut tenir en un token, un mot rare en demander plusieurs. Le découpage varie d'un modèle à l'autre.

Pourquoi c'est important :

- **Coût** : les interfaces de programmation (API) facturent souvent les tokens envoyés et les tokens produits. Certains services les convertissent en **crédits** (par exemple 1 crédit = 1000 tokens) ou fixent des quotas.
- **Mémoire de travail** : chaque modèle a une **fenêtre de contexte**, c'est-à-dire une quantité maximale de tokens pris en compte à la fois.
- **Longues conversations** : l'historique est généralement relu à chaque message. La consommation augmente et des détails anciens peuvent être négligés.

Bons réflexes : ne fournir que les documents utiles, demander une réponse de longueur adaptée et ouvrir une nouvelle conversation quand on change de sujet.

## 4. Limites

- **Hallucinations** : l'IA peut inventer un fait, une citation, une source ou un chiffre avec beaucoup d'assurance.
- **Connaissances datées** : sans recherche web, elle ignore les événements récents.
- **Calcul et logique** : des erreurs restent possibles, surtout sans outil de calcul.
- **Biais** : les réponses peuvent reproduire des stéréotypes présents dans les données d'entraînement.
- **Complaisance** : elle a tendance à aller dans le sens de la question posée.
- **Variabilité** : un même prompt peut donner des réponses différentes.

Pour réduire les risques : demander les sources puis les vérifier, autoriser l'IA à répondre « je ne sais pas », poser des questions neutres et garder un regard critique.

## 5. Les frameworks de rédaction

Un framework est un aide-mémoire qui structure un prompt. Il en existe de nombreux (RTF, CO-STAR, RISEN, etc.) mais le principe de base reste le même : ne rien oublier d'important en remplissant des rubriques.

Exemple avec **RTF** (Rôle, Tâche, Format) :

```text
Rôle : tu es un conseiller en insertion professionnelle.
Tâche : propose des améliorations à l'accroche de mon CV, sans rien inventer.
Format : 3 versions de 2 lignes maximum.
Accroche : [coller]
```

Un framework est une aide, pas une obligation. Une demande simple et claire suffit souvent.

## 7. À retenir

1. Donner le contexte, la tâche, les contraintes et le format.
2. Améliorer le prompt par essais successifs.
3. Vérifier les informations importantes.
4. Protéger les données et utiliser l'IA avec mesure.
