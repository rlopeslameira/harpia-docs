# Instrumentos de Avaliação

## Objetivo

Registrar as notas de vários **instrumentos avaliativos** (IA1 a IA6) que, somados/combinados,
compõem a nota de uma **avaliação** em uma disciplina. Permite trabalhar com provas, trabalhos,
participação etc. de forma separada antes de consolidar a nota da etapa.

---

## Como acessar

```
Notas
→ Instrumentos de Avaliação
```

---

## Quando utilizar

- Quando a nota de uma etapa é composta por mais de um instrumento (prova + trabalho, etc.).

---

## Como utilizar

1. Abra **Instrumentos de Avaliação**.
2. Selecione a **Turma**, a **Disciplina** e a **Matéria** (se houver).
3. Selecione a **Avaliação** (etapa). O combo mostra apenas as avaliações previstas no parâmetro
   **Quantidade de Avaliações** do período (ex.: com 5 avaliações, não aparece AVA6).
4. Clique em **Pesquisar**. São listados **todos os alunos matriculados da turma**, mesmo os que ainda
   não têm boletim processado para a disciplina/matéria.
5. Para cada aluno, informe as notas dos instrumentos **IA1, IA2, ... IA6** e marque
   **Fez Avaliação** quando aplicável. O **Total** é calculado.
6. Clique em **Gravar**.

---

## Campos e colunas

| Campo/Coluna | Descrição |
|--------------|-----------|
| Selecione a Turma | Turma |
| Selecione a Disciplina | Disciplina |
| Selecione a Matéria | Matéria (quando aplicável) |
| Selecione a Avaliação | Etapa avaliativa |
| Ordem / Matrícula / Nome | Identificação do aluno |
| IA1 … IA6 | Notas dos instrumentos de avaliação |
| Total | Soma/composição dos instrumentos |
| Fez Avaliação | Indica se o aluno realizou a avaliação |

---

## Botões

| Botão | O que faz |
|-------|-----------|
| **Pesquisar** | Lista os alunos |
| **Gravar** | Salva as notas dos instrumentos |

---

## Resultados

- As notas dos instrumentos são registradas e compõem a **nota da avaliação** da etapa.

---

## Regras importantes

- **Turma**, **Disciplina** e **Avaliação** são obrigatórias; matéria é obrigatória se houver.
- Só aparecem as turmas e disciplinas com **Lançamento das notas via Instrumento de Avaliação** marcado em
  **Oferta de Disciplina**.
- No **processamento do boletim**, a nota da avaliação dessas disciplinas passa a ser o **Total** gravado aqui
  (aluno sem lançamento fica com a nota em branco no boletim).
- A **Fórmula de cálculo** inicial vem do parâmetro **Fórmula dos Instrumentos de Avaliação**
  (Configurações de Secretaria), que tem três opções:
  | Palavra na fórmula | Como o Total é calculado |
  |--------------------|--------------------------|
  | `SOMA` | Soma das notas dos instrumentos |
  | `MEDIA` | Soma das notas **÷ 6** (média por 6) |
  | `MEDIA_ARITMETICA` | Soma das notas **÷ quantidade de notas lançadas** |
- Também é possível digitar uma fórmula própria com `IA1`..`IA6` (com apoio da assessoria Path).
- Nota máxima por instrumento conforme a configuração (padrão até 10,00).
- **Cabeçalhos sugeridos:** quando ainda não há nenhum lançamento de instrumentos para a
  turma/disciplina/matéria/avaliação selecionada, os cabeçalhos IA1..IA6 vêm preenchidos com os
  **cabeçalhos padrão do Cadastro de Turmas**. Eles podem ser alterados antes de gravar. Depois do
  primeiro lançamento, valem os cabeçalhos gravados.

---

## Mensagens do sistema

- *"Selecione Turma!"* / *"Selecione Disciplina!"* / *"Selecione Materia!"* / *"Selecione Avaliação!"*
- *"Erro ao salvar o registro"*

---

## Fluxo da funcionalidade

```mermaid
flowchart TD
    A[Selecionar turma, disciplina, matéria] --> B[Selecionar avaliação]
    B --> C[Pesquisar]
    C --> D[Lançar IA1..IA6 por aluno]
    D --> E[Total calculado]
    E --> F[Gravar]
    F --> G[Compõe a nota da avaliação]
```

---

## Exemplos práticos

**Exemplo:** na disciplina "Matemática", 1º Bimestre: IA1 = prova (7,0), IA2 = trabalho (8,0),
IA3 = participação (9,0); o total compõe a nota da etapa.

---

## Dicas

- Defina antes, nas configurações, **como** os instrumentos formam a nota (média, soma, pesos).

---

## FAQ

**Preciso usar todos os IA1..IA6?**
Não. Use apenas os instrumentos que a disciplina realmente utiliza.

---

## Prints

- [ ] Seleção de turma/disciplina/avaliação.
- [ ] Grade com IA1..IA6 e Total.

---

## Histórico

| Data | Alteração |
|------|-----------|
| 30/07/2026 | Página criada. |
| 03/12/2026 | Lista todos os matriculados da turma (mesmo sem boletim processado); combo de avaliação limitado pelo parâmetro de quantidade; fórmula inicial vem do parâmetro de secretaria (Soma, Média/6 ou Média Aritmética). |
| 09/12/2026 | Cabeçalhos IA1..IA6 sugeridos a partir do Cadastro de Turmas quando ainda não há lançamento. |
| 11/12/2026 | Só turmas/disciplinas marcadas para Instrumento na Oferta de Disciplina; o Total vira a nota no processamento do boletim. |
