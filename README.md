# Trabalho Prático: Caixeiro Viajante Assimétrico

Este projeto foi desenvolvido como o Trabalho 2 da disciplina de Algoritmos e Estruturas de Dados 1 (AEDS 1) na Universidade Federal de Viçosa (UFV) - Campus Florestal. O objetivo principal foi implementar uma solução para o Problema do Caixeiro Viajante Assimétrico utilizando um algoritmo de permutação para encontrar a rota de menor distância entre N cidades.

## 1. Descrição do Projeto
O software resolve o clássico problema do Caixeiro Viajante, onde um vendedor precisa visitar um conjunto de cidades exatamente uma vez e retornar à cidade de origem, percorrendo a menor distância total possível. A versão assimétrica considera que a distância entre duas cidades pode ser diferente dependendo da direção da viagem (i → j ≠ j → i). O programa implementa um algoritmo de permutação lexicográfica para gerar todas as rotas possíveis e identificar a de menor custo.

## 2. Estrutura e Organização
O projeto foi organizado de forma modular para garantir a manutenibilidade e clareza do código, seguindo boas práticas de desenvolvimento de software:

* **Módulo Permutação**: Responsável pela geração de todas as permutações possíveis das cidades utilizando o algoritmo lexicográfico, excluindo a cidade de partida/retorno definida pelo usuário.
* **Módulo Matriz**: Gerencia a estrutura de dados que armazena as distâncias entre as cidades, incluindo alocação dinâmica de memória, preenchimento aleatório e cálculos de distâncias das rotas.
* **Módulo Menu**: Controla a interação com o usuário, oferecendo diferentes modos de entrada (arquivo ou aleatório) e opções de visualização dos resultados.
* **Módulo ArquivoTexto**: Responsável pela leitura de arquivos de entrada e salvamento dos resultados em arquivos de texto.


## 3. Funcionalidades

* **Modo Arquivo**: Permite carregar uma matriz de distâncias pré-definida a partir de um arquivo de texto.
* **Modo Aleatório**: Gera aleatoriamente as distâncias entre as cidades, com base no número de cidades informado pelo usuário.
* **Cidade Inicial Personalizada**: Calcula a cidade de partida e retorno com base na soma dos dígitos das matrículas dos integrantes do grupo.
* **Visualização Flexível**: Oferece opção de exibir os resultados no terminal ou salvá-los em um arquivo de texto.
* **Análise de Desempenho**: Mede e exibe o tempo de execução para diferentes quantidades de cidades.

## 4. Compilação e Execução
O projeto utiliza um Makefile para facilitar o processo de compilação, gerenciando corretamente os arquivos distribuídos em diferentes pastas.

Para compilar e executar o projeto, execute os seguintes comandos no terminal:

```bash
make all
./programa