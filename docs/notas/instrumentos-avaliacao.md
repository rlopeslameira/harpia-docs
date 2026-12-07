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
3. Selecione a **Avaliação** (etapa). A lista de alunos é carregada automaticamente.
4. Preencha os **Cabeçalhos IA1 a IA6** com o nome de cada instrumento (prova, trabalho,
   participação etc.) e ajuste a **Fórmula de cálculo** se necessário.
5. Para cada aluno, informe as notas dos instrumentos **IA1 a IA6**. Só ficam liberadas as colunas
   cujo cabeçalho está preenchido. Ao digitar uma nota, **Fez avaliação?** passa para **Sim**
   automaticamente; ajuste-o quando aplicável. O **Total** é recalculado a cada nota.
   Use **Enter** ou **↓** para descer ao próximo aluno, **↑** para subir e **←**/**→** para
   trocar de instrumento na mesma linha.
6. Use **Buscar aluno** para localizar um aluno pelo nome, matrícula ou número de ordem.
7. Clique em **Gravar**. Se houver linhas alteradas ainda não gravadas, **Descartar** recarrega
   a lista e confirma a perda das alterações.

---

## Campos e colunas

| Campo/Coluna | Descrição |
|--------------|-----------|
| Selecione a Turma | Turma |
| Selecione a Disciplina | Disciplina |
| Selecione a Matéria | Matéria (quando aplicável) |
| Selecione a Avaliação | Etapa avaliativa |
| Cabeçalhos IA1 … IA6 | Nome de cada instrumento (prova, trabalho etc.) |
| Fórmula de cálculo | SOMA, MEDIA, MEDIA_ARITMETICA ou fórmula com IA1..IA6 |
| Buscar aluno | Localiza aluno por nome, matrícula ou número de ordem |
| Ordem / Aluno | Identificação do aluno (nome e matrícula) |
| IA1 … IA6 | Notas dos instrumentos de avaliação |
| Total | Soma/composição dos instrumentos |
| Fez avaliação? | Indica se o aluno realizou a avaliação |

---

## Botões

| Botão | O que faz |
|-------|-----------|
| **Descartar** | Recarrega a lista e descarta linhas alteradas não gravadas |
| **Gravar** | Salva as notas e o **Fez avaliação?** selecionado das linhas alteradas |

---

## Resultados

- As notas dos instrumentos são registradas e compõem a **nota da avaliação** da etapa.

---

## Regras importantes

- **Turma**, **Disciplina** e **Avaliação** são obrigatórias; matéria é obrigatória se houver.
- A forma como IA1..IA6 compõem o total depende das **Configurações de Avaliações/Fórmulas**.
- Nota máxima por instrumento conforme **Nota Máxima na Avaliação** (Configurações de Secretaria);
  sem configuração, até 10,00.
- Coluna IA sem cabeçalho fica sem título e não aceita nota.
- Apagar todas as notas do aluno volta **Fez avaliação?** para **Sem lançamento** (exceto **Ignorar**).

---

## Mensagens do sistema

- *"Selecione {turma, disciplina, matéria, avaliação} para listar os alunos."* — falta algum filtro.
- *"Preencha ao menos um cabeçalho."* — é necessário nomear pelo menos um instrumento.
- *"Corrija as notas destacadas em vermelho antes de gravar."* — nota inválida.
- *"{n} linha(s) alterada(s) — ainda não gravado"* — há alterações pendentes.
- *"Descartar alterações?"* — confirmação ao trocar a seleção ou usar Descartar com pendências.

---

## Fluxo da funcionalidade

```mermaid
flowchart TD
    A[Selecionar turma, disciplina, matéria] --> B[Selecionar avaliação]
    B --> C[Lista de alunos carregada]
    C --> D[Preencher cabeçalhos e fórmula]
    D --> E[Lançar IA1..IA6 por aluno]
    E --> F[Total calculado]
    F --> G[Gravar]
    G --> H[Compõe a nota da avaliação]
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

- [ ] Seleção de turma/disciplina/avaliação e lista de alunos.
- [ ] Cabeçalhos IA1..IA6, fórmula e grade com notas e Total.

---

## Histórico

| Data | Alteração |
|------|-----------|
| 30/07/2026 | Página criada. |
| 05/12/2026 | Tela alinhada ao padrão de Lançamento por Turma: carga automática, busca de alunos, cabeçalhos/fórmula, pendências e Descartar. |
| 07/12/2026 | Fez avaliação? automático ao digitar nota, colunas liberadas só com cabeçalho, navegação por setas, nota máxima pelo parâmetro do período e gravação do Fez avaliação? selecionado. |
