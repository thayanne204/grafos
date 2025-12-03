# grafos

🎯 Objetivo do Trabalho
Este trabalho tem como objetivo implementar uma estrutura de dados de grafo em Python, demonstrando operações básicas, algoritmos clássicos e aplicações práticas. A implementação visa consolidar os conceitos teóricos sobre grafos através da prática de programação, atendendo aos requisitos estabelecidos pela disciplina de Estrutura de Dados.

📊 Escopo do Projeto
Representação do Grafo
Estrutura escolhida: Lista de adjacência

Justificativa: Mais eficiente para grafos esparsos, utiliza menos memória quando há poucas arestas, e facilita a iteração sobre os vizinhos de um vértice

Flexibilidade: Suporte tanto para grafos direcionados quanto não-direcionados

Pesos: Arestas podem ter pesos (valores numéricos)

Decisões de Implementação
Grafo não-direcionado por padrão: A implementação padrão cria grafos não-direcionados, mas pode ser configurada para direcionados

Tipagem dinâmica: Os vértices podem ser de qualquer tipo hashable (strings, números, tuplas)

Tratamento de erros: Validações básicas para operações inválidas

Eficiência: Utilização de estruturas Python nativas (dicionários, listas) para otimização

🏗️ Arquitetura do Sistema
Componentes Principais
1. Módulo grafo.py - Núcleo do Sistema
Contém a implementação completa da classe Grafo com:

Estrutura de dados base (dicionário de listas de adjacência)

Operações CRUD (Create, Read, Update, Delete)

Algoritmos de busca e caminho mínimo

Métodos utilitários e de visualização

2. Módulo aplicacoes.py - Casos de Uso
Implementa três aplicações temáticas:

A. Grafo Social

Representação de usuários e relações de amizade

Algoritmos de sugestão de amigos baseados em conexões em comum

Cálculo de distância social (graus de separação)

Identificação de comunidades (componentes conexas)

B. Grafo de Dependências

Modelagem de tarefas e suas dependências

Detecção de ciclos (impedem a execução do projeto)

Ordenação topológica para sequenciamento de tarefas

Cálculo de caminho crítico e folgas

C. Grafo de Rotas

Representação de cidades e conexões terrestres

Cálculo de rotas mais curtas considerando distâncias

Possibilidade de considerar múltiplos critérios (distância, tempo, custo)

Visualização do mapa de conexões

3. Módulo main.py - Interface Principal
Menu interativo para navegação entre funcionalidades

Demonstrações pré-programadas de cada aplicação

Sistema de testes automáticos

Interface de linha de comando amigável

