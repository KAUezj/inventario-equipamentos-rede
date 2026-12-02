# Manual de Utilizador Preliminar - Inventario de Equipamentos de Rede (v0.3)

## 1. Objetivo

Aplicacao CLI em Python para gerir o inventario de equipamentos de rede com persistencia em ficheiro CSV.

## 2. Como Executar

1. Abrir o terminal na raiz do repositorio.
2. Executar: python3 src/inventario_cli.py
3. Navegar pelas opcoes do menu interativo (listar, adicionar, atualizar estado, pesquisar, resumo por estado e sair).

## 3. Regras de Preenchimento

- ID: identificador unico do equipamento (nao pode ser duplicado).
- IP: endereco IPv4 valido.
- MAC: endereco MAC valido.
- Estado: estado operacional permitido (ex.: Ativo, Manutencao).

## 4. Correr Testes Automatizados

Executar: python3 -m unittest discover -s tests -v
