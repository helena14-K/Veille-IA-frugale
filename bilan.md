# Bilan du projet de veille IA frugale

Projet final · Veille technologique B3 · Keyce · 2026-2027
Sujet : IA frugale, pour les connexions et le matériel limités
Destinataire : étudiants et PME qui n'ont ni carte graphique ni bonne bande passante
Rédaction : Luc (P1) et Calixta (P3), avec les apports de toute l'équipe.
Période couverte : du ____ au ____ (____ semaines de collecte).

> Modèle à remplir au fil du projet. Objectif final : 1 à 2 pages. Supprimer les consignes en italique avant le rendu.

---

## 1. Les chiffres

*Source : registre Google Sheets (Calixta), historique des exécutions n8n (Bertrand), sessions Hermes (Cédric).*

| Indicateur | Valeur |
|------------|--------|
| Jours de collecte (exécutions réussies / prévues) | __ / __ |
| Éléments collectés au total | __ |
| Éléments retenus | __ (__ %) |
| Éléments écartés | __ (__ %) |
| Alertes « urgent » envoyées (Telegram, Discord, WhatsApp) | __ |
| Briefs publiés dans Notion et envoyés sur les 3 canaux | __ |
| Fiches Obsidian créées par Hermes | __ |
| Commits dans le dépôt (total / par membre) | __ / voir section 7 |

### Éléments par source

| Source | Collectés | Retenus | Part retenue |
|--------|-----------|---------|--------------|
| GitHub Releases llama.cpp | | | |
| GitHub Releases Ollama | | | |
| GitHub Releases ONNX Runtime | | | |
| PyPI onnxruntime | | | |
| PyPI llama-cpp-python | | | |
| Hugging Face Hub : modèles GGUF | | | |
| Bibliothèque Ollama | | | |
| arXiv cs.LG | | | |
| arXiv cs.CL | | | |
| Hugging Face Daily Papers | | | |
| Blog Hugging Face | | | |
| Reddit r/LocalLLaMA | | | |

### Accord entre Hermes et l'équipe

*Comparer la colonne `categorie_ia` (proposée par Hermes) avec la décision de l'équipe. On compte un accord quand
Hermes a dit « urgent » ou « à lire » et que l'élément a été retenu, ou quand il a dit « hors sujet » et que
l'élément a été écarté.*

| | Retenu par l'équipe | Écarté par l'équipe |
|---|---|---|
| Hermes : urgent ou à lire | __ (accord) | __ (désaccord) |
| Hermes : hors sujet | __ (désaccord) | __ (accord) |

**Taux d'accord : __ %** (accords / total des éléments qualifiés).

### Ce que la veille a appris (propre au sujet)

*Les modèles légers repérés pendant le projet, avec leur taille et la mémoire demandée.*

| Modèle ou outil | Taille à télécharger | Mémoire nécessaire | Classement final du Radar |
|-----------------|----------------------|--------------------|---------------------------|
| | | | |

## 2. Les sources : utiles ou inutiles

- **Constats du test initial (12 déc.)** : les 9 flux RSS et Atom fonctionnent ; llama.cpp publie plusieurs
  versions par jour et arXiv publie beaucoup hors sujet, d'où des filtres dès la collecte ; arXiv est vide le
  week-end.
- Sources les plus utiles : ____
- Sources les moins utiles : ____
- Sources ajoutées ou retirées en cours de projet : ____

## 3. Les erreurs de l'IA repérées

*Tirées des relectures des brouillons (Cédric tient la liste). Pour chaque erreur : semaine, ce que Hermes a
écrit, ce qui était juste, la règle du SKILL.md concernée, et la correction apportée au SKILL.md.
Attention particulière aux tailles et à la mémoire des modèles : un chiffre inventé trompe directement le
destinataire.*

| Semaine | Erreur de Hermes | Correction | Modification du SKILL.md |
|---------|------------------|------------|--------------------------|
| | | | |

*Noter aussi les erreurs de classement (éléments mal classés « urgent » ou « hors sujet »).*

## 4. La diffusion sur plusieurs canaux

*Telegram, Discord, WhatsApp, Notion : lesquels ont bien marché, lesquels ont posé problème, et pourquoi.*

- ____

## 5. Ce qui a marché, ce qui n'a pas marché

- **Changements de sujet** : deux sujets abandonnés avant l'IA frugale (le premier était l'exemple du cours,
  le second a été jugé moins adapté par l'équipe). Leçon : ____
- Ce qui a marché : ____
- Ce qui n'a pas marché, et pourquoi : ____
- Pannes de la chaîne (PC éteint, quota du modèle dépassé, connexion coupée, credential expiré…) et leur durée : ____

## 6. Ce que nous changerions

- ____
- ____

## 7. Contribution de chaque membre

| Membre | Rôle | Réalisations principales | Commits |
|--------|------|--------------------------|---------|
| Luc | P1 · Chef de projet et cadrage | Fiche besoin, 12 sources et carte, test Inoreader, README, planning, bilan | |
| Bertrand | P2 · n8n collecte, classement via Hermes, alertes | | |
| Calixta | P3 · Registre et export | | |
| Cédric | P4 · Hermes : classement, rédaction, fiches Obsidian, 3 canaux | | |
| Alyzée | P5 · Coffre Obsidian, Notion multi-pages, publication | | |
| Chloé | P6 · GitHub, sécurité, soutenance | | |
