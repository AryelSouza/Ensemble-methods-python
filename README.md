# Métodos de Ensemble em Python: Uma Coleção de Projetos de Machine Learning

Este repositório serve como uma coletânea de três projetos de Machine Learning (Aprendizado de Máquina) que demonstram o uso prático de métodos de ensemble (combinação de múltiplos modelos de classificação e regressão) 
através da linguagem Python e da biblioteca scikit-learn.

## 🎬 1. Previsão da Duração de Aluguel de Filmes
Finalidade: Estimar o tempo que um filme ficará alugado utilizando modelos de regressão.

Modelos Base Empregados:

Regressão Linear.

Random Forest Regressor.

Técnica de Ensemble: Combinação das previsões individuais através do cálculo da média.

### Métrica de Avaliação: Erro Quadrático Médio (MSE - Mean Squared Error).

## 📚 2. O que Define um Livro Popular?
Finalidade: Categorizar livros como "populares" ou "não populares" com base em seus atributos estruturais e textuais.

Modelos Base Empregados:

Regressão Logística.

Random Forest Classifier.

Gradient Boosting Classifier.

Técnicas de Ensemble:

Soft Voting (Votação Suave).

Ajuste do Limite de Decisão (threshold).

### Métricas de Avaliação: Accuracy (Acurácia), Precision (Precisão), Recall (Revocação) e F1-score.

## 👤 3. Reconhecimento Facial com Aprendizado Supervisionado
Finalidade: Classificar imagens, identificando se a face pertence a "Arnie" ou "Não-Arnie", com base em características (features) extraídas.

Modelos Base Empregados:

Regressão Logística (modelo de referência).

Support Vector Machine (SVM).

K-Nearest Neighbors (KNN).

Técnicas de Ensemble:

Soft Voting Ponderado (Votação Suave com pesos).

Stacking (Empilhamento), utilizando a Regressão Logística como meta-modelo.

### Métricas de Avaliação: Accuracy, Precision, Recall, F1-score e Área Sob a Curva ROC (ROC AUC - Receiver Operating Characteristic Area Under the Curve).
