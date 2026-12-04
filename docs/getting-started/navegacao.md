# Como navegar no sistema

## Objetivo

Explicar como se localizar dentro do Harpia: o menu lateral, a busca de opções e a forma
como os caminhos são apresentados nesta documentação.

## O menu lateral

Todas as funcionalidades ficam no **menu lateral**, à esquerda da tela. O menu é organizado
em grupos (por exemplo: **Financeiro**, **Bancário**, **Tabelas**, **Relatórios**). Ao clicar
em um grupo, ele se expande e mostra as opções internas.

## O menu mostra apenas o que o seu perfil permite

O menu é montado a partir das **permissões do seu perfil de acesso**. As telas que o perfil não
libera **não aparecem** — e um grupo que ficar sem nenhuma tela liberada também deixa de ser
exibido.

Por isso, é normal que dois usuários da mesma escola vejam menus diferentes. Se você espera
encontrar uma opção e ela não está lá, provavelmente é uma questão de permissão: fale com o
administrador do sistema, que pode ajustá-la em [Perfil](../gerenciador/perfil.md).

> **Atenção:** o menu é montado no momento do login. Se o administrador liberar uma tela para
> você agora, ela aparece no seu **próximo acesso** — saia e entre novamente no sistema.

## Tela inicial

Após o login, o sistema abre o **Dashboard**, com os painéis (widgets) que você escolheu
acompanhar. Ver [Dashboard](dashboard.md).

## Ajuda dentro do sistema

Em qualquer tela, o botão flutuante da **Talita**, a assistente virtual, responde a dúvidas sobre
como usar o sistema. Ver [Talita — Assistente Virtual](assistente-virtual.md).

## Pesquisar uma opção

No topo do menu existe um campo **"Pesquisar opção"**. Ao digitar parte do nome de uma tela
(por exemplo, `boleto`), o menu passa a mostrar apenas as opções que correspondem ao texto,
mesmo que estejam dentro de grupos diferentes. Isso ajuda a chegar rápido a uma tela sem
precisar lembrar em qual grupo ela está.

A busca **ignora maiúsculas, minúsculas e acentos**: digitar `relatorio` encontra *Relatório*,
e `Financeiro` ou `financeiro` dão o mesmo resultado.

## Opção exclusiva do usuário Master

Usuários **Master** veem no menu, além das telas do perfil, a opção **Reset Financeiro do Aluno**.
Ela não aparece para os demais usuários. Veja [Reset Financeiro do Aluno](../gerenciador/reset-financeiro-aluno.md).

## Endereço de acesso (login)

A tela de login fica em **/login** (por exemplo, `https://seu-endereco/login`). Links antigos com o
código da escola (`/12345`) continuam abrindo o login. O endereço raiz (`/`) agora mostra a página
de apresentação do Harpia, e ao sair do sistema você volta para a tela de login. Atualize seus
favoritos se você salvava o endereço raiz para entrar.

## Como lemos os caminhos nesta documentação

Sempre que uma página indicar **como acessar** uma tela, o caminho é mostrado assim:

```
Financeiro
→ Recebimento de Mensalidade
```

Isso significa: abra o grupo **Financeiro** no menu lateral e clique em **Recebimento de Mensalidade**.

> **Atenção:** o menu é configurável por escola. Os nomes e a posição das opções podem variar
> conforme a configuração da sua instituição. Em caso de dúvida, use a busca de opções.

---

## Páginas relacionadas

- [Dashboard (Meus widgets)](dashboard.md)
- [Talita — Assistente Virtual](assistente-virtual.md)
- [Perfil (Permissões de Acesso)](../gerenciador/perfil.md)

---

## Histórico

| Data | Alteração |
|------|-----------|
| 30/07/2026 | Página criada. |
| 21/08/2026 | Incluídas as seções **menu filtrado pelas permissões do perfil**, **tela inicial (Dashboard)** e **ajuda pela assistente virtual Talita**. |
| 07/10/2026 | Busca do menu ignora acentos e maiúsculas; opção **Reset Financeiro do Aluno** (Master); endereço de login em **/login**. |

## Abrir chamado

Em qualquer tela do sistema, clique em **Abrir chamado** na barra superior (no celular, use o ícone de ajuda). Preencha o formulário e envie. Também é possível abrir o formulário pelo painel da Talita ou pedindo **abrir chamado** na conversa. O formulário depende da configuração do serviço de suporte pela administração.
