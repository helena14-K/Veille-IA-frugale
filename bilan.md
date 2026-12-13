# Bilan de la veille IA frugale

Période couverte : du 12 au 14 décembre 2026 (rendu du 14 décembre 2026). Équipe : Luc, Bertrand, Calixta, Cédric, Alyzée, Chloé.

## 1. Les chiffres

Source : registre Google Sheets et historique des exécutions n8n, relevés le 13 décembre 2026 au soir.

| Indicateur | Valeur |
|------------|--------|
| Éléments collectés par n8n | 10 (une seconde collecte le 13 décembre au soir a ré-ajouté 9 doublons, supprimés du registre) |
| Éléments qualifiés par l'équipe | 10 |
| Éléments retenus | 3 sur 10 (30 %) : Spark2.5 dans llama.cpp, Ollama v0.40.22-rc1, article du blog Hugging Face sur les petits modèles de langage |
| Taux d'accord entre la catégorie de l'IA et la décision de l'équipe | 80 % (8 sur 10) |
| Briefs publiés | 1 (semaine du 13 décembre 2026), relu et signé avant publication |
| Exécutions de la collecte quotidienne | [nombre], depuis le 13 décembre 2026 |

Règle du taux d'accord : « hors sujet » correspond à « écarté » ; « urgent » ou « à lire » correspondent à « retenu ». Les éléments « à vérifier » ne sont pas comptés.

Détail de l'accord :

| Catégorie proposée par Hermes | Retenu par l'équipe | Écarté par l'équipe |
|---|---|---|
| urgent ou à lire (1) | 1 : Ollama rc1 (accord) | 0 |
| hors sujet (9) | 2 : Spark2.5 et l'article HF (désaccord) | 7 (accord) |

## 2. Les sources

**Utiles**
- Les releases GitHub de llama.cpp et d'Ollama : sources primaires, datées, au cœur du sujet. Deux des trois éléments retenus en viennent.
- L'API Hugging Face des modèles GGUF tendance : elle fait remonter les nouveaux modèles quantifiés.
- Le blog Hugging Face : le troisième élément retenu (retour d'expérience sur les petits modèles de langage).

**Peu utiles ou bruyantes**
- Hugging Face Daily Papers : beaucoup d'articles hors sujet (robotique, agents) qui passaient le filtre à cause de mots trop larges comme « offline » ou « security ». Nous avons créé une liste de mots-clés plus stricte pour les articles.
- Les releases de llama.cpp : de nombreuses versions ne concernent que la compilation ou les tests (macOS, CI). Un filtre les retire.
- Reddit : flux inaccessible depuis n8n (erreur 404). Gardé en lecture manuelle dans Inoreader.

## 3. Les erreurs de l'IA repérées

- **Instabilité** : la même release d'Ollama (v0.40.22) a été classée « à lire » le 12 décembre, puis « hors sujet » le 13 décembre.
- **Sévérité** : le 13 décembre, Hermes a classé 9 éléments sur 10 en « hors sujet ». L'équipe en a pourtant retenu 2 (Spark2.5 et l'article HF) : Hermes est trop sévère sur les éléments utiles mais indirects.
- **Règle du brief trop stricte** : la compétence de rédaction sautait tout élément classé « hors sujet » par l'IA, même retenu par l'équipe. Le brief n'aurait contenu qu'un élément sur trois. Correction : la décision de l'équipe prime toujours sur la catégorie de l'IA (commit `999c6e7`).
- **Consignes de format** : lors du premier test, Hermes a ajouté une phrase avant le JSON demandé. Une consigne système stricte et une extraction du JSON dans n8n ont réglé le problème.
- **Valeur par défaut** : dans une fiche Obsidian de test, Hermes a rempli l'anneau du Radar alors qu'aucune donnée ne l'indiquait. La compétence a été corrigée.
- **Brouillon du 13 décembre** : relu sans correction de fond ; les rubriques et les sources étaient justes après la correction ci-dessus (voir `brouillons/` puis `valides/` dans l'historique Git).

## 4. Ce qui a marché

- La chaîne complète tourne seule sur un PC hôte : collecte et classement chaque jour à 8 h, export le lundi à 8 h, brouillon de Hermes à 9 h, publication dans Notion dès qu'un brief arrive dans `valides/`.
- Le premier vrai brief (semaine du 13 décembre) a suivi tout le cycle : export, brouillon de Hermes, relecture humaine, validation, publication automatique.
- Hermes classe chaque élément avec une raison, sans mélanger les éléments entre eux.
- Les garde-fous de Hermes : pas d'invention (« à vérifier »), rien d'écrit si l'export est vide, jamais d'écriture dans `valides/`.
- Aucun secret dans le dépôt (vérification automatique avant chaque commit), et un agent aux droits limités.

## 5. Ce que nous changerions

- Utiliser un petit modèle local (Ollama) pour le classement : cohérent avec notre sujet, sans coût ni quota.
- Ne plus dépendre d'un seul PC hôte (un petit serveur, ou un hébergement).
- Ne jamais vider l'historique anti-doublons de n8n en production : lors des tests, cela a fait ré-ajouter 9 éléments déjà présents au registre.
- Commencer la collecte plus tôt : elle n'a démarré que le 13 décembre, après deux changements de sujet.
- Donner à Hermes la page des modèles (taille, mémoire nécessaire) pour réduire les « à vérifier ».
- Ajouter WhatsApp par l'API officielle de Meta (Cloud API), qui demande un numéro dédié et des modèles de messages approuvés.

## 6. Diffusion et bonus

- **Canaux** : chaque alerte urgente part sur Telegram, Discord et par e-mail ; chaque brief publié crée une page Notion et part sur les mêmes canaux. Tous les messages contiennent le lien de l'appli.
- **Appli mobile (PWA)** : alertes et briefs consultables sur téléphone, installable sans magasin d'applications, avec notifications push (OneSignal). n8n met à jour ses données par l'API GitHub.
- **Appel téléphonique** : pour une alerte urgente, un serveur Asterisk appelle le téléphone de garde (Linphone), lit un message vocal en français, puis transfère l'appel vers toute l'équipe si l'on appuie sur 1.
- Difficultés : GitHub Pages mettait jusqu'à 11 minutes à se mettre à jour (l'appli lit maintenant les données directement sur GitHub) ; un caractère invisible (BOM) en tête de fichier bloquait la lecture par n8n ; le réseau entre les téléphones et le serveur a demandé des règles de pare-feu.

## 7. Contribution de chaque membre

Commits comptés le 13 décembre 2026 au soir (`git shortlog -sn --all`).

| Membre | Rôle | Réalisations principales | Commits |
|--------|------|--------------------------|---------|
| Luc | P1 · Chef de projet et cadrage | Fiche besoin, sources et carte, README, planning, qualification du registre, bilan | 22 |
| Bertrand | P2 · Collecte n8n et canaux | Workflow de collecte et filtres, bots Telegram et Discord | 3 |
| Calixta | P3 · Registre et export | Registre Google Sheets et indicateurs, export hebdomadaire | 3 |
| Cédric | P4 · Hermes | Absent ; tâches reprises par Luc et Alyzée | 0 |
| Alyzée | P5 · Hermes, Notion, publication | Hôte de la chaîne, Hermes et ses compétences, publication Notion, e-mail, appli mobile, notifications, téléphonie | 15 |
| Chloé | P6 · GitHub, sécurité, soutenance | Dépôt GitHub, règles de sécurité, diaporama | 6 |
