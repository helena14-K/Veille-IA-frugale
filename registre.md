# Registre de veille : IA frugale

Responsable : Calixta (P3)

Le registre est un Google Sheet partagé avec l'équipe et avec les comptes de service n8n.
Il garde la trace de chaque élément collecté et de la décision de l'équipe.

- Lien (accès limité à l'équipe) : https://docs.google.com/spreadsheets/d/10yw8rFj6A93lVOLG6sk6kEX0CquP3v8MZ0EJEidvwlc/edit
- Aucune clé de compte de service n'est dans ce dépôt : elles sont uniquement dans les credentials de n8n.

## Onglet « registre »

| Colonne | Contenu | Rempli par |
|---|---|---|
| date | date de publication de l'élément (AAAA-MM-JJ) | n8n (collecte) |
| source | GitHub, PyPI, Hugging Face, arXiv | n8n (collecte) |
| titre | titre de l'élément | n8n (collecte) |
| lien | adresse de l'élément, sert au dédoublonnage | n8n (collecte) |
| categorie_ia | urgent, à lire, hors sujet, ou à vérifier si Hermes n'a pas répondu | Hermes (via n8n) |
| score | note de 0 à 10, grille de la séance 1 | garde du jour |
| decision | retenu ou écarté | garde du jour |
| commentaire | ce qui change et pourquoi c'est utile ; « Signal faible » en début de commentaire envoie l'élément dans cette rubrique du brief | garde du jour |
| taille | taille à télécharger, en Mo (pour un modèle) | garde du jour |
| raison_ia | phrase de Hermes qui justifie sa catégorie | Hermes (via n8n) |

Valeurs exactes (avec les accents) : categorie_ia = urgent / à lire / hors sujet / à vérifier ;
decision = retenu / écarté. Contrôles en place : listes déroulantes, score entre 0 et 10,
taille positive, ligne d'en-tête figée.

## Garde du registre

Chaque jour, la personne de garde qualifie les nouveaux éléments :
lundi Luc, mardi Bertrand, mercredi Calixta, jeudi Cédric, vendredi Alysée, samedi Chloé.
Les éléments du dimanche sont traités le lundi avant l'export.

Le commentaire est la seule matière dont Hermes dispose pour écrire le brief :
il doit dire ce qui change et pourquoi c'est utile au destinataire.

Règle de décision (fiche-besoin.yaml) : on retient ce qui aide à choisir un modèle
ou un outil léger (sans carte graphique, 8 Go de mémoire, taille connue, hors ligne,
poids et licence publiés) ; on écarte ce qui exige un GPU ou un serveur, les services
uniquement en ligne, les annonces sans poids ni code et l'actualité financière.

## Onglet « indicateurs » (pour bilan.md)

Calculés automatiquement à partir du registre :

- éléments collectés (lignes avec un lien) ;
- éléments qualifiés (lignes avec une décision) ;
- éléments retenus et part retenue = retenus / qualifiés ;
- éléments à vérifier (Hermes n'a pas répondu) ;
- nombre d'éléments par source.

Taux d'accord IA / équipe, règle de calcul :

- il y a accord quand Hermes a classé « urgent » ou « à lire » et que l'équipe a « retenu »,
  ou quand Hermes a classé « hors sujet » et que l'équipe a « écarté » ;
- taux = nombre d'accords / nombre d'éléments qualifiés par l'équipe et classés par Hermes ;
- les éléments « à vérifier » et ceux sans décision ne sont pas comptés.

## Export du lundi

Le workflow n8n `n8n/export-hebdo.json` tourne chaque lundi à 8 h, une heure avant Hermes.
Il lit le registre, garde les éléments « retenu » des 7 derniers jours (triés par score)
et écrit `veille/semaine-AAAA-MM-JJ.json`, que Hermes utilise pour rédiger le brief.