
# Déploiement sur Vercel — ANOURA Formation

## Prérequis
- Compte Vercel : https://vercel.com
- Node.js 18+ installé en local (si vous souhaitez tester avant déploiement)

## Étapes (rapides)
1. **Téléchargez/ouvrez** ce dossier du projet.
2. (Optionnel) Testez en local :
   ```bash
   npm install
   npm run dev
   # puis ouvrez l'URL affichée (ex: http://localhost:5173)
   ```
3. **Déployez sur Vercel** (au choix) :
   - **A)** via l'interface Vercel : bouton *New Project* → *Import* → choisissez votre repo ou importez le dossier → confirmez.  
   - **B)** via **Vercel CLI** :
     ```bash
     npm i -g vercel
     vercel
     vercel --prod
     ```

Vercel détecte Vite automatiquement. Le fichier `vercel.json` force l'export statique et sert `index.html` en fallback.

## Accès privé admin
- URL secrète : ajoutez `#admin?pin=210789` à votre domaine Vercel, par ex.  
  `https://votre-projet.vercel.app/#admin?pin=210789`
- Pour changer le PIN, ouvrez l'onglet **Admin → Paramètres**.

## Paiements (CinetPay)
Le front contient une **simulation** de paiement. Pour activer le vrai paiement :
1. Créez une petite API (serverless) côté Vercel (`/api/...`) ou déployez un micro-serveur (Render/Railway).
2. Le front appellera `/api/cinetpay/create` pour obtenir l'URL de paiement, puis redirigera l’utilisateur.  
3. Gérez le **webhook** CinetPay `/api/cinetpay/notify` pour marquer l’inscription **PAYÉE**.

> Je peux fournir un dossier `/api` prêt à l’emploi si vous le souhaitez (Node/Express serverless).

## Variables d’environnement (si API plus tard)
Dans le dashboard Vercel → *Settings* → *Environment Variables* :
- `CINETPAY_SITE_ID`
- `CINETPAY_API_KEY`
- `CINETPAY_NOTIFY_URL`
- `CINETPAY_RETURN_URL`

Bon déploiement !


---
## API Serverless incluse
- `api/cinetpay/create.js` : crée la transaction et renvoie `paymentUrl`.
- `api/cinetpay/notify.js` : reçoit le webhook CinetPay.

### Variables d’environnement à définir sur Vercel
- `CINETPAY_SITE_ID`
- `CINETPAY_API_KEY`
- `CINETPAY_NOTIFY_URL` → `https://<votre-domaine>/api/cinetpay/notify`
- `CINETPAY_RETURN_URL` → `https://<votre-domaine>/#admin?pin=210789`

### Base de données Vercel Postgres
Dans Vercel → **Storage → Postgres** : créez une base et liez-la au projet.
Vercel injectera `POSTGRES_URL` automatiquement. Vous pouvez aussi définir `DATABASE_URL`.

Les fonctions créent la table `enrollments` si elle n'existe pas.
