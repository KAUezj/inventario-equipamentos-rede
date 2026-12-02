# Documentacao Tecnica Preliminar - Inventario de Equipamentos de Rede (v0.3)

## 1. Arquitetura

- src/inventario_cli.py: logica principal da CLI, validacoes (IP, MAC, estado e unicidade de ID), operacoes de pesquisa/atualizacao/resumo e persistencia CSV.
- tests/test_inventario_cli.py: suite de testes unitarios com unittest.
- docs/casos-de-teste.md: matriz de casos de teste (CT-01 a CT-09) e resultados da validacao.

## 2. Tratamento de Erros

- ValueError: entradas invalidas (IP, MAC, estado) ou ID duplicado.
- KeyError: tentativa de atualizar o estado de um ID inexistente.
- FileNotFoundError: ausencia do ficheiro CSV quando esperado na leitura.

## 3. Estado da Consolidacao (E3)

Branch ativa de trabalho: feat/consolidacao-e3, com 6 testes unitarios aprovados.
