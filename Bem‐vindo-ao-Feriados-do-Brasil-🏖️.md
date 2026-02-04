# Bem-vindo ao Feriados do Brasil 🏖️

Bem-vindo à Wiki oficial do projeto **Feriados do Brasil**! Este repositório tem como objetivo centralizar e fornecer dados precisos sobre feriados nacionais, estaduais e municipais do Brasil em formatos estruturados (CSV, JSON, SQL) para facilitar a integração em suas aplicações.

## 📌 Índice

- [Introdução](#introdução)
- [Estrutura de Dados (v2.0)](#estrutura-de-dados-v20)
- [Como Usar](#como-usar)
  - [Importação via SQL](#importação-via-sql)
  - [Uso com JSON/Python](#uso-com-jsonpython)
  - [Integração com Pandas/CSV](#integração-com-pandascsv)
- [Consultas Úteis](#consultas-úteis)
- [Contribuição](#contribuição)

---

## Introdução

Este projeto oferece uma base de dados completa e normalizada de feriados brasileiros. Utilizamos fontes oficiais, incluindo a API de Localidades do IBGE para dados de estados e municípios, garantindo a integridade das referências geográficas.

**Principais Fontes:**
- [Feriados API](https://feriadosapi.com) (Fonte primária de feriados)
- [IBGE](https://servicodados.ibge.gov.br/api/docs/localidades) (Dados de localização)

---

## Estrutura de Dados (v2.0)

> [!IMPORTANT]
> A versão 2.0 introduziu mudanças significativas com a adoção de **tabelas relacionais normalizadas**. O uso de chaves estrangeiras (`foreign keys`) baseadas no código IBGE substitui o modelo anterior baseado apenas em strings de nomes.

O banco é composto por três tabelas principais. Abaixo está o diagrama de relacionamento (ERD):

```mermaid
erDiagram
    estados ||--o{ municipios : "possui"
    estados ||--o{ feriado : "tem"
    municipios ||--o{ feriado : "tem"
    
    estados {
        INTEGER codigo_uf "Código IBGE"
        VARCHAR(2) uf PK "Sigla UF"
        VARCHAR(100) nome "Nome completo"
    }
    
    municipios {
        INTEGER codigo_ibge PK "Código IBGE"
        VARCHAR(100) nome "Nome"
        VARCHAR(2) uf FK "Sigla UF"
    }
    
    feriado {
        VARCHAR(32) id PK "ID único"
        VARCHAR(10) data "Data DD/MM/YYYY"
        VARCHAR(255) nome "Nome"
        VARCHAR(50) tipo "NACIONAL/ESTADUAL/MUNICIPAL/FACULTATIVO"
        VARCHAR(2) uf FK "Sigla UF"
        INTEGER codigo_ibge FK "Código IBGE município"
    }
```

### Detalhes das Tabelas

#### 1. Tabela `estados` (UFs)

Contém os 27 estados brasileiros (incluindo DF).

**Colunas:**
*   `codigo_uf` (PK): Código oficial do IBGE (ex: 11 para Rondônia).
*   `uf`: Sigla da Unidade Federativa.
*   `nome`: Nome completo.
*   `regiao`: Região geopolítica (Norte, Nordeste, etc).
*   `latitude` / `longitude`: Coordenadas do centróide ou capital.

**Exemplo de Objeto (JSON):**
```json
{
  "codigo_uf": 11,
  "uf": "RO",
  "nome": "Rondônia",
  "latitude": -10.83,
  "longitude": -63.34,
  "regiao": "Norte"
}
```

#### 2. Tabela `municipios`

Contém todos os 5.570 municípios brasileiros, vinculados aos estados.

**Colunas:**
*   `codigo_ibge` (PK): Código de 7 dígitos do IBGE.
*   `nome`: Nome do município.
*   `codigo_uf`: Referência ao estado.
*   `capital`: Booleano indicando se é capital.
*   `siafi_id`: Código usado em sistemas federais (SIAFI).
*   `ddd`: Código de Discagem Direta a Distância.
*   `fuso_horario`: Timezone IANA (ex: `America/Porto_Velho`).

**Exemplo de Objeto (JSON):**
```json
{
  "codigo_ibge": 1100015,
  "nome": "Alta Floresta D'Oeste",
  "latitude": -11.9283,
  "longitude": -61.9953,
  "capital": false,
  "codigo_uf": 11,
  "siafi_id": "0033",
  "ddd": 69,
  "fuso_horario": "America/Porto_Velho"
}
```

#### 3. Tabela `feriado`

Registra os feriados e pontos facultativos.

**Colunas:**
*   `id`: Identificador único (UUID ou string).
*   `data`: Data no formato `YYYY-MM-DD` ou `DD/MM/YYYY` (verifique formato de saída).
*   `nome`: Nome descritivo.
*   `tipo`: Categoria (`NACIONAL`, `ESTADUAL`, `MUNICIPAL`, `FACULTATIVO`).
*   `descricao`: Detalhes históricos ou legais.
*   `uf`: Preenchido se for feriado estadual.
*   `codigo_ibge`: Preenchido se for feriado municipal.

---

## Tipos de Feriados

O sistema classifica os eventos em quatro categorias distintas. É importante diferenciar feriados obrigatórios de pontos facultativos para correta aplicação em regras de negócio.

### 1. Nacional 🇧🇷
Feriados oficiais previstos em lei federal, válidos para **todo o território brasileiro**.
*   **Exemplos:** Confraternização Universal (01/01), Dia do Trabalho (01/05), Natal (25/12).
*   **Impacto:** Folga obrigatória para todos os trabalhadores (CLT), com exceções para serviços essenciais.

### 2. Estadual 🏛️
Feriados decretados por lei estadual. Válidos apenas dentro dos limites do estado específico.
*   **Exemplos:** Revolução Constitucionalista (SP - 09/07), Dia da Consciência Negra (em estados onde foi adotado antes da lei nacional).
*   **Impacto:** Folga obrigatória dentro do estado.

### 3. Municipal 🏙️
Feriados de âmbito local, decretados pela prefeitura ou câmara municipal. Normalmente limitados a 4 datas por ano (incluindo a Sexta-feira Santa).
*   **Exemplos:** Aniversário da Cidade, Padroeiro do Município.
*   **Impacto:** Folga obrigatória apenas no município.

### 4. Facultativo ⚠️
Datas comemorativas onde a liberação do trabalho **não é obrigatória** por lei para a iniciativa privada. A folga depende de:
*   Decreto governamental (para servidores públicos).
*   Acordo Coletivo de Trabalho.
*   Decisão liberal da empresa.
*   **Exemplos Comuns:** Carnaval (muitas vezes é facultativo, não feriado), Quarta-feira de Cinzas (até as 14h), Dia do Servidor Público (28/10), Corpus Christi (em cidades onde não é feriado municipal).

---

## Como Usar

Os dados estão organizados na pasta `dados/` por categoria e ano.

### Importação via SQL

Para usuários de bancos relacionais (PostgreSQL, MySQL, etc.), a ordem de importação é **crítica** para respeitar as chaves estrangeiras.

```sql
-- 1. Dados de Localização (OBRIGATÓRIOS)
\i dados/localizacao/estados/estados.sql
\i dados/localizacao/municipios/municipios.sql

-- 2. Dados de Feriados (Exemplo: 2024)
\i dados/feriados/nacional/sql/2024.sql
\i dados/feriados/estadual/sql/2024.sql
\i dados/feriados/municipal/sql/2024.sql
\i dados/feriados/facultativo/sql/2024.sql
```

### Uso com JSON/Python

Ideal para APIs ou scripts de automação.

```python
import json

# Carregar municípios
with open('dados/localizacao/municipios/municipios.json', 'r', encoding='utf-8') as f:
    municipios = json.load(f)

# Carregar feriados
with open('dados/feriados/nacional/json/2024.json', 'r', encoding='utf-8') as f:
    feriados = json.load(f)

for feriado in feriados:
    print(f"{feriado['data']} - {feriado['nome']}")
```

### Integração com Pandas/CSV

Útil para análise de dados e ciência de dados.

```python
import pandas as pd

# Ler feriados municipais
df = pd.read_csv('dados/feriados/municipal/csv/2024.csv')
print(df.head())
```

---

## Consultas Úteis

Exemplos de queries SQL comuns para extrair informações do banco:

**Feriados de um Município (ex: São Paulo/SP)**
```sql
SELECT f.data, f.nome, f.descricao
FROM feriado f
WHERE f.codigo_ibge = 3550308
ORDER BY f.data;
```

**Feriados Estaduais (ex: SP)**
```sql
SELECT f.data, f.nome, f.tipo
FROM feriado f
WHERE f.uf = 'SP' AND f.tipo = 'ESTADUAL'
ORDER BY f.data;
```

---

## Contribuição

Contribuições são muito bem-vindas! O projeto cresce com a ajuda da comunidade.

**Como Contribuir:**

1.  **Discuta primeiro:** Antes de fazer alterações grandes, abra uma [Issue](https://github.com/joaopbini/feriados-brasil/issues) para discutir sua proposta.
2.  **Fork e Pull Request:**
    *   Faça um fork do projeto.
    *   Crie uma branch para sua feature (`git checkout -b feature/minha-melhoria`).
    *   Commit suas alterações.
    *   Envie para o seu fork e abra um Pull Request.
3.  **Revisão:** Aguarde o aceite de um ou mais mantenedores.

Consulte o arquivo [CONTRIBUTING.md](https://github.com/joaopbini/feriados-brasil/blob/master/CONTRIBUTING.md) para diretrizes completas.

---

## Licença

Este projeto está licenciado sob a **Licença MIT**.

Copyright (c) 2019 João Felipe Pizzolotto Bini.

Veja o arquivo [LICENSE](https://github.com/joaopbini/feriados-brasil/blob/master/LICENSE) para mais detalhes.
