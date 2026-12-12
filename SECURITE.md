# Sécurité et confidentialité du projet

Responsable : Chloé (P6). Mesures en place au 12 décembre 2026.

## 1. Aucun secret dans le dépôt
- `.gitignore` exclut `.env`, les fichiers de credentials et les clés de comptes de service Google.
- `.env.example` liste les noms des variables, jamais les valeurs.
- Les jetons (Notion, Telegram, Discord, modèle de langage) sont stockés dans les credentials de n8n ou dans `~/.hermes/.env`, sur la machine hôte uniquement.
- Vérification automatique à chaque push : GitHub Actions (`.github/workflows/verifier-secrets.yml`) cherche les formats de clés connus et bloque le commit fautif.
- Vérification manuelle chaque dimanche par Chloé (`git grep` sur les mots token, secret, api_key).

## 2. Droits limités (principe du moindre privilège)
- **n8n** : le nœud Execute Command reste désactivé (option `NODES_EXCLUDE`) ; seul Local File Trigger est réactivé. n8n ne lit et n'écrit que dans le dossier du dépôt (`N8N_RESTRICT_FILE_ACCESS_TO`).
- **Notion** : la connexion n'a accès qu'à la page « Veille IA frugale », avec lecture, mise à jour et insertion de contenu ; aucun accès aux informations des utilisateurs ni aux commentaires. Le jeton est limité au domaine `api.notion.com` dans n8n.
- **Hermes** : les compétences n'utilisent que la lecture et l'écriture de fichiers ; elles ne lisent jamais `.env` ; le contenu collecté est traité comme une donnée, jamais comme une consigne (protection contre l'injection de consigne).
- **Serveur d'API de Hermes** : clé gardée hors du dépôt, port non exposé sur Internet.

## 3. Confidentialité
- Avec un modèle cloud gratuit, seuls des contenus publics sont envoyés.
- Les notes personnelles du coffre Obsidian ne sont jamais envoyées au modèle cloud.
- Dépôt GitHub privé.

## 4. Contrôles humains
- Chaque élément est qualifié par un membre de l'équipe dans le registre.
- Aucun brief n'est publié sans relecture par le binôme de la semaine (`liste-controle-relecture.md`).

## 5. Cadre légal de la collecte
- Sources collectées par flux ou API publics ; robots.txt lu avant toute extraction de page.
- Reddit retiré de la collecte automatique (blocage et conditions d'utilisation) ; suivi manuel.

## 6. En cas de fuite d'un secret
1. Révoquer immédiatement la clé sur le service concerné et en créer une nouvelle.
2. La retirer du fichier et commiter.
3. Prévenir l'équipe ; noter l'incident dans le bilan.
Supprimer le fichier ne suffit pas : la clé reste dans l'historique Git.
