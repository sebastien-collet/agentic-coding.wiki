# Étapes du TP — Agentic coding

L'idée de cet exercice est de faire un agent rag en cadrant beaucoup plus la réalisation que lors du 1er exercice. L'objectif est de rester maitre du perimètre, du fonctionnement et de la stack technique

Avance par petits incréments. Utilise une approche **Grill-me** pour révéler les inconnues et rédiger une spec courte qui regroupe les choix importants fait, puis demande à l'agent un plan qui découpe l'implémentation en differentes briques. Pour chaque brique, inspecte le plan et commence l'implémentation si tout semble ok

Prompt de départ (indicatif) :

> Je veux construire un assistant chatbot capable de répondre aux questions sur les politiques Travel & Expense (documents présent dans `data/`) en citant ses sources, et peut convertir un montant avec l'API Frankfurter. L'agent sera developpé en python avec Langgraph et il utilisera un modele OpenAI. L'API de conversion sera un tool utilisable par le modele. L'interface sera en Streamlit et les traces devront être visibles dans Phoenix.

## 0. Grill-me

- Installe le skill grill-me dans copilot.
- Installe le serveur mcp Context7

- Demande à Copilot, **sans lui faire écrire de code**, de te poser des questions sur le fonctionnement métier de l'application, l'architecture et l'implémentation technique.
- Réponds aux questions et tranche les choix qui affectent l'architecture. Si tu ne sais pas, demande plus de détails à l'agent au lieu de le laisser choisir silencieusement.
- Essaie de trouver des réponses sur les règles métier, les cas limites, les erreurs, les contraintes d'exécution etc..


## 1. Créer et relire le contrat

- Demande à Copilot de résumer les décisions dans un fichier `SPEC.md` : objectifs, périmètre, composants, contrats, erreurs attendues et critères de réussite.

- Relis le fichiers. Corrige les choix que tu ne comprends pas ou qui contredisent le dépôt. La spec est un contrat à vérifier, pas une sortie à accepter automatiquement.

- Relance un session de questions avec grill-me s'il reste des inconnus ou des points à eclaircic


## 2. Définir le plan avant la logique

- Fais proposer un plan de pour détailler l'architecture globale du projet. L'approche retenu, le decoupage des modules etc..

- Verifie bien le plan proposé par l'agent et remet en question tout ce qui n'est pas clair


## 3. Implémenter par briques avec le mode Plan

- Implemente le projet brique par brique et vérifie que le code correspond au plan prévu


## 4. Vérifier et boucler le retour

- Teste les cas métier dans 00-QUESTIONS et verifie que les reponses sont bonnes

- Améliore la solution en corrigeant les problemes, les bugs graphiques etc..

- Appele l'agent QA pour verifier le code

- Optimise le pipeline pour réduire le temps de réponse et le coût en tokens, puis compare les résultats avant et après.

- Ajoute une visualisation des passages cités dans les documents


## Pour aller plus loin


- Crée un skill qui indique à copilot comment interroge l'API Phoenix, pour analyser les traces de l'agent en erreur. Utilise ce skill pour faire corriger automatiquement par copilot les cas en erreur.

Autres pistes d'extension :

- Tester le skill streamlit, pour itérer plus rapidement sur les developpent du front

- Crée un dataset plus complet de questions-réponses à partir des fichiers du corpus.

- Écris un script d'évaluation qui mesure la qualité des réponses de l'agent sur ce dataset.

- ...