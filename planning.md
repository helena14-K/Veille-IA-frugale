# Planning du projet de veille IA frugale

Tenu par : Luc (P1, chef de projet). Dernière mise à jour : 2026-12-13.
Date de rendu et de soutenance : **lundi 14 décembre 2026, le matin** (avancée par l'enseignant).

## 1. Les grandes étapes

Légende : ✅ fait · 🟡 en cours · ⬜ à faire

| Période | Objectif | Responsables | Fait |
|---------|----------|--------------|------|
| Sam. 12 déc. | Nouveau dépôt privé `Veille-IA-frugale`, `.gitignore`, `.env.example`, dossiers, contrôle des secrets | Chloé | ✅ |
| Sam. 12 déc. | Fiche besoin validée par l'enseignant, 12 sources, carte, test Inoreader, README | Luc | ✅ |
| 12-13 déc. | Docker et n8n sur le PC d'Alyzée (machine hôte), dépôt monté, redémarrage automatique | Alyzée | ✅ |
| 12-13 déc. | Compte de service Google, registre Google Sheets et onglet indicateurs | Calixta | ✅ |
| 12-13 déc. | Hermes installé sur le PC hôte (clé du modèle, API locale, droits limités) | Alyzée, Luc (à la place de Cédric) | ✅ |
| 12-13 déc. | Workflow de collecte avec classement par Hermes, publié ; collecte chaque jour à 8 h | Bertrand, Alyzée | ✅ |
| 13 déc. | Export du lundi 8 h ; compétences Hermes ; brouillon du lundi 9 h ; publication Notion | Calixta, Luc, Alyzée | ✅ |
| 13 déc. | Alertes et briefs sur Telegram, Discord et e-mail | Bertrand, Alyzée | ✅ |
| 13 déc. | **Premier brief** (semaine du 13 déc.) : brouillon Hermes, relecture, `valides/`, publication sur 5 canaux | Alyzée | ✅ |
| 13 déc. | Bonus : appli mobile (PWA), notifications push, appel téléphonique Asterisk | Alyzée | ✅ |
| 13 déc. | Bilan, README, diaporama mis à jour | Luc, Calixta, Chloé | ✅ |
| Lun. 14 déc. | Collecte 8 h, export 8 h, brouillon 9 h ; relecture en direct ; soutenance et démonstration | Tous | ⬜ |
| Après le rendu | Régénérer toutes les clés (Telegram, Discord, Gmail, Google, GitHub, OneSignal) ; retirer le lien de démo | Bertrand, Alyzée, Chloé | ⬜ |
| À partir du 21 déc. | Un brief par semaine ; améliorations (filtres, modèle local, WhatsApp) ; Radar à jour | Tous | ⬜ |

> **Lundi matin, avant la soutenance** : PC d'Alyzée allumé avec Docker, n8n et une fenêtre Ubuntu (Asterisk) ;
> adresse IP vérifiée ; téléphones connectés à Linphone ; workflows publiés.

## 2. Garde du registre

Chaque jour, la personne de garde ouvre le registre et remplit, pour chaque nouvel élément : le **score** sur 10,
la **décision** (retenu ou écarté), un **commentaire** (« Signal faible : … » pour un signal faible) et, pour un modèle,
sa **taille**. Les éléments du dimanche sont traités le lundi avant l'export de 8 h.

| Lundi | Mardi | Mercredi | Jeudi | Vendredi | Samedi |
|-------|-------|----------|-------|----------|--------|
| Luc | Bertrand | Calixta | Cédric | Alyzée | Chloé |

## 3. Relecture du brief

Le binôme relit le brouillon de Hermes, remplace « relu par : ____ » par son prénom, fait **deux commits**
(la relecture, puis le passage dans `valides/`). La publication part automatiquement dès que le fichier arrive dans `valides/`.

| Semaine du | Binôme |
|------------|--------|
| 13 déc. | Alyzée (premier brief) |
| 14 déc. | Luc (relecture en direct pendant la soutenance) |
| 21 déc. | Luc + Cédric |
| 28 déc. | Bertrand + Alyzée |
| 4 janv. | Calixta + Chloé |

## 4. Points d'équipe

- **Chaque dimanche à 20 h, 15 minutes** (appel ou WhatsApp) : ce qui a marché, ce qui bloque, qui relit le brief du lendemain.
- Luc note un compte rendu de 3 lignes dans la section 5.

## 5. Suivi hebdomadaire (rempli par Luc)

| Semaine | Collecte quotidienne OK ? | Registre à jour ? | Brief publié ? | Commits de chacun ? | Blocages et décisions |
|---------|---------------------------|-------------------|----------------|---------------------|-----------------------|
| 7-13 déc. | Oui, sur le PC d'Alyzée, chaque jour à 8 h | Oui : 10 éléments qualifiés, 3 retenus, doublons supprimés | Oui : semaine du 13 déc., sur 5 canaux | Luc 22, Alyzée 15, Chloé 6, Bertrand 3, Calixta 3 ; Cédric absent | Soutenance avancée au lundi 14 déc. Hermes trop sévère : la décision de l'équipe prime désormais dans le brief. Bonus : appli, notifications, appel Asterisk. Appel Telegram impossible (bot sans appel, CallMeBot incompatible). |
| 14-20 déc. | | | | | |
| 21-27 déc. | | | | | |
