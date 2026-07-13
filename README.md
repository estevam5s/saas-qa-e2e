# saas-qa-e2e

**Claude Code skill** para rodar um **QA end-to-end profissional** de qualquer SaaS —
usando **TestSprite** e um **navegador real (Claude in Chrome)** em conjunto — e entregar
um **relatório visual** ao final.

Feita para quem mantém vários SaaS e precisa auditar cada um de ponta a ponta: descobrir
bugs e erros críticos, corrigi-los, e ter um relatório entregável/compartilhável.

## O que ela faz

1. **Mapeia o app pelo código** — rotas públicas e autenticadas, gating por plano, features de risco.
2. **TestSprite** — cria e roda testes na nuvem para vereditos automatizados e repetíveis.
3. **Navegador real** — loga como usuário de teste e varre todas as telas e funcionalidades
   (executando features de verdade: chat de IA, IDE, formulários), caçando crashes, telas em
   branco, erros de console e error boundaries. Serve de **rede de segurança** quando o
   TestSprite volta `blocked` por infraestrutura (ex.: challenge de bot da Vercel).
4. **Cruza com os logs do Supabase** (`error_logs`) para achar a causa-raiz com stack trace.
5. **Corrige os bugs críticos** e re-verifica ao vivo.
6. **Publica um relatório profissional** como Artifact (padrão em `report-template.html`)
   — com botões **⬇ Baixar HTML** (relatório self-contained, abre offline) e **🖨 PDF**,
   para o time poder baixar e compartilhar o relatório como arquivo, não só como link.

Modelo de referência do relatório:
<https://claude.ai/code/artifact/77e0468a-f47f-4acc-851e-7e4fc8916996>

## Instalação

Copie a pasta da skill para o diretório de skills do Claude Code — nível de usuário (vale
em qualquer projeto) ou nível de projeto (vale naquele repo):

```bash
# nível de usuário
mkdir -p ~/.claude/skills
cp -r skills/saas-qa-e2e ~/.claude/skills/

# OU nível de projeto (na raiz do seu monorepo de SaaS)
mkdir -p .claude/skills
cp -r skills/saas-qa-e2e .claude/skills/
```

A skill aparece como **`/saas-qa-e2e`** na lista de skills do Claude Code.

## Uso

Invoque apontando o SaaS, a URL e um usuário de teste (de preferência do plano mais alto,
para alcançar as features pagas):

```
/saas-qa-e2e  Rode o QA no SaaS https://www.meusaas.com.br/
              usuário de teste: teste@exemplo.com / senha
```

Ela roda os testes, corrige o que for crítico e entrega o link do relatório no final.

## Pré-requisitos

- **Claude Code** com as ferramentas do **Claude in Chrome** disponíveis.
- **TestSprite** configurado (`testsprite setup`) para a camada automatizada.
- Acesso ao **repositório** do SaaS (para mapear rotas e corrigir bugs).
- *(Opcional)* credenciais do **Supabase** do projeto, para ler a tabela de erros.

## Conteúdo

```
skills/saas-qa-e2e/
├── SKILL.md              # instruções da skill (fluxo de 8 passos + rubricas)
└── report-template.html  # template do relatório (placeholders {{...}})
```

## Licença

MIT.
