# L'IA pour la recherche d'emploi > Introduction aux IA génératives (LLM)

![images/prompts-emploi-logo.png](images/prompts-emploi-logo.png)

Le concept d'intelligence artificielle émerge dès les années 1940-1950. Après plusieurs décennies de recherche et de progrès successifs, l'IA connaît une avancée majeure en 2017 avec la publication de l'architecture *Transformer* par des chercheurs de Google. Cette innovation permet la mise au point des grands modèles de langage (LLM) dont découlent les IA génératives actuelles.

## 1. Qu'est-ce qu'un modèle de langage ?

Un modèle de langage - *Large Language Model*, ou LLM - est un modèle d'intelligence artificielle entraîné sur de grandes quantités de données textuelles afin de comprendre et de produire du langage naturel.

Il est capable notamment de :

- Comprendre des questions et des instructions.
- Générer des textes et de réponses.
- Rédiger, résumer, reformuler des contenus et documents (synthèses, rapports, présentations, médias)
- Effectuer des raisonnements et résoudre des problèmes. Fournir une assistance.
- Traduire des contenus.
- Rechercher des informations.
- Produire, analyser et corriger du code informatique.
- Extraire des informations, analyser et structurer des données.
- Exporter ou convertir des fichiers vers tous types de formats.

Tous les LLM ne possèdent cependant pas les mêmes capacités. Selon leur conception, leur entraînement et leur taille, ils peuvent être plus ou moins performants dans certains domaines.

Il existe également plusieurs catégories de modèles, adaptées à des besoins différents : conversation, raisonnement complexe, programmation, analyse de données ou encore traitement multimodal.

## 2. Les grandes catégories de modèles

### 2.a. Les modèles généralistes

Les modèles généralistes sont conçus pour répondre à une grande variété de demandes.

Ils constituent généralement le modèle par défaut des assistants conversationnels.

Exemples :

- ChatGPT, OpenAI.
- Claude, Anthropic.
- Copilot, Microsoft.
- DeepSeek, DeepSeek.
- Gemini, Google.
- Llama (Meta).
- Vibe (anciennement Le Chat), Mistral AI.

Ces modèles constituent une solution polyvalente lorsqu'une tâche ne nécessite pas de spécialisation particulière.

### 2.b. Les modèles de raisonnement

Les modèles de raisonnement (*Reasoning Models*) sont conçus pour traiter des problèmes nécessitant une analyse approfondie et plusieurs étapes de réflexion.

Ils consacrent davantage de ressources au traitement de certaines demandes avant de produire leur réponse.

Usages :

- Résolution de problèmes mathématiques complexes.
- Analyse de situations professionnelles.
- Débogage de programmes informatiques.
- Analyse de données.
- Planification de projets.
- Comparaison de plusieurs scénarios.
- Résolution de problèmes logiques.

Exemple : plutôt que de simplement produire une requête de bases de données (SQL), un modèle de raisonnement peut analyser la structure des tables, identifier les relations, vérifier les contraintes et proposer une requête optimisée.

En contrepartie, ces modèles peuvent être plus lents et consommer davantage de ressources informatiques.

### 2.c. Les modèles spécialisés dans le code

Certains modèles sont optimisés pour la programmation informatique, les plus connus sont *Codex* chez OpenAI/ChatGPT et *Claude Code* chez Anthropic.

Ils sont particulièrement adaptés à :

- La génération de code.
- La correction d'erreurs.
- La refactorisation.
- La création de tests unitaires.
- L'analyse de projets existants.
- La documentation technique.
- La compréhension de plusieurs fichiers d'un projet.

Exemples :

- Modèles GPT orientés programmation.
- Claude avec ses capacités de développement.
- Modèles spécialisés dans le code, comme Code Llama.

Attention : un modèle généraliste récent peut également être très performant en programmation. La spécialisation ne garantit donc pas systématiquement de meilleurs résultats.

### 2.d. Les modèles multimodaux

Un modèle multimodal est capable de traiter plusieurs types de données, pas uniquement du texte.

Selon ses capacités, il peut comprendre :

- Du texte.
- Des images.
- Des documents PDF.
- Des graphiques et tableaux.
- De l'audio.
- De la vidéo.

Exemples d'utilisation :

- Analyser une capture d'écran.
- Extraire des informations d'une facture.
- Interpréter un graphique.
- Transcrire un enregistrement audio.
- Analyser un document contenant du texte et des images.

La multimodalité permet de dépasser les limites des modèles exclusivement textuels.

## 3. Les différentes gammes de modèles

Les IA génératives proposent plusieurs modèles, qui ne possèdent pas tous les mêmes caractéristiques ni les mêmes objectifs. Exemples dont vous avez peut-être entendu les noms : *Astra* chez Open AI (ChatGPT) ou *Fable* chez Anthropic (Claude).

Il faut distinguer deux notions :

- La famille et la version du modèle : elles déterminent notamment ses capacités générales.
- Le niveau de raisonnement : il détermine les ressources que le modèle peut consacrer à une demande.

Demandez (prompt) à l'IA générative que vous utilisez quels sont ses modèles et leurs usages : un choix approprié à votre besoin peut permettre une économie conséquente de crédits (tokens).

### 3.a. Les principales familles de modèles

Voici quelques exemples issus de la gamme GPT-6 et des modèles GPT-5.6 proposés chez OpenAI (ChatGPT) en décembre 2026 dans certaines configurations de ChatGPT.

| Modèle | Caractéristiques | Utilisations recommandées |
| --- | --- | --- |
| GPT-6 Luna | Rapide et économique en ressources | Questions courantes, extraction d'informations, tâches répétitives |
| GPT-6.1 Terra | Équilibre entre rapidité, précision et traitement visuel | Analyse de captures d'écran, utilisation d'interfaces, rédaction |
| GPT-6.2 Sol | Bon équilibre entre raisonnement et rapidité | Programmation, recherche, analyse et tâches complexes |
| GPT-6.3 Astra | Modèle haut de gamme destiné aux tâches exigeantes | Raisonnement avancé, développement complexe, recherche approfondie |
| GPT-5.6 Sol | Modèle de génération précédente, toujours disponible dans certaines offres | Programmation, recherche et analyse approfondie |

Les noms et les versions disponibles évoluent régulièrement. Par ailleurs, certains modèles ne sont accessibles que selon le type d'utilisateur (profils particulier ou entreprise) ou le niveau d'abonnement.

### 3.b. Le choix du modèle selon le besoin

On peut simplifier le choix de la manière suivante :

| Besoin | Type de modèle à privilégier |
| --- | --- |
| Poser une question simple | Modèle rapide |
| Rédiger un courrier | Modèle généraliste |
| Résumer un document | Modèle généraliste |
| Développer une application Symfony | Modèle performant en programmation |
| Déboguer un problème complexe | Modèle de raisonnement |
| Analyser un jeu de données | Modèle de raisonnement |
| Interpréter une capture d'écran | Modèle multimodal |
| Réaliser une recherche approfondie | Modèle de raisonnement avancé |

Il n'est pas nécessaire de sélectionner systématiquement le modèle le plus puissant. Pour une tâche simple, un modèle rapide peut fournir un résultat tout aussi satisfaisant.

## 4. Le niveau de raisonnement : une notion à distinguer du modèle

Dans ChatGPT, il est possible de choisir différents niveaux de raisonnement, selon le modèle et l'abonnement utilisé. Ces niveaux correspondent à la quantité de ressources que le modèle peut consacrer à l'analyse d'une demande.

Les appellations peuvent varier, mais on retrouve notamment :

| Niveau | Fonctionnement | Utilisation |
| --- | --- | --- |
| Instant | Réponse rapide, raisonnement limité | Questions simples, reformulations |
| Medium | Raisonnement intermédiaire | Analyse courante, comparaison |
| High | Raisonnement approfondi | Problèmes complexes, programmation |
| Extra High | Raisonnement particulièrement approfondi | Recherche complexe, problèmes difficiles |

Exemple :

Vous souhaitez développer une API avec Symfony.

- Instant : obtenir rapidement un exemple de contrôleur.
- Medium : concevoir une architecture CRUD avec Doctrine.
- High : analyser les choix architecturaux, la sécurité et les performances.
- Extra High : examiner une architecture complexe, identifier les risques et comparer plusieurs solutions.

Un niveau de raisonnement supérieur ne garantit pas une réponse exacte. Il augmente les ressources consacrées à la résolution du problème, mais ne supprime pas les risques d'erreur ou d'hallucination.

## 6. Les critères pour choisir un LLM

Le choix d'un modèle doit tenir compte de plusieurs critères.

| Critère | Question à se poser |
| --- | --- |
| Qualité | Le modèle fournit-il des réponses suffisamment fiables ? |
| Raisonnement | Est-il capable de résoudre des problèmes complexes ? |
| Rapidité | Quel est son temps de réponse ? |
| Coût | Quel est son coût d'utilisation ? |
| Contexte | Quelle quantité d'informations peut-il traiter simultanément ? |
| Multimodalité | Peut-il traiter des images, des documents ou de l'audio ? |
| Confidentialité | Quelles garanties sont proposées concernant les données ? |
| Intégration | Peut-il être utilisé via une API ou intégré dans une application ? |

Dans un projet professionnel, le choix du LLM est particulièrement important.

Par exemple, pour développer un système de classification automatique des demandes clients, un modèle rapide et peu coûteux peut être largement suffisant.

En revanche, pour analyser des documents complexes, interpréter des situations ambiguës ou prendre en charge plusieurs étapes de raisonnement, un modèle plus performant peut être préférable.

## 7. À retenir

1. Un Large Language Model est un modèle d'intelligence artificielle entraîné à comprendre et à générer du langage.
2. Il existe différentes catégories de modèles : généralistes, spécialisés, modèles de raisonnement et modèles multimodaux.
3. Les modèles d'une même famille peuvent posséder des capacités et des performances différentes.
4. Un modèle puissant n'est pas nécessairement le meilleur choix pour toutes les tâches.
5. Le niveau de raisonnement est une caractéristique distincte de la version du modèle.
6. Le choix d'un LLM doit prendre en compte la qualité, la rapidité, le coût, la confidentialité et les besoins du projet.
7. Un prompt peut demander au modèle de préciser son identité, mais ne garantit pas l'accès à ses informations techniques internes.

**Principe essentiel :** il faut choisir le modèle en fonction du problème à résoudre, et non systématiquement utiliser le modèle le plus puissant disponible.

## 8. Enjeux éthiques de l'IA

- **Données personnelles et confidentialité** : ne pas transmettre d'informations sensibles, anonymiser, respecter le RGPD et les règles de son organisation.
- **Environnement** : l'entraînement et l'utilisation des modèles consomment d'importantes quantités d'électricité et d'eau pour refroidir les data centers. L'impact d'une requête varie beaucoup selon le modèle et l'usage. La génération d'images et de vidéos est bien entendu plus gourmande que du texte. Pour un usage sobre : se demander si l'IA est nécessaire, choisir un modèle adapté à la tâche (un petit modèle suffit souvent) et éviter les requêtes inutiles.
- **Droit d'auteur** : l'origine des données d'entraînement et la réutilisation des contenus produits soulèvent des questions.
- **Désinformation** : textes, images, vidéos et voix truqués sont de plus en plus crédibles.
- **Transparence et responsabilité** : signaler l'usage de l'IA quand c'est pertinent, définir la dangerosité et ce qui est interdit : c'est ce qu'impose [l'AI Act](https://fr.wikipedia.org/wiki/R%C3%A8glement_sur_l%27intelligence_artificielle) (Wikipédia) pour les états membres de l'Union Européenne. La personne qui diffuse un contenu en reste responsable.
- **Compétences et usages** : utiliser l'IA sans cesser d'exercer son propre jugement. Craintes de la perte de créativité (uniformisation) versus libérer la créativité en déchargeant des tâches à faible valeur ajoutée.
- **Impact sur le monde du travail** : peur du remplacement des métiers et par conséquent du nombre d'emploi, fin du travail humain.
- **Perte de contrôle** : mythe des IA autonomes que l'Homme ne parviendrait plus à contrôler.
