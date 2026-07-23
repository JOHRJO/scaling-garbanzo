# scaling-garbanzo

Scaffold pour un agent "surveillance + rédaction" adapté aux projets SaaS : collecte de métriques, détection d'anomalies et génération automatique de drafts (emails, pages, changelogs) via LLM.

Structure créée dans ce commit :
- .env.example (variables à renseigner)
- requirements.txt (dépendances minimal)
- Makefile (commandes utiles)
- scripts/fetch_metrics.py (connecteurs mocks / exemples)
- scripts/detect_anomalies.py (règles simples + notifications Slack/GitHub)
- services/llm/generate.py (exemple d'appel OpenAI pour générer 3 variantes de draft)
- drafts/ (répertoire pour drafts générés)
- .github/workflows/schedule.yml (workflow planifié quotidien)

Note : Aucune clé/API n'est committée. Utilise GitHub Secrets pour les clés (voir .github/workflows/schedule.yml).
