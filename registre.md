\# Registre de veille : IA frugale



Responsable : Calixta (P3)



Le registre est un Google Sheet partagé avec l'équipe et avec le compte de service n8n.

Il garde la trace de chaque élément collecté et de la décision de l'équipe.



\- Lien (accès limité à l'équipe) : https://docs.google.com/spreadsheets/d/10yw8rFj6A93lVOLG6sk6kEX0CquP3v8MZ0EJEidvwlc/edit

\- Compte de service qui écrit dans le registre : n8n-veille@veille-ia-frugale.iam.gserviceaccount.com

\- La clé JSON du compte de service n'est jamais dans ce dépôt : elle est uniquement dans les credentials de n8n.



\## Onglet « registre »



| Colonne | Contenu | Rempli par |

|---|---|---|

| date | date de publication de l'élément | n8n (collecte) |

| source | GitHub, PyPI, Hugging Face, arXiv | n8n (collecte) |

| titre | titre de l'élément | n8n (collecte) |

| lien | adresse de l'élément, sert au dédoublonnage | n8n (collecte) |

| categorie\_ia | urgent, à lire ou hors sujet | Hermes (via n8n) |

| score | note de 0 à 10, grille de la séance 1 | garde du jour |

| decision | retenu ou écarté | garde du jour |

| commentaire | justification courte | garde du jour |

| taille | taille à télécharger, en Mo (pour un modèle) | garde du jour |



Contrôles en place : listes déroulantes pour categorie\_ia et decision,

score limité entre 0 et 10, taille positive, ligne d'en-tête figée.



\## Garde du registre



Chaque jour, la personne de garde qualifie les nouveaux éléments :

lundi Luc, mardi Bertrand, mercredi Calixta, jeudi Cédric, vendredi Alysée, samedi Chloé.

Les éléments du dimanche sont traités le lundi avant l'export.



Règle de décision (fiche-besoin.yaml) : on retient ce qui aide à choisir un modèle

ou un outil léger (sans carte graphique, 8 Go de mémoire, taille connue, hors ligne,

poids et licence publiés) ; on écarte ce qui exige un GPU ou un serveur, les services

uniquement en ligne, les annonces sans poids ni code et l'actualité financière.



\## Onglet « indicateurs » (pour bilan.md)



Calculés automatiquement à partir du registre :



\- éléments collectés, éléments qualifiés, éléments retenus ;

\- part retenue = retenus / qualifiés ;

\- taux d'accord IA / équipe = part des éléments où la décision de l'équipe suit

&#x20; le classement de Hermes (urgent ou à lire → retenu ; hors sujet → écarté) ;

\- nombre d'éléments par source.



\## Export du lundi



Le workflow n8n `n8n/export.json` lit le registre chaque lundi, garde les éléments

retenus des 7 derniers jours et écrit `veille/semaine-AAAA-MM-JJ.json`,

que Hermes utilise pour rédiger le brief.

