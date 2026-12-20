# PUC-RIO-MVP-Analise_Dados_Boas_Praticas
MVP da Pós-Graduação em Ciência de Dados e Analytics da PUC-Rio: análise exploratória de autuações ambientais no Estado de São Paulo (2019-2025).

**Autor:** César Juliano dos Santos Alves

## 🎯 Objetivo

Realizar uma análise exploratória dos Autos de Infração Ambiental no Estado de São Paulo entre 2019 e 2025, investigando sua distribuição territorial por UGRHI e a associação com a cobertura vegetal nativa dos municípios.

## 📁 Dados utilizados

- Autos de Infração Ambiental a partir de 2019
- Códigos de municípios e regiões IBGE/Seade
- Municípios por UGRHI
- Índice de Cobertura Vegetal Nativa de 2020

Os quatro arquivos CSV estão disponíveis na pasta `dados/`.

## 🐍 Tecnologias

Python, Pandas, Matplotlib e Google Colab.

## 🚀 Como executar

1. Abra o notebook `.ipynb` disponível na raiz deste repositório.
2. Abra-o no Google Colab.
3. Execute as células sequencialmente.

Os datasets são carregados diretamente do GitHub, sem necessidade de upload manual.

## 📊 Resultados exploratórios

- 139.076 autuações analisadas no período de 2019 a 2025.
- 645 municípios e 22 UGRHIs integrados.
- Correlação de Pearson: 0,455.
- Correlação de Spearman: 0,323.

Os resultados indicam associação positiva entre cobertura vegetal nativa e quantidade de autuações, sem estabelecer causalidade.

## ⚠️ Observação

Projeto acadêmico de caráter exploratório e descritivo. As fontes, decisões metodológicas, limitações e declaração de uso de IA estão documentadas no notebook.
