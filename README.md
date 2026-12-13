# Veille IA frugale : modèles et outils légers pour les connexions et le matériel limités

Projet final · Veille technologique · Bachelor 3 IABD · Keyce · 2026-2027
Enseignant : Evaris Fomekong

Chaîne de veille automatisée qui surveille chaque jour les modèles et outils d'IA capables de tourner sur un PC
modeste, sans carte graphique et avec peu de connexion (llama.cpp, Ollama, GGUF, petits modèles ouverts,
ONNX Runtime). Chaque lundi, elle produit un brief relu par l'équipe et l'envoie sur Telegram, Discord et WhatsApp.

---

## 1. Le problème que résout notre veille

Un étudiant ou une PME au Cameroun veut utiliser l'IA mais n'a **ni carte graphique ni bonne connexion**.
Il ne sait pas quel modèle peut tourner sur son PC, combien de Mo il faudra télécharger, ni quel outil choisir.
Chaque semaine sortent de nouveaux modèles et de nouvelles versions.

Notre veille fait ce tri à sa place et lui dit chaque semaine, en une page : quel modèle léger essayer, **quelle
taille il fait et quelle mémoire il demande**, et quelle mise à jour faire.

| | |
|---|---|
| **Question de veille** | Quel modèle ou outil léger peut tourner sur un PC modeste, avec peu de connexion ? |
| **Destinataire** | Étudiants et PME qui n'ont ni carte graphique ni bonne bande passante |
| **Produits suivis** | llama.cpp, Ollama, quantification (GGUF), petits modèles ouverts, ONNX Runtime |
| **Livrables** | Alertes et brief hebdomadaire sur Telegram, Discord et WhatsApp ; espace Notion (Briefs, Radar, Modèles suivis, À propos) ; fiches Obsidian |

Détails : [`fiche-besoin.yaml`](fiche-besoin.yaml) (v1.1) et [`sources.md`](sources.md)
(12 sources justifiées, carte fiabilité × pertinence, cadre légal).

## 2. L'équipe

| Rôle | Mission | Membre | GitHub |
|------|---------|--------|--------|
| P1 | Chef de projet et cadrage | Luc | @Luc2005344 |
| P2 | n8n : collecte, classement via Hermes, alertes (workflow 1) | Bertrand | @CodeBertrand |
| P3 | Registre Google Sheets et export (workflow 2) | Calixta | @CalixtaND |
| P4 | Hermes Agent : classement, rédaction, fiches Obsidian, envoi sur 3 canaux | Cédric | @Cedvianney |
| P5 | Obsidian (organisation du coffre), Notion et publication (workflow 3) | Alyzée | @alyzee-chan |
| P6 | GitHub, sécurité et soutenance | Chloé | @Helena14-K |

Machine hôte (n8n + Hermes) : PC d'Alyzée.

## 3. Les 6 étapes du cycle de veille dans notre chaîne

| Étape du cycle | Ce qu'on fait | Outil | Responsable | Trace dans le dépôt |
|----------------|---------------|-------|-------------|---------------------|
| 1. Besoin | Pour qui, sur quoi, pour décider quoi | Fiche YAML | Luc | `fiche-besoin.yaml` |
| 2. Sourcing | 12 sources justifiées et testées | Carte des sources, Inoreader | Luc | `sources.md`, `carte-sources.png`, `mes-flux.opml` |
| 3. Collecte | Lire les sources chaque jour, filtrer, dédoublonner ; classement rapide par Hermes | n8n (workflow 1), Hermes via HTTP, Google Sheets | Bertrand, Cédric, Calixta | `n8n/collecte.json`, registre |
| 4. Analyse | Score sur 10 et décision de chaque élément ; Hermes rédige le brouillon et les fiches Obsidian | Registre, n8n (workflow 2), Hermes | Toute l'équipe, Calixta, Cédric | `veille/`, `brouillons/`, `coffre/` |
| 5. Diffusion | Relecture du brief, envoi sur 3 canaux, publication dans Notion | Hermes (cron), n8n (workflow 3), Notion | Binôme de la semaine, Cédric, Alyzée | `valides/`, `n8n/publication.json` |
| 6. Retour | Retirer les sources inutiles, ajuster mots-clés et catégories, bilan | Point d'équipe du dimanche | Luc, toute l'équipe | `planning.md`, `bilan.md`, historique Git |

## 4. Schéma de la chaîne

```
Sources (RSS, Atom, API, page web)
   │  chaque jour à 8 h
   ▼
n8n (workflow 1) : collecte, filtre, dédoublonne
   │  requête HTTP vers Hermes : classement urgent / à lire / hors sujet
   ├──► Telegram + Discord + WhatsApp : alerte si urgent
   ▼
Google Sheets : registre ◄── ÉQUIPE : score sur 10, décision, taille du modèle
   │  chaque lundi 8 h, n8n (workflow 2) exporte les éléments retenus
   ▼
veille/semaine-AAAA-MM-JJ.json
   │  lundi 9 h, tâche cron Hermes + SKILL.md brief-veille
   ├──► coffre/ : fiches Obsidian créées ou mises à jour (une par outil ou modèle)
   ▼
brouillons/brief-AAAA-MM-JJ.md
   │
   ▼
BINÔME DE LA SEMAINE : relecture, corrections, déplacement dans valides/
   │
   ├──► n8n (workflow 3) : publication dans Notion (Briefs, Radar, Modèles suivis, À propos)
   └──► tâche cron Hermes : message rédigé envoyé sur Telegram + Discord + WhatsApp
```

**Deux contrôles humains obligatoires** : la qualification de chaque élément dans le registre, et la relecture
du brief. Hermes n'envoie et n8n ne publie **que les briefs présents dans `valides/`**.

| Outil | Rôle |
|-------|------|
| n8n | Collecte, export du lundi, publication dans Notion (3 workflows) |
| Hermes Agent | Classement rapide (appelé par n8n), rédaction du brief, fiches Obsidian, envoi sur 3 canaux |
| Google Sheets | Registre de veille : une ligne par élément |
| Obsidian | Carnet : une fiche par outil ou modèle suivi |
| Notion | Vitrine pour le destinataire, sur plusieurs pages |
| Telegram, Discord, WhatsApp | Alertes urgentes et brief hebdomadaire |
| GitHub | Traçabilité : tout est versionné |

## 5. Structure du dépôt

```
veille-ia-frugale/
├── README.md
├── fiche-besoin.yaml
├── sources.md
├── carte-sources.png
├── mes-flux.opml
├── planning.md
├── bilan.md
├── n8n/                    # collecte.json, export.json, publication.json
├── hermes/skills/
│   ├── classement/SKILL.md     # classement rapide appelé par n8n
│   └── brief-veille/SKILL.md   # rédaction du brief, fiches Obsidian, message des canaux
├── coffre/                 # coffre Obsidian (fiches créées par Hermes, modèles)
├── veille/                 # fichiers exportés par n8n chaque lundi
├── brouillons/             # briefs écrits par Hermes
├── valides/                # briefs relus et corrigés par l'équipe
├── .env.example
└── .gitignore
```

## 6. Mode d'emploi

### Lancer n8n (sur la machine hôte)

Depuis le dossier qui contient le dépôt :

```bash
docker volume create n8n_data
docker run -d --restart always --name n8n -p 5678:5678 \
  -e GENERIC_TIMEZONE=Africa/Douala -e TZ=Africa/Douala \
  -e N8N_RESTRICT_FILE_ACCESS_TO=/home/node/veille \
  -e 'NODES_EXCLUDE=["n8n-nodes-base.executeCommand"]' \
  -v n8n_data:/home/node/.n8n \
  -v ./veille-ia-frugale:/home/node/veille \
  docker.n8n.io/n8nio/n8n:stable
```

Puis ouvrir http://localhost:5678 et importer les workflows du dossier `n8n/` (menu ⋯ → Import from File).

L'option `NODES_EXCLUDE` réactive le nœud **Local File Trigger** (désactivé par défaut depuis n8n 2),
nécessaire au workflow de publication, tout en laissant **Execute Command** désactivé : n8n ne peut pas
lancer de commandes sur la machine hôte. **Sous Windows avec Git Bash ou MSYS2 (machine hôte d'Alyzée)** : Git Bash transforme les chemins qui
commencent par `/` (par exemple `/home/node/veille` devient `C:/Program Files/Git/home/node/veille`), ce qui
casse le montage du dépôt. Il faut désactiver cette conversion et donner à Docker le chemin au format Windows :

```bash
cd "/d/ANNEE 3 KEYCE/SEMESTRE 1/Veille Technologie/FINAL"
MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL="*" docker run -d --restart always --name n8n -p 5678:5678 -e GENERIC_TIMEZONE=Africa/Douala -e TZ=Africa/Douala -e N8N_RESTRICT_FILE_ACCESS_TO=/home/node/veille -e 'NODES_EXCLUDE=["n8n-nodes-base.executeCommand"]' -v n8n_data:/home/node/.n8n -v "$(pwd -W)/Veille-IA-frugale:/home/node/veille" docker.n8n.io/n8nio/n8n:stable
```

Vérification du montage :

```bash
MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL="*" docker exec n8n ls -la /home/node/veille
```

### Le cycle de chaque semaine

| Quand | Qui | Quoi |
|-------|-----|------|
| Chaque jour, 8 h | n8n + Hermes | Collecte, classement, ajout au registre, alerte si urgent |
| Chaque jour | Membre de garde | Score, décision et taille des nouveaux éléments |
| Lundi, 8 h | n8n | Export des éléments retenus dans `veille/` |
| Lundi, 9 h | Hermes | Fiches Obsidian et brouillon dans `brouillons/` |
| Lundi / mardi | Binôme | Relecture, commit, déplacement dans `valides/`, commit |
| Aussitôt | n8n | Publication dans Notion |
| Mardi, 18 h | Hermes | Message du brief sur Telegram, Discord et WhatsApp |

## 7. Configuration des connexions

Chaque responsable coche « État » quand c'est fait et corrige les étapes si la réalité a été différente.
Aucun jeton n'est écrit ici.

| Service | Responsable | Étapes | État |
|---------|-------------|--------|------|
| Dépôt GitHub | Chloé | Dépôt privé, invitations, `.gitignore`, `.env.example`, dossiers | ⬜ |
| Docker et machine hôte | Alyzée | Docker Desktop installé, dépôt cloné, PC allumé chaque jour à 8 h | ⬜ |
| Google Sheets | Calixta | Projet Google Cloud, API Sheets, compte de service, clé dans un credential n8n, Sheet partagé avec le compte de service | ⬜ |
| Modèle de langage | Cédric | Clé OpenRouter ou Gemini (ou Ollama en local), dans `~/.hermes/.env` | ⬜ |
| Hermes : point d'entrée HTTP | Cédric | Activer l'adresse que n8n appelle pour le classement (voir la documentation de Hermes) | ⬜ |
| Telegram | Cédric, Bertrand | Bot créé avec @BotFather ; jeton dans `~/.hermes/.env` et dans un credential n8n | ⬜ |
| Discord | Cédric, Bertrand | Webhook ou bot du salon ; passerelle Hermes et nœud Discord de n8n | ⬜ |
| WhatsApp | Cédric | Passerelle WhatsApp de Hermes (vérifier dans sa documentation) | ⬜ |
| Notion | Alyzée | Intégration interne, jeton dans un credential n8n, pages partagées avec l'intégration | ⬜ |

## 8. Règles de l'équipe

- **Aucun secret dans le dépôt** : les jetons vont dans les credentials de n8n ou dans `~/.hermes/.env`.
  Vérifier avec `git diff --staged` avant chaque commit.
- Avec un modèle cloud gratuit, on n'envoie **que des contenus publics**.
- Hermes ne diffuse que les briefs de `valides/`. Les droits de ses tâches planifiées sont limités au strict
  nécessaire (lecture et écriture de fichiers, envoi sur les canaux).
- Chacun commite son propre travail, avec son propre compte, au fil de l'eau.
- Messages de commit : `type(portée): description`, par exemple `feat(n8n): filtre des versions de llama.cpp`.
  Un brouillon et sa version validée font l'objet de deux commits distincts.

## 9. Machine hôte et fonctionnement automatique

La chaîne tourne en continu sur le PC d'Alyzée (Windows, 64 Go de RAM, Docker Desktop). Ce PC doit rester allumé, session ouverte, sans mise en veille.

| Quand | Ce qui se passe tout seul |
|-------|---------------------------|
| Chaque jour à 8 h | n8n collecte, filtre, dédoublonne, fait classer chaque élément par Hermes, puis l'ajoute au registre Google Sheets |
| Lundi à 8 h | n8n exporte les éléments « retenu » de la semaine dans `veille/semaine-AAAA-MM-JJ.json` |
| Lundi à 9 h | Hermes rédige le brouillon dans `brouillons/` et met à jour les fiches du coffre Obsidian |
| Après relecture | Le binôme déplace le brief dans `valides/` ; n8n crée la page dans Notion et prévient l'équipe |

n8n tourne dans Docker avec `--restart always` : il redémarre seul avec Docker Desktop, qui démarre avec la session Windows.

## 10. Les connexions en détail

Aucun secret n'est dans ce dépôt. Chaque jeton est rangé dans les credentials de n8n ou dans le dossier de données de Hermes.

| Service | Ce qui a été créé | Où est le secret |
|---------|-------------------|------------------|
| Google Sheets | Projet Google Cloud `veille-ia-frugale`, API Google Sheets et Google Drive activées, compte de service `n8n-veille` ; le registre est partagé en Éditeur avec l'adresse de ce compte | Credential n8n « Google - registre veille » (mode Service Account) |
| Notion | Connexion développeur « Veille IA frugale n8n » (jeton d'API ; lecture, mise à jour et insertion de contenu ; aucune information d'utilisateur), avec accès à la page « Veille IA frugale » | Credential n8n « Notion Veille IA frugale » |
| Modèle de langage | Clé API Anthropic dédiée au projet, modèle Claude Sonnet 5.5 (effort medium), utilisé uniquement par Hermes. Seuls des contenus publics lui sont envoyés | Coffre d'identifiants de Hermes (`hermes auth add anthropic --type api-key`) |
| n8n vers Hermes | Serveur API de Hermes, port 8642, accessible seulement depuis le PC hôte ; n8n l'appelle sur `http://host.docker.internal:8642/v1/chat/completions` | Clé du serveur API dans le `.env` de Hermes et credential n8n « Hermes API locale » (Header Auth) |
| Telegram | Bot créé avec @BotFather, groupe de l'équipe, bot administrateur du groupe ; identifiant du groupe : `-1005833494783` | Credential n8n « Telegram - bot veille » |
| Discord | Bot (à la demande de l'enseignant) sur le serveur « Veille IA frugale », salon `#veille-ia-frugale` (identifiant `1581597074166644803`), droits : envoyer des messages, joindre des fichiers, intégrer des liens, lire l'historique | Credential n8n du bot Discord |

Les jetons ne passent que par message privé vers la personne qui configure la machine hôte, puis le message est supprimé. Ils seront régénérés après la soutenance.

## 11. Hermes sur la machine hôte

- Hermes Agent v1.0.0, installé avec Hermes Desktop. Sous Windows, ses données sont dans `%LOCALAPPDATA%\hermes`, et non dans `~/.hermes`.
- Hermes se lance toujours dans un terminal normal, jamais en administrateur.
- Les compétences du dépôt sont copiées dans `%LOCALAPPDATA%\hermes\skills\veille-ia-frugale\`. Après chaque modification d'un `SKILL.md` dans le dépôt, il faut le recopier :

```
copy /Y "hermes\skills\brief-veille\SKILL.md" "%LOCALAPPDATA%\hermes\skills\veille-ia-frugale\brief-veille\SKILL.md"
copy /Y "hermes\skills\classement\SKILL.md" "%LOCALAPPDATA%\hermes\skills\veille-ia-frugale\classement\SKILL.md"
```

- Droits limités : seuls les outils de fichiers, de compétences, de mémoire, de liste de tâches, de recherche dans les sessions et de questions sont activés. Recherche web, navigateur, terminal, exécution de code, contrôle de l'ordinateur, délégation, création de tâches planifiées et génération d'images sont désactivés (`hermes tools`).
- Tâche planifiée « Brief IA frugale - redaction du lundi » : `0 9 * * 1`, dossier de travail = racine du dépôt. Elle n'écrit rien si l'export de la semaine est absent ou vide.
- Passerelle installée avec `hermes gateway install` : la tâche Windows `Hermes_Gateway` la relance à chaque ouverture de session.

## 12. Bonus : l'appli mobile (PWA) et les notifications push

L'appli **Veille IA frugale** affiche les alertes urgentes et les briefs publiés, et fait sonner le téléphone à
chaque nouveauté. C'est une application web installable (PWA) : pas de magasin d'applications à passer.

- Adresse : https://alyzee-chan.github.io/veille-ia-frugale-app/
- Code : dépôt public `alyzee-chan/veille-ia-frugale-app` (hébergé par GitHub Pages)
- Onglets : Accueil, Alertes, Briefs, Chaîne (le fonctionnement en 8 étapes), Équipe

### Comment elle est alimentée

```
Collecte n8n ── « Est urgent ? » (true) ──┬── Telegram, Discord, e-mail (avec le lien de l'appli)
                                          ├── Push appli alerte (OneSignal) ──► le téléphone sonne
                                          └── Lire data.json ► Ajouter les alertes ► Écrire data.json (GitHub)

Publication n8n ── Créer la page Notion ──┬── Telegram, Discord, e-mail (avec le lien de l'appli)
                                          ├── Push appli brief (OneSignal) ──► le téléphone sonne
                                          └── Lire data.json ► Ajouter le brief ► Écrire data.json (GitHub)
```

- `data.json` (dans le dépôt de l'appli) contient les 50 dernières alertes et les 30 derniers briefs.
  n8n le met à jour par l'API GitHub : un commit « … ajoute(s) par n8n » par mise à jour.
- L'appli lit `data.json` directement sur GitHub, donc une nouveauté apparaît en quelques secondes, sans attendre
  le redéploiement de GitHub Pages. Si GitHub ne répond pas, elle lit la copie du site, puis sa copie hors ligne.
- Les notifications passent par **OneSignal** (offre gratuite), vers le segment `Total Users`.

### Installer l'appli sur son téléphone

1. Android : ouvrir l'adresse dans Chrome, menu ⋮ → « Installer l'application ».
   iPhone : Safari → Partager → « Sur l'écran d'accueil », puis ouvrir l'appli depuis l'icône.
2. Onglet Alertes : toucher la cloche, puis « Autoriser ». La cloche s'allume quand l'abonnement est actif.

### Connexions utilisées (aucune clé dans les dépôts)

| Credential n8n | Rôle | Remarque |
|----------------|------|----------|
| `GitHub - appli veille` (Header Auth, `Bearer …`) | Lire et écrire `data.json` | Token « fine-grained » limité au dépôt de l'appli, droit Contents uniquement, expire le 12 janvier 2027 |
| `OneSignal - appli veille` (Header Auth, `Key …`) | Envoyer les notifications | Clé REST API OneSignal, gardée seulement dans n8n |

L'**App ID** OneSignal est écrit dans `app.js` : ce n'est pas un secret, il est fait pour être public.
Le dépôt de l'appli est public et ne contient que des informations déjà publiées (titres, liens, briefs validés).

### Tester

Déposer un faux brief dans `valides/`, attendre une minute : page Notion, messages sur les 3 canaux, sonnerie du
téléphone, brief visible dans l'onglet Briefs. Ensuite, supprimer le fichier et la page Notion, puis remettre
`data.json` à `{"mis_a_jour":"","alertes":[],"briefs":[]}` (en UTF-8 **sans BOM**, sinon n8n ne peut plus le lire).
Toujours faire `git pull` avant de modifier le dépôt de l'appli : n8n y écrit tout seul.
