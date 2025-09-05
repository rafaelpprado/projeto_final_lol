# 🏆 Previsão de Vitórias no League of Legends (LoL)

## 📌 Objetivo do Projeto
O projeto tem como objetivo prever o vencedor de partidas de *League of Legends* utilizando técnicas de **Ciência de Dados** e **Machine Learning**, explorando variáveis estratégicas do jogo para gerar insights aplicáveis em análises de e-sports.

---

## 🎮 Contexto
- O *League of Legends (LoL)* é um dos jogos eletrônicos mais populares do mundo, com milhões de jogadores ativos e competições globais.
- Prever o vencedor de uma partida é um desafio relevante para compreender **estratégias, desempenho e fatores determinantes de vitória**.

---

## 📂 Base de Dados
- Dataset com **10 mil partidas ranqueadas**.
- Variáveis analisadas incluem:
  - Ouro acumulado (gold)  
  - Experiência (XP)  
  - Kills e Assists  
  - Objetivos estratégicos (*First Blood*, Dragões, Arauto, Buffs Vermelho/Azul)  
- Variável alvo: `blueWins` → indica se o time azul venceu (`1`) ou perdeu (`0`).  

---

## ⚙️ Metodologia
- Pré-processamento e exploração dos dados.  
- Divisão em treino e teste utilizando **Holdout** e **Validação Cruzada**.  
- Modelos aplicados:
  - **Regressão Logística**  
  - **Random Forest**  
  - **SVM (Support Vector Machine)**  

---

## 📊 Resultados
- **Modelo vencedor:** SVM Tuned  
- **Acurácia média:** ~71%  
- **AUC-ROC:** ~0.81  
- Visualizações utilizadas:
  - Heatmap da matriz de confusão  
  - Gráficos de importância de variáveis  
  - Curva ROC  

---

## 🚀 Aplicações Práticas
- **Estratégias de Times:** suporte a análises táticas.  
- **Análise de Desempenho:** avaliação individual e coletiva em campeonatos.  
- **Ferramentas para e-sports:** criação de soluções inovadoras para suporte competitivo.  

---

## 📌 Limitações
- Ausência de timestamps detalhados para capturar evolução temporal das partidas.  
- Dados de picks e bans não incluídos na base utilizada.  

---

## 📁 Estrutura do Repositório
```
📂 projeto-lol-predictions
 ┣ 📂 data/              # Base de dados (se permitido compartilhar)
 ┣ 📂 notebooks/         # Jupyter Notebooks com análises e modelos
 ┣ 📂 presentation/      # Apresentação em PowerPoint/PDF
 ┣ 📄 requirements.txt   # Dependências do projeto
 ┣ 📄 README.md          # Este arquivo
```

---

## 🛠️ Tecnologias Utilizadas
- Python (Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn)  
- Jupyter Notebook  
- PowerPoint (para apresentação final)  

---

## 👤 Autor
**Rafael Prado**  
Projeto desenvolvido como **Trabalho Final** do curso de **Ciência de Dados - EBAC**.  
