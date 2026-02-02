# Configuration DNS GoDaddy pour CAPITUNE

## ✅ État du déploiement

- ✅ **Backend**: Railway → `capituneapp-production.up.railway.app`
- ✅ **Frontend**: Firebase Hosting → `https://capitune-9c3c7.web.app`

---

## 🌐 Configuration DNS sur GoDaddy

### Étape 1 : Accédez à GoDaddy DNS

1. Allez sur https://dcc.godaddy.com/control/capitune.com/dns
2. Cliquez sur **Manage DNS**

---

### Étape 2 : Ajouter les enregistrements

#### A. Backend API (Railway) - CNAME

| Type | Nom | Valeur | TTL |
|------|-----|--------|-----|
| CNAME | api | `capituneapp-production.up.railway.app` | 600 |

**⚠️ Important**: N'ajoutez PAS `https://` - juste le domaine

---

#### B. Frontend (Firebase) - Redirection

Firebase Hosting utilise une redirection simple. Vous avez 2 options :

**Option 1 : Redirection HTTP/HTTPS (Recommandée)**

| Type | Nom | Valeur |
|------|-----|--------|
| Forwarding (Domain) | capitune.com | Forward to: `https://capitune-9c3c7.web.app` |
| CNAME | www | `capitune-9c3c7.web.app` |

**Option 2 : CNAME + Firebase A Records**

| Type | Nom | Valeur | TTL |
|------|-----|--------|-----|
| A | @ | `151.101.1.195` | 600 |
| A | @ | `151.101.65.195` | 600 |
| CNAME | www | `capitune.com` | 600 |

---

### Étape 3 : Configuration sur Railway (Custom Domain)

1. Allez sur **Railway Dashboard** → `capituneapp`
2. Cliquez **Settings** → **Domains**
3. Cliquez **+ Custom Domain**
4. Entrez : `api.capitune.com`
5. Attendez confirmation (10-30 min)

Railway générera automatiquement le certificat SSL.

---

## ✅ Résumé final des enregistrements DNS

```
api.capitune.com  CNAME  capituneapp-production.up.railway.app
capitune.com      A      151.101.1.195
capitune.com      A      151.101.65.195
www.capitune.com  CNAME  capitune-9c3c7.web.app
```

---

## ⏱️ Délai de propagation

- **Immédiat**: GoDaddy met à jour (< 5 min)
- **Propag. mondiale**: 10-30 minutes (rare 24-48h)

Vérifiez avec : https://dnschecker.org/?query=capitune.com

---

## 🧪 Test après configuration

### Test Frontend
```bash
curl https://capitune.com
```
Devrait afficher la page d'accueil CAPITUNE.

### Test Backend API
```bash
curl https://api.capitune.com/api/health
```
Devrait retourner :
```json
{
  "status": "ok",
  "timestamp": "2026-02-02T..."
}
```

---

## 🚀 Mise à jour Supabase (OAuth)

Une fois le DNS configuré, mettez à jour dans Supabase :

1. Allez sur https://app.supabase.com/project/dalyhxlamcrcictknjah
2. **Settings** → **Auth**
3. Mettez à jour :

```
Site URL: https://capitune.com
Redirect URLs:
  - https://capitune.com/auth/callback
  - https://www.capitune.com/auth/callback
```

---

## 📋 Checklist finale

- [ ] Backend Railway déployé ✅
- [ ] Frontend Firebase déployé ✅
- [ ] DNS GoDaddy configuré (api.capitune.com → Railway)
- [ ] DNS GoDaddy configuré (capitune.com → Firebase)
- [ ] SSL/TLS valide (Railway auto, Firebase auto)
- [ ] Supabase OAuth URLs mises à jour
- [ ] Frontend → Backend communication testée
- [ ] OAuth Google testé
- [ ] OAuth Microsoft testé

---

## 🔗 URLs finales

| Service | URL | Status |
|---------|-----|--------|
| Frontend | `https://capitune.com` | À configurer |
| Backend API | `https://api.capitune.com` | À configurer |
| Firebase | `https://capitune-9c3c7.web.app` | ✅ Actif |
| Railway | `https://capituneapp-production.up.railway.app` | ✅ Actif |

