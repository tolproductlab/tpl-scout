# tpl-scout

Système de veille sectorielle automatisé en n8n. Lit chaque matin une sélection de flux RSS techniques, résume les entrées pertinentes, extrait des angles d'articles exploitables, et livre le tout par email.

Construit par [Tol Product Lab](https://tolproductlab.com), studio d'ingénierie produit spécialisé en automatisation, développement web et fonctionnalités IA.

<!-- Capture du workflow n8n complet -->
![tpl-scout workflow](./screenshot.png)

---

## Le problème que ça résout

Une ressource officielle publiée par une source qui fait autorité a une fenêtre de pertinence limitée pour être commentée en premier, avant d'être largement reprise ailleurs. Repérer ça à la main sur plusieurs sources vérifiées demande une vérification régulière que personne ne tient vraiment dans la durée. tpl-scout automatise la lecture, le tri et la mise en forme, pour transformer ce repérage en une simple option éditoriale : publier ou non, jamais une contrainte de veille manuelle.

Ce système applique la même logique qu'un autre projet du Lab, [NovaFit](https://tolproductlab.com/project/novafit-assistant-rag-n8n) pour le RAG : construire un outil interne réel plutôt qu'une démo, et documenter honnêtement ce qui a été appris en le construisant.

---

## Fonctionnement

1. **Sources actives** — une liste de flux RSS est maintenue dans une n8n Data Table, chacun marqué actif ou inactif
2. **Lecture** — chaque flux actif est lu, les entrées publiées dans les dernières 24h sont retenues
3. **Analyse** — les entrées du jour sont envoyées à Google Gemini avec un prompt structuré : résumé factuel, classification par domaine, extraction de 1 à 3 angles d'article par ressource pertinente
4. **Déduplication** — chaque entrée est comparée à l'historique déjà traité, pour ne jamais retraiter deux fois la même ressource
5. **Livraison** — les nouvelles entrées sont regroupées par domaine dans un email HTML, envoyé automatiquement chaque matin, et archivées pour garder une trace consultable

---

## Stack

| Outil | Rôle |
|---|---|
| [n8n](https://n8n.io) (self-hosted) | Orchestration du workflow |
| n8n Data Table | Liste des sources RSS actives |
| Google Gemini | Résumé, classification, extraction d'angles |
| Google Sheets | Historique et déduplication |
| Gmail API | Envoi du rapport quotidien |

Aucune base de données externe, aucune dépendance lourde. Le choix des outils reflète le positionnement du Lab : pas de no-code fermé, des briques simples et auto-hébergées ou déjà maîtrisées, assemblées à la main dans l'éditeur n8n.

---

## Sources suivies actuellement

- Google Search Central Blog — actualités SEO et GEO officielles de Google
- n8n Blog — évolutions produit et cas d'usage n8n
- Zapier Blog — veille comparative sur l'écosystème automatisation

D'autres sources techniques (IA générative, dev web, UX/design) sont une extension possible, pas un prérequis. Le système a été volontairement gardé simple au démarrage plutôt que d'ajouter des sources pour gonfler la démo.

---

## Mise en place

Prérequis :
- Une instance n8n self-hosted ou cloud
- Un compte Google Gemini API
- Un compte Gmail avec OAuth2 configuré côté n8n
- Un Google Sheet dédié à l'historique (colonnes : `source`, `titre_original`, `lien`, `resume`, `domaine`, `angles`)

Étapes :
1. Importer le workflow dans ton instance n8n
2. Créer la Data Table des sources RSS avec les colonnes `link`, `source`, `status`
3. Connecter les credentials Gemini, Gmail et Google Sheets
4. Ajuster le prompt d'extraction si ton positionnement ou tes domaines de veille diffèrent
5. Activer le Schedule Trigger

---

## Limites connues

Ce projet documente un système fonctionnel, pas une architecture finalisée à 100%. Certains choix restent volontairement simples pour rester lisibles à faible échelle (peu de sources, faible volume quotidien). Ils ne sont pas pensés pour scaler tels quels sur un volume de flux beaucoup plus large.

---

## Pour aller plus loin

- Article complet sur la construction de ce système : [Construire un agent de veille sectorielle en n8n](https://tolproductlab.com/blog/agent-veille-sectorielle-n8n-build)
- Page projet dédiée avec résultats et apprentissages : [tpl-scout sur tolproductlab.com](https://tolproductlab.com/project/tpl-scout)
- Projet lié sur le même principe (RAG plutôt que veille RSS) : [Build RAG NovaFit complet](https://tolproductlab.com/blog/build-rag-novafit-n8n-pinecone-gemini)
- Sur la place de l'IA générative dans la recherche et pourquoi cette veille a du sens : [GEO : pourquoi ton entreprise doit apparaître dans les réponses de ChatGPT](https://tolproductlab.com/blog/geo-entreprise-reponses-chatgpt)
- Sur l'automatisation de la prospection avec la même logique n8n : [Qualifier ses prospects sans y passer ses journées](https://tolproductlab.com/blog/machine-a-prospects)

---

## À propos

Ce repo fait partie de l'activité de build in public de [Tol Product Lab](https://tolproductlab.com), studio solo d'automatisation, développement web et design produit pour PME et fondateurs SaaS francophones.

Besoin d'un système de veille, de prospection ou d'automatisation sur mesure ? [Parlons-en](https://tolproductlab.com/service/automatisation-processus-metier).
