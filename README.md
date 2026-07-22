# Philippe Montaclair

**Consultant, vulgarisateur & accompagnateur en IA · RAG, Agents et Automatisation**

J'aide les professionnels indépendants, les PME et les associations à intégrer l'IA dans leurs pratiques métier : cabinets d'avocats, experts-comptables, médecins, artisans, services RH, divers...  Sans jargon, avec des résultats concrets.

---

## Ce que je construis

### 🔍 RAG — Interroger vos documents en langage naturel
Systèmes qui permettent de poser des questions à vos propres documents (contrats, textes de loi, fiches produits, procédures) et d'obtenir des réponses sourcées — sans qu'une seule donnée ne quitte votre organisation.

Contrairement à un assistant IA classique qui peut inventer des informations plausibles mais fausses — ce qu'on appelle les hallucinations — le RAG ancre chaque réponse dans vos propres documents. Le système ne peut répondre qu'à partir de ce qui est réellement écrit : chaque affirmation est vérifiable, chaque source est citée.

### 🤖 Agents autonomes
Automatisation de tâches répétitives à forte valeur : veille documentaire, extraction d'information, synthèse de dossiers.

### 🌐 Web scraping multi-usages
Collecte automatisée de données sur le web, adaptable à de nombreux secteurs : veille concurrentielle, suivi de prix, agrégation d'annonces, surveillance réglementaire. Architecture modulaire, réutilisable d'un projet à l'autre.

### 🔒 IA en local
Vos données restent chez vous. Les modèles tournent sur votre machine ou votre serveur — aucune information ne transite par le cloud. Une exigence, pas une option, pour les métiers soumis au secret professionnel ou à la confidentialité.

### 🎓 Vulgarisation & accompagnement — L'IA à portée de tous
J'aide les personnes qui ne sont pas développeurs à comprendre et utiliser l'IA dans leur quotidien professionnel. Je traduis le sujet sans jargon et j'accompagne pas à pas, à votre rythme et selon votre métier — pour que l'outil serve vraiment, dès le premier jour.

---

## Pour qui ?

- **Avocats & juristes** — RAG sur un corpus de droit (travail, locatif) : réponses sourcées, article à l'appui → [rag-droit-travail](https://github.com/philippe-montaclair/rag-droit-travail), [assistant-gestion-locative](https://github.com/philippe-montaclair/assistant-gestion-locative)
- **Services RH** — interroger conventions collectives et Code du travail en langage clair → [rag-droit-travail](https://github.com/philippe-montaclair/rag-droit-travail)
- **Experts-comptables** — RAG sur textes fiscaux et sociaux, veille réglementaire automatisée → *en cours*
- **Médecins & professions de santé** — assistant documentaire **100 % local** (secret médical) sur protocoles et recommandations
- **Artisans & TPE** — automatisation de devis, veille appels d'offres, réponses clients → web scraping + agents

---

## Projets

| Projet | Description | Stack |
|---|---|---|
| [rag-droit-travail](https://github.com/philippe-montaclair/rag-droit-travail) | RAG sur le Code du travail français — questions-réponses en langage naturel avec sources légales | ChromaDB · e5-large · qwen3:8b · HyDE |
| [assistant-gestion-locative](https://github.com/philippe-montaclair/assistant-gestion-locative) | RAG de droit locatif en IA locale (RGPD) — pipeline **réglé et mesuré pour le métier** (chaque paramètre adopté ou écarté sur preuve) + gabarits de courriers et amorce d'agent à outils sous validation humaine | ChromaDB · Marsilia-FR · qwen3:8b · cross-encoder · Ollama |
| [rag-evaluation-agent](https://github.com/philippe-montaclair/rag-evaluation-agent) | Agent d'évaluation automatique de pipelines RAG (**RagEval**) — audit qualité multi-niveaux (métriques automatiques, LLM juge, revue humaine), diagnostic des scores et intégration continue. **Éprouvé sur l'audit du RAG de droit locatif** ci-dessus | RAGAS · TruLens · Ollama · Phoenix · CI |

*Projets en cours : RAG finance personnelle, RAG immobilier avec embeddings entraînés sur corpus métier, web scraping multi-domaines, wiki métier / base de connaissances.*

---

## Approche

- **Local d'abord** : les modèles tournent sur votre machine ou votre serveur. Vos données ne partent pas dans le cloud.
- **Terrain avant théorie** : chaque projet part d'un vrai problème métier, pas d'une démo générique.
- **Honnêteté sur les limites** : je documente ce qui fonctionne et ce qui ne fonctionne pas encore.

---

## Contact

📧 [pierkymouss@mailo.com](mailto:pierkymouss@mailo.com)

*Portfolio en cours de constitution — n'hésitez pas à me contacter pour échanger sur vos besoins.*
*Bretagne (35, 44, 56) et distanciel.*
