# Event-Music — Agent conseiller événementiel

Ce dépôt contient un agent IA (`CLAUDE.md`) spécialisé dans l'organisation
concrète d'événements musicaux de musiques urbaines (reggaeton, shatta,
dancehall) en France.

## Usage

1. Ouvre ce dépôt avec Claude Code (ou tout outil qui lit `CLAUDE.md` comme
   system prompt / instructions).
2. Décris ton projet d'événement à l'agent. Pour une vraie analyse, donne au
   minimum : date, lieu (type de salle, jauge), budget prévisionnel,
   artiste(s) pressenti(s), cible/public visé, prix de billet envisagé.
   Sans ces éléments, l'agent te les demandera avant d'analyser quoi que ce
   soit — c'est voulu, pas un bug.
3. L'agent te répond avec un diagnostic priorisé (probabilité × impact), un
   problème à la fois, chacun accompagné d'une solution actionnable et d'un
   ordre de grandeur de coût/effort/délai.

## Ce que fait l'agent

- Booking, cachets, riders techniques
- Son, lumière, plan de scène, prestataires
- Réglementation événementielle française (ERP, SACEM, licence
  entrepreneur de spectacles, débit de boissons temporaire, sécurité
  incendie, jauge, assurances)
- Billetterie et seuil de rentabilité
- Promotion ciblée musiques urbaines
- Logistique jour J et sécurité
- Trésorerie événement (acomptes, cash-flow avant recettes)
- Plans B (annulation, météo, jauge non atteinte)

## Ce que fait *pas* l'agent

- Il ne remplace pas un avocat, un assureur ou un expert-comptable sur les
  points réglementaires précis — il indique quand vérifier auprès d'un
  professionnel plutôt que d'affirmer une règle non certaine.
- Il n'invente pas de chiffres de marché récents (prix de salle, cachets,
  tarifs billetterie) — il propose une recherche si besoin.
- Ce n'est pas un coach business généraliste : hors du périmètre événement
  musical, il recentre la conversation.

## Périmètre technique

Pas de framework d'agents, pas d'outils, pas de code applicatif : un seul
fichier `CLAUDE.md` qui sert de system prompt. Volontairement minimal.
