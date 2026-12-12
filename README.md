# Estudo de Python — Gestão de Estoque no Terminal

Projeto educacional em Python que implementa um sistema de gestão de estoque com menu interativo e dados armazenados em memória.

## Funcionalidades

- Listar produtos com nome, código, quantidade, custo e preço de venda.
- Cadastrar produtos sem repetir códigos.
- Buscar produtos por nome parcial ou código.
- Remover produtos.
- Ordenar por quantidade (o menu utiliza ordem crescente).
- Consultar produtos esgotados ou abaixo de um limite.
- Atualizar quantidade e preço de venda.
- Calcular valor total do estoque a preço de venda e lucro potencial bruto.
- Exibir relatório textual.

## Execução

Requer Python 3, sem dependências externas importadas pelo script.

```bash
python "phyton AT/projetoAT.py"
```

O menu aparece automaticamente e recebe opções numéricas.

## Estrutura

```text
README.md
phyton AT/
  projetoAT.py
```

O programa usa uma lista de dicionários com os campos `nome`, `codigo`, `quantidade`, `custo` e `precoVenda`. O estoque inicial é definido no próprio arquivo.

## Conceitos praticados

Listas, dicionários, funções, laços, condicionais, entrada de dados, buscas, filtros, ordenação e operações numéricas.

## Limitações identificadas

- Não há persistência: as alterações se perdem ao fechar o programa.
- Entradas não numéricas em campos convertidos com `int` ou `float` podem interromper a execução.
- Na função `excluirP`, o caminho em que nenhum produto é encontrado usa a variável indefinida `termo`, causando `NameError`.
- A exclusão por nome parcial pode remover mais de um produto.
- Não há validação contra quantidades e preços negativos.
- O lucro exibido é potencial bruto, não lucro realizado.

## Verificação

README elaborado a partir da inspeção de `phyton AT/projetoAT.py` e do README existente no GitHub. O código não foi executado nem testado nesta revisão.
