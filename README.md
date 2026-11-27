# WAHONU — projet d'essai Android

Projet de départ structuré pour préparer une compilation APK avec Codemagic depuis un téléphone Android.

## Contenu
- `mobile/` : application mobile web empaquetée avec Capacitor.
- `backend/` : API Node.js + Express + Prisma + PostgreSQL.
- `codemagic.yaml` : pipeline de compilation Android APK.
- `docs/` : étapes de configuration.

## Important
Ce dépôt est un **MVP technique de démonstration**, pas une plateforme commerciale prête pour la production.
Les données de catalogue sont des exemples. Les commandes de démonstration sont enregistrées dans PostgreSQL si le backend est configuré.
Aucun paiement réel n'est activé. Les identifiants, URL de production et secrets doivent être fournis dans les paramètres sécurisés de l'hébergeur; ne les mettez jamais dans Git.

## Étapes générales
1. Créer un dépôt GitHub privé et y importer le contenu de ce dossier.
2. Créer une base PostgreSQL hébergée (par exemple Neon ou Supabase) et récupérer son URL de connexion.
3. Déployer `backend/` sur un hébergeur Node.js et définir `DATABASE_URL`, `JWT_SECRET`, `CORS_ORIGIN`.
4. Dans `mobile/src/config.ts`, remplacer `API_BASE_URL` par l'URL HTTPS réelle de l'API.
5. Connecter le dépôt GitHub à Codemagic.
6. Dans Codemagic, lancer le workflow `android-apk`. Télécharger l'APK depuis les artefacts si le build réussit.

## Développement local (ordinateur facultatif)
Mobile: `cd mobile && npm install && npm run build`
Backend: `cd backend && npm install && npx prisma generate && npx prisma migrate deploy && npm start`

## Sécurité avant toute mise en service
- Remplacer `JWT_SECRET` par une valeur aléatoire longue (au moins 32 octets).
- Créer le premier administrateur via une procédure contrôlée; ne pas utiliser un compte admin public.
- Configurer HTTPS, CORS limité au domaine mobile/web attendu, sauvegardes PostgreSQL et surveillance.
- Ajouter tests, politique de confidentialité, conditions d'utilisation, vérification des stocks/prix et contrôles anti-abus.
