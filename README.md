Segue uma versão **mais informativa**, mas ainda objetiva e profissional:

---

# Análise de Sobrevivência – Variantes da COVID-19

Este projeto apresenta uma aplicação completa de **Análise de Sobrevivência** utilizando o dataset *COVID-19 Variants Survival Data*, disponível no Kaggle. O foco da análise foi modelar o tempo até o evento (óbito ou desfecho clínico), avaliando o impacto das diferentes variantes da COVID-19 no risco ao longo do tempo.

## 🔎 Etapas do Projeto

### 1. Análise Exploratória

* Estatísticas descritivas das variáveis
* Avaliação da distribuição do tempo de sobrevivência
* Identificação de padrões e possíveis inconsistências

### 2. Tratamento dos Dados

* Limpeza e organização da base
* Ajuste das variáveis categóricas e numéricas
* Construção da variável tempo e do indicador de evento
* Verificação de valores ausentes e inconsistências

### 3. Modelagem de Sobrevivência

Foram ajustados três modelos distintos:

* **Kaplan-Meier**:
  Estimação não paramétrica das curvas de sobrevivência e comparação entre variantes.

* **Modelo de Cox (Riscos Proporcionais)**:
  Estimação dos Hazard Ratios e avaliação do efeito das variantes sobre o risco, incluindo verificação do pressuposto de proporcionalidade.

* **Modelo Paramétrico de Sobrevivência**:
  Ajuste de modelo com distribuição paramétrica apropriada aos dados e comparação com a abordagem semiparamétrica.

### 4. Análise Diagnóstica

* Avaliação de resíduos
* Identificação de observações influentes
* Verificação dos pressupostos dos modelos
* Comparação entre os ajustes obtidos

## 📊 Resultados

* Estimação e visualização das curvas de sobrevivência
* Comparação entre abordagens não paramétrica, semiparamétrica e paramétrica
* Interpretação do comportamento do risco associado às variantes

---

