# Philippe Montaclair

**Consultant, vulgarisateur & accompagnateur en IA · RAG, évaluation et IA locale**

J'aide les professionnels indépendants, les PME et les associations à intégrer l'IA dans leurs pratiques métier : cabinets d'avocats, experts-comptables, artisans, services RH. Sans jargon, avec des résultats mesurés.

> **Ce que je publie, je le mesure — y compris quand la mesure me donne tort.**
> Sur le corpus d'exemple, le moteur de [createur-rag](https://github.com/philippe-montaclair/createur-rag) fait moins bien que sa propre version dépouillée : les réglages qu'il ajoute lui coûtent des points. C'est écrit dans son README, chiffres à l'appui. Le RAG de droit du travail régresse entre la v1 et la v8b : c'est dans son tableau de résultats. L'audit du RAG de droit locatif a trouvé 10 % de réponses fausses, dont deux dangereuses que la métrique automatique notait bien : c'est dans le README de RagEval.
> Le correcteur de [moteur-cartes](https://github.com/philippe-montaclair/moteur-cartes) notait « correct » une réponse fausse sur une carte livrée : trouvé **après** la publication du dépôt, en écrivant sa démonstration, et écrit dans son README avec sa date.
> Un système qu'on vous vend sans ce genre de chiffres n'a pas été mesuré.

---

## Ce que je construis

### 🔍 RAG — interroger vos documents en langage naturel
Poser des questions à vos propres documents (contrats, textes de loi, fiches produits, procédures) et obtenir des réponses **sourcées**, sans qu'une donnée quitte votre organisation.

Contrairement à un assistant IA classique qui peut inventer des informations plausibles mais fausses — les *hallucinations* — le RAG ancre chaque réponse dans vos documents : chaque affirmation est vérifiable, chaque source est citée, et le système **refuse de répondre** quand l'information n'y est pas.

### 📏 Évaluation et audit de systèmes RAG
Un RAG qui répond n'est pas un RAG qui répond juste. Je mesure : est-ce que le bon passage remonte ? est-ce que la réponse s'appuie dessus ? est-ce qu'elle est exacte ? Métriques automatiques pour trier, jugement humain pour décider — [RagEval](https://github.com/philippe-montaclair/rag-evaluation-agent) fait le tri, il ne remplace pas le juriste.

### ⚙️ Réglage métier par métier, sur preuve
Les bons réglages d'un RAG dépendent des documents du métier. Sur le droit locatif, le reranking fait passer le bon passage en tête dans 10 → 17 cas sur 22 ; sur un corpus d'atelier, le même reranking ne fait rien gagner et coûte des secondes. On ne copie pas un réglage d'un métier à l'autre : on le remesure, et on garde ce qui prouve un gain.

### 🧪 Contrôler ce qu'un modèle produit, avant de le livrer
Un modèle produit sans difficulté deux cents questions **plausibles** ; il ne
produit pas deux cents questions **exactes**. Sur un lot rédigé avec
application, le taux mesuré de contenu fautif était de 2 % — soit, à l'échelle
d'un catalogue, des dizaines d'erreurs découvertes une par une par les
utilisateurs. [moteur-cartes](https://github.com/philippe-montaclair/moteur-cartes)
est la réponse à ce problème : treize vérificateurs déterministes ou
adversariaux, et une mesure psychométrique de la qualité des questions sur les
réponses réellement données. C'est le même métier que l'évaluation d'un RAG,
pris par l'autre bout — au lieu de mesurer si une réponse *récupérée* est
fidèle à ses sources, on mesure si un contenu *généré* est juste avant qu'il
parte chez le client.

### 🔒 IA en local
Modèles et index sur votre machine ou votre serveur. Aucun appel sortant. Pour les métiers soumis au secret professionnel ou à la confidentialité, c'est une exigence métier traduite en architecture, pas un argument marketing.

Deux façons de servir le modèle, et je travaille avec les deux. **Ollama** pour faire tourner un pipeline en autonomie : c'est un service sans interface, qui se relance seul et rend la mémoire après inactivité. **LM Studio** pour choisir le modèle avant de le mettre en production : son interface affiche la RAM consommée et les jetons par seconde en direct, ce qui rend la comparaison lisible. Le harnais à outils d'[assistant-gestion-locative](https://github.com/philippe-montaclair/assistant-gestion-locative) existe dans les deux variantes, avec les mêmes garde-fous — seule la façon d'appeler le modèle change.

### 🎓 Vulgarisation & accompagnement
J'aide les personnes qui ne sont pas développeurs à comprendre et utiliser l'IA dans leur quotidien professionnel : sans jargon, pas à pas, à leur rythme et selon leur métier.

---

## Pour qui ?

- **Avocats & juristes** — RAG sur un corpus de droit, réponses sourcées article à l'appui, et un dispositif d'audit qui mesure ce que le système se trompe → [assistant-gestion-locative](https://github.com/philippe-montaclair/assistant-gestion-locative), [rag-droit-travail](https://github.com/philippe-montaclair/rag-droit-travail), [rag-evaluation-agent](https://github.com/philippe-montaclair/rag-evaluation-agent)
- **Services RH** — interroger conventions collectives et Code du travail en langage clair → [rag-droit-travail](https://github.com/philippe-montaclair/rag-droit-travail)
- **Artisans & TPE** — interroger notices, procédures et registres d'atelier ; le corpus d'exemple livré avec le moteur est exactement ce cas → [createur-rag](https://github.com/philippe-montaclair/createur-rag)
- **Formation** — un tuteur qui répond à partir du support de cours et de rien d'autre, monté sur le même moteur → [createur-rag](https://github.com/philippe-montaclair/createur-rag), et de quoi produire les questions de révision qui vont avec, contrôlées avant livraison → [moteur-cartes](https://github.com/philippe-montaclair/moteur-cartes)

---

## Projets

| Projet | Description | Stack |
|---|---|---|
| [**createur-rag**](https://github.com/philippe-montaclair/createur-rag) | **Le moteur actuel.** RAG local générique : 11 briques, trois profils assemblables en YAML, chaîne de mesure intégrée et mémoire des réglages. Corpus d'exemple exécutable, 25 questions d'évaluation, 271 contrôles automatisés. | ChromaDB · Ollama · BM25 + RRF · cross-encoder · RAGAS |
| [rag-evaluation-agent](https://github.com/philippe-montaclair/rag-evaluation-agent) | Agent d'évaluation de pipelines RAG (**RagEval**) — trois niveaux (métriques automatiques → LLM juge → revue humaine), mémento de diagnostic des scores, CI. **Éprouvé sur l'audit du RAG de droit locatif ci-dessous.** | RAGAS · Ollama · Phoenix · Prometheus/Grafana · CI |
| [assistant-gestion-locative](https://github.com/philippe-montaclair/assistant-gestion-locative) | *Prototype métier — droit locatif.* Pipeline réglé et mesuré sur 22 questions : chaque paramètre adopté ou reverté sur preuve. Gabarits de courriers + harnais à outils sous validation humaine. | ChromaDB · Marsilia-FR · qwen3:8b · cross-encoder · Ollama / LM Studio |
| [rag-droit-travail](https://github.com/philippe-montaclair/rag-droit-travail) | *Prototype métier — droit du travail.* Le premier : 17 articles du Code du travail, séparation stricte dev/test, huit versions mesurées dont la dernière régresse. | ChromaDB · e5-large · qwen3:8b · HyDE |

| [**moteur-cartes**](https://github.com/philippe-montaclair/moteur-cartes) | *Outillage.* Contrôle qualité de contenu produit par un LLM : 13 vérificateurs, psychométrie (KR-20, discrimination), garde contre l'injection de prompt. Moteur de révision multi-matières où ajouter une matière ne modifie aucun `.py`. 345 cartes, 284 tests, CI. | Flask · SQLite · Ollama / LM Studio · CI |

Les deux prototypes métier sont conservés en l'état : ils sont la trace de la méthode dont `createur-rag` est le moteur généralisé.

**Chantiers en cours, pas encore publics :** RAG finance personnelle · RAG immobilier avec embeddings entraînés sur corpus métier · collecte web multi-domaines · wiki métier / base de connaissances.

---

## Approche

- **Local d'abord** : les modèles tournent chez vous. Vos données ne partent pas dans le cloud.
- **Terrain avant théorie** : chaque projet part d'un vrai problème métier, pas d'une démo générique.
- **La mesure décide** : un réglage qui ne prouve pas de gain sur vos documents ne reste pas dans la chaîne.
- **Le dernier mot est humain** : sur un sujet juridique, médical ou financier, le système trie et documente — il ne valide pas.

---

## Contact

📧 [pierkymouss@mailo.com](mailto:pierkymouss@mailo.com) — Bretagne (35, 56), Loire-Atlantique (44) et distanciel.
