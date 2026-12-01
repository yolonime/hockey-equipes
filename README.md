# PuckBalancer — Équilibrage Hockey Loisir

Application web (un seul fichier `index.html`) pour gérer l'effectif d'un club de hockey loisir et générer des équipes équilibrées.

## Fonctionnalités
- **Effectif partagé par tout le club** (Supabase) : effectif, présents, joueurs liés et équipes du jour sont les mêmes pour tout le monde, avec mise à jour automatique toutes les 15 s.
- **Code du club** : sans code, on voit seulement les équipes du jour (sans les scores). Avec le code, on modifie tout et on voit les scores.
- **Multi-postes** : Gardien (`G`), Défenseur (`D`), Centre (`C`), Ailier (`A`).
- **Gardiens** : un titulaire par équipe, les gardiens qui ne font que gardien en plus sont remplaçants (jamais joueurs de champ).
- **Joueurs inséparables** sans limite (duo, trio, ligne complète) ; un joueur déjà lié n'est plus proposé.
- **Recherche** (insensible aux accents) dans l'effectif, les présents et la sélection des liens.
- **Partage** : copie pour WhatsApp/Discord, impression, déplacement manuel d'un joueur.

## Mise en place (une seule fois, gratuit)

### 1. Base Supabase
1. Créer un compte sur [supabase.com](https://supabase.com) → **New project** (région Europe, mot de passe de base au choix).
2. Ouvrir **SQL Editor** → **New query**, coller tout le contenu de `supabase-setup.sql`.
3. **Tout en bas du script, remplacer `MON-CODE-SECRET` par le code du club**, puis **Run**.
4. Aller dans **Project Settings → API** et copier :
   - **Project URL** (ex. `https://abcdxyz.supabase.co`)
   - la clé **anon / publishable** (⚠️ jamais la clé `service_role` / `secret`).

### 2. Brancher le site
Dans `index.html`, renseigner les deux lignes :
```js
const SUPABASE_URL = 'https://abcdxyz.supabase.co';
const SUPABASE_KEY = 'sb_publishable_...';   // ou la clé anon "eyJ..."
```
La clé anon/publishable est faite pour être publique : sans le code du club, la base refuse toute écriture et ne renvoie aucun score.
Si ces deux valeurs restent vides, l'app fonctionne en **mode local** (données sur l'appareil seulement).

### 3. Mettre en ligne (GitHub Pages)
1. Créer un dépôt sur github.com (ex. `hockey-equipes`).
2. **Add file → Upload files** : déposer `index.html` uniquement.
3. **Settings → Pages → Branch : main → Save**. Le site est en ligne sous ~1 min : `https://<pseudo>.github.io/hockey-equipes/`.

> ⚠️ Ne pas mettre `players.json` sur GitHub : le dépôt est public et le fichier contient les scores. Avec Supabase il ne sert plus en ligne.

### 4. Remplir l'effectif
Ouvrir le site → **🔒 Code club** → entrer le code → onglet **1. Effectif Club** → **⬆️ Importer JSON** → choisir `players.json` (depuis votre ordinateur). C'est enregistré pour tout le monde.

### 5. Super admin et règles cachées (facultatif)
1. Dans Supabase → **SQL Editor** → **New query**, coller `supabase-superadmin.sql`.
2. **Tout en bas, remplacer `MON-CODE-SUPER` par un code différent du code du club**, puis **Run**.
3. Sur le site, **🔒 Code** → entrer le code super admin : le bouton devient **🛡️ Super admin** et un onglet **🛡️ Règles** apparaît.

**Tier list** (onglet 🛡️ Super) : ranger les joueurs en S / A / B / C / D (100 / 83 / 67 / 50 / 33) en touchant un joueur puis une ligne (ou par glisser-déposer sur ordinateur). Filtre par poste pour comparer les gardiens entre eux, les défenseurs entre eux, etc.

Règles « ne jamais mettre dans la même équipe » : l'algorithme les fait passer avant l'équilibre des forces, pour Générer comme pour les variantes.
- **Joueurs (sans code)** : ne reçoivent rien.
- **Admins (code du club)** : reçoivent seulement les paires d'identifiants, sans les notes, pour que la génération les respecte. Rien ne les affiche.
- **Super admin** : voit et modifie tout ; l'onglet Règles signale si la liste actuelle viole une règle (par exemple après un déplacement manuel).

> Limite : un admin qui ouvre les outils de développement du navigateur pourrait retrouver les paires (pas les notes).

Types de règles cachées : **🚫 Séparer** et **🤝 Ensemble** (sans « 🔗 » visible).
> Si `supabase-superadmin.sql` a déjà été lancé avant cette version : relancez-le **sans les 3 dernières lignes** (code super admin) pour mettre à jour les fonctions.

### Côté admins
- **Forme du moment** (fiche joueur, onglet Effectif) : bonus/malus de −30 à +30 pendant 1 semaine à 2 mois (blessure, reprise, grande forme). La vraie note ne change pas ; un badge 📈/📉 s'affiche ; les joueurs sans code ne le voient pas.
- **Ressenti après match** : une fois la liste validée, l'onglet Équipes demande « c'était équilibré ? » (Serré / Équipe X trop forte). Tout est gardé dans **📅 Historique des séances** (on peut y ajouter un ressenti oublié).
- **🔔 Notes à vérifier** (onglet Effectif) : un joueur dans l'équipe trop forte (ou trop faible) au moins 4 fois et 80 % du temps est signalé. « Monter » / « Descendre » ou « Ignorer » remettent son compteur à zéro.
- **Absent** : le ✕ sur un joueur le retire ; l'appli propose le plus petit déplacement pour rééquilibrer (à valider).
- **➕ Retardataire** : l'ajoute dans l'équipe qui en a le plus besoin, sans toucher aux autres.
- **Varier** : « Générer » évite de refaire les mêmes équipes que la séance précédente (si l'équilibre reste à 5 pts près).

## Utilisation au quotidien
- Les responsables entrent le code une fois par appareil (il est mémorisé ; bouton **🔓 Éditeur** pour le retirer).
- Ils cochent les présents, lient les joueurs, génèrent les équipes : tout le club voit les équipes à jour.
- Si deux responsables modifient au même instant, le second est prévenu et ses données sont rechargées : il refait sa dernière modification.
- **Changer le code** : relancer dans Supabase les 3 dernières lignes de `supabase-setup.sql` avec le nouveau code. Les appareils avec l'ancien code repassent en consultation.
- **Sauvegarde** : **⬇️ Exporter JSON** de temps en temps.

## Bon à savoir
- Un projet Supabase gratuit est mis en pause après ~7 jours sans aucune visite ; il se relance en un clic depuis le tableau de bord Supabase.
- Le code du club protège contre les fausses manipulations et les curieux, pas contre une attaque sérieuse : choisissez un code non trivial et ne le donnez qu'aux responsables.
