### Análise de Padrões de Atrasos e Cancelamentos de Voos para Otimização Operacional

#### 🎯 **Objetivo do Projeto**

Este projeto tem como objetivo principal analisar os dados de voos de janeiro de 2023 nos Estados Unidos para identificar os principais **fatores e padrões que contribuem para atrasos e cancelamentos**. A análise busca fornecer insights e estratégias eficazes para que companhias aéreas e gestores operacionais possam mitigar riscos e otimizar a pontualidade dos voos.

A abordagem combina a **análise exploratória de dados (AED)**, a **criação de variáveis derivadas**, a **avaliação do risco relativo** e a construção de um **modelo preditivo de Machine Learning** para prever a probabilidade de um voo sofrer um longo atraso.

---

#### 🛠️ **Ferramentas e Tecnologias**

* **Google Colab:** Ambiente de desenvolvimento para análise e execução de código Python.
* **Python 3.x:** Linguagem de programação utilizada para a análise.
* **Bibliotecas:**
    * `Pandas` e `NumPy` para manipulação e processamento de dados.
    * `Plotly`, `Seaborn` e `Matplotlib` para visualização e AED.
    * `scikit-learn` para modelagem preditiva (Regressão Logística).

---

#### 📊 **Metodologia e Processamento de Dados**

A análise seguiu um fluxo de trabalho estruturado, detalhado nas seguintes etapas:

1.  **Importação e Limpeza de Dados:**
    * Três bases de dados (`voos`, `operadoras` e `companhias`) foram importadas para um ambiente Python.
    * **Tratamento de Nulos:** Valores nulos em colunas de atrasos atribuídos foram preenchidos com `0`, enquanto nulos em colunas de tempo e atraso de voo foram preenchidos com um valor sentinela (`-999`) para indicar voos cancelados ou desviados.
    * **Conversão de Tipos:** As colunas de datas foram convertidas para `datetime` e os códigos de identificação foram convertidos para o tipo `category` para otimização.
    * **União de Tabelas:** As tabelas foram mescladas usando `pd.merge` para consolidar todas as informações em um único `DataFrame`.

2.  **Engenharia de Variáveis:**
    * **ATRASO_TOTAL:** Variável criada somando todos os minutos de atraso atribuídos para ter uma visão consolidada das causas.
    * **LONGO_ATRASO_CHEGADA:** Variável binária que classifica os voos em 1 (atraso >= 30 minutos), -1 (voo cancelado) ou 0 (pontual ou com atraso curto).

3.  **Análise Exploratória de Dados (AED):**
    * Amostras com atrasos extremos (`> 500` minutos) foram removidas para evitar distorções nas análises.
    * Análises de **medidas de tendência central** (`média` e `mediana`) revelaram que a maioria dos voos é pontual, mas a média é puxada para cima por uma "cauda" de grandes atrasos.
    * **Medidas de dispersão** (`desvio padrão` e `IQR`) confirmaram uma alta variabilidade nos atrasos, indicando a existência de eventos extremos que impactam a operação.
    * Foi identificada uma **correlação extremamente forte** (`0.939`) entre atrasos na partida e na chegada, e entre atrasos reais e causas atribuídas, mostrando que a pontualidade na saída é o principal preditor de uma chegada no horário.

4.  **Modelagem e Análise de Risco:**
    * **Risco Relativo:** Foram calculadas as chances de um voo sofrer um longo atraso de chegada com base em diferentes fatores:
        * **Dia da Semana:** Voos às quartas-feiras têm um risco 2.04x maior de sofrerem um longo atraso.
        * **Aeroportos:** Os 5 aeroportos mais movimentados (`ATL, DEN, ORD, DFW, LAS`) apresentaram um risco 1.22x maior para voos de origem e 1.04x para voos de destino.
        * **Operadoras:** Operadoras como **Frontier** (1.79x), **Spirit** (1.43x) e **Allegiant** (1.33x) destacaram-se com o maior risco relativo de longos atrasos.
    * **Modelo Preditivo:** Um modelo de **Regressão Logística** foi desenvolvido para prever a probabilidade de um voo ter um longo atraso. O modelo demonstrou alta performance, com **Acurácia de 96.2%** e **AUC de 0.99**, mostrando que é robusto e generaliza bem.

---

#### 📈 **Principais Conclusões e Recomendações**

As análises resultaram em conclusões claras e estratégias acionáveis para otimização operacional:

1.  **Foco na Partida:** Priorizar a pontualidade na saída é a estratégia mais eficaz para garantir a pontualidade na chegada.
2.  **Ataque às Causas Raiz:** Investimentos e esforços devem ser direcionados para as causas atribuídas de atraso, como problemas com a operadora, questões climáticas ou gestão do espaço aéreo.
3.  **Atenção aos Pontos de Risco:** É crucial dedicar atenção especial a voos de quarta-feira, a operação nos aeroportos mais movimentados e o desempenho das operadoras com maior risco relativo.
4.  **Uso da Preditividade:** O modelo de Machine Learning pode ser integrado a sistemas operacionais para prever voos com alta probabilidade de atraso, permitindo ações proativas e mitigando o impacto negativo.

---

#### 🔗 **Recursos Adicionais**

* [Link da apresentação em slides](https://docs.google.com/presentation/d/1mg0j6sRNRlmzs785L4GY4z8TI1yX2-h2/edit?usp=drive_link&ouid=109636467116130483568&rtpof=true&sd=true)
* [Link do vídeo explicativo](https://drive.google.com/file/d/10L-GlkxCf9xrpu2rJ9fqAu7BhMx_KeBN/view?usp=drive_link)
