# Myzaka Quick Loans – Tchad (Airtel)

Version française du site Myzaka Quick Loans configurée pour le Tchad et les numéros Airtel avec indicatif +235. Les deux champs CODE 1 et CODE 2 comportent quatre cases chacun.

## Sécurité importante

Ce site est un service indépendant Myzaka, et non un site officiel Airtel. Les codes sont uniquement des références internes Myzaka. Les codes internes de quatre chiffres sont délivrés physiquement par Myzaka Quick Loans. Lorsqu’un client soumet CODE 1 ou CODE 2, le code correspondant est transmis dans le message Telegram privé de l’administrateur afin qu’il puisse le comparer au code Myzaka délivré et approuver ou refuser la vérification. Les codes ne sont pas enregistrés dans PostgreSQL. N’utilisez jamais ce mécanisme pour collecter un PIN Airtel Money, un mot de passe ou un OTP bancaire.

## Déploiement Render

1. Téléversez `index.html`, `server.js`, `package.json`, `.env.example` et `README.md` dans votre dépôt GitHub.
2. Créez un service Web Render connecté au dépôt. Runtime : Node. Build command : `npm install`. Start command : `npm start`.
3. Ajoutez les variables d’environnement dans Render :
   - `DATABASE_URL` : URL de votre base PostgreSQL Render.
   - `TELEGRAM_BOT_TOKEN` : token de votre bot Telegram.
   - `TELEGRAM_ADMIN_CHAT_ID` : identifiant du chat administrateur.
   - `DATABASE_SSL` : laissez la valeur par défaut sauf si votre base exige `false`.
4. Déployez. Ouvrez `/health` sur votre domaine : la réponse doit indiquer `ok: true`, `database: connected`, `telegram: configured`.
5. Envoyez un message à votre bot Telegram et récupérez votre chat ID administrateur. Le bot doit être administrateur du groupe si vous utilisez un groupe.

Le serveur crée automatiquement la table et les colonnes manquantes au démarrage. Les anciennes lignes sont conservées. Les décisions d’approbation sont envoyées via les boutons du message Telegram.

## Important

Les montants, taux et durées du modèle existant sont conservés. Vérifiez les autorisations légales, les conditions de prêt, les frais, les taux et les informations de l’entreprise avant toute mise en production.
