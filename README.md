# OrganizaTarefas

Aplicação web simples para organizar as atividades do dia a dia. Adicione tarefas, marque como concluídas, exclua e filtre a lista, tudo direto no navegador, sem instalação e sem servidor.

> Projeto Integrador – Laboratório de Programação  
> Curso de Análise e Desenvolvimento de Sistemas – Universidade Santo Amaro (UNISA)

**Acesse online:** https://SEU-USUARIO.github.io/OrganizaTarefas/

## Funcionalidades

- Adicionar tarefas (campos vazios ou só com espaços são ignorados)
- Marcar e desmarcar tarefas como concluídas (texto riscado)
- Excluir tarefas
- Filtrar a lista por **Todas**, **Pendentes** e **Concluídas**
- Salvar automaticamente: as tarefas continuam ali depois de fechar ou recarregar a página
- Mensagem amigável quando não há tarefas na visualização atual
- Layout adaptável a telas de celular

## Tecnologias

- HTML5
- CSS3 (Flexbox)
- JavaScript puro (sem bibliotecas ou frameworks)
- `localStorage` para persistência dos dados no navegador

## Como executar

**Opção 1 – Online:** abra o link do GitHub Pages indicado acima.

**Opção 2 – Localmente:**

1. Baixe ou clone o repositório:
   ```bash
   git clone https://github.com/SEU-USUARIO/OrganizaTarefas.git
   ```
2. Abra o arquivo `index.html` em um navegador moderno (Chrome, Edge, Firefox ou Safari).

Não há etapa de instalação, compilação ou configuração.

## Estrutura do projeto

```
OrganizaTarefas/
├── index.html   # estrutura, estilos e lógica da aplicação
├── README.md    # este arquivo
└── docs/        # artigo do Projeto Integrador
```

## Como o código funciona

Cada tarefa é um objeto `{ id, nome, concluida }`, guardado em um vetor. Toda ação do usuário segue o mesmo ciclo: altera o vetor, salva no `localStorage` e redesenha a lista.

| Função | O que faz |
|---|---|
| `salvarTarefas()` | Converte o vetor para JSON e grava no `localStorage` |
| `adicionarTarefa(nome)` | Cria e insere uma nova tarefa |
| `concluirTarefa(id)` | Alterna o estado concluída/pendente |
| `excluirTarefa(id)` | Remove a tarefa do vetor |
| `mostrarTarefas()` | Aplica o filtro e monta a lista na tela |

O texto das tarefas é inserido com `textContent`, o que impede que HTML digitado seja interpretado como código.

## Limitações conhecidas

- Os dados ficam apenas no navegador e no dispositivo usados; não há sincronização entre aparelhos.
- Limpar os dados de navegação apaga as tarefas.
- Ainda não é possível editar uma tarefa já criada, nem definir prazos, categorias ou prioridades.

## Ideias para o futuro

- Editar o texto das tarefas
- Datas de vencimento, categorias e prioridades
- Botão para limpar todas as concluídas
- Exportar e importar as tarefas
- Sincronização entre dispositivos com back-end
- Testes automatizados

## Autoria

- Gabriela de Carvalho
- Nome do(a) integrante 2

Orientação: Prof.(a) Nome do(a) orientador(a)
