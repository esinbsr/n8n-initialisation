Contexte du projet
Dans un environnement tech en évolution rapide, un Data Engineer ou un AI Engineer doit être capable de maintenir une veille active et structurée. Lire manuellement des dizaines de blogs et newsletters chaque matin n'est pas scalable. L'automatisation de cette veille est donc une compétence concrète et immédiatement applicable en entreprise.

Ce brief te place dans la peau d'un ingénieur qui doit concevoir, déployer et maintenir un pipeline d'information automatisé. Tu utiliseras N8N, un outil d'automatisation de workflows open source très répandu dans les équipes data et ops, que tu hébergeras toi-même via Docker Compose.

Le projet se décompose en deux phases :

Phase 1 — Veille RSS sans IA

Tu construis un workflow qui lit plusieurs flux RSS de blogs tech, filtre les articles publiés dans les dernières 24h, formate les données et les envoie dans un salon Discord sous forme de messages enrichis appelés Embeds. Ce workflow tourne automatiquement chaque matin via un déclencheur horaire.

Phase 2 — Veille augmentée par IA

Une fois la Phase 1 validée, tu construis un second workflow qui utilise un LLM connecté via OpenRouter pour générer automatiquement un rapport de veille stratégique sur les dernières actualités IA, Data Engineering, MLOps et Cloud. Ce rapport est parsé, structuré et envoyé dans Discord sous forme d'Embeds classés par niveau d'importance stratégique.

Pourquoi Discord ?

Discord est devenu un outil de communication central dans de nombreuses équipes tech. Savoir y envoyer des notifications automatiques structurées via Webhook est une compétence utile et directement transférable à d'autres outils comme Slack ou Teams.

Pourquoi N8N self-hébergé ?

Utiliser Docker Compose pour lancer N8N localement t'expose à des problématiques réelles d'infrastructure : persistance des données, exposition de ports, gestion des variables d'environnement. C'est une première approche concrète du déploiement d'outils open source.

Pourquoi OpenRouter ?

OpenRouter est une API unifiée qui donne accès à de nombreux LLMs, dont certains ont la capacité de rechercher sur internet en temps réel. C'est un outil de plus en plus utilisé pour construire des agents et des pipelines IA sans dépendre d'un seul fournisseur.

Modalités pédagogiques
Avant de commencer — Lancer N8N avec Docker
Ta première mission est de faire tourner N8N sur ta machine via Docker Compose. Cherche le fichier docker-compose.yml recommandé dans la documentation officielle N8N pour le self-hosting. Assure-toi que les données sont persistantes et que tu peux accéder à l'interface dans ton navigateur. Crée ton compte admin.

💡 Piste : documentation officielle → section Self-hosting → Docker
---

Phase 1 — RSS → Discord
Étape 1 — Prépare ton Discord

Crée un serveur Discord personnel dédié à ce projet
Crée un salon texte pour ta veille tech
Génère un Webhook sur ce salon (Paramètres du salon → Intégrations → Webhooks)
Conserve l'URL du Webhook, tu en auras besoin dans N8N
Étape 2 — Architecture du workflow

Reproduis cette logique nœud par nœud dans N8N :

Déclencheur horaire
      ↓
Lecture RSS (x5 sources en parallèle)
      ↓
Fusion de tous les articles
      ↓
Filtre : articles < 24h uniquement
      ↓
Formatage des données
      ↓
Construction du payload Embed Discord
      ↓
HTTP POST vers ton Webhook Discord
      ↓
Pause anti rate-limit
Étape 3 — Sources RSS suggérées

https://www.stat4decision.com/fr/feed/
https://blog.octo.com/feed/
https://medium.com/feed/tag/data-engineering
https://practicaldataengineering.substack.com/feed
https://towardsdatascience.com/feed
Questions à explorer par toi-même :

Quel nœud N8N permet de lire un flux RSS ?
Comment fusionner plusieurs flux en un seul dans N8N ?
Comment écrire une condition de filtre dynamique basée sur une date calculée ?
Quelle est la structure JSON d'un Discord Embed ?
Comment envoyer un HTTP POST avec un body JSON dans N8N ?
Comment ajouter une pause entre les requêtes ?
---

Phase 2 — LLM → Discord
✅ Ne commence cette phase que lorsque la Phase 1 fonctionne correctement.
Étape 1 — Compte OpenRouter

Crée un compte sur openrouter.ai
Génère une clé API
Explore les modèles disponibles et identifie ceux ayant accès à internet en temps réel
Étape 2 — Architecture du workflow

Déclencheur horaire
      ↓
LLM OpenRouter (prompt de veille structuré)
      ↓
Parsing JavaScript (nœud Code)
      ↓
HTTP POST Discord (Embeds structurés)
Questions à explorer :

Comment connecter OpenRouter à N8N ? (cherche les nœuds LangChain)
Comment rédiger un prompt qui force le LLM à structurer sa réponse dans un format parsable ?
Comment utiliser le nœud Code de N8N pour transformer du texte brut en données structurées avec JavaScript ?
Comment envoyer plusieurs Embeds en une seule requête Discord ?