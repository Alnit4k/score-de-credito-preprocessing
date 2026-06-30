# 🏦 Credit Score — Pré-processamento de Dados

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.x-F7931E?logo=scikitlearn&logoColor=white)
![Imbalanced-learn](https://img.shields.io/badge/Imbalanced--learn-SMOTE-orange)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)

---

## 📌 Sobre o Projeto

Primeira etapa de um projeto completo de **Credit Score**, focada no pré-processamento e análise exploratória de dados financeiros e demográficos de clientes bancários.

O objetivo é preparar uma base limpa, balanceada e codificada para ser consumida por modelos de machine learning nas etapas seguintes.

Este projeto é parte do **Módulo 17 – Pré-Modelagem** do curso de Ciência de Dados da EBAC.

---

## 🎯 Objetivos

- Verificar e corrigir tipos de dados (conversão de `Income` e `Age`)
- Tratar valores nulos com estratégia justificada (média para `Age` — 30% ausente)
- Identificar e tratar inconsistências em variáveis categóricas
- Realizar análise univariada (numéricas e categóricas) e bivariada
- Balancear as classes com **SMOTE**
- Separar base de treino e teste com `train_test_split`

---

## 📂 Estrutura do Repositório

```
credit-score-preprocessing/
├── Profissao Cientista de Dados M17 Projeto.ipynb   # Notebook principal
├── CREDIT_SCORE_PROJETO_PARTE1.csv                  # Dataset
└── README.md
```

---

## 🔍 Dataset

| Campo               | Descrição                                    |
|---------------------|----------------------------------------------|
| `Age`               | Idade do cliente                             |
| `Income`            | Salário mensal                               |
| `Gender`            | Gênero                                       |
| `Education`         | Nível de escolaridade                        |
| `Marital Status`    | Estado civil                                 |
| `Number of Children`| Número de filhos                             |
| `Home Ownership`    | Tipo de residência (própria / alugada)       |
| `Credit Score`      | Variável alvo — score de crédito do cliente  |

---

## 🔬 Etapas de Processamento

### 1. Tipagem e Limpeza
- `Income` convertido de string (com separadores BR) para `float`
- `Age` com 30% de nulos — preenchido com a média (decisão justificada no notebook)

### 2. Análise Exploratória
**Univariada numérica:**  
- `Income` com alta concentração e outliers positivos significativos

**Univariada categórica:**  
- Alta proporção de clientes com imóvel próprio  
- Distribuição equilibrada entre os gêneros  
- Credit Score correlacionado com `Home Ownership`

**Bivariada:**
- Clientes casados tendem a ser mais velhos
- Escolaridade mais alta → score de crédito mais alto (visualizado via heatmap)
- Salário não apresentou relação clara com idade

### 3. Balanceamento com SMOTE
Classes desbalanceadas foram corrigidas com oversampling sintético para evitar viés no modelo.

---

## 🛠️ Tecnologias Utilizadas

| Biblioteca           | Uso                                      |
|----------------------|------------------------------------------|
| `pandas`             | Manipulação e limpeza de dados           |
| `seaborn / plotly`   | Visualizações uni e bivariadas           |
| `sklearn.preprocessing` | LabelEncoder para variáveis categóricas |
| `sklearn.model_selection` | Separação treino/teste              |
| `imblearn (SMOTE)`   | Balanceamento de classes                 |

---

## ▶️ Como Executar

```bash
git clone https://github.com/Alnit4k/credit-score-preprocessing.git
cd credit-score-preprocessing

pip install pandas seaborn plotly scikit-learn imbalanced-learn

jupyter notebook
```

---

## 🔗 Projetos Relacionados

- [➡️ Módulo 21 — Árvore de Decisão (Credit Score Parte 2)](https://github.com/Alnit4k/credit-score-decision-tree)

---

## 👤 Autor

**Misael** — Estudante de Ciência de Dados pela EBAC  
[GitHub](https://github.com/Alnit4k)
