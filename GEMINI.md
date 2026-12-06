# GEMINI.md — Contexto do Projeto FinSight (`finPredInstruments`)

## Visão Geral
Projeto de análise de séries históricas financeiras e previsão de preços de ativos com Machine Learning, desenvolvido em Python com Jupyter Notebook. A fonte primária de dados é a API do Yahoo Finance via `yfinance`, utilizando inicialmente o índice **S&P 500** (`^GSPC`).

- **Repositório remoto:** `https://github.com/IvairBezerra/FinSight.git`
- **Branch ativa de desenvolvimento:** `dev` (branch principal: `main`)
- **Estágio atual:** Fase exploratória (EDA). A coleta de dados, inspeção inicial, visualização da série histórica de fechamento (`Close`) e limpeza inicial de colunas já estão implementadas. Os imports de modelagem (`scikit-learn`) estão prontos no notebook, mas a engenharia de atributos, divisão treino/teste, treinamento e avaliação do modelo ainda serão construídos.

---

## Arquitetura e Fluxo de Trabalho
Atualmente o projeto segue uma arquitetura centrada em um único notebook (**single-notebook workflow**), sem pacotes Python modularizados (`src/`).

Fluxo implementado em `FinSight.ipynb` (17 células):
1. **Setup e Reprodutibilidade:** Instalação opcional via `%pip` (`watermark`, `yfinance`), imports das bibliotecas de análise, visualização e modelagem, e registro de versões com `%watermark`.
2. **Extração de Dados via API:** Instanciação de `yf.Ticker("^GSPC")` e download do histórico completo com `.history(period="max")` armazenado em `df_hist`.
3. **Análise Exploratória (EDA):**
   - Inspeção estrutural (`shape`, `head(5)`, `tail(5)`, `index`).
   - Gráfico temporal da coluna `Close` com `matplotlib`.
   - Remoção de colunas não utilizadas na modelagem (`Dividends` e `Stock Splits`).
   - Estatísticas descritivas (`describe()`).
4. **Modelagem (Próxima etapa — imports já preparados):** Padronização com `StandardScaler`, divisão de dados com `train_test_split`, treinamento com `LinearRegression` e avaliação com `sklearn.metrics`.

---

## Arquivos Principais
- `FinSight.ipynb` — Notebook principal contendo todo o pipeline de extração, EDA e base de modelagem (kernel Python 3 / 3.11.9).
- `requirements.txt` — Lista completa (`pip freeze`) com 124 dependências fixadas.
- `README.md` — Documentação inicial mínima (contém apenas `# assetsPredict`).
- `.github/copilot-instructions.md` — Instruções de contexto já existentes no repositório para assistentes de IA.
- `.gitignore` — Template Python padrão (ignora `.venv/`, `venv/`, `__pycache__/`, `.ipynb_checkpoints`, etc.).

---

## Dependências Principais
- **Python:** 3.11.x (notebook salvo com `3.11.9`)
- **Dados Financeiros:** `yfinance==0.2.63`
- **Manipulação de Dados e Cálculo Numérico:** `pandas==2.3.0`, `numpy==2.3.0`, `scipy==1.15.3`
- **Visualização:** `matplotlib==3.10.3`
- **Machine Learning:** `scikit-learn==1.7.0`
- **Notebook e Reprodutibilidade:** `jupyter==1.1.1`, `jupyterlab==4.4.3`, `notebook==7.4.3`, `ipykernel==6.29.5`, `watermark==2.5.0`

> **Notas de ambiente:**
> - Há pequena divergência entre o `requirements.txt` (`yfinance==0.2.63`, `scikit-learn==1.7.0`, `pandas==2.3.0`, `numpy==2.3.0`) e as versões registradas na última execução do `%watermark` no notebook (`yfinance 0.2.57`, `sklearn 1.6.0`, `pandas 2.2.3`, `numpy 2.1.1`, `matplotlib 3.10.0`).
> - `requirements.txt` inclui `appnope==0.1.4` (pacote de macOS); em ambientes Linux, pode ser necessário ignorá-lo caso a instalação reclame de compatibilidade.

---

## Comandos Úteis

### Configuração de ambiente
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Execução do notebook
```bash
# Abrir no Jupyter Notebook clássico
jupyter notebook FinSight.ipynb

# Ou abrir no JupyterLab
jupyter lab

# Executar todas as células via linha de comando (sem interface gráfica)
jupyter nbconvert --to notebook --execute --inplace FinSight.ipynb
```

### Testes e Linting
- Não há suíte de testes automatizados (`pytest`), formatadores/linters configurados nem pipelines de CI no repositório até o momento.

---

## Convenções do Projeto
- **Idioma:** Títulos de seções, textos explicativos em Markdown e comentários de código são escritos em **português (pt-BR)**. Rótulos de gráficos (`Date`, `Close Price (USD)`) e identificadores/colunas de dados seguem **inglês**.
- **Nomenclatura:**
  - `df` para o objeto `yfinance.Ticker`.
  - `df_hist` para o `pandas.DataFrame` com a série histórica do ativo.
- **Reprodutibilidade:** Manter o registro de autor e versões no início do notebook via `%watermark -a "Ivair Bezerra" --iversions`.
- **Warnings:** Supressão global via `warnings.filterwarnings('ignore')` no bloco de imports.
- **Extensibilidade de Ativos:** O ticker (`^GSPC`) foi documentado para fácil substituição por outros ativos/índices suportados pelo Yahoo Finance.
- **Cuidados para Modelagem de Séries Temporais:** Ao evoluir o pipeline de ML, preservar a ordem cronológica na separação treino/teste (ex.: `shuffle=False` ou validação temporal) e ajustar `StandardScaler` apenas no conjunto de treino para evitar vazamento de dados (*data leakage*).
