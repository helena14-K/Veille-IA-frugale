# Planning du projet de veille IA frugale

Tenu par : Luc (P1, chef de projet). Dernière mise à jour : 2026-12-12.
Date de rendu et de soutenance : **à confirmer avec l'enseignant**.

## 1. Les grandes étapes

Légende : ✅ fait · 🟡 en cours · ⬜ à faire

| Période | Objectif | Responsables | Fait |
|---------|----------|--------------|------|
| Sam. 12 déc. | Nouveau dépôt privé `Veille-IA-frugale`, `.gitignore`, `.env.example`, dossiers, contrôle des secrets | Chloé | ✅ |
| Sam. 12 déc. | Fiche besoin validée par l'enseignant, 12 sources, carte, test Inoreader, README | Luc | ✅ |
| 12 au 14 déc. | Docker installé sur le PC d'Alyzée, dépôt cloné, n8n lancé avec le dépôt monté | Alyzée | ✅ |
| 12 au 14 déc. | Compte de service Google et registre Google Sheets (8 colonnes + taille), onglet indicateurs | Calixta | ✅ |
| 12 au 14 déc. | Clé du modèle ; vérifier que Hermes peut être appelé en HTTP et envoyer sur WhatsApp | Luc (remplace Cédric), Alyzée | 🟡 |
| 14 au 16 déc. | n8n sur le PC d'Alyzée ; workflow de collecte avec classement par Hermes | Bertrand, Luc | 🟡 |
| **Mer. 16 déc.** | **La collecte tourne chaque jour à 8 h** et remplit le registre | Bertrand | ⬜ |
| 16 au 20 déc. | Début des gardes du registre | Tous | ⬜ |
| 16 au 20 déc. | Export du lundi (Calixta) ; SKILL.md, fiches Obsidian et crons (Luc, à la place de Cédric) ; Notion multi-pages et publication (Alyzée) | Calixta, Luc, Alyzée | 🟡 |
| **Lun. 21 déc.** | **Premier brief** : brouillon Hermes, relecture, publication Notion, envoi sur 3 canaux | Binôme Luc + Cédric | ⬜ |
| À partir du 28 déc. | Un brief par semaine ; améliorations (filtres, catégories, SKILL.md) ; Radar à jour | Tous | ⬜ |
| Avant le rendu | Bilan, livrables rassemblés, support de soutenance, répétition | Luc, Calixta, Chloé, tous | ⬜ |

> **Priorité absolue : la collecte quotidienne doit démarrer le mercredi 16 décembre au plus tard.**
> La régularité est notée : l'historique n8n et les commits doivent couvrir toute la durée du projet.

> **Fêtes de fin d'année** : la chaîne continue de tourner pendant les vacances (PC d'Alyzée allumé).
> Chacun prévient le groupe à l'avance s'il est absent et échange sa garde ou sa relecture.

## 2. Garde du registre (à partir du mercredi 16 décembre)

Chaque jour, la personne de garde ouvre le registre et remplit, pour chaque nouvel élément : le **score** sur 10
(grille de la séance 1), la **décision** (retenu ou écarté), un **commentaire** et, pour un modèle, sa **taille**.
Les éléments du dimanche sont traités le lundi avant l'export de 8 h.

| Lundi | Mardi | Mercredi | Jeudi | Vendredi | Samedi |
|-------|-------|----------|-------|----------|--------|
| Luc | Bertrand | Calixta | Cédric | Alyzée | Chloé |

## 3. Relecture du brief (à partir du lundi 21 décembre)

Le binôme relit le brouillon de Hermes avec la liste de contrôle de la séance 2, fait **deux commits**
(le brouillon, puis la version corrigée déplacée dans `valides/`), au plus tard le mardi à 17 h, avant l'envoi
automatique sur les 3 canaux à 18 h.

| Semaine du | Binôme |
|------------|--------|
| 21 déc. | Luc + Cédric |
| 28 déc. | Bertrand + Alyzée |
| 4 janv. | Calixta + Chloé |
| 11 janv. | Luc + Cédric |
| 18 janv. | Bertrand + Alyzée |
| 25 janv. | Calixta + Chloé |

## 4. Points d'équipe

- **Chaque dimanche à 20 h, 15 minutes** (appel ou WhatsApp) : ce qui a marché, ce qui bloque,
  qui relit le brief du lendemain.
- Luc note un compte rendu de 3 lignes dans la section 5.

## 5. Suivi hebdomadaire (rempli par Luc)

| Semaine | Collecte quotidienne OK ? | Registre à jour ? | Brief publié ? | Commits de chacun ? | Blocages et décisions |
|---------|---------------------------|-------------------|----------------|---------------------|-----------------------|
| 7-13 déc. | workflow prêt sur le Mac de Bertrand (filtre et dédoublonnage testés), pas encore planifié | créé, contrôles et indicateurs ; écriture depuis n8n testée | – (publication Notion testée) | Luc, Chloé, Bertrand, Calixta, Alyzée ; Cédric absent | Sujet IA frugale validé le 12 déc. ; nouveau dépôt. Reddit retiré de n8n (404) ; modèles GGUF normalisés ; filtre des articles plus strict ; skills Hermes alignés sur le registre et Notion. Luc reprend la partie de Cédric. Reste : Hermes, export du lundi, collecte sur le PC d'Alyzée |
| 14-20 déc. | | | – | | |
| 21-27 déc. | | | | | |
| 28 déc.-3 janv. | | | | | |
| 4-10 janv. | | | | | |
