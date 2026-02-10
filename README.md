# 🗺️ Automação RPA - Google Maps - Scraping

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/python-v3.10%2B-blue?style=flat-square">
  <img alt="Selenium" src="https://img.shields.io/badge/selenium-4.15%2B-brightgreen?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green?style=flat-square">
  <img alt="Status" src="https://img.shields.io/badge/status-active-success?style=flat-square">
</p>

Automação profissional em Python que acessa o Google Maps e coleta informações de estabelecimentos (academias, restaurantes e sorveterias), gerando relatórios estruturados em JSON e Excel com formato profissional.

---

## 📑 Índice

- [Início Rápido](#início-rápido)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Requisitos do Sistema](#requisitos-do-sistema)
- [Instalação](#instalação)
- [Execução](#execução)
- [Configurações](#configurações)
- [Exemplo de Output](#exemplo-de-output)
- [Logs](#logs)
- [Troubleshooting](#troubleshooting)
- [Licença](#licença)

---

## 🚀 Início Rápido

```bash
# Clonar repositório
git clone https://github.com/BrunoSu97/Scraping_maps.git
cd Scraping_maps

# Criar e ativar ambiente virtual
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # Linux/macOS

# Instalar dependências
pip install -r requirements.txt

# Executar
python main.py
```

## Estrutura do Projeto

```
rpa-google-maps/
├── config.py           # Configurações e constantes da automação
├── utils.py            # Funções auxiliares (logging, JSON, Excel)
├── scraper.py          # Lógica de scraping do Google Maps (Selenium)
├── main.py             # Script principal - executa a automação
├── requirements.txt    # Dependências Python
├── README.md           # Este arquivo
├── automation.log      # Log da execução (gerado automaticamente)
├── resultados.json     # Dados coletados em JSON (gerado automaticamente)
└── resultados.xlsx     # Planilha Excel formatada (gerado automaticamente)
```

## Requisitos do Sistema

### Obrigatório

| Requisito | Versão Mínima | Observações |
|-----------|---------------|-------------|
| **Python** | 3.10+ | Verificar com `python --version` |
| **Google Chrome** | Versão Atual | O ChromeDriver é gerenciado automaticamente |
| **Memória RAM** | 2 GB mínimo | Recomendado 4 GB |
| **Conexão Internet** | ADSL mínimo | Necessária para acessar Google Maps |

### Sistema Operacional Compatível

- ✅ **Windows** 10 / 11
- ✅ **macOS** 10.15+
- ✅ **Linux** (Debian/Ubuntu)

### Dependências Python

- `selenium>=4.15.0` — Automação do navegador
- `openpyxl>=3.1.0` — Geração de planilhas Excel

## Dependências
## Instalação

### 1. Clonar o repositório

```bash
git clone https://github.com/BrunoSu97/Scraping_maps.git
cd rpa-google-maps
```

### 2. Criar ambiente virtual (recomendado)

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/macOS
source venv/bin/activate
```

### 3. Instalar dependências

```bash
pip install -r requirements.txt
```

### 4. Verificar o Google Chrome

Certifique-se de que o Google Chrome está instalado. O ChromeDriver é gerenciado automaticamente pelo Selenium Manager (integrado ao Selenium 4.6+), sem necessidade de download manual.

## Execução

```bash
python main.py
```

A automação irá:
1. Abrir o Google Chrome (modo visível por padrão).
2. Buscar academias, restaurantes e sorveterias em São Paulo.
3. Coletar nome, nota, avaliações e endereço de cada estabelecimento.
4. Salvar os dados em `resultados.json` e `resultados.xlsx`.
5. Registrar toda a execução em `automation.log`.

## Configurações (config.py)

Para executar em outro computador ou com outras preferências, edite o arquivo `config.py`:

| Variável | Descrição | Padrão |
|---|---|---|
| `CIDADE` | Cidade alvo para as buscas | `"São Paulo"` |
| `HEADLESS` | Navegador sem interface gráfica | `False` (visível) |
| `MAX_RESULTADOS_POR_TIPO` | Limite de resultados por categoria | `20` |
| `MAX_SCROLLS` | Quantidade de scrolls para carregar resultados | `5` |
| `TIMEOUT` | Tempo máximo de espera por elementos (segundos) | `15` |
| `SEARCH_INPUT_XPATH` | XPath do campo de busca do Google Maps | `//*[@id="UGojuc"]` |

### O que ajustar em outro computador

- **`CIDADE`**: Altere para a cidade desejada.
- **`HEADLESS`**: Mude para `True` se quiser execução sem interface gráfica (servidores, CI/CD).
- **`SEARCH_INPUT_XPATH`**: Se o Google Maps alterar o ID do campo de busca, atualize este XPath.
- **Google Chrome**: Deve estar instalado. O ChromeDriver é gerenciado automaticamente pelo Selenium.

## Logs

O arquivo `automation.log` registra toda a execução com 5 níveis:

| Nível | Uso |
|---|---|
| `DEBUG` | Detalhes de depuração (seletores, scrolls, dados brutos) |
| `INFO` | Eventos normais (início, buscas, resultados, finalização) |
| `WARNING` | Avisos (dados incompletos, elementos não encontrados) |
| `ERROR` | Erros recuperáveis (falha em uma busca específica) |
| `CRITICAL` | Falhas graves que interrompem a automação |

Formato: `2026-01-28 14:30:00 [INFO] Mensagem aqui`

<<<<<<< HEAD
## Exemplo de Output

### Estrutura de Dados Coletados

Para cada estabelecimento coletado, a automação extrai:
=======
## Dados Coletados

Para cada estabelecimento:
>>>>>>> 3754afdd5805ba6b361bd0b6762225c9611073f4

## Exemplo de Output

### Estrutura de Dados Coletados

Para cada estabelecimento coletado, a automação extrai:

```json
{
    "nome": "BW Academia | Santana - Zona Norte - São Paulo",
    "tipo": "academia",
    "nota": "4,9",
    "avaliacoes": "1.293",
    "endereco": "R. Mateus Leme, 114"
}
```

### Arquivos Gerados

| Arquivo | Descrição |
|---------|-----------|
| `resultados.json` | Dados brutos em formato JSON (estruturado) |
| `resultados.xlsx` | Planilha Excel com formatação profissional |
| `automation.log` | Log completo da execução |

**Exemplo de conteúdo `resultados.json`:**
```json
[
  {
    "nome": "BW Academia | Santana",
    "tipo": "academia",
    "nota": "4,9",
    "avaliacoes": "1.293",
    "endereco": "R. Mateus Leme, 114"
  },
  {
    "nome": "Pizzaria Luigi",
    "tipo": "restaurante",
    "nota": "4,6",
    "avaliacoes": "845",
    "endereco": "Av. Paulista, 1000"
  }
]
```

## ❌ Troubleshooting

### Problema: "Chrome não encontrado"

**Erro:**
```
WebDriverException: Chrome not found
```

**Solução:**
- Verifique se o Google Chrome está instalado em seu computador
- Baixe em: https://www.google.com/chrome
- Reinicie a automação após instalar

### Problema: "Element not found / TimeoutException"

**Erro:**
```
TimeoutException: element not found (SEARCH_INPUT_XPATH)
```

**Causas e soluções:**
1. **Google Maps alterou o layout** → Atualize o `SEARCH_INPUT_XPATH` em `config.py`
2. **Conexão lenta** → Aumente `TIMEOUT` em `config.py` (ex: `30` segundos)
3. **VPN/Proxy bloqueando** → Desative VPN e tente novamente

### Problema: "Nenhum resultado foi coletado"

**Erro no log:**
```
WARNING: Nenhum resultado foi coletado. Verifique a conexão de internet
```

**Checklist:**
- ✅ Internet está ativa?
- ✅ Google Maps carrega normalmente no navegador?
- ✅ Alterou a cidade em `config.py`?
- ✅ Os XPaths em `config.py` ainda são válidos?

**Teste manual:**
```bash
python -c "
from scraper import init_driver, search_maps
driver = init_driver()
search_maps(driver, 'academias em São Paulo')
input('Pressione Enter...')
driver.quit()
"
```

### Problema: "Falha ao salvar resultados"

**Erro:**
```
PermissionError: [Errno 13] Permission denied: 'resultados.json'
```

**Solução:**
- Feche o arquivo Excel se estiver aberto
- Verifique permissões de escrita no diretório: clique direito > Propriedades > Segurança
- Execute como administrador (última opção)

### Problema: "Erro ao gerar Excel"

**Erro:**
```
openpyxl.exceptions.InvalidFileException
```

**Solução:**
```bash
pip install --upgrade openpyxl
```

### Perguntas Frequentes

**P: Quanto tempo leva para completar?**  
R: Aprox. 3-5 minutos (depende de conexão e quantidade de scrolls).

**P: Posso buscar em outra cidade?**  
R: Sim! Altere `CIDADE` em `config.py` e execute novamente.

**P: Google Maps pode bloquear a automação?**  
R: Raramente, mas se isso acontecer, aguarde algumas horas antes de tentar novamente.

---

## 📄 Licença

Este projeto está licenciado sob a **Licença MIT**.

Você é livre para:
- ✅ Usar para fins comerciais
- ✅ Modificar o código
- ✅ Distribuir o projeto
- ✅ Usar em projetos privados

**Restrições:**
- ⚠️ Deve incluir a licença original
- ⚠️ Sem garantia de funcionamento

Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

---

<p align="center">
  <strong>Desenvolvido com ❤️ para automação e scraping ético</strong>
</p>