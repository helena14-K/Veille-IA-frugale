# Bilan de la veille IA frugale

Période couverte : du 12 décembre 2026 au [date du rendu]. Équipe : Luc, Bertrand, Calixta, Cédric, Alyzée, Chloé.

## 1. Les chiffres

Source : onglet `indicateurs` du registre Google Sheets, relevé le [date].

| Indicateur | Valeur |
|------------|--------|
| Éléments collectés par n8n | [nombre] |
| Éléments qualifiés par l'équipe | [nombre] |
| Éléments retenus | [nombre] ([part] %) |
| Taux d'accord entre la catégorie de l'IA et la décision de l'équipe | [taux] % |
| Briefs publiés | [nombre] |
| Exécutions de la collecte quotidienne | [nombre], depuis le 13 décembre 2026 |

Règle du taux d'accord : « hors sujet » correspond à « écarté » ; « urgent » ou « à lire » correspondent à « retenu ». Les éléments « à vérifier » ne sont pas comptés.

## 2. Les sources

**Utiles**
- Les releases GitHub de llama.cpp et d'Ollama : sources primaires, datées, au cœur du sujet.
- L'API Hugging Face des modèles GGUF tendance : elle fait remonter les nouveaux modèles quantifiés.
- [à compléter avec les chiffres par source]

**Peu utiles ou bruyantes**
- Hugging Face Daily Papers : beaucoup d'articles hors sujet (robotique, agents) qui passaient le filtre à cause de mots trop larges comme « offline » ou « security ». Nous avons créé une liste de mots-clés plus stricte pour les articles.
- Les releases de llama.cpp : de nombreuses versions ne concernent que la compilation ou les tests (macOS, CI). Un filtre les retire.
- Reddit : flux inaccessible depuis n8n (erreur 404). Gardé en lecture manuelle dans Inoreader.

## 3. Les erreurs de l'IA repérées

- **Instabilité** : la même release d'Ollama (v0.40.22) a été classée « à lire » le 12 décembre, puis « hors sujet » le 13 décembre.
- **Sévérité** : le 13 décembre, Hermes a classé 9 éléments sur 10 en « hors sujet ». [Comparer avec les décisions de l'équipe.]
- **Consignes de format** : lors du premier test, Hermes a ajouté une phrase avant le JSON demandé. Une consigne système stricte et une extraction du JSON dans n8n ont réglé le problème.
- **Valeur par défaut** : dans une fiche Obsidian de test, Hermes a rempli l'anneau du Radar alors qu'aucune donnée ne l'indiquait. La compétence a été corrigée.
- [Corrections apportées au premier brouillon : voir l'écart entre `brouillons/` et `valides/` dans l'historique Git.]

## 4. Ce qui a marché

- La chaîne complète tourne seule sur un PC hôte : collecte et classement chaque jour à 8 h, export le lundi à 8 h, brouillon de Hermes à 9 h, publication dans Notion dès qu'un brief arrive dans `valides/`.
- Hermes classe chaque élément avec une raison, sans mélanger les éléments entre eux.
- Les garde-fous de Hermes : pas d'invention (« à vérifier »), rien d'écrit si l'export est vide, jamais d'écriture dans `valides/`.
- Aucun secret dans le dépôt, et un agent aux droits limités.

## 5. Ce que nous changerions

- Utiliser un petit modèle local (Ollama) pour le classement : cohérent avec notre sujet, sans coût ni quota.
- Ne plus dépendre d'un seul PC hôte (un petit serveur, ou un hébergement).
- Commencer la collecte plus tôt : elle n'a démarré que le 13 décembre, après deux changements de sujet.
- Donner à Hermes la page des modèles (taille, mémoire nécessaire) pour réduire les « à vérifier ».
- [À compléter après la soutenance.]
