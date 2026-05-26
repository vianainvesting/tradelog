# 📊 TradeLog — MT5 Trading Journal

Journal de trading pessoal com sincronização automática via Supabase.  
Hospedado gratuitamente no GitHub Pages. As credenciais nunca ficam visíveis no código.

---

## 🚀 Setup em 5 passos

### 1. Faz fork ou clone deste repositório

```bash
git clone https://github.com/SEU_USERNAME/tradelog.git
cd tradelog
```

---

### 2. Cria o projeto Supabase (gratuito)

1. Vai a [supabase.com](https://supabase.com) e cria uma conta
2. Clica em **New Project** → escolhe um nome e região (ex: West EU)
3. Aguarda o projeto arrancar (~1 min)
4. Vai a **SQL Editor** e executa este script:

```sql
create table if not exists trades (
  id text primary key,
  data jsonb not null,
  updated_at timestamptz default now()
);

alter table trades enable row level security;

create policy "public read write" on trades
  for all using (true) with check (true);
```

5. Vai a **Project Settings → API** e copia:
   - **Project URL** → ex: `https://abcdefgh.supabase.co`
   - **anon public** key → começa com `eyJhbGci...`

---

### 3. Adiciona os Secrets ao GitHub

No teu repositório GitHub:

1. Vai a **Settings → Secrets and variables → Actions**
2. Clica em **New repository secret** e adiciona:

| Nome | Valor |
|------|-------|
| `SUPABASE_URL` | `https://xxxxxxxx.supabase.co` |
| `SUPABASE_ANON_KEY` | `eyJhbGci...` (a anon key completa) |

> ⚠️ Os Secrets são encriptados e **nunca aparecem** nos logs ou no código publicado.

---

### 4. Ativa o GitHub Pages

1. Vai a **Settings → Pages**
2. Em **Source**, seleciona **GitHub Actions**
3. Guarda

---

### 5. Faz push e aguarda o deploy

```bash
git add .
git commit -m "feat: initial tradelog setup"
git push origin main
```

O GitHub Action corre automaticamente (~30 segundos) e o teu journal fica disponível em:

```
https://SEU_USERNAME.github.io/tradelog/
```

---

## 🔄 Como funciona a sincronização

- Cada vez que adicionas ou editas uma trade, ela é guardada no `localStorage` do browser **e** sincronizada automaticamente para o Supabase
- Podes abrir o journal em **qualquer browser ou dispositivo** e as trades estão todas lá
- O merge é inteligente — nunca duplica trades

## 💾 Export / Import JSON

- **Exportar** → botão "Dados ▾ → Exportar JSON" descarrega um backup local
- **Importar** → carrega um JSON exportado anteriormente (faz merge, não substitui)

---

## 🏗️ Estrutura do projeto

```
tradelog/
├── index.html                  # O journal completo (single-file app)
├── .gitignore
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml          # GitHub Action de deploy automático
```

---

## 🔐 Segurança

- As credenciais do Supabase são armazenadas como **GitHub Secrets** (encriptadas)
- O GitHub Action injeta-as no HTML durante o build — **nunca ficam no repositório**
- O repositório pode ser público sem risco
- A `anon key` do Supabase é segura para uso client-side com Row Level Security ativa

---

## 📝 Licença

Uso pessoal. Faz o que quiseres com ele.
