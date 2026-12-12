# Carte des sources : IA frugale

Sujet : modèles et outils légers pour les connexions et le matériel limités
(llama.cpp, Ollama, GGUF, petits modèles ouverts, ONNX Runtime).
Destinataire : étudiants et PME qui n'ont ni carte graphique ni bonne bande passante.
Voir `fiche-besoin.yaml` (v1.0, validée par l'enseignant le 2026-12-12).
Rédaction : Luc (P1). Dernière mise à jour : 2026-12-12.

Cette carte correspond à l'**étape 2 du cycle de veille : le sourcing**.

## 1. Liste des sources

| # | Source | Type | Format | Adresse | Pourquoi cette source |
|---|--------|------|--------|---------|-----------------------|
| 1 | GitHub Releases llama.cpp | Primaire | Atom | https://github.com/ggml-org/llama.cpp/releases.atom | Le moteur de référence pour faire tourner un modèle sur processeur ; nouveaux modèles et formats pris en charge |
| 2 | GitHub Releases Ollama | Primaire | Atom | https://github.com/ollama/ollama/releases.atom | L'outil le plus simple pour un débutant ; notes de version détaillées |
| 3 | GitHub Releases ONNX Runtime | Primaire | Atom | https://github.com/microsoft/onnxruntime/releases.atom | Moteur d'exécution léger de Microsoft, utilisé aussi sur mobile |
| 4 | PyPI onnxruntime | Primaire | RSS | https://pypi.org/rss/project/onnxruntime/releases.xml | Version Python d'ONNX Runtime : savoir quand mettre à jour |
| 5 | PyPI llama-cpp-python | Primaire | RSS | https://pypi.org/rss/project/llama-cpp-python/releases.xml | Pour utiliser llama.cpp depuis Python dans un projet étudiant |
| 6 | Hugging Face Hub : modèles GGUF en tendance | Primaire | API JSON | https://huggingface.co/api/models?library=gguf&sort=trendingScore&direction=-1&limit=20 | Modèles déjà quantifiés, prêts pour un PC modeste ; la tendance montre ceux qui intéressent vraiment la communauté |
| 7 | Bibliothèque de modèles Ollama | Primaire | Page web | https://ollama.com/library?sort=newest | Nouveaux modèles disponibles dans Ollama, **avec leur taille de téléchargement** ; pas de flux, donc extraction de la page |
| 8 | arXiv cs.LG (apprentissage) | Primaire | RSS | https://rss.arxiv.org/rss/cs.LG | Articles sur la quantification, la distillation, les petits modèles |
| 9 | arXiv cs.CL (langage) | Primaire | RSS | https://rss.arxiv.org/rss/cs.CL | Articles sur les petits modèles de langage |
| 10 | Hugging Face Daily Papers | Secondaire | API JSON | https://huggingface.co/api/daily_papers | Sélection humaine des articles du jour, filtrée par nos mots-clés |
| 11 | Blog Hugging Face | Secondaire | RSS | https://huggingface.co/blog/feed.xml | Annonces et tutoriels sur les petits modèles et la quantification |
| 12 | Reddit r/LocalLLaMA | Tertiaire | RSS | https://www.reddit.com/r/LocalLLaMA/.rss | Communauté qui teste les modèles en local ; retours rapides, signaux faibles à recouper. **Suivi à la main dans Inoreader uniquement** (bloqué dans n8n, voir section 3) |

Bilan : 9 sources primaires, 2 secondaires, 1 tertiaire ; 4 formats (Atom, RSS, API JSON, page web).

Pourquoi GitHub **et** PyPI pour ONNX Runtime : PyPI dit **qu'une** version est sortie, GitHub Releases dit
**ce qui change** dedans.

## 2. Carte fiabilité × pertinence

![Carte des sources](carte-sources.png)

| Quadrant | Sources | Ce qu'on en fait |
|----------|---------|------------------|
| À automatiser en priorité (fiable et pertinent) | GitHub llama.cpp, GitHub Ollama, Bibliothèque Ollama, HF Hub modèles GGUF, PyPI llama-cpp-python, GitHub ONNX Runtime, PyPI onnxruntime | Collecte automatique quotidienne dans n8n |
| À surveiller de loin (fiable mais peu ciblé) | arXiv cs.LG, arXiv cs.CL, HF Daily Papers, Blog Hugging Face | Collecte avec filtre strict sur les mots-clés de la fiche besoin |
| Signaux à recouper (pertinent mais peu fiable) | Reddit r/LocalLLaMA | Suivi manuel dans Inoreader ; liste des signaux faibles, jamais diffusé sans confirmation par une source primaire |
| À écarter (ni fiable ni pertinent) | Tutoriels « IA sans GPU » sans auteur ni source, vidéos promotionnelles | Non suivis : souvent recopiés, parfois générés par IA, versions inventées |

Pourquoi arXiv est « de loin » alors qu'il est primaire : des centaines d'articles par jour, dont une petite
part seulement porte sur l'IA frugale. C'est une question de **pertinence**, pas de fiabilité.

**Point d'attention pour la collecte** : llama.cpp publie **plusieurs versions par jour** (numérotées b1234,
b1235…). Sans filtre, il noierait le registre. On ne garde que les versions dont les notes contiennent les
mots-clés de la fiche besoin.

## 3. Test manuel des sources (lecteur RSS Inoreader, 2026-12-12)

Flux ajoutés un par un dans Inoreader (4 dossiers : Outils légers, Versions Python, Recherche, Analyses et
signaux), puis lecture des publications récentes. Liste exportée : `mes-flux.opml`.

| Source | Le flux répond ? | Rythme observé | Utile ? | Décision |
|--------|------------------|----------------|---------|----------|
| GitHub Releases llama.cpp | Oui | **Plusieurs versions par jour** (b13177 à b13209 en quelques jours) | Oui, mais beaucoup de bruit (corrections techniques, builds macOS) | Conservé, avec **filtre obligatoire** sur les mots-clés dans n8n |
| GitHub Releases Ollama | Oui | Plusieurs versions par mois | Oui : nouveaux modèles pris en charge | Conservé |
| GitHub Releases ONNX Runtime | Oui | Très peu d'entrées affichées (3) | Oui, détail des nouveautés | Conservé, en complément de PyPI |
| PyPI onnxruntime | Oui | Environ 1 version par mois (1.32.0 le 13 nov., 1.31.1 le 26 oct.) | Oui, pour savoir quand mettre à jour | Conservé |
| PyPI llama-cpp-python | Oui | 1 à 2 versions par mois (0.3.37 le 15 nov., 0.3.36 le 1er oct.) | Oui | Conservé |
| arXiv cs.LG | Oui | **Des centaines d'articles par jour** ; sur un échantillon de 47 titres, 1 ou 2 seulement liés au sujet | Peu ciblé | Conservé avec **filtre strict** sur les mots-clés |
| arXiv cs.CL | Oui | Gros volume en semaine ; **vide le week-end** (pas d'annonces arXiv le samedi et le dimanche) | Peu ciblé | Conservé avec filtre strict ; ne pas s'inquiéter d'un flux vide le week-end |
| Blog Hugging Face | Oui | 2 à 3 articles par jour | En partie : par exemple « Qwen 4 on-device » (4 déc.), « Ash … built for the edge » (4 déc.), petits modèles sur matériel local (9 déc.) | Conservé avec filtre sur les mots-clés |
| Reddit r/LocalLLaMA | Oui dans Inoreader ; **non dans n8n (erreur 404)** | Très actif, plusieurs messages par heure | Signaux faibles | **Retiré de la collecte automatique** : Reddit bloque les requêtes venant d'un serveur et limite l'aspiration dans ses conditions d'utilisation. Suivi à la main dans Inoreader, jamais diffusé sans recoupement |

Les sources en API JSON (HF Hub, Daily Papers) et en page web (Bibliothèque Ollama) ne se lisent pas dans un
lecteur RSS : elles seront testées directement dans n8n par Bertrand.

**Conclusions du test** : les 9 flux fonctionnent dans Inoreader ; 8 sur 9 fonctionnent dans n8n (Reddit bloqué). Deux sources demandent un filtre dès la collecte
(llama.cpp à cause du nombre de versions, arXiv à cause du volume hors sujet). Les flux PyPI sont calmes
(une version par mois environ) : ils servent surtout aux alertes de mise à jour.

## 4. Cadre légal de la collecte

- Toutes les sources sont publiques et proposent un flux ou une API : pas d'aspiration de pages, sauf la
  bibliothèque Ollama. Avant de la collecter, lire `https://ollama.com/robots.txt` et respecter ses règles.
- Reddit : ses conditions d'utilisation limitent l'aspiration automatique, et il bloque les requêtes de notre
  serveur n8n. Il n'est donc **pas collecté automatiquement** : lecture manuelle dans Inoreader. Si un message
  est cité, on garde seulement le titre et le lien, jamais le nom de l'auteur (RGPD).
- Dans les briefs, on résume et on cite la source ; on ne recopie jamais un article entier (droit d'auteur).

## 5. Historique des modifications

- 2026-12-12 : première carte de 12 sources pour le sujet IA frugale.
- 2026-12-12 : test manuel des 9 flux RSS et Atom dans Inoreader ; filtres décidés pour llama.cpp et arXiv.
- 2026-12-12 : flux Reddit bloqué dans n8n (erreur 404) ; retiré de la collecte automatique, conservé en suivi
  manuel dans Inoreader (constat de Bertrand lors de la construction du workflow de collecte).
- 2026-12-12 : API Hugging Face : passage des 50 derniers modèles GGUF créés aux 20 modèles GGUF en tendance
  (des centaines de copies quantifiées sont publiées chaque jour, trop de bruit ; constat de Bertrand).
