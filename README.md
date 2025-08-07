# 📊 Análise de Desempenho - Lojas Alura Store

## 📖 Sobre o Projeto

Este projeto consiste em uma análise exploratória de dados (EDA) de quatro lojas da rede fictícia "Alura Store". O objetivo é avaliar o desempenho de cada loja com base em diversas métricas de vendas, com o propósito final de identificar a unidade com menor eficiência e recomendar sua venda para viabilizar um novo empreendimento.

Esta análise foi desenvolvida como parte de um desafio de ciência de dados, aplicando técnicas de manipulação e visualização de dados com as bibliotecas Pandas e Matplotlib/Seaborn.

## 🎯 Objetivos da Análise

A análise foi guiada pelos seguintes objetivos para cada uma das quatro lojas:

* Calcular o Faturamento Total: Somar o valor total das vendas.

* Analisar Vendas por Categoria: Identificar as categorias de produtos mais populares.

* Avaliar a Satisfação do Cliente: Calcular a média das avaliações de compra.

* Identificar Produtos Chave: Determinar os produtos mais e menos vendidos.

* Analisar o Custo de Frete: Calcular o valor médio do frete.

* Gerar Visualizações: Criar gráficos para apresentar os insights de forma clara.

* Elaborar uma Recomendação Final: Sintetizar os resultados e justificar qual loja deveria ser vendida.

## 🛠️ Tecnologias Utilizadas

As seguintes ferramentas e bibliotecas foram utilizadas na construção do projeto:

-   **Python 3**
-   **Jupyter Notebook**
-   **Pandas:** Para manipulação e análise dos dados.
-   **Matplotlib:** Para a criação de gráficos e visualizações.
-   **Seaborn:** Para deixar os gráficos mais atraentes.

## ✅ Pré-requisitos

Antes de começar, você vai precisar ter o [Python 3](https://www.python.org/downloads/) e o gerenciador de pacotes `pip` instalados em sua máquina.

## 🚀 Instalação e Execução

Siga os passos abaixo para executar o projeto localmente.

1.  **Clone o repositório (ou baixe os arquivos):**
    ```bash
    git clone https://[URL-DO-SEU-REPOSITORIO].git
    ```
2.  **Navegue até o diretório do projeto:**
    ```bash
    cd challenge1-data-science
    ```
3.  **(Opcional, mas recomendado) Crie e ative um ambiente virtual:**
    ```bash
    # Criar o ambiente
    python -m venv venv

    # Ativar no Windows
    .\\venv\\Scripts\\activate

    # Ativar no macOS/Linux
    source venv/bin/activate
    ```
4.  **Instale as dependências:**

    Para facilitar, você pode criar um arquivo `requirements.txt` com o seguinte conteúdo:
    ```txt
    pandas
    matplotlib
    seaborn
    jupyter
    ```
    E então instalar tudo de uma vez:
    ```bash
    pip install -r requirements.txt
    ```

5.  **Inicie o Jupyter Notebook:**
    ```bash
    jupyter notebook
    ```
6.  Abra o arquivo `AluraStoreBr.ipynb` no seu navegador e execute as células na ordem para ver toda a análise.

## 📊 Resumo da Análise

Após a análise dos dados, concluiu-se que a **Loja 4** é a menos eficiente. Embora apresente o menor custo de frete, seu faturamento total foi o mais baixo entre as quatro unidades, com `R$ 1.384.497,58`. Em comparação, a Loja 1, apesar de ter a pior avaliação média (3,98), alcançou o maior faturamento (`R$ 1.534.509,12`), indicando que seus problemas são operacionais e potencialmente corrigíveis.

A recomendação final, baseada em dados, é que o Senhor João considere a venda da Loja 4 para investir em seu novo empreendimento, mantendo os ativos mais lucrativos da rede.

## 👨‍💻 Autor

Projeto desenvolvido por **[Jamesson Ferreira de Oliveira Junior]**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jamessonferreira/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jamesson-dev)