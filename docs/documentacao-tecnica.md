# Documentação Técnica — ERP Lety Studio 3D v1.4.4

## Sumário
1. [Arquitetura](#1-arquitetura)
2. [Estrutura de Diretórios](#2-estrutura-de-diretórios)
3. [Banco de Dados](#3-banco-de-dados)
4. [Camada de Dados (Repository)](#4-camada-de-dados-repository)
5. [Camada de Cálculos (orcamento.py)](#5-camada-de-cálculos-orcamentopy)
6. [Camada de Apresentação (Telas)](#6-camada-de-apresentação-telas)
7. [Navegação](#7-navegação)
8. [Widgets e Utilitários](#8-widgets-e-utilitários)
9. [Configurações (config.json)](#9-configurações-configjson)
10. [PDF (gerar_pdf_orcamento.py)](#10-pdf-gerar_pdf_orcamentopy)
11. [Build e Instalação](#11-build-e-instalação)
12. [Versionamento](#12-versionamento)

---

## 1. Arquitetura

### Stack
- **Linguagem:** Python 3.14
- **UI:** PySide6 (Qt for Python)
- **Banco:** SQLite 3 (via `sqlite3` nativo) ou PostgreSQL (via `psycopg2` na versão Cloud)
- **Build:** PyInstaller 6.20 → Inno Setup 6.7
- **Testes:** pytest 9.0 (103 testes)

### Conexão SQLite — Local (`conexao.py`)
```python
def conectar():
    conn = sqlite3.connect(str(CAMINHO_BANCO), timeout=5)
    conn.execute("PRAGMA journal_mode=WAL")
    return conn
```
- `timeout=5`: aguarda até 5s se o banco estiver ocupado (evita "database is locked")
- `PRAGMA journal_mode=WAL`: Write-Ahead Log — permite leitura concorrente durante escritas

### Conexão PostgreSQL — Cloud (`conexao.py`)
```python
def _get_pool():
    import psycopg2
    from psycopg2 import pool
    url = os.environ.get("DATABASE_URL")
    if url:
        _pool = pool.SimpleConnectionPool(2, 5, url)
    return _pool

class _PooledConnection:
    def close(self):
        self._pool.putconn(self._conn)

def conectar():
    p = _get_pool()
    conn = p.getconn()
    return _PooledConnection(conn, p)
```
- `SimpleConnectionPool(2, 5)`: mantém 2-5 conexões reutilizáveis
- `_PooledConnection`: wrapper que delega atributos para conexão real mas retorna ao pool no `close()`
- `.env` carregado ao lado do exe (`sys.executable.parent` se frozen)
- Lazy import `psycopg2` — não quebra se não instalado

### Padrão Arquitetural
**3 camadas:** Apresentação → Lógica → Dados

```
main.py (entry point)
  │
  ├── navbar.py (navegação — 3 classes)
  │
  ├── telas/ (12 telas, cada uma herda QWidget)
  │   ├── tela_dashboard.py       (8 cards)
  │   ├── tela_clientes.py        (CRUD completo)
  │   ├── tela_materiais.py       (CRUD + estoque)
  │   ├── tela_impressoras.py     (CRUD)
  │   ├── tela_composicao_padrao.py (itens + parâmetros)
  │   ├── tela_orcamentos.py      (~2220 linhas, a mais complexa)
  │   ├── tela_pedidos.py         (aprovação/cancelamento)
  │   ├── tela_producao.py        (status production)
  │   ├── tela_estoque.py         (venda direta)
  │   ├── tela_financeiro.py      (3 abas)
  │   ├── tela_relatorios.py      (2 abas)
  │   └── tela_configuracoes.py   (5 páginas, ~970 linhas)
  │
  ├── banco/ (camada de dados)
  │   ├── conexao.py              (conexão SQLite)
  │   └── repository.py           (~1480 linhas, ~80 funções)
  │
  ├── utils/ (lógica de negócio)
  │   ├── orcamento.py            (fórmulas de cálculo)
  │   ├── formatadores.py         (moeda, ID, tempo)
  │   ├── validadores.py          (float, inteiro, vazio)
  │   ├── widgets.py              (transições, máscaras, 50%)
  │   └── gerar_pdf_orcamento.py  (ReportLab PDF)
  │
  └── config_manager.py           (config.json em DATA_DIR)
```

---

## 2. Estrutura de Diretórios

```
ERP_LetyStudio_3d/
├── Python/
│   ├── main.py                   # Entry point, JanelaPrincipal
│   ├── version.py                # __version__, __release_date__
│   ├── navbar.py                 # 3 classes de navbar (~324 linhas)
│   ├── config_manager.py         # get/set/del_config (~75 linhas)
│   ├── ERP_LetyStudio3D.spec     # Spec PyInstaller (com icon)
│   ├── assets/
│   │   └── logo.png              # Logo padrão da empresa
│   ├── resources/
│   │   └── app.ico               # Ícone do .exe e janela
│   ├── banco/
│   │   ├── __init__.py
│   │   ├── conexao.py            # Conexão SQLite (WAL, timeout=5)
│   │   └── repository.py         # ~80 funções SQL
│   ├── telas/
│   │   ├── __init__.py
│   │   ├── tela_dashboard.py
│   │   ├── tela_clientes.py
│   │   ├── tela_materiais.py
│   │   ├── tela_impressoras.py
│   │   ├── tela_composicao_padrao.py
│   │   ├── tela_orcamentos.py
│   │   ├── tela_pedidos.py
│   │   ├── tela_producao.py
│   │   ├── tela_estoque.py           # NOVO v1.4.0
│   │   ├── tela_financeiro.py
│   │   ├── tela_relatorios.py
│   │   └── tela_configuracoes.py
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── orcamento.py             # 17 funções de cálculo
│   │   ├── formatadores.py          # 6 funções
│   │   ├── validadores.py           # 5 funções
│   │   ├── widgets.py               # transições, máscaras, 50%
│   │   ├── import_materiais.py      # CSV/xlsx import (~225 linhas)
│   │   ├── modelo_materiais.csv     # Modelo CSV (obsoleto)
│   │   └── modelo_materiais.xlsx    # Modelo Excel para importação
│   │   └── gerar_pdf_orcamento.py   # ReportLab (A4)
│   └── tests/
│       ├── __init__.py
│       ├── test_orcamento.py        # Testes de cálculo
│       └── test_repository.py       # Testes de banco
├── docs/
│   ├── manual-funcional-e2e.md
│   └── documentacao-tecnica.md
├── BancoDados/                      # (gitignored)
├── installer/                       # Build output (gitignored)
├── build/                           # PyInstaller temp (gitignored)
├── build_cloud/                     # Cloud PyInstaller temp
├── setup.iss                        # Inno Setup Local
├── build.ps1                        # Build script automatizado
├── sync_to_cloud.ps1               # Sync público → Cloud
├── AGENTS.md
├── CLAUDE.md
└── .gitignore
```

---

## 3. Banco de Dados

### 3.1 Schema Completo

Todas as tabelas usam `INTEGER PRIMARY KEY AUTOINCREMENT` (SQLite) e `TIMESTAMP DEFAULT CURRENT_TIMESTAMP` para datas automáticas.

#### clientes (8 colunas)
```sql
id              INTEGER PRIMARY KEY AUTOINCREMENT
nome            TEXT NOT NULL
telefone        TEXT
email           TEXT
cpf_cnpj        TEXT
endereco        TEXT
observacoes     TEXT
data_cadastro   TEXT DEFAULT (datetime('now','localtime'))
```

#### materiais (14 colunas)
```sql
id              INTEGER PRIMARY KEY AUTOINCREMENT
nome            TEXT NOT NULL
tipo            TEXT
cor             TEXT
unidade         TEXT DEFAULT 'kg'
custo_unitario  REAL NOT NULL
estoque         REAL DEFAULT 0
fornecedor      TEXT
observacoes     TEXT
ativo           INTEGER DEFAULT 1
classificacao   TEXT DEFAULT ''
valor           REAL DEFAULT 0.0
quantidade      REAL DEFAULT 1.0
observacao      TEXT DEFAULT ''
```

#### impressoras (10 colunas)
```sql
id                  INTEGER PRIMARY KEY AUTOINCREMENT
nome                TEXT NOT NULL
modelo              TEXT
consumo_watts       REAL
custo_hora          REAL
velocidade_media    REAL
ativa               INTEGER DEFAULT 1
valor_impressora    REAL
vida_util_horas     REAL
valor_kwh           REAL
```

#### orcamentos (15 colunas)
```sql
id                  INTEGER PRIMARY KEY AUTOINCREMENT
numero_orcamento    TEXT UNIQUE
cliente_id          INTEGER NOT NULL REFERENCES clientes(id)
status              TEXT DEFAULT 'PENDENTE'
valor_bruto         REAL DEFAULT 0
desconto_valor      REAL DEFAULT 0
desconto_percentual REAL DEFAULT 0
valor_final         REAL DEFAULT 0
prazo_entrega       DATE
observacoes         TEXT
data_criacao        TEXT DEFAULT (datetime('now','localtime'))
data_aprovacao      TEXT
produto             TEXT DEFAULT ''
link_produto        TEXT DEFAULT ''
custo_interno       INTEGER DEFAULT 0     -- v1.4.0
```

#### orcamento_produtos (12 colunas)
```sql
id                  INTEGER PRIMARY KEY AUTOINCREMENT
orcamento_id        INTEGER NOT NULL REFERENCES orcamentos(id) ON DELETE CASCADE
nome                TEXT NOT NULL DEFAULT ''
link_produto        TEXT DEFAULT ''
status              TEXT DEFAULT 'Pendente'
valor_unitario      REAL DEFAULT 0
valor_total         REAL DEFAULT 0
prazo_entrega       DATE
desconto_valor      REAL DEFAULT 0        -- v1.3.3
desconto_percentual REAL DEFAULT 0        -- v1.3.3
valor_final         REAL DEFAULT 0        -- v1.3.3
quantidade          INTEGER DEFAULT 1     -- v1.4.4
```

#### orcamento_itens (16 colunas)
```sql
id                  INTEGER PRIMARY KEY AUTOINCREMENT
orcamento_id        INTEGER NOT NULL REFERENCES orcamentos(id) ON DELETE CASCADE
descricao           TEXT NOT NULL
quantidade          INTEGER DEFAULT 1
peso_gramas         REAL DEFAULT 0
tempo_minutos       INTEGER DEFAULT 0
material_id         INTEGER REFERENCES materiais(id)
impressora_id       INTEGER REFERENCES impressoras(id)
custo_material      REAL DEFAULT 0
custo_energia       REAL DEFAULT 0
custo_mao_obra      REAL DEFAULT 0
margem_lucro        REAL DEFAULT 0
valor_unitario      REAL DEFAULT 0
valor_total         REAL DEFAULT 0
observacoes         TEXT
produto_id          INTEGER DEFAULT NULL REFERENCES orcamento_produtos(id)
```

#### producao (8 colunas)
```sql
id                  INTEGER PRIMARY KEY AUTOINCREMENT
orcamento_id        INTEGER NOT NULL REFERENCES orcamentos(id)
status              TEXT DEFAULT 'AGUARDANDO'
data_inicio         TEXT
data_finalizacao    TEXT
previsao_entrega    DATE
observacoes         TEXT
produto_id          INTEGER DEFAULT NULL REFERENCES orcamento_produtos(id)
```

#### composicao_padrao (8 colunas)
```sql
id                  INTEGER PRIMARY KEY AUTOINCREMENT
descricao           TEXT NOT NULL
quantidade          REAL DEFAULT 1
peso_gramas         REAL DEFAULT 0
tempo_minutos       REAL DEFAULT 0
custo_unitario      REAL DEFAULT 0
observacoes         TEXT
ativo               INTEGER DEFAULT 1
```

#### parametros_padrao (8 colunas, id fixo = 1)
```sql
id                  INTEGER PRIMARY KEY CHECK (id = 1)
taxa_falha          REAL DEFAULT 0.02
taxa_manutencao     REAL DEFAULT 0.01
taxa_acabamento     REAL DEFAULT 0.05
custo_modelagem     REAL DEFAULT 0.0
valor_kwh           REAL DEFAULT 0.75
horas_dia           REAL DEFAULT 8
dias_mes            REAL DEFAULT 20
meses_retorno       REAL DEFAULT 12
```

#### contas_receber (10 colunas)
```sql
id                  INTEGER PRIMARY KEY AUTOINCREMENT
orcamento_id        INTEGER REFERENCES orcamentos(id)   -- NULL p/ vendas diretas
descricao           TEXT NOT NULL
valor               REAL NOT NULL
data_vencimento     DATE
data_pagamento      TEXT
status              TEXT DEFAULT 'Pendente'
observacoes         TEXT
cliente_nome        TEXT DEFAULT ''        -- v1.4.0: nome p/ vendas sem orçamento
```

#### contas_pagar (8 colunas)
```sql
id                  INTEGER PRIMARY KEY AUTOINCREMENT
descricao           TEXT NOT NULL
valor               REAL NOT NULL
data_vencimento     DATE
data_pagamento      TEXT
categoria           TEXT
status              TEXT DEFAULT 'A Pagar'
observacoes         TEXT
```

#### estoque (9 colunas, NOVO v1.4.0)
```sql
id                  INTEGER PRIMARY KEY AUTOINCREMENT
produto_nome        TEXT NOT NULL
quantidade          INTEGER DEFAULT 1
custo_unitario      REAL DEFAULT 0
valor_venda         REAL
data_entrada        TEXT DEFAULT CURRENT_TIMESTAMP
producao_id         INTEGER REFERENCES producao(id)
orcamento_id        INTEGER REFERENCES orcamentos(id)
status              TEXT DEFAULT 'disponivel'
```

#### Tabelas de Referência (7 tabelas, estrutura idêntica)
```sql
id                  INTEGER PRIMARY KEY AUTOINCREMENT
nome                TEXT NOT NULL UNIQUE
ativo               INTEGER DEFAULT 1
```
Tabelas: `ref_tipos_material`, `ref_classificacoes`, `ref_unidades`, `ref_categorias_despesa`, `ref_status_orcamento`, `ref_status_producao`, `ref_status_financeiro`.

### 3.2 Migrações

```python
_MIGRATIONS = [
    # v1.2.0: multi-produto
    "ALTER TABLE orcamentos ADD COLUMN produto TEXT DEFAULT ''",
    "ALTER TABLE orcamentos ADD COLUMN link_produto TEXT DEFAULT ''",
    "ALTER TABLE orcamento_itens ADD COLUMN produto_id INTEGER DEFAULT NULL",
    "ALTER TABLE producao ADD COLUMN produto_id INTEGER DEFAULT NULL",
    # v1.3.3: desconto por produto
    "ALTER TABLE orcamento_produtos ADD COLUMN desconto_valor REAL DEFAULT 0",
    "ALTER TABLE orcamento_produtos ADD COLUMN desconto_percentual REAL DEFAULT 0",
    "ALTER TABLE orcamento_produtos ADD COLUMN valor_final REAL DEFAULT 0",
    # v1.4.4
    "ALTER TABLE orcamento_produtos ADD COLUMN quantidade INTEGER DEFAULT 1",
    # v1.4.0
    "ALTER TABLE orcamentos ADD COLUMN custo_interno INTEGER DEFAULT 0",
    "ALTER TABLE estoque ADD COLUMN orcamento_id INTEGER DEFAULT NULL",
    "ALTER TABLE contas_receber ADD COLUMN cliente_nome TEXT DEFAULT ''",
    # v1.4.1
    "ALTER TABLE orcamentos ADD COLUMN status TEXT DEFAULT 'Aguardando Aprovação'",
    "ALTER TABLE orcamento_produtos ADD COLUMN status TEXT DEFAULT 'Aguardando Aprovação'",
]

# v1.4.2: 9 índices (CREATE INDEX IF NOT EXISTS)
_INDEX_STATEMENTS = [
    "CREATE INDEX IF NOT EXISTS idx_orcamentos_cliente_id ON orcamentos(cliente_id)",
    "CREATE INDEX IF NOT EXISTS idx_orcamento_itens_orcamento_id ON orcamento_itens(orcamento_id)",
    "CREATE INDEX IF NOT EXISTS idx_orcamento_itens_material_id ON orcamento_itens(material_id)",
    "CREATE INDEX IF NOT EXISTS idx_orcamento_itens_impressora_id ON orcamento_itens(impressora_id)",
    "CREATE INDEX IF NOT EXISTS idx_orcamento_produtos_orcamento_id ON orcamento_produtos(orcamento_id)",
    "CREATE INDEX IF NOT EXISTS idx_producao_orcamento_id ON producao(orcamento_id)",
    "CREATE INDEX IF NOT EXISTS idx_contas_receber_orcamento_id ON contas_receber(orcamento_id)",
    "CREATE INDEX IF NOT EXISTS idx_contas_receber_status ON contas_receber(status)",
    "CREATE INDEX IF NOT EXISTS idx_contas_pagar_status ON contas_pagar(status)",
]
```

### 3.3 Migração Especial: contas_receber nullable

`_migrar_contas_receber_nullable()` torna `orcamento_id` nullable em bancos existentes:
1. Testa INSERT com NULL → se falhar (NOT NULL), recria a tabela
2. Cria `contas_receber_new` com schema correto
3. Copia dados, DROP + RENAME
4. Usa **única conexão** para todo o processo (evita "database is locked")

### 3.4 Migração Especial v1.4.1: cliente_id nullable (PostgreSQL `_migrar_cliente_id_nullable()`)

Remove `NOT NULL` de `orcamentos.cliente_id` para permitir `delete_cliente_master()`:
- **SQLite:** usou `PRAGMA writable_schema` direto no sys_table
- **PostgreSQL:** `ALTER TABLE orcamentos ALTER COLUMN cliente_id DROP NOT NULL`

---

## 4. Camada de Dados (Repository)

**Arquivo:** `Python/banco/repository.py` (~1761 linhas, ~95 funções)

### Padrões de Acesso

```python
def _fetchall(query, params=()):     # → lista de tuplas
def _fetchone(query, params=()):     # → tupla única ou None
def _execute(query, params=()):      # → lastrowid (conn.commit automático)
```
Cada função abre **nova conexão** (via `conectar()`), executa, commita, fecha.
**Cloud:** `conexao.close()` retorna a conexão ao pool via `_PooledConnection`. A conexão não é fisicamente fechada, apenas devolvida ao `SimpleConnectionPool`.

### Funções por Entidade

| Entidade | Funções | Total |
|----------|---------|-------|
| **Clientes** | `get`, `insert`, `update`, `delete`, `get_orcamentos_por_cliente`, `delete_cliente_master` | 6 |
| **Materiais** | `get`, `get_by_id`, `insert`, `update`, `delete`, `update_estoque`, `get_fornecedores` (distinct), `get_tipos_material` (distinct), `get_classificacoes` (distinct), `get_itens_por_material`, `delete_material_master` | 11 |
| **Impressoras** | `get`, `insert`, `update`, `delete`, `get_itens_por_impressora`, `delete_impressora_master` | 6 |
| **Orçamentos** | `get` (15 cols, incl. custo_interno), `get_max_id`, `insert` (12 params), `update` (12 params), `update_status`, `delete` (cascade manual), `update_orcamento_cascata` | 7 |
| **Orçamento Itens** | `get_by_orcamento` (16 cols), `get_por_produto` (16 cols), `insert` (produto_id opcional), `delete_by_orcamento` (filtro por produto_id) | 4 |
| **Orçamento Produtos** | `get_by_orcamento` (11 cols), `insert` (8 params), `update` (parcial), `update_status`, `update_status_by_orcamento`, `delete` | 6 |
| **Produção** | `get_all`, `get_detalhadas` (14 cols), `get_by_orcamento`, `get_by_produto`, `insert` (produto_id opcional), `update` (parcial) | 6 |
| **Estoque** (novo) | `get` (9 cols, WHERE status='disponivel'), `get_by_id`, `insert` (6 params), `vender_do_estoque` (UPDATE status), `add_producao_to_estoque` (auto-insert) | 5 |
| **Composição** | `get`, `insert`, `update`, `delete` | 4 |
| **Parâmetros** | `get`, `save` | 2 |
| **Contas Receber** | `get` (10 cols, COALESCE cliente_nome), `insert` (6 params incl. cliente_nome), `update`, `update_status`, `receber`, `estornar`, `delete`, `cancelar_por_orcamento` | 8 |
| **Contas Pagar** | `get` (8 cols, CASE Vencido), `insert`, `update`, `update_status`, `pagar`, `estornar`, `delete` | 7 |
| **Reference** | `get_ref`, `get_ref_items`, `add_ref_item`, `update_ref_item`, `toggle_ref_item` | 5 |
| **Conveniência (ref)** | `get_tipos_material`, `get_classificacoes`, `get_unidades`, `get_categorias_despesa`, `get_status_orcamento`, `get_status_producao`, `get_status_financeiro` | 7 |

### Funções-Chave Modificadas na v1.4.0

#### `get_contas_receber()` — COALESCE cliente_nome
```sql
SELECT cr.id, cr.orcamento_id, o.numero_orcamento,
       COALESCE(c.nome, cr.cliente_nome) AS cliente_nome,
       cr.descricao, cr.valor, cr.data_vencimento, cr.data_pagamento,
       CASE WHEN cr.status = 'Pendente' AND cr.data_vencimento < date('now')
            THEN 'Vencido' ELSE cr.status END AS status,
       cr.observacoes
FROM contas_receber cr
LEFT JOIN orcamentos o ON o.id = cr.orcamento_id
LEFT JOIN clientes c ON c.id = o.cliente_id
ORDER BY cr.data_vencimento ASC, cr.id DESC
```

#### `insert_conta_receber()` — novo parâmetro cliente_nome
```python
def insert_conta_receber(orcamento_id, descricao, valor, data_vencimento,
                         observacoes="", cliente_nome=""):
```

#### `add_producao_to_estoque()` — auto-insert no estoque
```python
def add_producao_to_estoque(producao_id):
    # SELECT p.orcamento_id, o.custo_interno, COALESCE(op.nome, o.produto), o.valor_bruto
    # FROM producao p JOIN orcamentos o ON o.id = p.orcamento_id
    # LEFT JOIN orcamento_produtos op ON op.id = p.produto_id
    # WHERE p.id = ?
    if not row or row[1] != 1:  # só insere se custo_interno == 1
        return None
    return insert_estoque(row[2], 1, row[3], None, producao_id, row[0])
    #                       nome    qtd  custo      valor   prod_id   orc_id
```

### Funções e Melhorias na v1.4.2

#### `get_all_orcamento_produtos()`
```python
def get_all_orcamento_produtos():
    return _fetchall("""
        SELECT id, orcamento_id, nome, link_produto, status,
               valor_unitario, valor_total, prazo_entrega
        FROM orcamento_produtos
    """)
```
Carrega todos os produtos de todos os orçamentos em batch. Usado em `carregar_orcamentos()` para eliminar N+1.

#### `get_all_producao()` — nova coluna `produto_id`
```sql
SELECT id, orcamento_id, status, data_inicio, data_finalizacao,
       previsao_entrega, observacoes, produto_id
FROM producao
ORDER BY ...
```
`produto_id` no índice 7 (backward compatible). Usado em `carregar_pedidos()` para batch load.

#### Índices de Banco (9 índices)
```sql
CREATE INDEX IF NOT EXISTS idx_orcamentos_cliente_id ON orcamentos(cliente_id);
CREATE INDEX IF NOT EXISTS idx_orcamento_itens_orcamento_id ON orcamento_itens(orcamento_id);
CREATE INDEX IF NOT EXISTS idx_orcamento_itens_material_id ON orcamento_itens(material_id);
CREATE INDEX IF NOT EXISTS idx_orcamento_itens_impressora_id ON orcamento_itens(impressora_id);
CREATE INDEX IF NOT EXISTS idx_orcamento_produtos_orcamento_id ON orcamento_produtos(orcamento_id);
CREATE INDEX IF NOT EXISTS idx_producao_orcamento_id ON producao(orcamento_id);
CREATE INDEX IF NOT EXISTS idx_contas_receber_orcamento_id ON contas_receber(orcamento_id);
CREATE INDEX IF NOT EXISTS idx_contas_receber_status ON contas_receber(status);
CREATE INDEX IF NOT EXISTS idx_contas_pagar_status ON contas_pagar(status);
```

#### Paginação (limit/offset)
```python
def get_clientes(limit=None, offset=0):
    sql = "SELECT ... FROM clientes ORDER BY ..."
    if limit is not None:
        sql += " LIMIT ? OFFSET ?"
        params = (limit, offset)
    return _fetchall(sql, params)
```
Aplicado em: `get_clientes()`, `get_materiais()`, `get_orcamentos()`, `get_producoes_detalhadas()`.

#### `insert_orcamento()` — parâmetro `custo_interno`
```python
def insert_orcamento(..., custo_interno=0):
```
Já existente na v1.4.0, mantido para compatibilidade.

### Funções-Chave Modificadas na v1.4.1

#### `delete_orcamento()` — cascade manual com transação atômica
```python
def delete_orcamento(orcamento_id):
    conn = conectar()
    cursor = conn.cursor()
    cursor.execute("BEGIN")
    cursor.execute("DELETE FROM contas_receber WHERE orcamento_id = ?", (orcamento_id,))
    cursor.execute("DELETE FROM contas_pagar WHERE orcamento_id = ?", (orcamento_id,))
    cursor.execute("DELETE FROM producao WHERE orcamento_id = ?", (orcamento_id,))
    cursor.execute("DELETE FROM orcamento_produtos WHERE orcamento_id = ?", (orcamento_id,))
    cursor.execute("DELETE FROM orcamento_itens WHERE orcamento_id = ?", (orcamento_id,))
    cursor.execute("DELETE FROM orcamentos WHERE id = ?", (orcamento_id,))
    conn.commit()
    conn.close()
```
Cascade em 6 tabelas. Usa `BEGIN` manual em vez de autocommit para atomicidade.

#### `update_orcamento_cascata()` — recalcula contas a receber
```python
def update_orcamento_cascata(orcamento_id, novo_valor, forcar=False):
    # Recalcula contas a receber proporcionalmente
    # Se forcar=True, recalcula inclusive contas "Pago"
    # Se forcar=False, só altera contas "Pendente"/"Vencido"
```

#### Validação de exclusão (`get_orcamentos_por_cliente`, `get_itens_por_material`, `get_itens_por_impressora`)
Funções que verificam referências ativas antes de permitir exclusão, usadas nas 3 telas de cadastro para bloquear deleção de registros com filhos.

#### Master delete functions
```python
def delete_cliente_master(cliente_id):
    # UPDATE orcamentos SET cliente_id = NULL WHERE cliente_id = ?
    # DELETE FROM clientes WHERE id = ?

def delete_material_master(material_id):
    # UPDATE orcamento_itens SET material_id = NULL WHERE material_id = ?
    # DELETE FROM materiais WHERE id = ?

def delete_impressora_master(impressora_id):
    # UPDATE orcamento_itens SET impressora_id = NULL WHERE impressora_id = ?
    # DELETE FROM impressoras WHERE id = ?
```
Anulam FKs via `UPDATE SET NULL` antes de deletar. Exigem `cliente_id` nullable (migração v1.4.1).

---

## 5. Camada de Cálculos (orcamento.py)

**Arquivo:** `Python/utils/orcamento.py` (~467 linhas)

### Funções de Cálculo

| Função | Params | Retorno | Fórmula |
|--------|--------|---------|---------|
| `calcular_custo_hora_por_consumo` | consumo_watts, valor_kwh | R$/h | `consumo/1000 * valor_kwh` |
| `calcular_custo_material` | qtd, custo_unit, unidade | R$ × qtd | `custo_unit * qtd` (Kg: ÷1000) |
| `calcular_filamento_total` | rows[{material, peso_g, tempo_min}] | {custo, peso, tempo} | `Σ(material.preco_g × peso_g)` |
| `calcular_total_material` | filamento, embalagem, cola, chaveiro, outros | R$ | soma |
| `calcular_custo_energia` | tempo_min, consumo_w, valor_kwh | R$ | `(consumo/1000) * kwh * (tempo/60)` |
| `calcular_depreciacao` | valor_imp, vida_util_h, tempo_min | R$ | `valor / (vida*60) * tempo` |
| `calcular_custo_falhas` | total_material, taxa | R$ | `total * taxa` |
| `calcular_custo_acabamento` | total_material, taxa | R$ | `total * taxa` |
| `calcular_custo_manutencao` | total_material, taxa | R$ | `total * taxa` |
| `calcular_total_operacional` | modelagem, energia, depreciacao, falhas, acabamento, manutencao | R$ | soma |
| `calcular_total_investimento` | valor_imp, h_dia, d_mes, meses, tempo_min | R$ | `valor / (h_dia*60*d_mes*meses) * tempo` |
| `calcular_custo_producao` | material, operacional, investimento | R$ | soma |
| `calcular_valor_venda` | custo, margem% | R$ | `custo * (1 + margem/100)` |
| `calcular_desconto` | venda, com_desconto | {desconto, perc} | `venda - com_desconto` |
| `calcular_prazo_entrega` | data_inicio, dias_uteis=7 | YYYY-MM-DD | Soma dias úteis (pula sáb/dom) |
| `calcular_orcamento_detalhado` | 14+ params | dict | Pipeline completo |
| `calcular_orcamento` | 13 params (wrapper) | dict | Chama detalhado + composição |

### Funções Utilitárias

**`_parse_tempo(valor)`** (linha 903-916): Aceita múltiplos formatos:
- `"HH:MM"` → horas * 60 + minutos
- `"MM"` (numérico) → minutos
- `"X.YH"` (ex: "1.5h") → horas * 60
- Decimal → minutos

---

## 6. Camada de Apresentação (Telas)

### Mapa Completo

| Tela | Classe | Arquivo | Construtor | Linhas |
|------|--------|---------|------------|--------|
| Dashboard | `TelaDashboard` | `tela_dashboard.py` | `()` | 141 |
| Clientes | `TelaClientes` | `tela_clientes.py` | `(callback=None, fecha_ao_salvar=False)` | 257 |
| Materiais | `TelaMateriais` | `tela_materiais.py` | `()` | 491 |
| Impressoras | `TelaImpressoras` | `tela_impressoras.py` | `()` | 470 |
| Composição | `TelaComposicaoPadrao` | `tela_composicao_padrao.py` | `()` (+ `_ItemDialog` interna) | 338 |
| Orçamentos | `TelaOrcamentos` | `tela_orcamentos.py` | `(read_only=False, voltar_callback=None)` | 2221 |
| Pedidos | `TelaPedidos` | `tela_pedidos.py` | `()` | 440 |
| Produção | `TelaProducao` | `tela_producao.py` | `(abrir_orcamento_callback=None)` | 197 |
| Estoque | `TelaEstoque` | `tela_estoque.py` | `()` | 168 |
| Financeiro | `TelaFinanceiro` | `tela_financeiro.py` | `()` | 598 |
| Relatórios | `TelaRelatorios` | `tela_relatorios.py` | `()` | 216 |
| Config | `TelaConfiguracoes` | `tela_configuracoes.py` | `(on_logo_change=None, on_color_change=None)` | 972 |

#### Telas Vivas (v1.4.2)
`switch_to()` em `main.py` não destrói mais telas ao navegar:
```python
def switch_to(self, key):
    if key != self._tela_atual:
        tela = self._telas.get(key)
        if tela is None:
            tela = self._criar_tela(key)
            self._telas[key] = tela
            self.stacked_widget.addWidget(tela)
        if hasattr(tela, 'refresh_data'):
            tela.refresh_data()
        self.stacked_widget.setCurrentWidget(tela)
```
Todas as 8 telas principais implementam `refresh_data()`. Telas com formulário (TelaOrcamentos) chamam `limpar_campos()` internamente.

### Detalhes da Tela de Orçamentos (a mais complexa)

**Estrutura dos widgets de edição (`_campos_edicao`):**
```python
# Controlados por _set_editable(False) quando status == "Aprovado":
input_produto, input_link_produto,
combo_cliente, combo_impressora,
input_prazo_entrega, input_observacoes,
input_valor_venda_desconto, input_desconto_valor, input_desconto_percentual,
botao_add_produto, botao_rem_produto,
botao_adicionar_material, botao_itens_composicao,
botao_salvar, botao_atualizar,
check_custo_interno
```

**Diálogo de Composição** (inline em `abrir_composicao_orcamento`, ~275 linhas):
- Tabela 7 colunas (Descrição, Qtde, Peso, Tempo, Custo Unit., Subtotal, Obs) — `AllEditTriggers`
- 6 parâmetros desabilitados por padrão (toggle "Habilitar Edição")
- Toggle `checkable` `_btn_habilitar_param` → `_toggle_param_edicao`
- Consolidado com 6 labels + 3 breakdowns HTML monospace
- Botão "Aplicar" salva em `self.composicao_orcamento` e recalcula

**Manipulação de desconto:**
- 3 handlers conectados via `textChanged`: `_on_valor_venda_desconto_changed`, `_on_desconto_valor_changed`, `_on_desconto_percentual_changed`
- Flag `_recalculando_desconto` previne loop infinito entre os 3 campos
- `_obter_base_desconto()`: retorna valor_final do produto atual (single) ou total_produtos (multi)

---

## 7. Navegação

### `navbar.py` — 3 Classes

| Classe | Altura | Largura | Logo max | Características |
|--------|--------|---------|----------|----------------|
| `NavBarSingleRow` | 92px | 100% | 84px | Horizontal, botões compactos |
| `NavBarTwoRow` | 130px | 100% | 120px | 2 linhas, labels de grupo |
| `NavBarSidebar` | 100% | 220px fixa | 210px | Vertical, ícones Unicode, wordWrap |

**GRUPOS** (12 chaves em 5 seções):
```python
[
    ("",             ["dashboard"]),
    ("Cadastros",    ["clientes", "materiais", "impressoras", "composicao"]),
    ("Operacional",  ["orcamentos", "pedidos", "producao", "estoque"]),
    ("Financeiro",   ["financeiro", "relatorios"]),
    ("",             ["configuracoes"]),
]
```

**Highlight:** `update_active(key)` — troca `objectName` dos botões e força `style().unpolish()/polish()`.

**Logo:** `_caminho_logo()` → 1º config `logo_path`, 2º `LOCALAPPDATA/assets/logo.png`, 3º `assets/logo.png` ao lado do exe. Escalado com `scaledToHeight()` e `SmoothTransformation`.

**Título:** `get_config("nav_title_text", "Lety Studio 3D")` com cor opcional `nav_title_color`.

### `main.py` — Roteamento

**`switch_to(key)`:**
1. Se key em `telas_com_ref` + já existir → remove, deleteLater, del
2. Se não existir → cria via `_criar_tela(key)` + addWidget
3. `setCurrentWidget` + `_highlight(key)`

**Telas vivas (v1.4.2+):** Nenhuma tela é recriada — todas são mantidas em cache e têm `refresh_data()` para atualizar dados.

**Read-only mode:** Chave `orcamento_readonly`, sem botão na navbar. `_highlight(None)` desliga todos.

**Reconstrução da navbar:** `_reconstruir_nav()` — remove navbar atual, cria nova baseada em `nav_style`, ajusta altura, aplica cores, reaplica highlight.

**Ícone:** `QIcon('resources/app.ico')` aplicado via `app.setWindowIcon()` + `janela.setWindowIcon()`.

---

## 8. Widgets e Utilitários

**Arquivo:** `Python/utils/widgets.py` (92 linhas)

### Transições de Status (v1.4.0)

```python
TRANSICOES_ORCAMENTO = {
    "Aguardando Aprovação": ["Aprovado", "Cancelado"],
    "Aprovado": ["Cancelado"],
    "Cancelado": [],
}

TRANSICOES_PRODUCAO = {
    "Aguardando": ["Em Produção", "Cancelado"],
    "Em Produção": ["Pausado", "Finalizado"],
    "Pausado": ["Em Produção", "Cancelado"],
    "Finalizado": [],
    "Cancelado": [],
}

TRANSICOES_FINANCEIRO_RECEBER = {
    "Pendente": ["Pago", "Cancelado"],
    "Vencido": ["Pago"],
    "Pago": [],
    "Cancelado": [],
}

TRANSICOES_FINANCEIRO_PAGAR = {
    "A Pagar": ["Pago"],
    "Vencido": ["Pago"],
    "Pago": [],
}
```

**Helper:**
```python
def status_proximos_validos(transicoes, status_atual):
    return transicoes.get(status_atual, [])
```

### Diálogo 50% (v1.4.0)
```python
def perguntar_registrar_50_pct(parent=None):
    # QMessageBox.question: "Deseja registrar recebimento de 50% do valor agora?"
    # Retorna bool
```
Usado em 10 ocorrências nos 4 pontos de aprovação.

### Máscaras

```python
def aplicar_mascara_cpf_cnpj(input_field):
    # One-shot: detecta CPF (≤11) ou CNPJ (>11) e aplica inputMask

def aplicar_mascara_telefone(input_field):
    # Fixa: inputMask = "(00)00000-0000"

def aplicar_mascara_cpf_cnpj_ao_digitar(input_field):
    # Dinâmica: conecta textChanged, troca máscara em tempo real
```

### `utils/formatadores.py` (101 linhas)

| Função | Descrição |
|--------|-----------|
| `converter_tempo_para_minutos(valor)` | Aceita "HH:MM", decimal, "XhYmin" |
| `converter_minutos_para_texto(minutos)` | "2h 30min" |
| `formatar_moeda(valor)` | `float → "R$ 1.234,56"` |
| `formatar_id(valor)` | `int → "#0001"` |
| `formatar_estoque(valor, unidade)` | `"1,500 kg"` conforme unidade |
| `converter_moeda_para_float(valor)` | `"R$ 1.234,56" → 1234.56` |

### `utils/validadores.py` (57 linhas)

| Função | Descrição |
|--------|-----------|
| `_normalizar_numero(valor)` | Remove "R$", espaços, converte vírgula |
| `validar_float(valor)` | True se convertível para float |
| `validar_inteiro(valor)` | True se convertível para int |
| `validar_numero(valor)` | Alias de `validar_float` |
| `validar_obrigatorio(valor)` | True se não vazio |
| `campo_vazio(valor)` | True se string vazia após strip |

---

## 9. Configurações (config.json)

**Arquivo:** `{DATA_DIR}/config.json` (DATA_DIR = LOCALAPPDATA se frozen, raiz do projeto se dev)

### Chaves Completas

| Chave | Tipo | Padrão | Função |
|-------|------|--------|--------|
| **Nav / Estilo** | | | |
| `nav_style` | string | `"two_row"` | `single_row`, `two_row`, `sidebar` |
| `nav_title_text` | string | `"Lety Studio 3D"` | Nome fantasia / título |
| `nav_title_color` | string | `""` | Cor CSS do título |
| **Cores Navbar** | | | |
| `nav_bg` | string | `"#0f1724"` | Fundo (aceita `qlineargradient(...)`) |
| `nav_text` | string | `"rgba(255,255,255,0.65)"` | Texto botões |
| `nav_hover_bg` | string | `"rgba(255,255,255,0.08)"` | Fundo hover |
| `nav_hover_text` | string | `"#ffffff"` | Texto hover |
| `nav_active_bg` | string | `"rgba(52,152,219,0.2)"` | Fundo ativo |
| `nav_active_text` | string | `"#5dade2"` | Texto ativo |
| `nav_active_border` | string | `"#3498db"` | Borda sidebar ativa |
| `app_bg` | string | `"#f0f2f5"` | Fundo conteúdo |
| **Empresa** | | | |
| `logo_path` | string | `""` | Caminho do logo |
| `razao_social` | string | `""` | Razão social |
| `cnpj` | string | `""` | CPF/CNPJ |
| `empresa_endereco` | string | `""` | Endereço |
| `empresa_telefone` | string | `""` | Telefone |
| `empresa_email` | string | `""` | E-mail |
| `empresa_website` | string | `""` | Site |
| `usuario_nome` | string | `""` | Responsável |

### API

```python
get_config(key, default=None) → value
set_config(key, value) → None
del_config(key) → None
```

### Editor de Gradiente (DialogGradiente, linhas 804-972)

- Preview 40px em tempo real
- 4 direções (Horizontal, Vertical, Diagonal, Diagonal inversa)
- Stops: cor + slider 0-100% + remover (mínimo 2)
- Gera string: `qlineargradient(x1:0,y1:0,x2:1,y2:0,stop:0 #667eea,stop:1 #764ba2)`

### Temas (11 temas na página 2)

Cada tema define 8 propriedades (7 cores nav + app_bg). Aplicados via `_aplicar_tema()` que seta cada chave no config e dispara `_on_color_change`.

---

## 10. PDF (gerar_pdf_orcamento.py)

**Arquivo:** `Python/utils/gerar_pdf_orcamento.py` (275 linhas)  
**Tecnologia:** ReportLab (`SimpleDocTemplate`, A4)

### Função Principal

```python
def gerar_pdf_orcamento(orcamento, itens, output_path, produtos=None):
```

**Parâmetros:**
- `orcamento` — tupla de 14+ elementos de `get_orcamentos()`
- `itens` — lista de itens (NÃO usado atualmente no PDF)
- `output_path` — caminho de saída
- `produtos` — opcional, lista de `get_orcamento_produtos()` (12 colunas: + `quantidade`)

### Estrutura do PDF

1. **Logo** (se existir): `_find_logo()` busca assets/logo.png em 3 locais
2. **Dados da empresa**: nome_fantasia + razao + cnpj + endereco + tel + email (alinhado à direita)
3. **Separador** (linha horizontal)
4. **Título "Orçamento"** (negrito, 16pt)
5. **Tabela de informações**: Nº, Cliente, Data, **Validade (15 dias)**, Prazo
6. **Tabela de produtos**: Descrição, Qtd (quantidade real), Valor Unitário, Valor Total (4 colunas)
   - Com `produtos`: 1 linha por produto + Total se multi
   - Sem `produtos`: 1 linha com `orcamento.produto`
7. **Desconto** (R$ apenas se >0, vermelho):
   - Se `desc_valor > 0`: exibe `"Desconto: -R$ X.XXX,XX"` (vermelho #e74c3c)
   - Se `desc_valor = 0`: omitido
8. **Valor Final** (verde #27ae60, negrito 11pt)
9. **Observações** (se houver)
10. **Separador**
11. **Footer**: Responsável + empresa + tel + email + website + data de geração

### Cópia Automática
```python
auto_dir = Path.home() / "Downloads" / "Orcamento_LetyStudio3D"
auto_dir.mkdir(parents=True, exist_ok=True)
shutil.copy2(str(output_path), str(auto_dir / Path(output_path).name))
```

### Registro de Fontes
Tenta Arial (`C:/Windows/Fonts/arial.ttf` + `arialbd.ttf`). Se falhar, usa Helvetica.

---

## 11. Build e Instalação

### Pré-requisitos
- Python 3.14 (instalado em `C:\Python314\`)
- PySide6, PyInstaller 6.20, reportlab, PIL
- Inno Setup 6+ em `C:\Users\flavi\AppData\Local\Programs\Inno Setup 6\`

### Python 3.14 Specific
`sys.prefix = CWD` — PyInstaller/pip só funcionam do diretório onde foram instalados.  
PyInstaller está em `C:\Users\flavi\Downloads\ERP_LetyStudio_3d\Lib\site-packages\`.  
Build DEVE ser executado da raiz do projeto público.

### Build Local

```powershell
.\build.ps1
```

**Pipeline:**
1. Lê `__version__` do `Python/version.py`
2. `PyInstaller Python\ERP_LetyStudio3D.spec --clean` → `.exe` em `Python\dist\`
3. `Copy-Item Python\assets Python\dist\assets -Recurse`
4. `ISCC.exe setup.iss` → `installer\LetyStudio3D-Setup-v{version}.exe`

**Spec PyInstaller (v1.4.2):**
```python
a = Analysis(
    ['main.py'],
    pathex=['.'],
    datas=[('resources/app.ico', 'resources')],
    hiddenimports=['PySide6.QtCore', 'PySide6.QtGui', 'PySide6.QtWidgets', 'openpyxl'],
)
exe = EXE(pyz, a.scripts, a.binaries, a.datas, ...)
```
`openpyxl` adicionado para suporte a importação de `.xlsx`. No Cloud, também inclui `psycopg2`.

### Build Cloud

```powershell
$env:PYTHONPATH = "Python"
python -m PyInstaller Python\ERP_LetyStudio3D_Cloud.spec --clean
ISCC.exe setup_cloud.iss
```

Executar PyInstaller do diretório **público** (único local com PyInstaller instalado), apontando para o spec do Cloud.

### Sync Público → Cloud

```powershell
.\sync_to_cloud.ps1 -CloudDir "C:\Users\flavi\Downloads\ERP_LetyStudio3D_Cloud"
```

**Arquivos cloud-only (preservados, não sobrescritos):**
- `Python/banco/conexao.py`
- `Python/banco/repository.py` (PostgreSQL)
- `Python/version.py`
- `.env`
- `setup_cloud.iss`

**Port manual:** `repository.py` do Cloud usa PostgreSQL — novas funções (estoque, cliente_nome, etc.) precisam ser portadas manualmente.

### Inno Setup (setup.iss)

- `AppVersion` lida do `#define MyAppVersion` (atualizar manualmente)
- Instala em `{autopf}\Lety Studio 3D ERP`
- Atalhos: Menu Iniciar + Área de Trabalho (opcional)
- Preserva em atualizações: `BancoDados\*` e `config.json` (`onlyifdoesntexist`)
- Idiomas: Português Brasileiro + Inglês

---

## 12. Versionamento

### Estrutura

```python
# Python/version.py
__version__ = "1.4.4"
__release_date__ = "2026-05-27"
__app_name__ = "Lety Studio 3D ERP"
```

### Fluxo de Release Completo

```bash
# 1. Editar version.py
# 2. Rodar testes
pytest Python/tests/
# 3. Build
.\build.ps1
# 4. Commit + tag + push
git add -A && git commit -m "v1.4.4"
git tag v1.4.4 && git push origin master --tags
# 5. GitHub Release (Local)
gh release create v1.4.4 installer/LetyStudio3D-Setup-v1.4.4.exe \
  --title "v1.4.4" --notes "..."
# 6. Sync Cloud
.\sync_to_cloud.ps1 -CloudDir "C:\caminho\ERP_LetyStudio3D_Cloud"
# 7. Portar repository.py para PostgreSQL
# 8. Build Cloud
# 9. GitHub Release (Cloud)
gh release create v1.4.1 installer/LetyStudio3D-Cloud-Setup-v1.4.1.exe \
  --title "Cloud v1.4.1" --notes "..."
```

### Tags Existentes

| Tag | Data | Destaques |
|-----|------|-----------|
| v1.0.0 | — | Primeira versão instalável |
| v1.0.1–3 | — | Bugfixes (path, readonly DB) |
| v1.1.0 | — | PDF Orçamento + Aba Empresa |
| v1.2.0 | — | Multi-produto + desconto proporcional |
| v1.3.0–3 | — | CI/CD, Status, Per-Product Discount |
| v1.3.4 | 23/05/2026 | Equalização Local/Cloud, Title Case, Ícone, Status Flow |
| v1.4.0 | 24/05/2026 | Estoque, Pagamento 50%, Custo Interno, Cliente_nome, Documentação |
| **v1.4.1** | **24/05/2026** | **Bug fixes v1.4.1 (10 tasks): cascade, validação, impressora_id, NOT NULL cliente_id, master delete, equalização repositórios** |
| **v1.4.2** | **25/05/2026** | **Performance Cloud (connection pool, índices, N+1, telas vivas, paginação) + Carga massiva CSV/xlsx** |
| **v1.4.3** | **27/05/2026** | **Campo Quantidade por Produto (QSpinBox 1-9999, multiplica peso/tempo/valor, PDF 4 colunas)** |
| **v1.4.4** | **28/05/2026** | **Bugfix: Remoção de produto bloqueada (cascade em Aguardando Aprovação), PDF Valor Unitário pós-desconto, Campo Valor Venda c/ Desconto não limpa** |
| **v1.4.5** | **28/05/2026** | **Bugfix: Valor Venda c/ Desconto — auto-preenchimento ao limpar/tabular por campos de desconto vazios; _obter_base_desconto agora calcula fresco × qtd** |
