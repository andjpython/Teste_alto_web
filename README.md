## SAP01 — Documentação e Guia Rápido

### Intenção do projeto
O objetivo deste repositório é centralizar um protótipo simples para manipular e analisar dados do arquivo `Banco_de_dados.xlsx` usando o notebook `man.ipynb`. Esse protótipo serve como base para futuras automações e integrações com o SAP (ex.: consumo de OData, execução de BAPIs via RFC, geração de arquivos para LSMW/Migration Cockpit, validações e relatórios).

### Pré‑requisitos (Windows)
- **Python**: instale a versão 3.10+ a partir de [Python.org](https://www.python.org/downloads/) e marque a opção “Add python.exe to PATH”.
- **Visual Studio Code**: instale a partir do site oficial [VS Code](https://code.visualstudio.com/).

### Extensões recomendadas (VS Code)
- **Python (Microsoft)**: suporte à execução de scripts e gerenciamento de ambientes.
- **Jupyter (Microsoft)**: execução de notebooks `.ipynb`.
- **Pylance (Microsoft)**: IntelliSense aprimorado para Python.
- **Excel Viewer (opcional)**: visualizar arquivos `.xlsx` diretamente no VS Code.
- **Markdown All in One (opcional)**: melhor edição de arquivos `.md`.

Como instalar: abra o VS Code, pressione `Ctrl+Shift+X`, pesquise pelo nome da extensão e clique em “Install”.

### Configuração do ambiente
No PowerShell, dentro da pasta do projeto `SAP01`:

```powershell
cd "D:\AREA DO PROGRAMADOR\SAP01"

# 1) Criar e ativar ambiente virtual
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 2) Atualizar pip e instalar dependências úteis
python -m pip install --upgrade pip
pip install jupyter pandas openpyxl
```

### Como abrir e testar (ambiente de teste local)
- Abra o VS Code e carregue a pasta `SAP01`.
- Ative o ambiente virtual no terminal integrado (veja comandos acima).
- Inicie o Jupyter:

```powershell
jupyter notebook
# ou
jupyter lab
```

- Abra o arquivo `man.ipynb` e execute as células. Para validar a leitura do Excel, experimente:

```python
import pandas as pd

df = pd.read_excel("Banco_de_dados.xlsx")
df.head()
```

### Site de teste (opcional)
Se desejar disponibilizar uma visualização simples via navegador, você pode usar Streamlit:

```powershell
pip install streamlit pandas openpyxl
```

Crie um arquivo `app.py` com um exemplo mínimo:

```python
import streamlit as st
import pandas as pd

st.set_page_config(page_title="SAP01 - Visualização de Dados", layout="wide")

df = pd.read_excel("Banco_de_dados.xlsx")
st.title("SAP01 - Tabela de Dados")
st.dataframe(df, use_container_width=True)
```

Execute:

```powershell
streamlit run app.py
```

Isso abrirá um site local para explorar rapidamente os dados.

### Futuras melhorias para integrar ao "SAP"
- **Integração via OData (SAP Gateway/S4)**: consumir e enviar dados por serviços OData (autenticação, filtros, paginação). Bibliotecas: `requests`, clientes OData.
- **Integração via RFC/BAPI**: usar `pyrfc` para chamar BAPIs e funções RFC. Observação: exige o SAP NW RFC SDK instalado e configuração de variáveis de ambiente.
- **Geração/ingestão via IDoc**: troca de mensagens por PI/PO/CPI quando necessário (cenários de alto volume e integração assíncrona).
- **Arquivos para LSMW / Migration Cockpit**: exportar planilhas/CSV com layout validado para cargas em massa.
- **Validações e conciliações**: regras de qualidade de dados (tipos, domínios, duplicidades) antes do envio ao SAP.
- **Orquestração e agendamento**: agendar rotinas no Windows Task Scheduler; em cenários maiores, considerar Airflow.
- **Observabilidade**: logs estruturados e trilhas de auditoria para cada operação.

### Estrutura do projeto
```text
SAP01/
├─ Banco_de_dados.xlsx
├─ man.ipynb
└─ README.md  ← este arquivo
```

### Boas práticas
- **Ambiente isolado**: mantenha a `.venv` por projeto.
- **Versionamento**: versionar notebooks e dados de exemplo pequenos; dados sensíveis/grandes devem ficar fora do repositório.
- **Reprodutibilidade**: sempre liste dependências instaladas (`pip freeze > requirements.txt`) quando estabilizar o ambiente.

### Próximos passos sugeridos
- Padronizar um `requirements.txt` e um `settings.json` do VS Code.
- Criar funções reutilizáveis para leitura/validação do Excel no `man.ipynb`.
- Prototipar uma primeira integração: exportar CSV compatível com LSMW/Migration Cockpit.

