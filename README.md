# 🚀 POSTECH Tech Challenge — Setup VSCode

**Análise de Satisfação e Logística no E-commerce Olist**

---

## ⚡ Quickstart (3 minutos)

### 1. Windows
```batch
setup.bat
```

### 2. macOS / Linux
```bash
chmod +x setup.sh
./setup.sh
```

Pronto! Agora abra o VSCode e carregue o notebook.

---

## 📋 Pré-requisitos

- ✅ **Python 3.8+** — [Download](https://www.python.org/downloads/)
- ✅ **VSCode** — [Download](https://code.visualstudio.com/)
- ✅ **Git** (opcional) — [Download](https://git-scm.com/)

**Para Windows:** Durante a instalação do Python, **marque "Add Python to PATH"**

---

## 🛠️ Setup Automático (Recomendado)

### Windows
```
1. Clique duplo em: setup.bat
2. Aguarde a instalação
3. Pressione qualquer tecla para finalizar
```

### macOS / Linux
```bash
# No terminal, vá até a pasta do projeto
cd seu-projeto

# Execute o script
chmod +x setup.sh
./setup.sh
```

**O que o script faz:**
- ✅ Cria um virtual environment (`venv/`)
- ✅ Instala todas as dependências Python
- ✅ Cria as pastas necessárias (`data/`, `outputs/`, `logs/`)
- ✅ Valida a instalação

---

## 🛠️ Setup Manual (Se o automático não funcionar)

### Passo 1: Criar Virtual Environment

**Windows (CMD):**
```cmd
python -m venv venv
venv\Scripts\activate
```

**Windows (PowerShell):**
```powershell
python -m venv venv
venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### Passo 2: Instalar Dependências

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### Passo 3: Criar Pastas

```bash
mkdir data
mkdir outputs
mkdir logs
```

### Passo 4: Abrir no VSCode

```bash
code .
```

---

## 📁 Estrutura do Projeto

```
seu-projeto/
│
├── .vscode/                              # Configuração do VSCode
│   ├── settings.json                     # Configurações de Python/Jupyter
│   ├── launch.json                       # Configuração de debug
│   └── extensions.json                   # Extensões recomendadas
│
├── data/                                 # Coloque seus CSVs aqui ⬅️
│   ├── olist_orders_dataset.csv
│   ├── olist_customers_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_order_payments_dataset.csv
│   ├── olist_order_reviews_dataset.csv
│   ├── olist_products_dataset.csv
│   ├── olist_sellers_dataset.csv
│   └── product_category_name_translation.csv
│
├── outputs/                              # Resultados (gerado automaticamente)
│   ├── T04_evolucao_quarter.csv
│   ├── T05_indicadores_gerais.csv
│   ├── T06_atraso_x_nota.csv
│   ├── T08_lead_time_regiao.csv
│   ├── T08b_seller_local_vs_distante.csv
│   ├── T09_segmentacao.csv
│   ├── T10_concentracao_sellers.csv
│   └── gráficos.png
│
├── logs/                                 # Logs de execução
│
├── venv/                                 # Virtual environment (criado automaticamente)
│
├── POSTECH_TechChallenge_Pipeline.ipynb  # 📓 SEU NOTEBOOK PRINCIPAL
│
├── requirements.txt                      # Dependências Python
├── pyproject.toml                        # Configuração do projeto
├── .gitignore                            # Arquivos ignorados pelo Git
├── setup.sh                              # Script setup (macOS/Linux)
├── setup.bat                             # Script setup (Windows)
├── SETUP_VSCODE.md                       # Guia de setup detalhado
└── README.md                             # Este arquivo
```

---

## 🎯 Como Usar no VSCode

### 1. Confirmar que o Setup Funcionou

Abra o terminal integrado do VSCode: **Ctrl + `** (backtick)

Você verá:
```
(venv) C:\seu-projeto>   # Windows
(venv) ~/seu-projeto$    # macOS/Linux
```

Se não vir `(venv)` no início, ative manualmente:

**Windows:**
```cmd
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### 2. Colocar os Dados

Coloque seus arquivos CSV na pasta **`data/`**:

```
data/
├── olist_orders_dataset.csv
├── olist_customers_dataset.csv
├── olist_order_items_dataset.csv
├── olist_order_payments_dataset.csv
├── olist_order_reviews_dataset.csv
├── olist_products_dataset.csv
├── olist_sellers_dataset.csv
└── product_category_name_translation.csv
```

### 3. Abrir o Notebook

No VSCode, abra o arquivo:

```
POSTECH_TechChallenge_Pipeline.ipynb
```

### 4. Selecionar o Kernel Python

No **canto superior direito** do notebook, você verá um botão **"Select Kernel"**:

```
┌─────────────────────────────────────┐
│                                     │
│  ◉ Python 3.10.x ◄ Clique aqui   │
│                                     │
└─────────────────────────────────────┘
```

Clique e escolha:
```
Python Environments
    └─ ./venv/bin/python  ◄ Escolha esta
       (ou a que contém "venv")
```

### 5. Executar o Notebook

Você verá células de código assim:

```python
# ===== ETAPA 1: INGESTÃO =====
data_path = 'data/'
# ... código ...
```

**Para executar célula a célula:**
- Selecione a célula
- Pressione **Shift + Enter**

**Para executar tudo de uma vez:**
- Pressione **Ctrl + Shift + Alt + Enter**
- Ou clique no ícone de play ▶️ ao lado de "Run All"

### 6. Ver Resultados

Após a execução, você verá:
- ✅ Tabelas com dados processados
- 📊 Gráficos renderizados (barras, linhas, dispersão)
- 📁 Arquivos CSV em `outputs/`

---

## 🔍 Verificação Rápida

Execute esta célula para confirmar que tudo está funcionando:

```python
import sys
print(f"Python: {sys.version}")
print(f"Path: {sys.executable}")

# Verificar bibliotecas
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import jupyter

print("\n✅ Tudo pronto!")
print(f"Pandas: {pd.__version__}")
print(f"NumPy: {np.__version__}")
print(f"Matplotlib: {plt.matplotlib.__version__}")
print(f"Jupyter: {jupyter.__version__}")
```

Se ver `✅ Tudo pronto!` — você está 100% configurado!

---

## ⌨️ Atalhos Úteis do VSCode

| Atalho | Ação |
|--------|------|
| **Ctrl + `** | Abrir/fechar terminal |
| **Shift + Enter** | Executar célula Jupyter |
| **Ctrl + Shift + Alt + Enter** | Executar todas as células |
| **Ctrl + Shift + P** | Paleta de comandos |
| **Ctrl + F** | Buscar no arquivo |
| **Alt + Shift + F** | Formatar código |
| **Ctrl + /** | Comentar linha |
| **Ctrl + D** | Selecionar palavra dupla |

---

## 📦 Extensões Recomendadas

Ao abrir o projeto, o VSCode perguntará se deseja instalar as extensões recomendadas:

```
💡 Extensões recomendadas (5 disponíveis)
   [Instalar] [Descartar]
```

Clique em **"Instalar"** para adicionar:
- 🐍 Python
- 🔍 Pylance (autocomplete inteligente)
- 📓 Jupyter
- 🔧 Makefile Tools
- 📊 Ruff (linting)

---

## 🐛 Troubleshooting

### ❌ "Python não encontrado"
```
→ Reinstale Python 3.8+ de https://www.python.org/downloads/
→ Windows: Marque "Add Python to PATH" durante a instalação
→ Reinicie o VSCode após instalar
```

### ❌ "ModuleNotFoundError: No module named 'pandas'"
```bash
# Certifique-se de que o venv está ativado
(venv) > pip install -r requirements.txt

# Se ainda não funcionar:
pip install --force-reinstall -r requirements.txt
```

### ❌ "Kernel não encontrado"
```
→ Clique em "Select Kernel" no notebook
→ Escolha "Python Environments"
→ Procure por ./venv/bin/python
→ Se não aparecer, abra um terminal e execute:
   (venv) > python -m ipykernel install --user
```

### ❌ "Permission denied ao executar setup.sh"
```bash
chmod +x setup.sh
./setup.sh
```

### ❌ "Jupyter doesn't work / crashes"
```bash
# Reinstale Jupyter
pip uninstall jupyter
pip install jupyter --force-reinstall
```

### ❌ "Import error on startup"
```bash
# Verifique se o venv está correto
which python  # macOS/Linux
where python  # Windows

# Deve mostrar: .../venv/bin/python
```

---

## 🚀 Próximos Passos

1. ✅ Setup completado
2. ✅ Coloque os CSVs em `data/`
3. ✅ Abra o notebook no VSCode
4. ✅ Selecione o kernel correto
5. ✅ Execute célula a célula (Shift + Enter)
6. ✅ Verifique os resultados em `outputs/`

---

## 📊 O que o Notebook Faz

**5 Etapas de Processamento:**

| Etapa | O quê | Resultado |
|-------|-------|-----------|
| **1. Ingestão** | Carrega 8 CSVs | 99.441 pedidos carregados |
| **2. Qualidade** | Trata nulos, datas | Dados limpos e validados |
| **3. Enriquecimento** | Cria 13+ colunas | Master table com contexto |
| **4. Análises** | 7 análises principais | Insights e descobertas |
| **5. Exportação** | Salva resultados | CSVs em `outputs/` |

**Tempo de Execução:** ~3-5 minutos ⏱️

---

## 💡 Dicas de Produtividade

### Executar Notebook Inteiro Rapidinho
```
Ctrl + Shift + Alt + Enter
```

### Debug de uma Célula
```
1. Clique no gutter esquerdo para adicionar breakpoint 🔴
2. Execute a célula
3. Use as ferramentas de debug para inspeccionar variáveis
```

### Salvar Notebook Automaticamente
No VSCode Settings (Ctrl + ,):
```json
"files.autoSave": "afterDelay",
"files.autoSaveDelay": 1000
```

### Ocultar Pastas Desnecessárias
Settings → Files: Exclude → Adicionar:
```
**/venv/**
**/__pycache__/**
```

---

## 📞 Suporte

Se encontrar problemas:

1. ✅ Verifique Python: `python --version` (deve ser 3.8+)
2. ✅ Verifique venv ativo: deve aparecer `(venv)` no terminal
3. ✅ Reinstale dependências: `pip install -r requirements.txt --force-reinstall`
4. ✅ Reinicie VSCode completamente
5. ✅ Veja o arquivo `SETUP_VSCODE.md` para troubleshooting detalhado

---

## 📄 Arquivos Importantes

| Arquivo | Para quê |
|---------|----------|
| `requirements.txt` | Lista de dependências Python |
| `pyproject.toml` | Configuração do projeto |
| `.vscode/settings.json` | Configurações do VSCode |
| `.vscode/extensions.json` | Extensões recomendadas |
| `.gitignore` | Arquivos não versionados |
| `setup.sh` / `setup.bat` | Scripts de setup |

---

**🎯 Pronto para começar!**

Se tiver dúvidas, consulte `SETUP_VSCODE.md` para um guia mais detalhado.
