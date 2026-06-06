# Lista com Saltos — Visualização Interativa

Simulação visual e interativa de uma **Skip List (Lista com Saltos)** implementada como uma única página HTML.

## O que é

Uma Skip List é uma estrutura de dados probabilística que permite buscas, inserções e remoções em **O(log n)** de tempo esperado. Ela funciona como uma lista encadeada com múltiplos níveis de "atalhos", onde nós mais altos conectam pontos distantes da lista, acelerando a travessia.

## Funcionalidades

- **Geração de lista** — cria lista vazia ou com N elementos aleatórios
- **Inserção** — insere um nó com chave e valor; detecta chaves duplicadas
- **Busca** — localiza um nó por chave com contagem de comparações
- **Remoção** — remove um nó por chave, com feedback caso não exista
- **Limpeza** — reseta a estrutura completamente
- **Modo passo a passo** — percorre cada etapa do algoritmo com destaque visual
- **Modo direto** — executa a operação instantaneamente
- **Painel de código C** — exibe o código C completo com destaque por etapa
- **Resize do painel** — arraste a borda superior do painel para ajustar a altura
- **Modal expandido** — botão "⤢ expandir" abre o código em tela cheia
- **Aba de informações** — explica o que é Skip List e como ela funciona, com diagrama visual

## Como usar

Basta abrir o arquivo `index.html` diretamente no navegador — não há dependências externas, servidor ou build necessários.

```
Abrir index.html no navegador
```

## Operações

| Operação | Atalho de teclado |
|----------|------------------|
| Próximo passo | `→` ou `Space` |
| Passo anterior | `←` |
| Pular tudo | `Enter` |
| Cancelar | `Esc` |

## Código C exibido

O painel de código mostra as funções na nomenclatura em português:

- `criarNo` — aloca e inicializa um nó
- `criarLista` — cria a estrutura da Skip List com nó cabeça
- `nivelAleatorio` — sorteia o nível de um novo nó
- `inserir` — insere ou atualiza um nó
- `buscar` — localiza um nó por chave
- `remover` — remove um nó por chave
- `exibir` — percorre e exibe todos os nós

## Tecnologias

- HTML5 / CSS3 (Grid Layout, variáveis CSS, animações)
- JavaScript puro (sem frameworks)
- Fonte: [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) via Google Fonts
