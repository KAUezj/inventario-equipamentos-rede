# Documentacao Tecnica - Inventario de Equipamentos de Rede (v0.3)

## 1. Estrutura do Projeto

- src/inventario_cli.py: funcoes de validacao (IP, MAC, estado), manipulacao de registos, resumo por estado, persistencia CSV e loop da CLI.
- tests/test_inventario_cli.py: 6 testes unitarios com unittest cobrindo validacoes, duplicados, atualizacao de estado, pesquisa, resumo e CSV.
- docs/casos-de-teste.md: matriz de casos de teste (CT-01 a CT-09) e resultados.
- docs/manual-utilizador.md: guia de utilizacao e regras de entrada.

## 2. Excecoes e Comportamento

- ValueError: dados invalidos (IP, MAC, estado) ou ID duplicado.
- KeyError: tentativa de atualizar estado de um ID inexistente.
- FileNotFoundError: ficheiro CSV inexistente na leitura.

## 3. Consolidacao E3 (v0.3)

- Branch de consolidacao: feat/consolidacao-e3.
- Entregas associadas: release v0.3, casos de teste, manuais, atualizacao de GitHub Project e GitHub Pages.
