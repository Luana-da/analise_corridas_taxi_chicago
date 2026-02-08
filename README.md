# Análise de Dados de Corridas de Táxi em Chicago

## 📋 Descrição do Projeto

Este projeto realiza uma análise exploratória de dados sobre corridas de táxi em Chicago, com foco em:
- Distribuição de corridas por empresa de táxi
- Identificação dos principais bairros como destinos
- Teste de hipóteses sobre o impacto das condições climáticas na duração das corridas

Os dados foram coletados durante os dias 15 e 16 de novembro de 2017 e complementados com informações de sábados durante o mesmo mês.

## 📊 Dados Utilizados

O projeto trabalha com três conjuntos de dados:

### 1. **project_sql_result_01.csv**
- Número de corridas por empresa de táxi
- Período: 15-16 de novembro de 2017
- Colunas principais: `company_name`, `trips_amount`

### 2. **project_sql_result_04.csv**
- Viagens por bairro de destino
- Período: Novembro de 2017
- Colunas principais: `dropoff_location_name`, `average_trips`

### 3. **project_sql_result_07.csv**
- Dados detalhados de corridas com informações de clima
- Período: Sábados de novembro de 2017
- Colunas principais: `start_ts`, `duration_seconds`, `weather_conditions`

## 🛠️ Bibliotecas utilizadas

```python
import requests
from bs4 import BeautifulSoup
import pandas as pd
import numpy as np
from scipy import stats
import matplotlib.pyplot as plt
```

## 📈 Análises Realizadas

### 1. Limpeza e Preparação de Dados
- ✅ Verificação de valores nulos
- ✅ Validação de tipos de dados
- ✅ Padronização de nomes em minúsculo (empresas e bairros)

### 2. Análise de Corridas por Empresa de Táxi
**Resultado**: Distribuição altamente desigual
- **Flash Cab** lidera com aproximadamente 20.000 corridas
- Muitas empresas possuem menos de 200 corridas
- Mercado fragmentado com diversas pequenas operadoras

**Visualização**: Gráfico de barras mostrando número de corridas por empresa

### 3. Análise dos Top 10 Bairros como Destino
**Principais Descobertas**:

1. **The Loop** - Principal destino de corridas
   - Centro financeiro e comercial de Chicago
   - Maior volume de deslocamentos para trabalho

2. **River North, Streeterville e West Loop** - Altamente ativos
   - Concentração de bares, restaurantes e escritórios
   - Grande fluxo para lazer e trabalho

3. **O'Hare** - Destino importante
   - Localização do maior aeroporto internacional de Chicago
   - Significativo volume de viagens

**Conclusão**: Concentração de demanda em poucos bairros, semelhante ao padrão encontrado nas empresas

### 4. Teste de Hipóteses: Impacto da Chuva na Duração das Corridas

**Hipótese Nula (H₀)**: A chuva não afeta a duração média das corridas
**Hipótese Alternativa (H₁)**: A chuva afeta a duração média das corridas

#### Metodologia:
- Filtrou-se apenas corridas de sábados
- Separaram-se corridas com condições "Good" (sem chuva) e "Bad" (com chuva)
- Aplicou-se o teste de Levene para verificar igualdade de variâncias
- Aplicou-se teste t (independente) com variância ajustada conforme necessário
- Calculou-se o tamanho de efeito (Cohen's d)

#### Resultados:
| Métrica | Valor |
|---------|-------|
| Duração média (com chuva) | ~maior |
| Duração média (sem chuva) | ~menor |
| Diferença de médias | ~428 segundos |
| Cohen's d (tamanho de efeito) | 0.568 (moderado) |
| p-value | < 0.05 |

**Conclusão**: ✅ **Rejeitamos a hipótese nula**
- Corridas aos sábados são significativamente mais longas quando está chovendo
- O aumento médio é de aproximadamente 428 segundos
- Tamanho de efeito moderado

## 📊 Visualizações Geradas

1. **Gráfico de Barras**: Número de corridas por empresa de táxi
2. **Gráfico de Barras**: Top 10 bairros por média de corridas (destino)

## 💡 Principais Insights

1. **Mercado de Táxi Concentrado**: Poucas empresas dominam o mercado, com Flash Cab liderando
2. **Destinos Concentrados**: The Loop e River North concentram a maior parte das corridas
3. **Clima Impacta Duração**: Chuva aumenta significativamente o tempo de deslocamento
4. **Padrões Detectados**: Distribuição de Pareto tanto em empresas quanto em destinos

## 🚀 Como Executar

1. Certifique-se de ter as bibliotecas instaladas:
   ```bash
   pip install pandas numpy scipy matplotlib beautifulsoup4 requests
   ```

2. Execute o notebook:
   ```bash
   jupyter notebook notebook.ipynb
   ```

3. O notebook carregará automaticamente os arquivos CSV do diretório `/datasets/`

## 📝 Estrutura do Notebook

- **Seção 1**: Importação de bibliotecas e dados
- **Seção 2**: Exploração inicial e limpeza de dados
- **Seção 3**: Análise de empresas de táxi
- **Seção 4**: Análise de bairros como destino
- **Seção 5**: Teste de hipóteses sobre impacto de chuva

## 🔍 Próximos Passos Possíveis

- Análise temporal de padrões de corridas
- Correlação entre clima e demanda de corridas
- Análise de rentabilidade por empresa
- Previsão de demanda por bairro

## 📜 Autor

Análise realizada como parte do Módulo 7 do Curso de Analista de Dados

## 📅 Data de Criação

Fevereiro de 2026
