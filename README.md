# 🦟 Análise de Dengue na Bahia

**Português** | [English](#english)

## Sobre o Projeto

Análise exploratória de dados sobre casos de dengue na Bahia (2010-2024), utilizando dados públicos do DATASUS. O objetivo é identificar padrões, tendências sazonais e distribuição geográfica dos casos.

## 📊 Dados

- **Fonte:** DATASUS (Departamento de Informática do SUS)
- **Período:** 2010-2024
- **Cobertura:** Todos os municípios da Bahia
- **Variáveis:** Casos confirmados, óbitos, taxa de incidência

## 🎯 Objetivos

- Explorar série temporal de casos
- Identificar sazonalidade e picos de dengue
- Comparar distribuição por região geográfica
- Visualizar tendências interanuais

## 📁 Estrutura
dengue-bahia-analise/
├── README.md
├── .gitignore
├── requirements.txt
├── data/
│   └── raw/                 # Dados baixados do DATASUS
├── notebooks/
│   └── analise_dengue.ipynb # Análise principal
└── src/
└── utils.py             # Funções auxiliares
## 🛠️ Instalação

1. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/dengue-bahia-analise.git
cd dengue-bahia-analise
```

2. Crie um ambiente virtual (recomendado):
```bash
python -m venv venv
source venv/bin/activate  # No Windows: venv\Scripts\activate
```

3. Instale as dependências:
```bash
pip install -r requirements.txt
```

4. Abra o Jupyter Notebook:
```bash
jupyter notebook notebooks/analise_dengue.ipynb
```

## 📈 Análises Realizadas

- **Série Temporal:** Evolução de casos ao longo dos anos
- **Sazonalidade:** Padrões por mês do ano
- **Distribuição Geográfica:** Cidades mais afetadas
- **Comparativo Anual:** Evolução ano a ano

## 📚 Bibliotecas Utilizadas

- **pandas:** Manipulação e limpeza de dados
- **matplotlib & seaborn:** Visualizações
- **jupyter:** Ambiente interativo

## 🚀 Como Usar

1. Coloque os dados no diretório `data/raw/`
2. Execute as células do notebook `analise_dengue.ipynb`
3. Adapt as análises conforme necessário

## 📝 Insights Principais

_(A ser preenchido após análise)_

## 🔗 Referências

- DATASUS: http://www2.datasus.gov.br/
- Vigilância de Arboviroses: https://www.saude.ba.gov.br/

---

## English

### About

Exploratory data analysis of dengue cases in Bahia (2010-2024) using public data from DATASUS (Brazilian Health System IT Department).

### Data Source

- **Source:** DATASUS
- **Period:** 2010-2024
- **Coverage:** All municipalities in Bahia
- **Variables:** Confirmed cases, deaths, incidence rate

### Goals

- Explore time series patterns
- Identify seasonality and dengue peaks
- Compare geographic distribution
- Visualize inter-annual trends

### Installation

```bash
git clone https://github.com/seu-usuario/dengue-bahia-analise.git
cd dengue-bahia-analise
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/analise_dengue.ipynb
```

### Libraries

- pandas, matplotlib, seaborn, jupyter

---

**Autor:** Maria Luiza Marques de Souza 
**Última atualização:** 2026