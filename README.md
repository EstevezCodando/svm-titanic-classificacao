# 🛳️ Classificação de Sobreviventes do Titanic com SVM

Este repositório contém uma **sequência didática em Python** para estudo de **Machine Learning supervisionado**, aplicando **Máquinas de Vetores de Suporte (SVM)** ao famoso dataset do Titanic.

---

## 📌 Objetivos

- Explorar o dataset Titanic (sobrevivência dos passageiros).
- Aplicar pré-processamento adequado (limpeza, codificação, normalização).
- Treinar classificadores **SVM** com diferentes kernels (linear, rbf, sigmoid).
- Avaliar os modelos com **métricas de classificação** e **matriz de confusão**.
- Comparar os resultados entre os kernels e discutir qual apresenta melhor desempenho.

---

## 📂 Estrutura do Projeto

- `tp2.ipynb` → Código principal com todas as etapas da sequência didática.
- `titanic_data.csv` → Dataset utilizado (carregado via link público).
- `README.md` → Documentação do repositório.

---

## 🛠️ Tecnologias Utilizadas

- **Python 3.11+**
- **Pandas** → Manipulação de dados
- **NumPy** → Operações numéricas
- **Matplotlib / Seaborn** → Visualizações
- **Scikit-learn** → Pré-processamento e modelagem

---

## 📊 Resultados (Resumo)

- **SVM Linear** → Acurácia = 0.7753 | F1 = 0.7101
- **SVM RBF** → Acurácia = 0.7753 | F1 = 0.7143 ✅ (melhor desempenho)
- **SVM Sigmoid** → Acurácia = 0.6910 | F1 = 0.5926

📌 **Conclusão:** O **kernel RBF** apresentou a melhor performance, com maior **Recall** e **F1-Score**, sendo preferível para este dataset.
