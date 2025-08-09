Análise Preditiva de Churn - Telecom X

Este projeto foca-se na análise e previsão da evasão de clientes (churn) para a empresa fictícia "Telecom X". Utilizando um conjunto de dados de clientes, o objetivo é identificar os principais fatores que levam ao cancelamento de serviços e construir um modelo de Machine Learning para prever quais clientes estão em maior risco de evasão.
🎯 Objetivos do Projeto

    Preparar os dados para a modelagem (tratamento de valores ausentes, encoding, normalização).

    Realizar análise de correlação para identificar as variáveis mais influentes.

    Treinar e comparar pelo menos dois modelos de classificação (Regressão Logística e Random Forest).

    Avaliar o desempenho dos modelos com métricas apropriadas (Acurácia, Precisão, Recall, F1-Score).

    Interpretar os resultados, identificando a importância das variáveis para o negócio.

    Criar uma conclusão estratégica com recomendações acionáveis para a redução do churn.

🚀 Como Executar o Projeto

Este projeto foi desenvolvido num ambiente de notebook (Google Colab). Para reproduzir a análise, siga os passos abaixo:

Pré-requisitos:

    Acesso ao Google Colab ou um ambiente Python com as bibliotecas listadas abaixo.

    O ficheiro de dados df_limpo.csv.

Instruções:

    Abra o ficheiro .ipynb (colab_notebook_churn_analysis.ipynb) no Google Colab.

    Na área de ficheiros do Colab, faça o upload do conjunto de dados df_limpo.csv.

    Execute as células do notebook sequencialmente para replicar a análise, desde a preparação dos dados até à visualização dos resultados.

🛠️ Metodologia

O projeto foi estruturado seguindo as melhores práticas de ciência de dados:

    Preparação dos Dados:

        Limpeza: Remoção de colunas irrelevantes (customerID) e tratamento de valores ausentes na coluna account.Charges.Total.

        Encoding: Transformação de variáveis categóricas em formato numérico utilizando One-Hot Encoding para que pudessem ser utilizadas pelos modelos. A variável alvo Churn foi mapeada para 0 (Não) e 1 (Sim).

        Balanceamento de Classes: Devido ao desequilíbrio entre clientes que evadiram e os que não evadiram, foi aplicada a técnica SMOTE (Synthetic Minority Over-sampling Technique) no conjunto de treino para evitar que os modelos fossem enviesados para a classe maioritária.

        Normalização: As variáveis numéricas foram padronizadas (escaladas) utilizando StandardScaler para o uso no modelo de Regressão Logística.

    Análise e Modelagem:

        Foi realizada uma análise de correlação para entender o impacto de cada variável na probabilidade de churn.

        Foram treinados dois modelos:

            Regressão Logística: Um modelo linear robusto e altamente interpretável, ideal para entender o peso de cada fator.

            Random Forest: Um modelo baseado em árvores de decisão, conhecido pela sua alta performance e capacidade de capturar relações não lineares.

📊 Resultados e Conclusões

A análise revelou que os principais fatores que aumentam a probabilidade de churn são:

    Ter um contrato mês a mês.

    Pouco tempo de contrato (tenure).

    Possuir o serviço de Fibra Óptica.

O modelo de Regressão Logística foi selecionado como o mais adequado para o objetivo de negócio, pois, apesar de uma acurácia ligeiramente inferior, foi capaz de identificar 84% dos clientes que realmente evadiram, uma métrica crucial para ações de retenção proativas.

As recomendações estratégicas focam-se em campanhas para migração de contratos, investigação da satisfação com o serviço de Fibra Óptica e programas de onboarding para novos clientes.
💻 Tecnologias Utilizadas

    Python 3

    Pandas: Para manipulação e análise de dados.

    Scikit-learn: Para pré-processamento, modelagem e avaliação.

    Imbalanced-learn (imblearn): Para balanceamento de classes com SMOTE.

    Matplotlib & Seaborn: Para visualização de dados.
