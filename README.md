# Bwat Sekrèm — Recrutement (espace RH)

Application web de l'équipe RH pour suivre les candidatures reçues sur bwatsekrem.com.

- Données : projet Supabase « Bwat Sekrèm | RH » (tables `candidatures`, `entretiens`, `candidature_historique`, stockage privé `candidatures`).
- Accès : connexion par email et mot de passe. Seuls les comptes inscrits dans `rh_utilisateurs` voient les données (règles RLS côté base).
- La clé présente dans `index.html` est la clé **publique** (publishable) de Supabase : elle ne donne accès à aucune donnée sans connexion.
- Aucune donnée de candidat n'est stockée dans ce dépôt.

Hébergement : GitHub Pages (branche `main`, dossier racine).
