# Manual de Utilizador - Inventario de Equipamentos de Rede (v0.3)

## 1. Visao Geral

Aplicacao CLI em Python para gerir o inventario de equipamentos de rede com persistencia em ficheiro CSV.

## 2. Como Executar

1. Abrir o terminal na raiz do repositorio (branch feat/consolidacao-e3 ou main apos merge).
2. Executar: python3 src/inventario_cli.py
3. Utilizar o menu para listar, adicionar, atualizar estado, pesquisar, ver resumo por estado ou sair (opcao 0).

## 3. Campos e Regras de Validacao

- ID: identificador unico (ex.: RTR-01); valores duplicados sao rejeitados.
- Tipo, Marca, Modelo e Localizacao: campos descritivos do equipamento.
- IP: endereco IPv4 valido (ex.: 192.168.1.1).
- MAC: endereco MAC valido (ex.: AA:BB:CC:DD:EE:FF).
- Estado: estado operacional valido (ex.: Ativo, Manutencao).

## 4. Verificacao e Testes

Executar: python3 -m unittest discover -s tests -v
