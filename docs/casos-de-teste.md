# Casos de Teste - Inventario de Equipamentos de Rede (E3 / v0.3)

## 1. Estrategia de Validacao

Validacao via testes unitarios automatizados (unittest em tests/test_inventario_cli.py) e cenarios de borda (IP, MAC, estado, ID duplicado, ID inexistente, pesquisa vazia e resumo por estado).

## 2. Casos de Teste (CT-01 a CT-09)

- CT-01: Persistencia e leitura em CSV -> Aprovado
- CT-02: Adicao de equipamento e bloqueio de ID duplicado -> Aprovado
- CT-03: Validacao de IPv4 invalido -> Aprovado
- CT-04: Validacao de MAC invalido -> Aprovado
- CT-05: Validacao de estado invalido -> Aprovado
- CT-06: Atualizacao de estado por ID -> Aprovado
- CT-07: Atualizacao de estado com ID inexistente (KeyError) -> Aprovado
- CT-08: Pesquisa com e sem resultados -> Aprovado
- CT-09: Resumo por estado coerente com total de registos -> Aprovado

## 3. Execucao dos Testes

Comando: python3 -m unittest discover -s tests -v (6 testes executados com sucesso).
