# D'DIAS CEL — vitrine + painel

Site estático (HTML/CSS/JS, sem framework) que lê o catálogo do **Supabase** e envia os pedidos para o **WhatsApp**.

```
public/                 site (index.html = loja, admin.html = painel, dados.json = catálogo de segurança, imagens/)
scripts/build.mjs       monta dist/ e injeta variáveis de ambiente públicas
scripts/check.mjs       verifica sintaxe, imagens e procura segredos
scripts/smoke.mjs       teste automático da loja (celular e desktop)
supabase/migrations/    estrutura do banco (001 inicial, 002 melhorias) — rodar em ordem
supabase/seed.sql       dados iniciais (sem códigos secretos)
.github/workflows/      ci (qualidade), backup (semanal), uptime (a cada 30 min)
vercel.json             cabeçalhos de segurança e cache
```

## 1. Configurar (uma vez)
**Supabase** — já aplicado no projeto. Para um projeto novo: SQL Editor → rode `001_schema_inicial.sql`, `seed.sql` e `002_melhorias.sql`, nessa ordem.
Primeiro acesso do painel: abra `/admin.html` → *Primeiro acesso* → crie e-mail e senha → informe o código de configuração (guardado fora deste repositório). Depois, desligue novos cadastros em *Authentication*.

**GitHub** — crie o repositório **privado** e envie estes arquivos. Em *Settings → Secrets and variables → Actions*:
| Tipo | Nome | Valor |
|---|---|---|
| Secret | `SUPABASE_DB_URL` | string de conexão do banco (para o backup semanal) |
| Variable | `SITE_URL` | endereço do site publicado |
| Variable | `SUPABASE_URL` | URL do projeto |
| Variable | `SUPABASE_ANON_KEY` | chave pública (anon) |

**Vercel** — *Add New → Project* → importe o repositório. Variáveis de ambiente: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SITE_URL`. A partir daí, **cada push na `main` publica sozinho** e cada pull request gera um endereço de teste.
> Atenção: o plano Hobby da Vercel é para uso pessoal e não comercial. Para a loja em produção use o plano Pro.

> **Torne o repositório PRIVADO** (Settings → General → Danger Zone → Change visibility). O backup semanal contém custos e pedidos de clientes e só roda em repositório privado.

### Como enviar para o GitHub sem perder arquivos (importante)
O envio pela página do GitHub (*Add files via upload*) **não extrai .zip** e costuma deixar de fora pastas e arquivos ocultos. Foi assim que a pasta `imagens/` ficou de fora e as fotos sumiram. Use o Git:
```
git clone https://github.com/<usuario>/<repositorio>.git
cd <repositorio>
git rm -r --ignore-unmatch index.html admin.html dados.json imagens   # remove a versão antiga da raiz
# descompacte aqui o ddias-cel-repo.zip (inclusive a pasta oculta .github)
git add -A
git commit -m "Nova versão: Supabase, painel e automação"
git push
```
Conferência: em `public/imagens` do GitHub devem aparecer **17 fotos**. Se faltar alguma, o build da Vercel **falha de propósito** (mensagem "imagem não encontrada") e a versão anterior continua no ar.
Mantenha **um único projeto** na Vercel para este repositório (cada projeto extra gera um deploy duplicado a cada push).

## 2. Rotinas automáticas
- **CI** (a cada push/PR): `check` → `build` → `smoke` + busca de segredos no histórico. Se falhar, não publique.
- **Backup** (segunda 06:00 UTC): gera `backup.dump` e `dados.sql`, guardados 30 dias em *Actions → Artifacts*. Contêm dados privados: não compartilhe.
- **Monitoramento** (30 em 30 min): confere o site, o banco e **se as tabelas privadas continuam protegidas**. Se algo falhar, o GitHub envia e-mail.
- **No painel**: *Backup* (JSON completo), *Monitoramento* (banco, site, erros do site em tempo real) e histórico automático de preços.

## 3. Restaurar um backup
`pg_restore --clean --if-exists --no-owner -d "$SUPABASE_DB_URL" backup.dump` — teste antes em um projeto vazio.

## 4. Regras de segurança
- Nunca commitar: `service_role`, senha do banco, tokens, código `DD-…`. O `check` e o `gitleaks` barram isso.
- A chave `anon` é pública por desenho; quem protege os dados são as regras (RLS) das migrações.
- Mudanças no banco: crie uma nova migração numerada; nunca edite as antigas.

## 5. Voltar atrás
Vercel → *Deployments* → versão anterior → *Promote to Production* (imediato). O site antigo no Netlify permanece como plano B enquanto você quiser.

## Testar localmente
`npm ci && npm test` (precisa do Chromium do Playwright: `npx playwright install chromium`).
