# 🧠 Redes Neurais — 2026.2

Repositório criado como backup e portfólio dos materiais, estudos, miniprojetos e projeto final desenvolvidos na disciplina de **Redes Neurais** (semestre 2026.2).

A disciplina abrange os fundamentos teóricos e práticos de Redes Neurais Artificiais e *Deep Learning*, partindo de modelos clássicos (Perceptron e MLP) até arquiteturas modernas para visão computacional, séries temporais, modelos generativos e dados tabulares (CNNs, Autoencoders, GANs, LSTMs, KANs, Transformers, FT-Transformer, PatchTST, entre outros).

---

## 📁 Estrutura do Repositório

```text
Redes_Neurais/
├── Links_Importantes/   # Referências bibliográficas, vídeos e repositórios úteis
├── MiniProjeto_1/       # Classificação de imagens (CIFAR-10) com MLP e CNN
├── MiniProjeto_2/       # Previsão de séries temporais (Bitcoin) com LSTMs
├── Projeto_Churn/       # Projeto final: previsão de Churn em telecomunicações
└── Slides/              # Slides teóricos de todas as aulas da disciplina
```

---

## 📚 Descrição das Pastas

### 1. [`Links_Importantes/`](./Links_Importantes)
Reúne referências complementares de estudo (`Referencias.md`), incluindo:
- Vídeos introdutórios sobre Redes Neurais (Luis Serrano) e Mecanismo de Atenção;
- Repositório de apoio para treinamento do **FT-Transformer**;
- Bibliografia recomendada de *Machine Learning*, *Deep Learning* e Inteligência Artificial (Andrew Ng, Michael Nielsen, *Dive into Deep Learning*, François Fleuret, Russell & Norvig, entre outros).

### 2. [`MiniProjeto_1/`](./MiniProjeto_1)
Primeiro projeto prático da disciplina, focado em **Visão Computacional e Classificação de Imagens** utilizando o dataset **CIFAR-10**.
- **`MLP.ipynb`**: Implementação e avaliação de uma rede *Multilayer Perceptron* (MLP).
- **`CNN.ipynb`**: Implementação e avaliação de uma Rede Neural Convolucional (CNN) para comparação de desempenho frente à MLP.
- **`Aula-Miniprojeto1-MLP-CNN-cifar10-vf.pdf`** e **`Slides.pdf`**: Especificação do miniprojeto e slides de apresentação dos resultados.

### 3. [`MiniProjeto_2/`](./MiniProjeto_2)
Segundo projeto prático da disciplina, voltado à **Previsão de Séries Temporais Financeiras** (cotação do Bitcoin — `data-bitcoin_timedata-2023_v2.csv`) com **Redes Neurais Recorrentes (LSTMs)**.
- **`LSTM_singlefeat.ipynb`**: Modelagem univariada utilizando apenas o preço de fechamento (`Close`).
- **`LSTM_allfeat.ipynb`**: Modelagem multivariada incorporando todas as features disponíveis.
- **`codigo.ipynb`**: Notebook auxiliar de experimentação.
- **`Observacoes.txt`**: Diretrizes de divisão dos dados (80% treino/validação e 20% teste) e métricas de avaliação (MSE, RMSE e **POCID** — acerto de direção de subida/queda).
- **Documentação e Apresentação**: Enunciado (`Aula-Miniprojeto-LSTMs-vf.pdf`), artigo de referência (`Evaluation_of_Cryptocurrency_Price_Prediction_Usin.pdf`), roteiro (`Roteiro_Aprensentacao.pdf`) e `Slides.pdf`.

### 4. [`Projeto_Churn/`](./Projeto_Churn)
Projeto final da disciplina dedicado à **Previsão de Churn (evasão de clientes)** no setor de telecomunicações (`customer_churn_telecom_services.csv`), comparando arquiteturas de *Deep Learning* para dados tabulares e modelos clássicos de *Gradient Boosting*.
> 🔗 Repositório dedicado: [Redes-Neurais-Churn](https://github.com/GabrielStamfordDev/Redes-Neurais-Churn)

- **`Notebooks_Entrega/`**: Notebooks finais dos modelos avaliados — **MLP**, **KAN**, **TabKAN**, **FT-Transformer**, **STab**, **TabPFNv2**, **Mitra**, **Gradient Boosting** e **XGBoost**.
- **`Documentacao/`**: Especificação do projeto, dataset, documento de insights, roteiro e slides da apresentação final.
- **`Projeto_Versoes_NaoFinais/`**: Histórico de experimentos e versões intermediárias dos notebooks.

### 5. [`Slides/`](./Slides)
Conjunto completo de slides teóricos da disciplina, cobrindo:
- **Fundamentos**: Introdução (`Aula_01`), Conceitos (`Aula_02`), Pré-processamento (`Aula_Bonus01`);
- **Redes Feedforward e Visão**: Perceptrons e MLP (`Aula_03_04`), Exemplos e ReLU (`Aula_04`), CNNs (`Aula_05`), RBFs (`Aula_06`);
- **Aprendizado Não Supervisionado e Generativo**: Autoencoders (`Aula_07`), GANs (`Aula_08`), Mapas de Kohonen (`Aula_10`);
- **Sequências e Arquiteturas Modernas**: Redes Recorrentes e LSTMs (`Aula_11`), KANs (`Aula_12`), Transformers (`Aula_13`), FT-Transformer e STab (`Aula_14`) e PatchTST (`Aula_15`).
