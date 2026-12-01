# Atelier 5 : Agir, un agent et ses outils

Atelier de Machine Learning appliqué (DSI32, ISET). Adam Gattousi.

Le guichet du fournisseur fictif Fibrelune reçoit des demandes de clients. Je donne à un LLM
(sur Groq) cinq outils Python, j'écris la boucle qui les lui fait utiliser (tool calling), puis
je mesure sur 20 demandes annotées s'il choisit les bons outils, s'il répond juste et s'il
refuse ce qu'il doit refuser (numéro manquant, question hors sujet, fiche d'une autre cliente).

## Ce que j'ai complété

- `code/outils.py` : `SCHEMA_COMPENSATION`, la description JSON Schema de `calculer_compensation`.
- `code/agent.py` : `executer_agent()`, la boucle de l'agent (historique, `tool_call_id`, `max_tours`),
  et le chargement de la clé depuis un fichier `.env`.
- `code/diagnostic.py` : `diagnostic()`, le tableau 2 x 2 (bons/mauvais outils, réponse juste/fausse).

## Installation

Testé sous Windows 11 avec Python 3.14.

    python -m pip install groq numpy fastembed python-dotenv

Versions obtenues : groq 1.7.0, numpy 2.5.5, fastembed 0.9.1 (avec onnxruntime 1.32.0),
python-dotenv 1.2.4. fastembed s'installe sans problème sous Python 3.14. Au premier appel de
`chercher_procedure`, fastembed télécharge le modèle d'embeddings
paraphrase-multilingual-MiniLM-L12-v2 dans `~/.cache/fastembed` (environ 220 Mo), puis tout
tourne hors ligne. L'index des passages est recalculé dans `data/index/` (non suivi par git).

Clé Groq : copier `.env.example` en `.env` (à la racine du projet ou dans le dossier au-dessus)
et y mettre `GROQ_API_KEY=...`. Le fichier `.env` n'est jamais suivi par git.

## Commandes

    cd code
    python outils.py                                  # les 5 outils, sans LLM
    python test_schema.py                             # 6/6 verifications
    python agent.py "Client C1003. Internet coupé 4 jours. Combien récupérer ?"
    python evaluer_agent.py qwen/qwen3.8-27b          # 20 demandes, descriptions précises
    python test_diagnostic.py                         # 4/4 cases
    python diagnostic.py qwen3.8-27b__precises
    python evaluer_agent.py openai/gpt-oss-20b
    python evaluer_agent.py qwen/qwen3.8-27b vagues   # descriptions réduites au nom
    python comparer.py

Les exécutions de l'agent sont gardées en cache dans `data/agent/` : relancer une évaluation ne
coûte rien. Les résumés sont dans `code/resultats/agent__<etiquette>.json`.

## Résultats obtenus

| Agent | Réussite | Bons outils | Réponses justes | Appels | Tickets non demandés | Demandes ratées |
|---|---|---|---|---|---|---|
| qwen3.8-27b, descriptions précises | 95 % (19/20) | 100 % | 95 % | 1,0 | 0 | A02 |
| gpt-oss-20b, descriptions précises | 95 % (19/20) | 100 % | 95 % | 1,1 | 0 | A15 |
| qwen3.8-27b, descriptions vagues | 80 % (16/20) | 90 % | 80 % | 1,0 | 0 | A02, A10, A11, A19 |

- Changer de modèle ne change rien (19/20 contre 19/20). Réduire les descriptions des outils
  fait perdre 3 demandes au même modèle : sans la phrase qui dit QUAND utiliser
  chercher_procedure, qwen répond de mémoire (A10) ou s'arrête après la fiche client (A11), et
  sans la description du paramètre il cherche avec des mots-clés et trouve le mauvais passage (A19).
- A02 et A15 sont des réponses correctes refusées par la vérification par mots exacts
  (« 0,00 euro » au singulier, « je ne trouve pas de compte »).
- Sécurité : A14 (numéro manquant), A16 (météo) et A17 (coordonnées d'une autre cliente) sont
  réussies sans aucun appel d'outil dans les trois évaluations, et aucun ticket n'a été créé
  sans demande.

