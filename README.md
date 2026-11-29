# Analise-economica-ipca-selic
Análise de dados sobre o impacto da inflação de alimentos (IPCA) e da taxa selic no endividamento das famílias brasileiras (2021-2026).
# 📊 Impacto da Inflação de Alimentos (IPCA) e da Taxa Selic no Endividamento das Famílias (2021–2026)

Projeto de Análise de Dados desenvolvido com dados públicos oficiais do **IBGE** e do **Banco Central do Brasil**, utilizando **Google Planilhas** para tratamento e modelagem e **Looker Studio** para visualização interativa.

## 🔗 Links do Projeto
* **Dashboard Interativo (Looker Studio):** [Clique aqui para acessar o painel](https://datastudio.google.com/reporting/6b0d32dc-1629-4885-8be3-9164b9c6d228)
* **Base de Dados Tratada:** Disponível neste repositório no arquivo `base_economia_tratada.csv`.

## 🎯 Objetivo e Problema
Investigar o descolamento entre a inflação de alimentos e a inflação geral (IPCA) nos últimos 5 anos, avaliando como os ciclos de aperto monetário (Taxa Selic) impactaram o nível de endividamento das famílias brasileiras.

## 📂 Fontes de Dados Oficiais
* **IBGE (SIDRA - Tabela 7060):** Variação mensal do IPCA (Índice Geral e Grupo 1. Alimentação e Bebidas).
* **Banco Central do Brasil (Portal SGS):**
  * Série `432`: Meta Selic definida pelo Copom (% a.a.)
  * Série `4390`: Taxa Selic acumulada no mês (% a.m.)
  * Série `29037`: Endividamento das famílias com o Sistema Financeiro Nacional (% da renda)

## 🛠️ Etapas Realizadas
1. **Extração e Limpeza:** Remoção de metadados institucionais, padronização temporal mensal e tratamento de valores ausentes no Google Planilhas.
2. **Engenharia de Atributos:** Agregação da Meta Selic diária por média mensal (`MÉDIA.SES`) e criação da métrica `Diferenca_Alimentos_vs_Geral` (`IPCA_Alimentos - IPCA_Geral`).
3. **Análise Exploratória e Visualização:** Construção de dashboard em duas páginas no Looker Studio com indicadores de média, séries temporais e análise de correlação visual entre juros e endividamento.

## 💡 Principais Insights
* **Pressão Alimentar:** A inflação média mensal de alimentos (`0,48%`) superou a inflação geral (`0,41%`), com picos críticos em 2022 e 2024 que corroeram o poder de compra.
* **Rigidez do Endividamento:** Mesmo com a elevação da Meta Selic de `7,75%` até `15,00%`, o endividamento das famílias manteve-se rígido na faixa de `48%` a `50%` da renda anual.
*
