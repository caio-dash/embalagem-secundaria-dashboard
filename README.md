# Dashboard Embalagem Secundária — Documentação Técnica

**Projeto:** Hemobrás — Acompanhamento de produção da linha de Embalagem Secundária
**Repositório:** https://github.com/caio-dash/embalagem-secundaria-dashboard
**Backend:** Supabase (projeto `jvunnfjzqqkrscjldfkf`, "Caio Duarte Project", região `us-west-2`)
**Última atualização deste documento:** 01/10/2026

> Este documento existe para que qualquer pessoa — não só quem construiu o sistema —
> consiga entender, manter e evoluir este dashboard. Se algo aqui ficar desatualizado
> depois de uma mudança, atualize esta seção correspondente no mesmo commit.

---

## 1. Visão geral

O sistema é composto por **dois arquivos HTML independentes**, hospedados como site
estático no GitHub Pages, e um **banco de dados Supabase** compartilhado entre eles.

| Arquivo | No repositório | URL pública | Quem acessa |
|---|---|---|---|
| Dashboard de visualização | `index.html` | `https://caio-dash.github.io/embalagem-secundaria-dashboard/` | Qualquer pessoa (leitura pública) |
| Dashboard editável | `editar.html` | `https://caio-dash.github.io/embalagem-secundaria-dashboard/editar.html` | Só usuários autenticados (login) |

Não existe backend próprio (Node, servidor, etc.) — os dois arquivos são HTML+CSS+JS
puro, e falam diretamente com o Supabase pelo SDK `supabase-js` embutido no `<script>`.
Não há build, bundler ou processo de compilação: o que está no arquivo `.html` é
exatamente o que roda no navegador.

Além dos dois HTMLs, existem mais dois arquivos no repositório, na **mesma pasta**:
- `dados-fallback.json` — a cópia de reserva dos lotes (ver seção 3.5). Só é lido
  quando o Supabase não responde.
- `dashboard-core.js` — código compartilhado entre os dois HTMLs (ver seção 3.6).
  **Sempre** é carregado por ambos; se faltar, os dois dashboards quebram.

> **Composição real dos arquivos (medido em 28/09/2026, antes da Fase 2):** ~43% de
> cada HTML era o Chart.js v4.4.4 embutido de propósito (para não depender de CDN
> externo), ~32% código do app, ~8% CSS/Modo TV. Os dados de lotes eram só ~6–9%.

### 1.1 Por que dois arquivos separados (não um só com controle de permissão)?

Separar fisicamente o dashboard público do dashboard de edição significa que quem só
precisa visualizar nunca baixa/carrega o código de edição (menor, mais rápido, sem
risco de alguém achar um jeito de habilitar edição via console do navegador).

---

## 2. Como publicar uma alteração (deploy)

**Não existe deploy automático.** Não há CI/CD, GitHub Actions, nem conector do
GitHub integrado a nenhuma ferramenta de IA usada neste projeto. Todo o processo é
manual:

1. Editar o(s) arquivo(s) (localmente, ou pedindo a uma IA para gerar a versão nova).
   Se mudou **código específico de uma página**, sobe só aquele `.html`. Se mudou
   **código compartilhado**, sobe o `dashboard-core.js` (ver 3.6) — e não precisa
   tocar nos HTMLs nesse caso. Se mudou **só a cópia de reserva**, sobe só o
   `dados-fallback.json` (ver 3.5).
2. No GitHub, abrir o repositório → clicar no arquivo antigo → **Edit** (ícone de
   lápis) → colar o conteúdo novo → **Commit changes**.
   - Alternativa para arquivos grandes: **Add file → Upload files**, arrastar o
     arquivo novo com o mesmo nome, confirmar substituição.
3. O GitHub Pages publica sozinho, geralmente em menos de 1 minuto. Sem necessidade
   de nenhum outro passo.

> ⚠️ Antes de subir uma mudança, rode o **checklist de testes manuais** (seção 9)
> pelo menos uma vez no arquivo baixado, localmente.

---

## 3. Estrutura de dados no Supabase

### 3.1 Tabelas principais

| Tabela | Conteúdo | Coluna de dados | Chave primária |
|---|---|---|---|
| `lotes` | Um registro por lote de produção (linha principal) | `dados` (jsonb) | `id` (texto, ex.: `261001B013`) |
| `kit_medico_lotes` | Um registro por lote do Kit Médico | `dados` (jsonb) | `id` (texto) |

Cada linha tem também `updated_at` (timestamp da última gravação). O **conteúdo real**
do lote (período, produção, descarte, OEE, insumos, dados diários etc.) vive inteiro
dentro da coluna `dados`, como um objeto JSON — a tabela em si só indexa pelo `id`.

> **Ponto de atenção histórico:** o `id` da linha (chave primária da tabela) e o
> `dados->>'id'` (campo interno do lote) **devem ser sempre iguais**. Um bug corrigido
> em setembro/2026 permitia que ficassem dessincronizados quando alguém editava o ID
> de um lote já salvo, criando lotes "fantasma". A validação de ID duplicado
> (seção 6.3) e o botão de exclusão corrigido (seção 6.1) previnem isso hoje.

### 3.2 Tabelas de apoio

| Tabela | Para que serve | Quem grava | Quem lê |
|---|---|---|---|
| `backups` | Snapshot automático toda vez que alguém salva pelo dashboard editável — usado pelo botão "🕐 Backups" pra desfazer uma edição recente | O próprio app, a cada save | Usuários autenticados |
| `backups_externos` | Snapshot diário automático (agendado), isolado do fluxo normal do app | Função `criar_snapshot_backup_externo()`, via `pg_cron` | Usuários autenticados |

### 3.3 Row Level Security (RLS)

RLS está habilitado em todas as tabelas. Resumo das políticas atuais:

| Tabela | SELECT | INSERT/UPDATE | DELETE |
|---|---|---|---|
| `lotes` | Público (qualquer um, inclusive anônimo) | Só autenticado | Só autenticado |
| `kit_medico_lotes` | Público | Só autenticado | Só autenticado |
| `backups_externos` | Só autenticado | Ninguém via API (só a função `security definer`) | Ninguém via API |

> **Se um botão de excluir/salvar "não funcionar" sem erro aparente no futuro**,
> o primeiro lugar a checar é se existe a política de RLS correspondente
> (`select policyname, cmd from pg_policies where tablename = '...'`). Foi
> exatamente isso que causou o bug da "exclusão fantasma" em setembro/2026: a
> política de `DELETE` simplesmente não existia, e o Supabase ignorava
> silenciosamente a tentativa de apagar.

### 3.4 Autenticação

Usa Supabase Auth (e-mail/senha). **Não há cadastro público** — novos usuários
precisam ser criados manualmente pelo administrador do projeto, direto no painel do
Supabase (Authentication → Users → Add user). O dashboard de visualização não exige
login; o editável exige.

### 3.5 Dados de reserva — `dados-fallback.json` (plano B)

O fluxo normal **não usa** este arquivo: ao abrir, os dois dashboards buscam os lotes
direto no Supabase (adicionou/editou um lote → todo mundo já vê atualizado, sem nenhum
passo manual). O `dados-fallback.json` só é baixado se o Supabase der erro, estiver
fora do ar, ou devolver a tabela vazia.

- **Onde fica:** raiz do repositório, ao lado de `index.html`, `editar.html` e
  `dashboard-core.js`. O nome precisa ser exatamente `dados-fallback.json`.
- **Formato:** `{ "geradoEm": "<data ISO>", "lotes": [ ... ] }`. Também são aceitos o
  formato do "⬇ Backup Externo" / e-mail semanal (`exportadoEm`, `lotes`,
  `kitMedicoLotes`) e um array puro.
- **Como atualizar (sem ferramenta nenhuma):** clicar em "⬇ Backup Externo" no
  dashboard editável (ou pegar o `.json` do e-mail de backup de segunda-feira),
  renomear o arquivo para `dados-fallback.json` e subir no GitHub por cima do antigo.
- **Como o usuário percebe que está no plano B:** o indicador de sincronização mostra
  "⚠ dados offline de DD/MM/AAAA" (data da cópia). Se nem o arquivo de reserva estiver
  disponível: "⚠ sem dados (offline)".
- **Limitação:** abrir o `.html` direto do computador (duplo clique, `file://`) faz o
  navegador bloquear a leitura do `.json`. Não afeta o uso pelo GitHub Pages.
- **Kit Médico não tem dado de reserva** (nunca teve): só é carregado do Supabase.

### 3.6 Código compartilhado — `dashboard-core.js` (Fase 2, 30/09/2026)

Os dois dashboards compartilham muita lógica (formatação de data, paleta de cores,
construção de gráficos). Até 30/09/2026, esse código existia **duplicado** nos dois
HTMLs — qualquer correção precisava ser aplicada duas vezes, em dois lugares
diferentes, e isso já causou pelo menos um caso real de "esqueci de replicar a
correção no outro arquivo" nesta mesma base de código.

A Fase 2 extraiu pra `dashboard-core.js` **só o que era 100% idêntico, byte a byte**,
entre os dois arquivos (confirmado por comparação automatizada, não por inspeção
visual): 20 constantes/paleta de cores/plugins do Chart.js (`clr`, `NOMES_MESES`,
`BASE_YEAR`, `refBandPlugin`, `trendSummaryPlugin`, etc.) e 55 funções (`setChart`,
`buildOEE`, `buildVisaoPeriodo`, `calcularTendencia`, `exportarChartCSV`, entre
outras).

- **O que FICOU local, de propósito, em cada HTML:** funções com qualquer diferença
  de comportamento entre os dois dashboards (ex.: `applyChanges`, `showSection`,
  `buildComparativo`, `sheetRow` — o editável tem edição, confirmação de exclusão,
  etc., que a visualização não tem) e variáveis de estado por página (`LOTES`,
  `KIT_LOTES`, `CHARTS`, `sb`) — cada página tem a sua própria, por design.
- **Ordem de carregamento obrigatória:** Chart.js → `dashboard-core.js` → SDK do
  Supabase → script da própria página. `dashboard-core.js` chama
  `Chart.register(...)` no carregamento, então precisa vir depois do Chart.js e
  antes de qualquer gráfico ser construído.
- **Se precisar corrigir algo que está em `dashboard-core.js`:** a correção vale
  para os dois dashboards automaticamente — não precisa (e não deve) copiar a mudança
  pro HTML também.
- **Se uma função parecida precisar de comportamento diferente nos dois
  dashboards:** ela deve ficar FORA de `dashboard-core.js`, duplicada mesmo — colocar
  ali só o que é (e deve continuar sendo) idêntico.

### 3.7 Lotes arquivados — `lotes_historico` (13/10/2026)

A tabela `lotes` cresce indefinidamente (um registro por lote, pra sempre), o que no
longo prazo pesa nas consultas e na tela de edição. A partir de 13/10/2026, na virada
de cada ano, os lotes do ano anterior são movidos automaticamente para uma segunda
tabela, `lotes_historico` — mesma estrutura (`id`, `dados` jsonb, `updated_at`), só que
com uma política de escrita mais restrita.

- **Quando roda:** função `arquivar_lotes_ano_anterior()`, agendada via `pg_cron`
  (`0 4 2 1 *` — todo dia 2 de janeiro, 04h) como o job `arquivar-lotes-ano-anterior`.
  Ela move (não copia) para `lotes_historico` todo lote de `lotes` cujo ano (extraído
  do campo `mes`, formato `Mês/AA`) seja anterior ao ano corrente.
- **RLS de `lotes_historico`:**

  | SELECT | INSERT/UPDATE/DELETE |
  |---|---|
  | Público (igual à tabela `lotes`) | Só a conta `caiosdd@gmail.com` (UID `0bcea836-bd19-461f-a220-42160cf867e2`), via `auth.uid() = '...'` nas políticas |

  Ou seja: qualquer pessoa autenticada no dashboard editável continua **vendo** os
  lotes arquivados, mas só essa conta específica consegue alterá-los ou excluí-los —
  tentativas de outras contas são recusadas pelo banco mesmo que, por algum bug futuro,
  a tela não bloqueie o campo primeiro.
- **Os gráficos não perdem dados arquivados.** Os dois dashboards (`carregarLotes()` em
  `index.html`, `carregarLotesSupabase()` em `editar.html`) buscam `lotes` **e**
  `lotes_historico` ao carregar e somam os dois conjuntos antes de montar qualquer
  gráfico/filtro. Essa segunda busca é isolada em `try/catch`: se a tabela não existir
  (ambiente antigo) ou a consulta falhar, o dashboard segue normalmente só com os
  lotes do ano corrente, sem travar.
- **Edição no dashboard editável:** ao carregar, cada lote vindo de `lotes_historico`
  recebe a marca `_historico: true` (só em memória — nunca é gravada dentro do JSON
  salvo). A planilha (`sheetRow`) usa essa marca pra travar os campos — e o botão
  "✕" — dessas linhas para qualquer conta que não seja a administradora, com um ícone
  🔒 e fundo diferenciado. Para a administradora, a linha continua totalmente editável.
  Ao salvar (`salvarLotesSupabase`), os lotes são separados pela marca: os normais vão
  para `lotes` como sempre; os arquivados só são enviados para `lotes_historico`
  (upsert/delete) quando é a administradora quem está logada — evita uma chamada que a
  RLS recusaria de qualquer forma.
- **Kit Médico não é afetado.** Este arquivamento vale só para a linha principal
  (tabela `lotes`) — `kit_medico_lotes` continua crescendo sem arquivamento (volume bem
  menor, não é um problema hoje).
- **Testado com:** `tests/teste-lotes-historico.js` (ver seção 9.1) e, manualmente,
  com um lote de teste inserido/arquivado/removido no Supabase antes de liberar a
  função — confirmando que os 27 lotes reais de 2026 permaneceram intocados.

### 3.8 Versão do SDK do Supabase (travada)

As duas páginas carregam o SDK do Supabase via CDN (jsDelivr) com a versão travada
num número exato (ex.: `@supabase/supabase-js@2.117.3`), em vez de `@2` (que sempre
pega a versão mais nova publicada). Isso evita que uma atualização do SDK, publicada
sem aviso pela Supabase, mude de comportamento ou quebre algo no dashboard em produção
sem que nenhuma mudança tenha sido feita no código deste repositório.

- **Como atualizar de propósito:** trocar o número da versão no `<script src=...>` dos
  dois arquivos (`index.html` e `editar.html` — precisa ser igual nos dois), testar
  localmente, e só então publicar.
- **Como não esquecer:** o comentário ao lado da tag `<script>` guarda a data em que a
  versão foi travada e aponta pra esta seção.

---

## 4. Backups — as 3 camadas de proteção

| Camada | O quê | Quando | Onde fica | Sobrevive a... |
|---|---|---|---|---|
| **1. Backup por save** | Cópia da tabela toda vez que alguém salva | A cada clique em "Atualizar Dashboard" | Tabela `backups` (mesmo projeto Supabase) | Erro de edição / querer desfazer algo recente |
| **2. Snapshot diário** | Cópia completa de `lotes` + `kit_medico_lotes` | Todo dia às 3h (automático, `pg_cron`) | Tabela `backups_externos` (mesmo projeto Supabase, isolada) | Bug de aplicação, RLS mal configurada, erro do upsert |
| **3. E-mail semanal** | Arquivo `.json` completo anexado | Toda segunda-feira às 7h (automático) | Enviado por e-mail via Resend, fora do Supabase | Perda do projeto Supabase inteiro (cobrança, exclusão acidental, etc.) |
| **(manual, sob demanda)** | Mesmo `.json` da camada 3 | Quando alguém clicar | Baixado pro computador de quem clicou | Qualquer coisa — fica onde a pessoa guardar |

### 4.1 Detalhes técnicos do backup automático diário

- Função: `public.criar_snapshot_backup_externo()` (`security definer`, roda com
  privilégio elevado).
- Job: `backup-diario-embalagem-secundaria` (`pg_cron`), agendado `0 3 * * *` (3h,
  horário do servidor = UTC).
- Retenção: apaga snapshots com mais de 60 dias automaticamente, a cada execução.

### 4.2 Detalhes técnicos do e-mail semanal

- Edge Function: `backup-semanal-email` (Deno), sem verificação de JWT do Supabase
  (`verify_jwt: false`) — em vez disso, valida um cabeçalho customizado
  `x-cron-secret` contra o segredo `CRON_SECRET`.
- Job: `backup-semanal-email-embalagem-secundaria` (`pg_cron` + `pg_net`), agendado
  `0 7 * * 1` (segunda-feira, 7h UTC).
- Envio via **Resend** (`resend.com`), usando o segredo `RESEND_API_KEY`.
- **Pendência conhecida:** o e-mail hoje vai para `caiosdd@gmail.com` (endereço de
  teste), porque nenhum domínio institucional foi verificado no Resend ainda. Isso
  depende da equipe de TI da Hemobrás adicionar registros DNS (ver combinado em
  27/09/2026). Quando o domínio for verificado, atualizar a constante
  `DESTINATARIO_BACKUP` dentro do código da Edge Function para
  `caio.duarte@hemobras.gov.br` (ou o endereço definitivo).

**Segredos usados por essa função** (configurados em Supabase → Edge Functions →
Secrets, nunca no código nem em texto de conversa):
- `RESEND_API_KEY` — chave da conta Resend.
- `CRON_SECRET` — token gerado internamente, só para autenticar a chamada do
  `pg_cron` para a função (não é credencial de nenhum serviço externo).

### 4.3 Como restaurar um backup

- **Camada 1 (`backups`):** pelo próprio dashboard editável, botão "🕐 Backups" →
  escolher a data → "Restaurar".
- **Camada 2 (`backups_externos`):** não tem tela própria ainda. Restaurar exige uma
  consulta SQL direta no Supabase (peça ajuda a quem tiver acesso ao projeto).
- **Camada 3 (e-mail/manual):** abrir o `.json` recebido e, se precisar repor os
  dados, pedir para reimportar manualmente (também via SQL direto, hoje).

---

## 4.4 Risco: pausa automática por inatividade (plano gratuito)

A organização "Hemobrás" no Supabase está no **plano gratuito**, que **pausa
projetos após 7 dias sem atividade**. Quando isso acontece: o banco para
completamente, o `pg_cron` para de rodar (os jobs perdidos **não são recuperados**
automaticamente depois), as Edge Functions ficam inacessíveis, e **não há nenhuma
notificação** avisando que a pausa ocorreu. Ou seja: os 3 backups descritos acima
também parariam de rodar, silenciosamente.

Não há confirmação oficial de que os próprios jobs do `pg_cron` (backup diário,
e-mail semanal) contam como "atividade" suficiente para evitar essa pausa — há
relatos conflitantes sobre isso. Por segurança, foi criado um mecanismo
**independente do Supabase**, que faz uma escrita real no banco a partir de fora:

- **Tabela:** `system_heartbeat` (uma linha única, sem política de escrita para
  clientes — só a função abaixo grava).
- **Edge Function:** `keep-alive` — recebe uma chamada autenticada (mesmo
  `CRON_SECRET` do backup semanal) e grava a hora atual em `system_heartbeat`.
- **Acionador:** GitHub Actions, workflow `.github/workflows/keep-alive.yml` no
  repositório, rodando a cada 3 dias (margem segura dentro do limite de 7).
- **Segredo necessário no GitHub:** `CRON_SECRET` (Settings → Secrets and
  variables → Actions) — mesmo valor configurado no Supabase.

> **Isso é uma mitigação, não uma garantia.** O Supabase não documenta publicamente
> o critério exato de "atividade". A solução definitiva, se algum dia fizer sentido
> orçamentariamente, é migrar a organização para o plano Pro (US$ 25/mês), que
> elimina esse risco por completo.

---

## 5. Modo TV (kiosk / telão)

Existe **só no dashboard de visualização** (`index.html`). Pensado para rodar sem
supervisão em uma tela grande (recepção, sala de controle, reunião).

### 5.1 O que ele mostra, em ordem

1. **Descarte de Insumos** — zoom individual em cada gráfico de insumo (Bula,
   Etiqueta, Granel, etc.), 20 segundos cada, um de cada vez.
2. **Índice de descarte (%)** — 45s.
3. **Paradas não planejadas registradas (h)** — 45s.
4. **Desvios abertos por lote** — 45s.
5. **OEE médio (equipamentos com dados)** — 45s.
6. **Progresso acumulado de lotes** — 45s, mas com uma particularidade: só neste
   passo, o gráfico é reconstruído com granularidade **mensal** (Jan–Dez, 12 pontos)
   em vez da visão **semanal** padrão do resto do dashboard — mais legível de longe.
   Essa reconstrução é temporária: assim que a aba "Comparativo" for recarregada
   normalmente (por qualquer motivo), o gráfico volta ao padrão semanal sozinho.

Depois do passo 6, o ciclo recomeça do passo 1.

### 5.2 Controles

- Botão flutuante **"▶ Iniciar Modo TV"** (canto inferior esquerdo) liga/desliga.
- Barra de controles (aparece só durante o Modo TV): **◀** anterior, **⏸/▶**
  pausar/retomar, **▶** próximo, **✕** sair.
- Atalhos de teclado (só funcionam com o Modo TV ativo): `Espaço` pausa/retoma,
  `←`/`→` navegam, `Esc` sai.
- Transição com fade suave entre um gráfico e outro (~350ms).

### 5.3 Atualização de dados em segundo plano

A cada 10 minutos, o Modo TV busca dados novos do Supabase silenciosamente, sem
interromper o que está na tela — a atualização só aparece na próxima troca de
gráfico do rodízio.

### 5.4 Onde mexer no código, se precisar mudar algo

- Lista de passos e durações: array `passosTV`, dentro do bloco `MODO TV` no HTML.
- Granularidade mensal do progresso: função `renderProgressoAnualPorMesTV()`.
- Filtro automático de "mês atual" ao entrar no Modo TV: função
  `aplicarFiltroMesAtual()` — só aplica se houver dados carregados para o mês/ano
  correntes, pra não deixar telas vazias.

---

## 6. Dashboard editável — funcionalidades de segurança/UX

### 6.1 Confirmação antes de excluir

Clicar no ✕ de uma linha (Linha Principal ou Kit Médico) sempre pede confirmação,
mostrando o ID do lote, antes de remover — e a exclusão só é persistida de fato no
Supabase quando "Atualizar Dashboard" é clicado depois.

### 6.2 Painel de edição focada

Botão **✎** em cada linha abre um painel maior, com um campo por linha e rótulos
claros, em vez de editar direto na grade densa. Tecnicamente, os campos mostrados no
painel são os **mesmos elementos** da tabela (só movidos de lugar na tela via DOM) —
não há cópia de dados nem sincronização separada. Insumos e dados diários continuam
sendo editados nas linhas expansíveis da própria tabela (fora do escopo do painel).

### 6.3 Validação de ID duplicado

Ao clicar em "Atualizar Dashboard" (ou "Atualizar" no Kit Médico), o sistema verifica
se dois lotes ficaram com o mesmo ID na tabela. Se sim, **bloqueia o salvamento** e
avisa qual ID está duplicado.

### 6.4 Bloqueio de salvamento quando os dados não puderam ser confirmados

Fecha o gap descrito na seção 10 (pendências): se o carregamento inicial dos dados
falhar (erro do Supabase, sem conexão, exceção de rede), o Editável passa a exibir os
dados de reserva ou o que sobrou de antes, **e bloqueia o botão de salvar** — tanto na
Linha Principal quanto no Kit Médico, de forma independente. Aparece uma faixa
vermelha no topo da página explicando o motivo, com um botão "🔄 Tentar novamente"
que recarrega dos dois (sem precisar dar F5).

- **Quando bloqueia:** erro do Supabase ao carregar, ou exceção (sem rede/timeout).
- **Quando NÃO bloqueia:** carregamento com sucesso (mesmo que o banco esteja
  genuinamente vazio — isso é um estado real confirmado, não uma incerteza).
- **Como sai do bloqueio:** um novo carregamento bem-sucedido (via "🔄 Tentar
  novamente" ou recarregando a página) limpa o bloqueio automaticamente.
- **Onde no código:** variáveis `salvamentoLotesBloqueado` / `salvamentoKitBloqueado`
  e `motivoBloqueioLotes` / `motivoBloqueioKit`; função `atualizarBannerBloqueioSalvamento()`.

### 6.5 Proteção contra sobrescrita simultânea

Antes de qualquer salvamento, o sistema compara um "retrato" (timestamp da última
alteração + contagem de registros) capturado quando a página carregou com o estado
atual do servidor. Se algo mudou nesse meio-tempo (outra pessoa editando ao mesmo
tempo), aparece um aviso perguntando se a pessoa quer mesmo sobrescrever ou prefere
recarregar a página primeiro.

### 6.6 Skeleton loading

Nos dois dashboards, enquanto os dados carregam (ou enquanto se decide se mostra o
login), aparece um layout "fantasma" (blocos cinza animados) em vez de tela em
branco. Há uma salvaguarda de 8 segundos: se algo impedir o carregamento normal, o
skeleton some sozinho, pra nunca travar a tela.

### 6.7 Interface responsiva (removida em 30/09/2026 — ver histórico de bugs, seção 8)

Existiu uma escala responsiva via CSS `zoom` (calculada em JS a partir de
`window.innerWidth`), que **foi removida** por quebrar o funcionamento dos
gráficos. Detalhes na seção 8. A interface voltou ao tamanho fixo original.
Se reintroduzir responsividade no futuro, ver a ressalva técnica registrada lá
antes de escolher a técnica.

### 6.8 Convenção visual — grade de 8px (Dash_Visualização, 11/11/2026)

O `Dash_Visualização.html` segue a regra de 8 (8pt grid): `padding`, `margin` e `gap`
usam múltiplos de 8, com 4px e 12px/20px como meio-passo para detalhes finos (hoje
~99% dos valores estão na grade). Escala tipográfica: 10 / 11 / 12 / 14 / 16 / 20 / 24 /
28px. Raios de borda: 4 / 8 / 12px (16px e os formatos "pílula" ficaram como estavam).
**Ao criar CSS novo, usar só esses valores.** O `Dash_Editável.html` ainda **não** foi
normalizado (~58% na grade) — mudar ali altera a altura das linhas da planilha de edição,
então foi deixado para uma segunda etapa, após validar o resultado na visualização.

### 6.9 Kit Médico — filtros de período (04/12/2026)

A aba **Kit Médico** (nos dois dashboards) tem uma barra de filtros igual à da aba
Descarte de Insumos:

- **Agrupar por:** *Por lote* (padrão), *Mensal*, *Trimestral* ou *Semestral*. Nos modos
  agrupados, volume (planejado/produzido), PNP e desvios abertos são **somados** por
  grupo; o % de descarte de cada insumo é **ponderado** (soma das unidades descartadas
  ÷ soma do planejado do insumo no grupo), não a média dos %. Os títulos dos gráficos
  mudam para "por mês / trimestre / semestre". A cor de alerta do PNP (>4h âmbar, >6h
  vermelho) só vale em *Por lote*, pois somas não são comparáveis a esses limites.
- **Período (De/Até, dia/mês/ano):** limita gráficos **e** a tabela "Lotes — Kit Médico".
  Um lote entra se o seu período (`per`) encosta no intervalo (mesma regra do Descarte).
  Sem mexer, o intervalo acompanha automaticamente do primeiro ao último lote; ao
  alterar um seletor aparece o botão **Todo o período** para voltar ao automático.
- O botão **⭳ CSV** dos gráficos exporta o que está na tela (já filtrado/agrupado); o
  CSV da tabela de lotes continua exportando **todos** os lotes.
- Código: funções `kit*` no final de `dashboard-core.js` (lógica pura, testada em
  `tests/teste-kit-filtros.js`) + `buildKitCharts()` em cada HTML. **Ao publicar, suba
  os 3 arquivos juntos** (`index.html`, `editar.html`, `dashboard-core.js`).

---

## 7. Como adicionar um novo tipo de insumo

Hoje, os insumos rastreados na aba "Descarte de Insumos" (produto principal) e na aba
"Kit Médico" vêm de listas fixas no código — `INSUMOS_META` e `KIT_INSUMOS_META`,
respectivamente, presentes nos dois arquivos (`Dash_Editável.html` e
`Dash_Visualização.html` — precisam ficar idênticas nos dois). Para adicionar um novo
insumo:

1. Localizar a lista certa (`INSUMOS_META` ou `KIT_INSUMOS_META`) nos dois arquivos.
2. Adicionar uma nova entrada com `key` (identificador interno, ex.: `novoInsumo`),
   `label` (nome mostrado na tela) e `prop` (proporção: `1` para "1 unidade do insumo
   por unidade de produto", `1/20` para "1 a cada 20", etc.).
3. **Opcional — faixa de referência (%):** acrescentar `refMin` e `refMax` (números,
   em %) faz o gráfico desse insumo desenhar uma faixa sombreada de referência
   (clicável na legenda, pra ligar/desligar) e mostrar o intervalo no texto acima do
   gráfico. Sem esses dois campos, o gráfico aparece normalmente, só sem a faixa —
   não é obrigatório preenchê-los. Valores atuais, pra referência:

   | Insumo | Faixa (%) |
   |---|---|
   | Escalpe, Seringa | 0,01 – 0,05 |
   | Curativo, Swab | 0,1 – 0,5 |
   | Cartucho | 2 – 5 |
   | Bula | 0,05 – 1,00 |
4. Repetir a mesma entrada, idêntica, no outro arquivo (editável e visualização
   mantêm cópias próprias dessas listas — não são compartilhadas via
   `dashboard-core.js`, de propósito, porque cada aba tem sua própria tabela e layout).
5. Nenhuma migração de banco é necessária — o campo entra dentro do `insumos` (jsonb)
   de cada lote automaticamente, e lotes antigos sem esse campo simplesmente não
   mostram dado pra ele (sem erro).

---

## 8. Problemas já resolvidos (para não repetir)

| Data | Sintoma | Causa raiz | Correção |
|---|---|---|---|
| Set/2026 | Lote excluído reaparecia ao recarregar | Botão ✕ só apagava da tela (DOM), nunca mandava `DELETE` pro Supabase — o salvamento fazia só `upsert` | Passou a rastrear IDs removidos e enviar `DELETE` explícito ao salvar |
| Set/2026 | Mesmo depois da correção acima, exclusão continuava não persistindo | Faltava política de RLS de `DELETE` nas tabelas `lotes` e `kit_medico_lotes` — o Supabase ignorava a tentativa silenciosamente | Criadas as políticas de `DELETE` para usuários autenticados |
| Set/2026 | Dashboard mostrava dados desatualizados (faltavam 2 lotes) | O arquivo tinha um array de dados "de fallback" desatualizado, usado antes do Supabase carregar | Dados de fallback ressincronizados com o estado atual do banco |
| Set/2026 | Gráficos de OEE e Descarte de Insumos com exibição de dados/tendências/médias com problema; botão de liga-desliga da legenda não respondia | A interface responsiva (seção 6.7) escalava a página com CSS `zoom`. Chart.js usa `getBoundingClientRect()` para desenhar e para traduzir clique-do-mouse → item-da-legenda; existe um bug documentado e ainda presente (2024/2025) no WebKit onde `zoom` faz `getBoundingClientRect()` devolver coordenadas erradas (WebKit Bugzilla #77998 / #185034) | Escala responsiva via `zoom` removida por completo (interface voltou ao tamanho fixo). **Se reintroduzir responsividade:** não usar `zoom` em telas com Chart.js. `transform: scale()` não tem esse bug de coordenadas, mas cria um novo *containing block* para elementos `position: fixed` — quebraria o Modo TV, o skeleton loading e o painel de edição, que dependem de ficar fixos à janela real. Qualquer nova tentativa precisa: (a) escalar só contâiners sem `position: fixed` dentro, ou (b) recalcular manualmente a posição desses elementos, ou (c) usar uma técnica que não exija `transform` nem `zoom` no ancestral comum (ex.: `rem` de verdade, com CSS reescrito) |

---

## 9. Testes antes de publicar uma mudança

### 9.1 Testes automatizados (pasta `/tests`)

Desde 01/10/2026 existe uma suíte de testes de regressão em Node.js, cobrindo a
lógica mais crítica (carregamento com Supabase fora do ar, bloqueio de salvamento).
Rode antes de qualquer commit que toque nessas áreas:

```bash
node tests/rodar-tudo.js
```

Detalhes de cada teste, pré-requisitos e como adicionar um novo: `tests/README.md`.

**O que isso cobre:** lógica pura (JS). **O que NÃO cobre:** renderização visual,
cliques reais em gráficos, CSS, Modo TV. Para isso, o checklist manual abaixo
continua necessário.

### 9.2 Checklist manual

Antes de subir uma alteração para o GitHub, rode manualmente, no arquivo baixado
(localmente, antes do commit):

- [ ] Login funciona no dashboard editável.
- [ ] Adicionar um lote novo (com ID único) salva corretamente.
- [ ] Excluir um lote pede confirmação, some da tela, e **não volta** depois de
      recarregar a página.
- [ ] Tentar salvar dois lotes com o mesmo ID é bloqueado com aviso.
- [ ] Painel de edição (✎) abre, edita e devolve os campos certos pra tabela.
- [ ] Dashboard de visualização carrega os dados certos (mesma contagem de lotes que
      o editável).
- [ ] Modo TV liga, percorre os 6 passos, e os controles (◀ ⏸ ▶ ✕) funcionam.
- [ ] Nos gráficos de OEE e Descarte de Insumos, clicar na legenda liga/desliga a
      série corretamente (verificação específica após o incidente de 30/09/2026 —
      ver seção 8).
- [ ] Nenhum erro aparece no Console do navegador (F12 → Console) durante o uso
      normal.

---

## 10. Pendências conhecidas

- [ ] Verificar domínio institucional (`hemobras.gov.br` ou subdomínio) no Resend,
      com apoio da equipe de TI, para trocar o destinatário do e-mail semanal de
      `caiosdd@gmail.com` para `caio.duarte@hemobras.gov.br`.
- [ ] Avaliar upgrade da organização para o plano Pro do Supabase (US$ 25/mês), que
      eliminaria de vez o risco de pausa por inatividade (ver seção 4.4) — hoje
      mitigado, mas não garantido, por um heartbeat externo via GitHub Actions.
- [ ] Não existe tela de restauração para os snapshots da camada 2
      (`backups_externos`) — hoje só é possível via SQL direto no Supabase.
- [ ] Sem MFA (autenticação em duas etapas) para os usuários que editam.
- [ ] Sem diferenciação de papéis entre usuários autenticados de forma geral — a
      única exceção hoje é `lotes_historico` (seção 3.7), restrita por RLS a uma
      única conta. Outras áreas continuam com o mesmo nível de permissão para
      qualquer conta autenticada.
- [ ] Sem alertas proativos (ex.: e-mail automático se o OEE cair abaixo de um
      limite) — hoje alguém precisa abrir o dashboard pra perceber.

---

## 11. Referências rápidas

- **Projeto Supabase:** `jvunnfjzqqkrscjldfkf`
- **Repositório GitHub:** `caio-dash/embalagem-secundaria-dashboard`
- **Tabelas:** `lotes`, `lotes_historico`, `kit_medico_lotes`, `backups`,
  `backups_externos`, `backup_status`, `auditoria`, `system_heartbeat`
- **Extensões Postgres usadas:** `pg_cron`, `pg_net`
- **Edge Functions:** `backup-semanal-email`, `keep-alive`, `alerta-falha-backup`
- **Jobs agendados (`pg_cron`, dentro do Supabase):**
  - `backup-diario-embalagem-secundaria` — `0 3 * * *`
  - `backup-semanal-email-embalagem-secundaria` — `0 7 * * 1`
  - `arquivar-lotes-ano-anterior` — `0 4 2 1 *` (seção 3.7)
- **SDK do Supabase (JS):** versão travada — ver seção 3.8
- **Workflow agendado (GitHub Actions, fora do Supabase):**
  - `.github/workflows/keep-alive.yml` — `0 12 */3 * *` (a cada 3 dias)
- **Serviço de e-mail:** Resend (resend.com)
- **Testes automatizados:** pasta `/tests` (ver seção 9.1 e `tests/README.md`)
- **Segredos usados (Supabase → Edge Functions → Secrets):** `RESEND_API_KEY`,
  `CRON_SECRET`
- **Segredos usados (GitHub → Settings → Secrets → Actions):** `CRON_SECRET` (mesmo
  valor do Supabase)
