# 🏀 Análise de Clusters da NBA (PySpark)

Projeto de **Machine Learning** para agrupar armadores (PG) da NBA (2012-2017) em perfis semelhantes, utilizando **PySpark** e **K-Means**.

## 🛠 Tecnologias
- **Python** & **PySpark** (Spark SQL e MLlib)
- **K-Means** (Agrupamento) & **PCA** (Redução de dimensionalidade)
- **Matplotlib** (Gráficos)

## 📊 O que foi feito

1.  **Tratamento de Dados**: Filtragem por posição (PG) e volume de jogo.
2.  **Padronização**: Escalonamento das métricas (`PTS`, `AST`, `FG%`, etc.) para a mesma escala.
3.  **Modelagem**:
    - Aplicação do **PCA** para simplificar os dados.
    - Divisão dos jogadores em **4 Clusters (Grupos)** com o algoritmo K-Means.

## 📈 Resultados

O algoritmo identificou 4 perfis distintos de jogadores, variando desde atletas de rotação até as estrelas da liga.

**Destaque (Elite/All-Stars):**
Um dos grupos capturou os principais jogadores da liga, com alto volume de pontos e assistências. Nomes frequentes neste grupo incluem:
- Stephen Curry
- Russell Westbrook
- James Harden
- Damian Lillard
