# ✅ Configuration Production CAPITUNE

## 1. Railway Custom Domain

**URL**: https://railway.app
**Projet**: capituneapp

### Ajouter le Custom Domain

1. Cliquez **Settings** → **Domains**
2. Cliquez **+ Custom Domain**
3. Entrez : `api.capitune.com`
4. Railway affichera un message de validation du CNAME
5. Attendez la confirmation (10-30 min)

**Le SSL sera automatiquement généré par Let's Encrypt**

---

## 2. Supabase OAuth Configuration

**URL**: https://app.supabase.com/project/dalyhxlamcrcictknjah/settings/auth

### Mettre à jour Site URL et Redirect URLs

```
Site URL: https://capitune.com

Redirect URLs:
  https://capitune.com/auth/callback
  https://www.capitune.com/auth/callback
```

---

## 3. Variables d'environnement Railway (À vérifier)

Allez dans **Railway Dashboard** → **Variables** :

```
NODE_ENV=production
PORT=3000
JWT_SECRET=0b73df070803a7a9a04e1573b63546162885ee9688f1b2effc1823be9c64c271
FRONTEND_URL=https://capitune.com
SUPABASE_URL=https://dalyhxlamcrcictknjah.supabase.co
SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Railway ajoute automatiquement** :
- `DATABASE_URL` (PostgreSQL)
- `REDIS_URL` (Redis)

---

## 4. Test Backend API

Attendez 5-10 minutes après configuration DNS, puis testez :

```bash
curl https://api.capitune.com/api/health
```

**Réponse attendue**:
```json
{
  "status": "ok",
  "timestamp": "2026-02-02T..."
}
```

---

## 5. Test Frontend

```bash
curl https://capitune.com
```

Devrait afficher la page HTML de CAPITUNE.

---

## 6. Test OAuth

1. Allez sur https://capitune.com
2. Cliquez **Se connecter**
3. Testez **Google OAuth** ✅
4. Testez **Microsoft OAuth** ✅

---

## 📋 Checklist Finale

- [ ] DNS GoDaddy propagé (5-10 min)
- [ ] Railway Custom Domain configuré
- [ ] SSL/TLS actif sur api.capitune.com
- [ ] Supabase URLs mises à jour
- [ ] Backend API répond sur /api/health
- [ ] Frontend accessible sur capitune.com
- [ ] OAuth Google fonctionne
- [ ] OAuth Microsoft fonctionne
- [ ] Dashboard accessible après login

---

## 🔗 URLs Finales

```
Frontend:      https://capitune.com ✅
Backend API:   https://api.capitune.com ✅
Supabase:      https://dalyhxlamcrcictknjah.supabase.co ✅
GitHub:        https://github.com/ndom2504/capituneapp ✅
```

