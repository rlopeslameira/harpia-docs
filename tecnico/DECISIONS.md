# Registro de decisões técnicas — Harpia Educacional

> Documento técnico interno. Contexto: [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) · Arquitetura: [ARCHITECTURE.md](ARCHITECTURE.md)

## Como usar

- Registre apenas decisões **confirmadas** (pelo Rodrigo ou já implementadas com origem rastreável).
- Nunca apague uma decisão: ao mudar, crie uma nova e marque a antiga como `Substituída por D-XXX`.
- Status: `Proposta` · `Ativa` · `Substituída` · `Revogada`.
- Modelo:

```
## D-XXX — Título curto
- Data: AAAA-MM-DD · Status: Ativa · Origem: quem decidiu / onde está registrado
- Contexto: por que a decisão foi necessária.
- Decisão: o que foi decidido.
- Impactos e restrições: o que isso obriga ou impede.
```

Documentos-fonte fora deste repositório (Projeto "Harpia Educacional" no Claude):
`boletim/analise-processamento-boletim.md`, `boletim/correcoes-processamento-boletim.md`,
`migrador/decisoes-mapeamento-maisescola-harpia.md`.

---

## D-001 — Boletim: sem arredondamento automático
- Data: 2026-10-31 · Status: Ativa · Origem: Rodrigo (`boletim/correcoes-processamento-boletim.md`, passo 5)
- Contexto: notas calculadas eram comparadas sem regra clara de arredondamento (item A7 da análise).
- Decisão: o sistema não arredonda nada automaticamente; quando a escola quiser, o arredondamento fica **na fórmula**.
  `ROUND(valor, casas)` passou a aceitar casas decimais; `ROUND(valor)` continua arredondando para inteiro.
- Impactos e restrições: a exibição em 2 casas (`toFixed(2)`) é só formatação e não entra nas regras.
  Documentado ao usuário em *Configurações › Fórmulas de Secretaria*.

## D-002 — Carga horária do boletim em `SMALLINT`
- Data: 2026-10-29 (migrador) / 2026-10-31 (script) · Status: Ativa — aplicação nos bancos pendente ·
  Origem: Rodrigo (`migrador/decisoes-...md`; `boletim/correcoes-...md`)
- Contexto: `Boletim.CargaHoraria` e `BoletimProcessado.CargaHoraria` eram `tinyint` (máx. 127), mas
  `OfertaDisciplina.Chr` chega a 240; com `STRICT_TRANS_TABLES` a gravação falha.
- Decisão: alterar as colunas para `SMALLINT` via `path-api/database/scripts/boletim_cargahoraria_smallint.sql` (idempotente).
- Impactos e restrições: aplicar em **todos os bancos de escola antes** de publicar a nova versão do processamento.

## D-003 — Atendente IA: escopo e local de execução
- Data: 2026-08-20 · Status: Ativa · Origem: [../../PLANO-ATENDENTE-IA.md](../../PLANO-ATENDENTE-IA.md) (seção 2)
- Decisão:
  - responde **apenas sobre o uso do sistema**, com base no `harpia-docs` + ajuda contextual da tela;
  - **não consulta dados do banco e não executa ações**;
  - documentação e índice ficam locais; só o trecho relevante e a pergunta vão para o LLM em nuvem;
  - o serviço roda **dentro do `path-api`** (controller + services em `app/Services/Ia`).
- Impactos e restrições: o índice é o mesmo para todas as escolas; mudanças no manual exigem `npm run ia:build`.

## D-004 — Atendente IA: proteção da rota sem auth global
- Data: 2026-08-20 · Status: Ativa (provisória até existir autenticação na API) · Origem: `PLANO-ATENDENTE-IA.md`
  (seção 1); implementado em `path-api/app/Middleware/IaGuard.ts`
- Contexto: a API não tem autenticação efetiva e cada chamada de IA gera custo.
- Decisão: rotas `/ia` exigem `codigo` + `usuarioid`, têm limite por usuário/minuto e por escola/dia e respeitam `IA_ATIVO`.
  A chave do provedor fica só no `.env`.
- Impactos e restrições: contador em memória por instância (aceito para conter abuso acidental; Redis se precisar ser exato).

## D-005 — Atendente IA: contexto de tela pela rota
- Data: 2026-08-20 · Status: Ativa · Origem: `PLANO-ATENDENTE-IA.md` (seção 1)
- Contexto: a constante `tarefa` das páginas é inconsistente (copiada entre telas).
- Decisão: a chave do mapa tela→documentação é a rota do React Router (`useLocation().pathname`).
- Impactos e restrições: a rota enviada para `/ia/*` não pode ser alterada (por isso `/ia/` é exceção no `UpperCase`).

## D-006 — Conexões de escola por variável de ambiente
- Data: 2026-10-29 · Status: Ativa · Origem: commit `f27f3a9` (path-api)
- Decisão: cada escola é configurada por `DATABASE_URL_<CODIGO>`; a conexão `db<codigo>` é registrada no boot ou sob demanda.
- Impactos e restrições: incluir escola não exige alteração de código; o código vem do header `codigo`.

## D-007 — Migração Mais Escola → Harpia: regras de mapeamento
- Data: 2026-10-29/30 · Status: Ativa · Origem: Rodrigo (`migrador/decisoes-mapeamento-maisescola-harpia.md`)
- Decisão: o conjunto de regras de mapeamento campo a campo está no documento-fonte e não é duplicado aqui.
  Destaques: destino é um banco novo só do cliente; reexecução não duplica (chave natural/upsert);
  o resultado do processamento do boletim do Mais Escola **não** é migrado — o boletim é reprocessado no Harpia.

## D-008 — Local da documentação técnica
- Data: 2026-11-01 · Status: **Proposta — confirmar** · Origem: configuração do contexto permanente do workspace
- Contexto: `harpia-docs/docs/` é publicado e indexado pela atendente IA; documentação técnica ali chegaria ao usuário final.
- Decisão proposta: documentação técnica em `harpia-docs/tecnico/` (versionada no repositório do manual, fora do
  Docusaurus e do índice da IA); instruções para agentes em `CLAUDE.md` na raiz e em cada aplicação.

## D-009 — Perfil de tarefas: permissões gravadas conforme a tela
- Data: 2026-11-02 · Status: Ativa · Origem: Rodrigo
- Contexto: ao cadastrar um perfil, tarefas não marcadas eram enviadas sem valor e o banco gravava `1` (default de
  `PerfilMenu`), liberando telas que apareciam desmarcadas.
- Decisão: o front envia `Visivel/Incluir/Editar/Deletar` sempre como booleano — desmarcado na tela = sem permissão.
  Na edição, tarefas ainda sem registro em `PerfilMenu` continuam vindo **liberadas** da API (`GET /perfil`) — comportamento confirmado.
- Impactos e restrições: `Imprimir` não aparece na tela e segue o comportamento anterior. Perfis já gravados não são alterados.

## D-010 — Barra de ações de formulário fixa na base
- Data: 2026-11-02 · Status: Ativa · Origem: Rodrigo
- Decisão: em todas as telas, a barra com Cancelar/Gravar (e Excluir/Fechar) fica sempre visível na base da área
  rolável — do diálogo ou da página — mesmo com scroll. Implementação padrão: `SCFormActions`
  (`harpia-ui/src/components/form/formActions/`), `position: sticky; bottom: 0`. O `footer` do `SCDialog` também atende.
- Impactos e restrições: formulários novos e revisados devem usar o componente; telas com barras em layout próprio
  migram conforme forem tocadas.


## D-011 — Relatório Lançamentos de Entrada de Caixa segue o critério do Encerramento de Caixa
- Data: 2026-11-16 · Status: Ativa · Origem: Rodrigo
- Contexto: a primeira versão listava todo `DiarioFinanceiro` com `Opcao = 'INC'`, o que incluía pagamentos de Contas a
  Pagar (`Tarefa = 'APAGAR'`), filtrava por Ano/Sequencial e escondia recebimentos estornados depois — não batia com o caixa do dia.
- Decisão: entrada = `Tarefa` em `OUTPAG, BAIAUT, RECPAG, RECADI, RECMEN` com `Opcao = 'INC'`, pelo dia do lançamento, sem
  filtro de período letivo e sem taxa de cartão; o estorno de recebimento (`Opcao = 'EST'`) aparece no dia em que foi feito,
  com valor negativo, e o recebimento original permanece no dia dele (marcado como estornado). APAGAR (inclusive estornos)
  e TRFFON ficam de fora. BAIAUT recompõe o valor pago com multa, juros e complementares. O relatório gera PDF e Excel
  e **não** é bloqueado pelo parâmetro `PER_DIACAIXA` (caixa aberto).
- Implementação: `path-api/app/Services/Relatorios/LancamentosEntradaCaixaService.ts` (lista de tarefas espelha
  `harpia-ui/src/utilities/calculoCaixa.ts` — mudar uma exige mudar a outra).

## D-012 — Filtros do relatório Lançamentos de Entrada de Caixa (paridade com o Mais Escola)
- Data: 2026-11-16 · Status: Ativa · Origem: Rodrigo (complementa D-011)
- Decisão: a tela reproduz os filtros do relatório do Mais Escola, exceto Convênio, ordenação por Campus/Sala e por
  Banco, tipo Detalhado/Listagem/Planilha, "Selecionar TODAS as bandeiras" e "Agrupar por Fonte/Forma".
  Regras confirmadas: **Considerar** Mensalidades = `RECPAG, RECADI, RECMEN, BAIAUT`, Outros = `OUTPAG`; **Baixas** =
  Todas / Só baixa automática (`BAIAUT`) / Sem baixa automática; **Exibir somente estornos com a mesma data de
  lançamento** (marcado por padrão) mantém o estorno só quando o recebimento original foi lançado no mesmo dia do
  estorno — com a opção marcada, estornos de recebimentos de outros dias não aparecem e o total do dia pode diferir do
  Encerramento de Caixa; **Exibir Nome do Responsável** = responsável financeiro (`AlunosResponsavel.Tipo = 'FIN'`).
- Mapeamento: Código Pagto. = `PlanosPagamentoId`; cartão (Máquina - Banco - Bandeira) = `CartoesId`; Banco da geração
  do boleto = `Mensalidades.BancoId` da mensalidade do lançamento; Conta = `ContaValorId`; Operador aceita vários.

## D-013 — Botões padronizados das telas de relatório
- Data: 2026-11-18 · Status: Ativa · Origem: Rodrigo (confirmado na conversa da tarefa)
- Contexto: as telas em `harpia-ui/src/pages/Impressao/Relatorio_*.tsx` misturavam botões só com ícone e tooltip
  (`react-icons` `SlPrinter`/`SiMicrosoftexcel`), cores fixas (`#0772B3`, `bg-green-400/500`), rótulos divergentes
  ("Imprimir", "Gerar Relatório", "Visualizar", "Excel") e larguras inline.
- Decisão: adotar **rótulo + ícone PrimeIcons**, cores exclusivamente por variáveis de `theme.css` e um componente único
  de design system: `SCRelatorioActions` (`harpia-ui/src/components/form/relatorioActions/`), exportado por `components/index.ts`.
  Padrão: **Exportar Excel** (`pi pi-file-excel`, `--success`), **Imprimir** (`pi pi-print`, `--primary`) e
  **Gerar Relatório** (`pi pi-eye`, `--info`, ação principal/submit). Cada ação só é renderizada quando informada
  (`excel` / `imprimir` / `gerar`), recebendo `onClick`, `type`, `disabled`, `loading` e `tooltip` do chamador.
- Impactos e restrições: aplicado a todas as telas `Relatorio_*`; os fluxos com prévia passaram a usar "Gerar Relatório"
  no lugar de "Visualizar". Botões de filtro (Pesquisar/Limpar) e de diálogo (Fechar/Cancelar/Confirmar) não fazem
  parte deste componente. Não altera contratos de API nem o manual do usuário.

## D-014 — Relatório Receitas x Despesas: escopo, fontes de dados e menu
- Data: 2026-11-25 · Status: **Proposta — regras de classificação aguardando confirmação do Rodrigo** ·
  Origem: plano da tarefa (`voc-o-sunny-noodle.md`) + levantamento em `HarpiaDemo`/`HarpiaEncantado`
- Contexto: novo relatório financeiro (form + PDF + Excel) que espelha o *Receitas x Despesas* do Mais Escola.
  Antes de implementar, era preciso fixar o formulário, o layout, as fontes de dados e a entrada no menu.
- Decisão (definida no escopo/plano):
  - **Formulário** sem o campo *Conta*: **Imprimir** (*Somente esta Escola* / *Global*), **Ano/Seq.**, **Período**,
    **Considerar a data** (*Pagamento* / *Disponibilização*), **Exibir** (*Receitas* / *Despesas* / *Ambos*),
    **Considerar** (*Mensalidades* / *Outros Recebimentos* / *Contas a Pagar*), **Considerar Acréscimos
    (Valores Complementares)**, **Considerar Parcelas Extras** e **Título**. Ações no padrão D-013:
    **Exportar Excel**, **Imprimir** e **Gerar Relatório** (`SCRelatorioActions`).
  - **Layout**: bloco **DESPESAS** agrupado por ano e bloco **RECEITAS** agrupado por ano/sequencial; colunas
    **CTA, Descrição, Pagas, Vencidas, A Vencer, Total**; subtotal por grupo e total por bloco.
  - **Fontes**: despesas = `Apagar` → `PlanoConta` (`ContaValorId`), com o filtro padrão de exclusão
    (`Excluido = 0 AND (Parcelado = 0 OR Parcelado IS NULL)`); receitas = `Mensalidades`/`MensalidadesPagamento`
    → `PlanosPagamento.ContaValorId`; acréscimos = `AlunosPeriodo.ContaValorComplementar01..06` (quando o
    complementar teve valor pago); parcelas extras = `ParcelaExtra.ContaValorId`; outros recebimentos =
    `OutrosRecebimentos.PlanoContaId`. Anti-duplicidade de parcelamento pela mesma regra de
    `ReceitasOutrosRecebimentosService` (`whereNotExists`).
  - **Data de disponibilização**: `COALESCE(DataDisponivel, DataBomPara, DataPagamento)` em mensalidades/outros;
    `DataBomPara` em `Apagar`.
  - **Global**: em *Global* (G) não se filtra `EmpresaId`; em *Somente esta Escola* (E) filtra-se a empresa do
    header — mesmo critério de `ContasAPagarController` (`tipo != 'G'`).
  - **Reaproveitamento**: `arredonda` e `hojeISO` (`PrevisaoFaturamentoService`); `agrupar`/`agruparReceitas` e
    `diasEntre` (`ReceitasMensalidadesService`).
  - **Contrato**: endpoint novo e aditivo `GET /relatorios/financeiro/receitas-despesas`; rota de tela
    `/Relatorios/Financeiro/ReceitasDespesas` (lazy em `Routes.tsx`).
  - **Menu**: o item já existe em `harpiademo` e `encantado` (`MenuId` 224) sob
    *Relatórios > Financeiro > Fechamento Mensal*, porém sem `CaminhoCompleto` e **sem nenhum registro em
    `PerfilMenu`** — ou seja, a tela não aparece para nenhum perfil. O ajuste é o script idempotente
    `path-api/database/scripts/receitas_despesas_menu.sql`, que garante os grupos, corrige o item e libera
    os perfis. **Script entregue, não executado.**
- Pendências (regras ainda **não** confirmadas — não implementar por suposição):
  1. Período × **Vencidas/A Vencer** (classificar pela data de hoje ou pelo fim do período).
  2. **Ano/Seq.** vazio (todos os períodos letivos ou obrigatório).
  3. **Global** no bloco de Receitas (todas as escolas ou todos os períodos letivos).
  4. Conta dos **acréscimos, juros e multa** (conta do complementar × conta da mensalidade).
  5. **Parcelas extras** (bloco Receitas na conta da parcela × Outros Recebimentos).
  6. Valor de **Pagas** (líquido recebido × bruto da parcela).
  7. **Resultado final** (exibir Receitas − Despesas ou só os totais dos blocos).
  8. **Menu**: manter em *Fechamento Mensal* e liberar para todos os perfis.
- Impactos e restrições: sem a execução do script (e sem a liberação em `PerfilMenu`) o relatório não aparece no
  menu, mesmo com a rota publicada. As respostas das pendências entram como complemento desta entrada (nova
  entrada ou atualização do status para `Ativa`), sem apagar o histórico.

## D-015 — Padrão de rodapé de filtros em linha única nos relatórios PDF
- Data: 2026-11-26 · Status: **Ativa** · Origem: pedido direto do Rodrigo
- Contexto: padronizar a exibição dos filtros utilizados no fim dos relatórios PDF (em vez de blocos multi-linha
  `FILTRO UTILIZADO:` com `<br/>` ou seções em grade `DADOS SELECIONADOS` com `keyvalue`).
- Decisão: todos os relatórios PDF devem exibir os filtros utilizados em **formato de linha única**
  (`font-size: 7pt`, alinhado à esquerda), separando pares `Rótulo: Valor` por ` | ` (`&nbsp;|&nbsp;`) e encerrando na
  mesma linha com `Emitido por: <OPERADOR>` (referência: `src/templates/razao.ts` e
  `src/templates/receitas_despesas.ts`). Exemplo:
  `Filtros: Baixas: Todas | Operador: Todos | Classificado por: Ordem de lançamento | Abastece MeuCaixa: Não | Sangria: Não   Emitido por: EDUARDO`
- Complemento (2026-12-03): filtros, períodos de consulta, ordenações e opções de impressão **não devem aparecer no
  cabeçalho**. O cabeçalho fica reservado à identificação da escola, ao nome do relatório, ao título livre e aos dados
  de emissão/paginação; todos os parâmetros utilizados ficam somente no rodapé em linha única. Os templates existentes
  foram migrados, incluindo os blocos antigos `DADOS SELECIONADOS` e a listagem de boletim em HTML.
- Impactos e restrições: obrigatório em novos relatórios e em revisões de templates existentes (`harpia-ui/CLAUDE.md` e
  `harpia-ui/.agents/rules/relatorios-rodape-filtros.md`). Cabeçalhos de grupos dentro do corpo (por exemplo, turma ou
  disciplina de cada bloco) continuam sendo identificação dos dados, não o cabeçalho geral do relatório.

## D-016 — Lançamento de notas por Instrumento de Avaliação definido na Oferta de Disciplina
- Data: 2026-12-11 · Status: **Ativa** · Origem: pedido direto do Rodrigo
- Contexto: as notas lançadas em Instrumentos de Avaliação ficavam só em `InstrumentoAvaliacao` e o processamento
  do boletim lia apenas `Boletim.Nota*`. Não havia como dizer por qual tela cada disciplina da turma é lançada.
- Decisão:
  - Nova coluna `OfertaDisciplina.LancaInstrumento` `TINYINT(1)` (1 = Instrumento de Avaliação; 0 = Notas por
    Turma/Aluno). Registros existentes ficam **0**; novos nascem **1** (DEFAULT 1). Script:
    `path-api/database/scripts/2026-12-11_oferta_disciplina_lanca_instrumento.sql` (+ migration equivalente).
  - Instrumentos de Avaliação lista só turmas/disciplinas marcadas; Notas por Turma/Aluno, só as desmarcadas.
  - Processamento do boletim (servidor e navegador, `aplicarNotasInstrumento` no cálculo compartilhado): nas
    disciplinas marcadas, os campos da avaliação processada (`camposNotaProcessamento`, ex. NotaB2 + NotaRI)
    recebem `InstrumentoAvaliacao.Media` (aluno + turma + disciplina + matéria, '' = NULL); sem registro → **null**.
    O valor é gravado no `Boletim` (linhas de disciplina e de matéria). Avaliações anteriores não são reescritas:
    alteração em Instrumento antigo exige reprocessar aquela avaliação.
- Impactos e restrições: aplicar o script em todos os bancos de escola antes do deploy; front e API publicados
  juntos (o lote do modo navegador ganhou `Alunos[].Materias`, validado pela API). Banco sem a coluna = tudo 0
  (comportamento anterior). Registros repetidos no Instrumento: vale o de maior `InstrumentoAvaliacaoId`.
