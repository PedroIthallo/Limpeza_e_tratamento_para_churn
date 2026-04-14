# 📊 Limpeza e Tratamento de Dados - Churn de Clientes

Projeto de **Data Cleaning e Pré-processamento** de um dataset de churn de uma empresa de telecomunicações.

---

## 📋 Sobre o Projeto

Este notebook tem como objetivo realizar a **limpeza, transformação e preparação** dos dados para análise e modelagem preditiva de churn (cancelamento de clientes).

O dataset original está em formato JSON aninhado, o que exige técnicas avançadas de normalização antes de poder ser utilizado.

---

## ✨ Principais Etapas Realizadas

- Carregamento do arquivo JSON aninhado (`dataset-telecon.json`)
- Normalização das colunas aninhadas (`cliente`, `telefone`, `internet`, `conta`) usando `pd.json_normalize()`
- Análise exploratória inicial (missing values, tipos de dados, duplicatas)
- Tratamento de valores ausentes
- Remoção de outliers
- Conversão de variáveis categóricas binárias (`sim`/`não` → `0`/`1`)
- One-Hot Encoding das variáveis categóricas multiclasse
- Criação de um dataset final limpo e pronto para Machine Learning

---

## 🗂️ Dataset

- **Nome:** `dataset-telecon.json`
- **Registros originais:** 7.344
- **Registros após limpeza:** 7.002
- **Colunas finais:** 41 (após dummies)

**Principais informações:**
- Dados demográficos do cliente
- Serviços contratados (telefone, internet, streaming, etc.)
- Tipo de contrato e forma de pagamento
- Valor das cobranças (mensal e total)
- Variável alvo: **`Churn`**

---

## 🛠️ Tecnologias Utilizadas

- **Python 3**
- **Pandas**
- **NumPy**
- **Matplotlib** (visualizações)
- `json` (leitura do arquivo bruto)

---

## 🚀 Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/SEU_USUARIO/nome-do-repositorio.git
