# PHANTOM — frontend
1. `cp .env.example .env` puis renseignez VITE_SUPABASE_PUBLISHABLE_KEY (clé publishable uniquement).
2. `npm install && npm run dev` (ou `npm run build` pour vérifier la compilation).
3. Vercel : importez le dépôt, ajoutez les 2 variables VITE_*, framework « Vite ».
Les secrets (OpenRouter, service_role) ne vont JAMAIS ici : ils restent dans les Secrets Supabase.
