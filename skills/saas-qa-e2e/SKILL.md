---
name: saas-qa-e2e
description: Rode um QA end-to-end completo e profissional de um SaaS em produção (ou local), usando TestSprite E um navegador real (Claude in Chrome) EM CONJUNTO — descobrir as rotas pelo código, criar/rodar testes no TestSprite para vereditos automatizados, logar como usuário de teste e varrer TODAS as telas e funcionalidades no navegador (cobertura EXAUSTIVA — todas as rotas do app, se tem 50 testa as 50, tanto no TestSprite quanto no navegador; profundidade + rede de segurança quando o TestSprite é bloqueado por infra), caçar bugs/erros críticos (crashes, telas em branco, console, error boundaries, features quebradas), cruzar com a tabela de logs do Supabase quando houver, CORRIGIR os bugs críticos e re-verificar, e no final publicar um RELATÓRIO visual profissional como Artifact (no padrão do modelo incluído). Use quando o usuário pedir para "testar o SaaS inteiro (com TestSprite)", "verificar se tem bug/erro crítico", "fazer QA da aplicação", "testar todas as funcionalidades e gerar relatório", ou apontar um SaaS para auditar ponta-a-ponta. Combina o TestSprite (veredito automatizado repetível) com auditoria por agente no navegador (profundidade + fallback), terminando num relatório entregável — NÃO é apenas setup de suíte (testsprite-onboard) nem verificação de uma única mudança (testsprite-verify).
---

# SaaS QA end-to-end (navegador real → correções → relatório)

Seu trabalho: pegar um SaaS e deixá-lo **auditado de ponta a ponta**. Você navega a
aplicação inteira como um usuário real, encontra o que está quebrado, **corrige os
bugs críticos**, e entrega um **relatório profissional** (Artifact) que o dono do
produto pode ler em 30 segundos e compartilhar com o time.

**Cobertura é EXAUSTIVA, não amostral.** Teste a aplicação COMPLETA — todas as rotas,
funcionalidades e features. Se a plataforma tem 50 rotas, o inventário tem 50 e todas
são testadas (inclusive no TestSprite). Nenhuma rota do inventário pode ficar de fora.

Você trabalha em **duas camadas que se complementam**:

- **TestSprite** — testes na nuvem que dão veredito automatizado e repetível
  (`passed`/`failed`/`blocked`). Ótimo para regressão e para deixar a suíte pronta.
- **Navegador real (Claude in Chrome)** — auditoria conduzida por agente: você opera o
  app, olha telas e console, lê stack traces, executa as features e conserta. É a camada
  profunda E a **rede de segurança**: quando o TestSprite volta `blocked` por infra (ex.:
  challenge de bot da Vercel no plano Hobby desafiando o IP de datacenter do TestSprite),
  é o navegador que garante que a cobertura aconteceu de verdade.

O relatório final junta as duas: veredito do TestSprite + o que você verificou no navegador.

## Quando usar / quando NÃO usar

- **Use** quando: "testa o SaaS inteiro", "vê se tem bug/erro crítico", "QA completo",
  "testa todas as funcionalidades e faz um relatório". Ideal para varrer vários SaaS.
- **NÃO use** para: montar suíte TestSprite do zero (→ `testsprite-onboard`); verificar
  uma única mudança de código (→ `testsprite-verify`); revisar código sem rodar o app.

## Pré-requisitos (levante no começo, não peça o que dá pra descobrir)

1. **URL alvo** — produção (ex.: `https://www.meusaas.com.br/`) ou local. Obrigatório.
2. **Usuário de teste** — e-mail/senha de uma conta (de preferência do plano mais alto,
   para alcançar features pagas sem paywall). Se o usuário não der, teste só o que é
   público e diga no relatório que o fluxo autenticado ficou não-coberto.
3. **Acesso ao repo** — você quase sempre está no diretório do SaaS. Leia o código para
   derivar rotas e features (muito melhor que adivinhar clicando).
4. **Supabase (opcional, ouro puro)** — se o app loga erros de cliente numa tabela
   (comum: `error_logs`), pegue `NEXT_PUBLIC_SUPABASE_URL` + `SUPABASE_SERVICE_ROLE(_KEY)`
   do `.env`/`vercel env pull` e leia os últimos registros. É onde o crash real aparece
   com stack trace — atalho direto para a causa-raiz.

## Fluxo

### 1. Entenda o app pelo código (é daqui que vem a cobertura de qualidade)

Varra o repo e monte um mapa concreto ANTES de abrir o navegador:

- **Framework** (Next App/Pages Router, Vite, Vue…), e onde ficam as rotas.
- **Rotas públicas** (landing, preços, blog) e **rotas autenticadas** (dashboard,
  configurações, features).
- **Gating por plano** — quais rotas exigem qual plano (procure `tierAtLeast`,
  `getUserTier`, `hasAccess`, middleware). Você quer testar que o plano do usuário de
  teste ABRE as features dele.
- **Features complexas / de risco** — o que provavelmente quebra: IDE/execução no
  navegador (WASM/Pyodide), chat de IA (timeouts/modelos), checkout (Stripe), upload,
  gráficos (hydration), tradução automática, real-time.
- **Onde erros são logados** (procure `logEvent`, `error_logs`, `global-error`).

**Enumere TODAS as rotas e funcionalidades — cobertura exaustiva, não amostra.** O
objetivo é testar a aplicação INTEIRA: se ela tem 50 rotas/features, o inventário tem 50
(e todas serão testadas, inclusive no TestSprite). Levante o inventário completo a partir
do código, sem cortar:

- **Toda rota de página** — no App Router, faça glob de `**/page.tsx|page.js` (inclusive
  grupos `(...)`, rotas dinâmicas `[param]` e catch-all `[...slug]`); no Pages Router,
  `pages/**`. Liste cada uma, pública e autenticada.
- **Toda feature/ação dentro de cada tela** — não só "a página abre": cada aba, modal,
  formulário, botão de ação, gráfico, filtro, busca, upload, export, toggle de plano.
- **Toda rota de API relevante** ao fluxo do usuário (as que uma feature consome).
- **Cada rota dinâmica** com ao menos um caso real (ex.: um `[username]`/`[id]` que exista)
  e o caso "não encontrado".

Monte a lista COMPLETA (numerada). Prefira rota derivada do código a crawl cego. Essa
mesma lista vira os cenários do TestSprite E o roteiro da varredura — e a régua do que
significa "terminei": nenhuma rota do inventário pode ficar sem ter sido testada. Se o
inventário for grande, agrupe por área para não perder nenhuma, mas NÃO reduza a um
"top N".

### 2. TestSprite — crie o projeto e rode os testes (camada automatizada)

Use o CLI do TestSprite (não chame a API direto). Requer `testsprite setup` feito uma vez
(chave configurada); se `testsprite project list` der erro de auth, peça ao usuário para
rodar `testsprite setup` — não configure por ele.

- **Projeto** (frontend precisa de URL; passe login se as telas exigem auth):
  ```bash
  testsprite project create --type frontend --name "<SaaS>" --url <URL> \
    [--username <user> --password-file <arquivo-secreto>]
  ```
- **Autoria — 1 plano JSON por rota/fluxo do inventário COMPLETO** (não um subconjunto),
  com `projectId`, `type:"frontend"`, `name` e `planSteps`. Cada `assertion` deve nomear um
  resultado **concreto e observável** (elemento/texto/URL/contagem) — nunca "verifica se
  funciona". Uma tela com várias features rende mais de um plano (ex.: "abre", "submete o
  form", "o filtro X funciona").
- **Criar em lote**: `testsprite test create-batch --plan-from-dir ./ts-plans` — o
  `create-batch` aceita **até 50 planos por chamada**; se o inventário passar de 50,
  divida em vários diretórios/lotes e rode o comando quantas vezes forem necessárias até
  TODOS os planos existirem. Não pare no primeiro lote.
- **Rodar TODOS** (com veredito): a meta é cobertura total, então rode cada teste
  (`testsprite test run <testId> --wait`, ou `test wait <runId>`). **Antes de disparar a
  suíte inteira, informe ao usuário o custo em créditos** (≈2 créditos/teste FE) para ele
  confirmar — mas o padrão desta skill é rodar TODOS, não uma amostra. Se algum teste
  voltar `blocked` por infra/2FA, cubra aquela rota no navegador (passos 3–5) — o importante
  é que nenhuma rota do inventário fique sem veredito (TestSprite) OU verificação manual.
- **Se voltar `blocked`**: baixe o bundle (`testsprite test artifact get <runId>`) e leia o
  `failure.json`. **`blocked` ≠ bug do app** — em geral é o alvo barrando o robô. O caso
  clássico é o **Vercel Security Checkpoint ("Failed to verify your browser", Code 29)**
  desafiando o IP do TestSprite; confirme que o Attack Challenge Mode está OFF e que o plano
  é Hobby (sem allowlist de IP). Registre como bloqueio de infra no relatório e **caia para
  a verificação no navegador** (passos 3–5), que cobre o mesmo cenário do seu próprio IP.

> Regra de ouro: TestSprite verde é o ideal, mas a auditoria NÃO depende dele. Se o
> TestSprite não alcança o app, o navegador real fecha a cobertura — e o relatório explica
> o porquê do bloqueio, com evidência.

### 3. Suba a sessão de navegador (Claude in Chrome)

Carregue as ferramentas numa única chamada de ToolSearch:
`select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__read_page,mcp__claude-in-chrome__get_page_text,mcp__claude-in-chrome__read_console_messages,mcp__claude-in-chrome__form_input,mcp__claude-in-chrome__tabs_create_mcp`

Chame `tabs_context_mcp` primeiro. Crie uma aba nova para esta sessão (não reuse abas do
usuário sem pedir).

### 4. Autentique

Vá à rota de login, preencha e-mail/senha do usuário de teste e entre. Dicas que evitam
falso-negativo:

- Campos controlados por React às vezes ignoram `form_input` puro. Se o submit não
  disparar, clique no campo e **digite** de fato (`type`) para o React registrar o
  estado, ou dispare um evento (space+backspace) antes de clicar em Enviar.
- Confirme o login pela **mudança de URL** (redirect ao dashboard), não pelo screenshot
  (que pode estar defasado). Confirme o **badge do plano** correto.

### 5. Varra TODAS as rotas e funcionalidades do inventário (o coração do QA)

Percorra o inventário COMPLETO do passo 1, item por item — sem pular nenhum. Marque cada
rota como coberta à medida que testa (uma lista de tarefas ajuda a não perder nenhuma numa
app grande). "Terminei" = todas as rotas do inventário foram abertas E suas features
exercidas. Para CADA rota/feature: navegue → espere carregar → screenshot → e cheque:

- **Crash / error boundary** — tela genérica de "Oops/Algo deu errado", página em
  branco, ou fallback do `global-error`. É o bug mais grave: registre a rota.
- **Console** — `read_console_messages` com `onlyErrors:true` (e um `pattern` p/ filtrar).
  Erros de hydration (#418/#423), CSP, 404 de chunk, `insertBefore/removeChild`, exceptions.
- **Dados carregam** — skeletons que nunca resolvem, listas vazias que deviam ter dados,
  contadores em 0 indevidos.
- **Features de verdade, não só render** — EXECUTE o fluxo:
  - Chat de IA → mande uma pergunta e espere a resposta REAL (não só o spinner).
  - IDE/runner → rode um código conhecido e confira a saída.
  - Formulários → preencha e submeta (sem realizar ações irreversíveis/pagas).
  - Paywall → confirme que o plano do usuário ABRE as features que deveria.
- **Não dispare ações destrutivas/irreversíveis** (deletar, pagar de verdade, enviar em
  massa). Verifique que o controle existe e chega até a confirmação — pare aí.

Registre cada achado com: rota, sintoma, severidade (ver rubrica), e evidência
(screenshot/linha de console).

### 6. Cruze com os logs do Supabase (se houver)

Leia os últimos registros de erro de cliente:

```bash
curl -s "$URL/rest/v1/error_logs?select=created_at,message,path,meta,stack&order=created_at.desc&limit=15" \
  -H "apikey: $SERVICE_ROLE" -H "Authorization: Bearer $SERVICE_ROLE"
```

O `meta.stack`/`stack` costuma entregar a causa-raiz exata (ex.: um `insertBefore` de
tradução automática, um `.single()` que estourou). Cruze o horário do erro com o do seu
deploy para saber se já está corrigido ou ainda vivo.

### 7. Corrija os bugs críticos e re-verifique

Conserte o que é **crítico/bloqueante** (crash, feature core quebrada, paywall furado,
login quebrado). Para cada fix:

- Edite, faça deploy (respeitando o padrão de deploy do projeto), e **re-teste ao vivo**.
- Cuidado com caches que mascaram o fix: no Vercel, o **Data Cache do `unstable_cache`
  persiste entre deploys** — mudar a chave do cache (`-vN`) força o valor novo.
- Se precisar do erro exato de um caminho server-side, faça um **deploy de diagnóstico**
  temporário que exponha `error`/`model`, capture, e REVERTA depois.

Bugs cosméticos/menores: liste no relatório como "conhecidos", não trave a entrega neles.

### 8. Publique o RELATÓRIO profissional (Artifact)

Este é o entregável. Use o template incluído nesta skill:

`report-template.html` (mesmo diretório desta SKILL.md)

- Carregue a skill de design com `Skill artifact-design` antes de escrever (calibra o
  acabamento) — o template já traz o sistema visual (dark violeta, pílulas de status,
  KPIs, tabela de cenários); adapte a identidade à marca do SaaS testado se fizer sentido.
- Preencha os placeholders `{{...}}` com os dados REAIS da auditoria (sem lorem):
  contadores, tabela de cenários, bloco de bloqueios (se houve), lista de bugs corrigidos
  (rota · causa-raiz · fix), e recomendações.
- Cada cenário deve refletir as DUAS camadas: o veredito do TestSprite (`passed` /
  `failed` / `blocked`) e o que você confirmou no navegador. Quando o TestSprite ficou
  `blocked` por infra mas você verificou OK manualmente, use a pílula `OK` e explique o
  bloqueio no bloco "Cobertura por TestSprite" (com a evidência do `failure.json`).
- Escreva o HTML preenchido num arquivo do scratchpad e publique com a ferramenta
  `Artifact` (favicon coerente com o SaaS; `title` estável).
- **Mantenha a barra de download** do template (`.dl-bar` + o `<script>` no fim): ela dá
  ao usuário os botões **"⬇ Baixar HTML"** (baixa o relatório self-contained, abre offline)
  e **"🖨 PDF"** (salva via impressão). Não remova esses elementos ao preencher o template —
  é o que torna o relatório baixável/compartilhável como arquivo, não só como link.
- No fim, **entregue o link do Artifact** ao usuário + um resumo de 3 linhas
  (verificados / bugs corrigidos / bloqueios). Diga que dá para **baixar** o relatório
  pelos botões no canto superior direito da página.

Modelo de referência do padrão esperado:
https://claude.ai/code/artifact/77e0468a-f47f-4acc-851e-7e4fc8916996

## Rubrica de severidade

- **Crítico** — app inutilizável: crash/erro-boundary, login quebrado, feature core morta,
  paywall que bloqueia quem pagou ou libera quem não pagou, perda de dados. → CORRIGIR.
- **Alto** — feature importante degradada (ex.: chat que não responde, lista que não
  carrega). → Corrigir se viável no escopo.
- **Médio/Baixo** — cosmético, edge case, texto. → Listar como "conhecido".

## Checklist de qualidade (antes de dizer "pronto")

- [ ] Montou o inventário COMPLETO de rotas/features a partir do código (nada de "top N").
- [ ] Criou um teste TestSprite para CADA rota/fluxo do inventário e rodou todos (ou
      registrou o bloqueio de cada um que não pôde rodar).
- [ ] Logou com o usuário de teste e confirmou o plano.
- [ ] Varreu TODAS as rotas do inventário (públicas E autenticadas) — nenhuma pulada.
- [ ] Executou as features de verdade (chat respondeu, código rodou, form submeteu).
- [ ] Checou o console em erro em cada tela; cruzou com `error_logs` se existia.
- [ ] Corrigiu e re-verificou AO VIVO cada bug crítico (não só "deve estar ok").
- [ ] Publicou o relatório Artifact com dados reais e entregou o link.

## Don'ts

- Não teste só uma amostra ("top 8–20") — a meta é a aplicação INTEIRA; toda rota do
  inventário precisa de teste (TestSprite) ou verificação manual antes de "terminei".
- Não pare no primeiro lote de 50 no `create-batch` se houver mais rotas — rode de novo.
- Não conclua "passou" sem ter EXECUTADO as features (render não é funcionamento).
- Não dispare ações irreversíveis/pagas/em massa para "testar".
- Não invente resultado de teste que você não observou — se não deu para cobrir, diga.
- Não trave a entrega do relatório em bugs cosméticos.
- Não confie em screenshot defasado; confirme estado por URL/《page_text》/console.
- Não deixe deploy de diagnóstico em produção — reverta.
