# Manual Funcional — ERP Lety Studio 3D v1.4.9

## Sumário
1. [Visão Geral](#1-visão-geral)
2. [Dashboard](#2-dashboard)
3. [Cadastros](#3-cadastros)
4. [Operacional](#4-operacional)
5. [Estoque](#5-estoque)
6. [Financeiro](#6-financeiro)
7. [Relatórios](#7-relatórios)
8. [Configurações](#8-configurações)
9. [Cálculos de Orçamento](#9-cálculos-de-orçamento)
10. [Navegação e Aparência](#10-navegação-e-aparência)
11. [Fluxos E2E Completos](#11-fluxos-e2e-completos)

### Novas Funcionalidades (v1.4.9)
- [4.1.1 Resumo de Materiais por Orçamento](#411-resumo-de-materiais-por-orçamento)
- [4.2.1 Seleção por Clique em Pedidos](#421-seleção-por-clique-em-pedidos)
- [4.2.2 Cancelamento Cascade de Pedidos](#422-cancelamento-cascade-de-pedidos)
- [4.3.1 Baixa Automática de Material ao Iniciar Produção](#431-baixa-automática-de-material-ao-iniciar-produção)
- [4.3.2 Rastreamento de Quantidade na Produção](#432-rastreamento-de-quantidade-na-produção)
- [4.3.3 Cancelamento de Produção](#433-cancelamento-de-produção)
- [4.4 Módulo de Compras](#44-módulo-de-compras)
- [3.2.1 Detalhes ao Excluir Material](#321-detalhes-ao-excluir-material)
- [5.1 Custo Médio Ponderado (CMP)](#51-custo-médio-ponderado-cmp)

---

## 1. Visão Geral

ERP para gestão de estúdio de impressão 3D. Gerencia clientes, materiais, impressoras, orçamentos (com cálculo de custo automático), produção, estoque, contas a receber/pagar, fluxo de caixa e relatórios.

**Tecnologia:** Python 3.14 + PySide6 (Qt) + SQLite  
**Padrão arquitetural:** 3 camadas — Apresentação (telas/) → Lógica (utils/) → Dados (banco/)  
**Instalação:** Baixe o Setup.exe (Inno Setup) em https://github.com/flavioolive-code/ERP_LetyStudio_3d/releases  
**Dados:** Banco SQLite em `%LOCALAPPDATA%\Lety Studio 3D ERP\BancoDados\erp_lety_studios.db`  
**Versão atual:** v1.4.9 (14/06/2026)

### Navegação principal

O sistema possui **13 telas** organizadas em 5 grupos na barra de navegação (navbar):

| Grupo | Telas |
|-------|-------|
| (sem grupo) | Dashboard |
| Cadastros | Clientes, Materiais, Impressoras, Composição |
| Operacional | Orçamentos, Pedidos, Produção, **Estoque**, **Compras** |
| Financeiro | Financeiro, Relatórios |
| (sem grupo) | Configurações |

A navbar tem **3 estilos visuais**: Single Row (92px), Two Row (130px) e Sidebar (220px). É configurada em Configurações > Aparência.

---

## 2. Dashboard

**Acesso:** Primeira tela ao abrir o sistema.  
**Layout:** Grid 3×3 com 8 cards de indicadores.

### Cards e seus cálculos

| Card | Ícone | Cor | Fórmula / Fonte |
|------|-------|-----|-----------------|
| **Orçamentos Aguardando** | 📋 | Azul `#3498db` | `COUNT(orcamentos WHERE status = "Aguardando Aprovação")` |
| **Orçamentos Aprovados** | ✅ | Verde `#2ecc71` | `COUNT(orcamentos WHERE status = "Aprovado")` |
| **Produção em Andamento** | ⚙️ | Amarelo `#f39c12` | `COUNT(producao WHERE status = "EM_PRODUCAO")` |
| **Contas a Receber** | 💰 | Verde escuro `#27ae60` | `SUM(contas_receber.valor WHERE status IN ("Pendente","Vencido"))` |
| **Contas a Pagar** | 💸 | Vermelho `#e74c3c` | `SUM(contas_pagar.valor WHERE status IN ("A Pagar","Vencido"))` |
| **Saldo Projetado** | 📊 | Azul escuro `#2c3e50` | `Total Receber - Total Pagar` (verde se ≥0, vermelho se <0) |
| **Faturamento Mensal** | 📅 | Roxo `#9b59b6` | `SUM(contas_receber.valor WHERE status="Pago" AND mês atual)` |
| **Faturamento Total** | 📈 | Roxo escuro `#8e44ad` | `SUM(contas_receber.valor WHERE status="Pago")` (histórico completo) |

**Botão "Atualizar":** Recarrega todos os cards com dados frescos do banco.

---

## 3. Cadastros

### 3.1 Clientes

**Acesso:** Navbar > Cadastros > Clientes (ou via botão "Novo Cliente" nos Orçamentos)  
**Tamanho mínimo:** 600×400

#### Formulário

| Campo | Widget | Detalhes |
|-------|--------|----------|
| **Nome do Cliente** | `QLineEdit` | Obrigatório. Placeholder "Nome do cliente" |
| **Telefone** | `QLineEdit` | Máscara fixa `(00)00000-0000` via `aplicar_mascara_telefone()`. Placeholder "(11)99999-9999" |
| **Email** | `QLineEdit` | Placeholder "Email". Sem validação de formato |
| **Endereço** | `QLineEdit` | Placeholder "Endereço" |
| **CPF / CNPJ** | `QComboBox` + `QLineEdit` | Combo seleciona CPF ou CNPJ → troca a máscara automaticamente:<br>CPF: `000.000.000-00` / CNPJ: `00.000.000/0000-00`.<br>Ao carregar um cliente, detecta automaticamente pelo tamanho do texto (>11 = CNPJ) |
| **Observações** | `QLineEdit` | Placeholder "Observações" |

#### Botões

| Botão | Ação |
|-------|------|
| **Salvar** | Valida nome (obrigatório), chama `insert_cliente()`, limpa campos, recarrega tabela. Se foi aberto via callback (ex: de Orçamentos), executa callback com o ID do novo cliente |
| **Excluir** | Confirma exclusão, chama `delete_cliente()`. Exclusão física (não soft delete) |
| **Carregar** | Lê linha selecionada da tabela, preenche formulário completo. Detecta CPF/CNPJ pelo tamanho |
| **Atualizar** | Valida nome, chama `update_cliente()`, limpa formulário |

#### Tabela

8 colunas: `ID` (formatado #0001), `Nome`, `Telefone`, `Email`, `Endereço`, `CPF/CNPJ`, `Observações`, `Data Cadastro`.

---

### 3.2 Materiais

**Acesso:** Navbar > Cadastros > Materiais (ou via "Adicionar do Estoque" na Composição)  
**Tamanho mínimo:** 850×600

#### Formulário

| Campo | Widget | Detalhes |
|-------|--------|----------|
| **Nome do Material** | `QLineEdit` | **Auto-preenchido** como `"{Tipo} {Cor}"`. Torna-se ReadOnly (fundo cinza) quando preenchido automaticamente |
| **Tipo** | `QComboBox` editável | Populado com `get_tipos_material()` (PLA, PETG, etc). Possui `QCompleter` com busca incremental. Mudar o tipo → atualiza o nome |
| **Cor** | `QLineEdit` | Placeholder "Ex: Preto, Azul". Mudar a cor → atualiza o nome |
| **Classificação** | `QComboBox` editável | Populado com `get_classificacoes()` (Filamento, Cola, Embalagem, Chaveiro, Acabamento, Outros). Com `QCompleter`. Obrigatório |
| **Quantidade** | `QLineEdit` | Dispara `_calcular_custo()` ao digitar |
| **Unidade** | `QComboBox` | Não editável. Itens: `Kg`, `Gr`, `Un`. Default `Kg`. Dispara `_calcular_custo()` |
| **Valor (R$)** | `QLineEdit` | Preço total pago. Dispara `_calcular_custo()` |
| **Custo (automático)** | `QLineEdit` | **ReadOnly** (fundo cinza). Calculado em tempo real:<br>• Kg: `valor / qtd / 1000` → ex: "R$ 0,12/g"<br>• Gr: `valor / qtd` → ex: "R$ 0,50/g"<br>• Un: `valor / qtd` → ex: "R$ 2,50/un" |
| **Fornecedor** | `QComboBox` editável | Populado com `get_fornecedores()` (SELECT DISTINCT). Com `QCompleter` |
| **Observação** | `QLineEdit` | Placeholder "Observações" |
| **Material Ativo** | `QCheckBox` | Marcado por padrão. Salva como 1 ou 0 |

#### Botões CRUD

| Botão | Ação |
|-------|------|
| **Salvar Material** | Valida nome, classificação, quantidade, valor. Calcula custo unitário da mesma forma que o automático. Insere no banco |
| **Carregar Material** | Carrega ID, nome, tipo, cor, classificação da tabela para o formulário (NÃO carrega custo/estoque) |
| **Atualizar Material** | Valida, lê estoque atual do banco, chama `update_material()` |
| **Excluir Material** | Confirma exclusão física |

#### Botões de Estoque do Material

| Botão | Ação |
|-------|------|
| **Receber Material** | Abre dialog de seleção de material + quantidade. Chama `update_estoque(mid, +qtd)` — incrementa o estoque do material |
| **Dar Baixa** | Abre dialog de seleção de material + quantidade. Chama `update_estoque(mid, -qtd)` — decrementa o estoque do material |

**Dialog de Estoque:** Tabela com ID, Nome, Estoque Atual, Classificação. Campo de quantidade. Confirmação atualiza o estoque no banco.

#### Tabela

12 colunas: `ID`, `Nome`, `Tipo`, `Cor`, `Classificação`, `Quantidade`, `Valor (R$)`, `Custo`, `Estoque` (com unidade), `Fornecedor`, `Observação`, `Ativo`.

Duplo clique em qualquer linha carrega o material no formulário.

#### 3.2.1 Detalhes ao Excluir Material

Ao clicar "Excluir Material", o sistema verifica vínculos antes de confirmar:

**Diálogo de confirmação mostra:**
- Lista de **orçamentos vinculados** (número, cliente, status) — orçamentos que usam este material nas linhas de material
- Lista de **produções vinculadas** (ID, status, orçamento) — produções associadas a esses orçamentos
- Mensagem de aviso sobre o impacto da exclusão

**Regra:** Se existirem vínculos, o diálogo exibe a lista completa para que o usuário tome decisão informada. A exclusão continua sendo física (não soft delete).

---

### 3.3 Impressoras

**Acesso:** Navbar > Cadastros > Impressoras  
**Tamanho mínimo:** 700×500

#### Formulário

| Campo | Widget | Detalhes |
|-------|--------|----------|
| **Nome** | `QLineEdit` | Obrigatório |
| **Modelo** | `QLineEdit` | Opcional |
| **Consumo (Watts)** | `QLineEdit` | Opcional. Dispara `_atualizar_custo_hora()` |
| **Custo por hora** | `QLineEdit` | **ReadOnly** (calculado automático). Fórmula: `(consumo / 1000) × valor_kwh` |
| **Velocidade Média** | `QLineEdit` | Opcional |
| **Valor da Impressora** | `QLineEdit` | Obrigatório |
| **Vida Útil (horas)** | `QLineEdit` | Opcional |
| **Valor do kWh** | `QLineEdit` | Obrigatório. Dispara `_atualizar_custo_hora()` |
| **Impressora Ativa** | `QCheckBox` | Marcado por padrão |

**Cálculo automático:** Toda vez que Consumo ou Valor kWh mudam, o Custo por hora é recalculado em tempo real.

#### Botões

| Botão | Ação |
|-------|------|
| **Salvar** | Valida nome, custo_hora, valor_impressora, valor_kwh (obrigatórios). Recalcula custo_hora. Insere |
| **Excluir** | Confirma exclusão |
| **Carregar** | Carrega todas as 9 colunas da tabela para o formulário |
| **Atualizar** | Mesmas validações do Salvar. Chama `update_impressora()` |

#### Tabela

10 colunas: `ID`, `Nome`, `Modelo`, `Watts`, `Custo Hora`, `Velocidade`, `Valor Máquina`, `Vida Útil`, `kWh`, `Ativa`.

---

### 3.4 Composição Padrão

**Acesso:** Navbar > Cadastros > Composição  
**Tamanho mínimo:** 850×650

**Função:** Itens que entram em TODO orçamento (embalagem, cola, etc) + parâmetros padrão de cálculo.

#### Itens da Composição (tabela)

5 colunas: `Descrição`, `Qtde`, `Peso (g)`, `Tempo (min)`, `Custo Unit. (R$)`.

**Botões:**
| Botão | Ação |
|-------|------|
| **Adicionar do Estoque** | Abre dialog com tabela de materiais. Seleciona um → abre `_ItemDialog` preenchido com descrição (Tipo+Cor) e custo. Confirma → insere na composição |
| **Adicionar Manualmente** | Abre `_ItemDialog` vazio para preencher descrição, quantidade, peso, tempo, custo |
| **Editar Item** | Seleciona linha, abre `_ItemDialog` preenchido com dados atuais |
| **Remover Item** | Confirma exclusão do item |

**_ItemDialog (diálogo interno):**
| Campo | Placeholder | Default |
|-------|-------------|---------|
| Descrição | "Ex: EmbalagemPersonalizada" | — |
| Quantidade | — | "1" |
| Peso (g) | — | "0" |
| Tempo (min) | — | "0" |
| Custo Unit. (R$) | — | "0,00" |

#### Parâmetros Padrão

8 campos em formulário. Os primeiros 3 são percentuais (armazenados como decimal, exibidos ×100):

| Parâmetro | Exemplo | Armazenamento |
|-----------|---------|---------------|
| Taxa de Falhas (%) | 2% → salva como `0.02` | `valor_digitado / 100.0` |
| Taxa de Manutenção (%) | 1% → salva como `0.01` | `valor_digitado / 100.0` |
| Taxa de Acabamento (%) | 5% → salva como `0.05` | `valor_digitado / 100.0` |
| Custo de Modelagem (R$) | R$ 0,00 | direto |
| Valor kWh (R$) | R$ 0,75 | direto (obrigatório) |
| Horas Trabalho/Dia | 8h | direto |
| Dias Trabalho/Mês | 20 | direto |
| Meses para Retorno | 12 | direto |

**Botão "Salvar Composição Padrão":** Valida valor_kwh obrigatório. Converte taxas (÷100). Salva no banco.

---

## 4. Operacional

### 4.1 Orçamentos

**Acesso:** Navbar > Operacional > Orçamentos  
**Arquivo:** `tela_orcamentos.py` (2221 linhas) — a tela mais complexa do sistema.  
**Função:** Calcula custo de produção e valor de venda com suporte a múltiplos produtos por orçamento.

#### Atributos de Estado

| Atributo | Descrição |
|----------|-----------|
| `id_orcamento_atual` | ID do orçamento carregado para edição |
| `_status_atual` | Status corrente (default "Aguardando Aprovação") |
| `_produtos` | Dict `{id_temp: {db_id, nome, link, valor_total, quantidade, materiais, composicao, ...}}` |
| `_produto_atual` | ID do produto selecionado na lista |
| `_percentual_lucro` | Margem de lucro (default 100%) |
| `_param_taxa_falha` a `_param_dias_mes` | Parâmetros vindos do diálogo Composição |
| `_recalculando_desconto` | Flag anti-loop nos handlers de desconto |
| `_read_only` | Modo somente leitura (via "Ver Orçamento" da Produção) |

#### Formulário — Todos os Campos

| # | Campo | Widget | ReadOnly? | Detalhes |
|---|-------|--------|-----------|----------|
| 1 | **Número do Orçamento** | `QLineEdit` | **Sim** | Auto-gerado sequencial (#0001) |
| 2 | **Cliente** | `QComboBox` editável | Não | Filtro por texto via `QCompleter`. Botão "Novo Cliente" ao lado abre cadastro |
| 3 | **Produtos** (lista) | `QListWidget` + botões +/− | — | Lista de produtos do orçamento (altura máx 80px) |
| 4 | **Total Produtos** | `QLineEdit` | **Sim** | Soma dos valor_final de todos os produtos |
| 5 | **+ Produtos** (botão) | `QPushButton` | — | Abre dialog expandido com tabela detalhada |
| 6 | **Produto** | `QLineEdit` | Não | Nome do produto atual |
| 7 | **Link Produto** | `QLineEdit` | Não | URL. Vira link clicável (`<a href>`) no modo leitura |
| 8 | **Impressora** | `QComboBox` | Não | Define consumo, valor, vida_util para cálculos |
| 9 | **Quantidade** | `QSpinBox` | Não | Multiplicador do produto (1-9999). Multiplica peso, tempo e valor final |
| 10 | **Material** (linhas) | Combo + Peso + Tempo + Valor/g | Misto | Ver seção "Linhas de Material" abaixo |
| 11 | **Peso Total** | `QLineEdit` | **Sim** | Peso por unidade × quantidade |
| 12 | **Tempo Total** | `QLineEdit` | **Sim** | Tempo por unidade × quantidade |
| 12 | **Valor de Custo** | `QLineEdit` | **Sim** | Custo de produção total |
| 13 | **Total Material** | `QLineEdit` | **Sim** | Custo de materiais (filamento + composição) |
| 14 | **Total Operacional** | `QLineEdit` | **Sim** | Modelagem + Energia + Depreciação + Falhas + Acabamento + Manutenção |
| 15 | **Total Investimento** | `QLineEdit` | **Sim** | Amortização da impressora |
| 16 | **Valor Final** | `QLineEdit` | **Sim** | Valor de venda calculado |
| 17 | **Valor Venda c/ Desconto** | `QLineEdit` | Não | Dispara cálculo de desconto. Se maior que Valor Final → desconto negativo (ágio) |
| 18 | **Desconto (R$)** | `QLineEdit` | Não | Valor do desconto. Atualiza os outros campos |
| 19 | **Desconto (%)** | `QLineEdit` | Não | Percentual calculado sobre a base |
| 20 | **Prazo de Entrega** | `QLineEdit` | Não | Formato YYYY-MM-DD |
| 21 | **Custo Interno** | `QCheckBox` | Não (controlado via `_set_editable`) | Marca orçamento como produção interna. Tooltip: "Orçamento para produção interna — não gera conta a receber". Quando marcado: não pergunta 50%, não cria conta a receber |
| 22 | **Observações** | `QLineEdit` | Não | Texto livre |

#### Linhas de Material (dinâmicas)

Cada linha representa um filamento/material usado. O usuário pode adicionar quantas linhas quiser:

| Coluna | Widget | Detalhe |
|--------|--------|---------|
| Material | `QComboBox` | Materiais filtrados por classificação "Filamento" |
| Peso (g) | `QLineEdit` | Dispara `recalcular()` ao mudar |
| Tempo (min) | `QLineEdit` | Aceita "HH:MM", "MM", decimal, "X.YH". Dispara `recalcular()` |
| Valor/g | `QLineEdit` | **ReadOnly** — preenchido automaticamente ao selecionar material (lê `material[5]` = custo_unitário) |
| Remover | `QPushButton` | Remove a linha (só permite se houver >1 linha) |

**Botões:**
- **Adicionar Material:** insere nova linha em branco
- **Itens da Composição:** abre diálogo avançado de composição

#### Diálogo de Composição do Orçamento

**Acesso:** Botão "Itens da Composição"  
**Tamanho mínimo:** 900×700  
**Título:** "Composição do Orçamento — {numero}"

**Tabela de Itens** (7 colunas, todas editáveis via `AllEditTriggers`):
| Coluna | Detalhe |
|--------|---------|
| Descrição | Texto |
| Qtde | Número |
| Peso (g) | Número |
| Tempo (min/HH:MM) | Aceita HH:MM, decimal |
| Custo Unit. | Número |
| Subtotal | **ReadOnly** (calculado: qtd × custo_unit) |
| Observações | Texto |

Qualquer alteração → recalcula o consolidado automaticamente.

**Botões:** "Adicionar Item" (abre dialog de materiais), "Remover Item" (com confirmação).

**Parâmetros editáveis (DESABILITADOS por padrão):**

Toggle "Habilitar Edição" → libera os 6 campos:

| Parâmetro | Default |
|-----------|---------|
| Falhas % | 2 |
| Manut. % | 1 |
| Acab. % | 5 |
| kWh | 0,75 |
| h/dia | 8 |
| d/mês | 20 |

**Sempre editáveis:**
| Parâmetro | Default |
|-----------|---------|
| % Lucro | 100 |
| C. Modelagem | 0,00 |

**Breakdown Visual (3 painéis HTML monospace):**

| Painel | Conteúdo |
|--------|----------|
| **Breakdown Total Material** | Cada material: `nome: R$ X.XX/g × Yg = R$ Z.ZZ` + itens composição |
| **Breakdown Total Operacional** | Modelagem + Energia + Depreciação + Falhas (X%) + Acabamento (X%) + Manutenção (X%) |
| **Breakdown Total Investimento** | `(valor_impressora / (h*d*m)) × (tempo/60)` |

**Consolidado (6 labels):**
```
Total Material: R$ X,XX
Total Operacional: R$ X,XX
Total Investimento: R$ X,XX
Custo Produção: R$ X,XX  (negrito)
Lucro: R$ X,XX
Valor Final: R$ X,XX     (negrito, 14px, verde)
```

**Botão "Aplicar":** Salva itens, percentual_lucro, parâmetros, fecha diálogo e recalcula tela principal.

#### Fluxo de Produtos (Multi-produto)

**`_produtos`**: Dict em memória `{temp_id: {db_id, nome, link, valor_total, quantidade, desconto_valor, desconto_percentual, valor_final, materiais[], composicao[]}}`

**Adicionar produto (+):** Cria novo ID temporário, adiciona à lista, seleciona como atual.
**Remover produto (-):** Confirma, remove da lista e do dict.
**Selecionar produto:** Clique na lista → `_on_produto_selecionado` salva produto atual e carrega o selecionado.

**"+ Produtos" (expandir):** Abre dialog "Produtos do Orçamento" com tabela: Produto, Link, Valor Total, Desconto, %, Valor Venda, Status. Apenas visualização (não edita).

**Desconto proporcional:** Quando multi-produto (`len > 1`):
```
valor_final = soma dos valor_final de cada produto (total_vf)
desconto_valor = soma dos desconto_valor de cada produto (total_desc)
desconto_percentual = total_desc / total_produtos * 100
```

#### Tabela de Orçamentos

15 colunas: `+` (botão expandir se multi-produto), `ID`, `Número`, `Cliente`, `Status`, `Valor Custo`, `Desconto R$`, `Desconto %`, `Valor Final`, `Prazo Entrega`, `Observações`, `Data Criação`, `Data Aprovação`, `Produto`, `Link Produto`.

#### Aprovação (status "Aprovado")

**Gatilhos de aprovação (4 lugares):**
1. **Salvar orçamento** com status "Aprovado" (`salvar_orcamento`)
2. **Atualizar orçamento** mudando status para "Aprovado" (`atualizar_orcamento`)
3. **Combo inline** na tela de Pedidos (`_on_status_changed_inline`)
4. **Botão "Aprovar Selecionados"** na tela de Pedidos (`_aprovar_selecionados`)

**Fluxo completo ao aprovar:**
```
1. Cria ordem de produção (status "AGUARDANDO")
2. Se NÃO for custo interno:
   2a. Pergunta "Deseja registrar recebimento de 50%?"
       - SIM: 1ª parcela 50% → Pago | 2ª parcela 50% → Pendente
       - NÃO: 1 conta 100% → Pendente
3. Se for custo interno: NÃO cria conta a receber
```

#### Controles de Edição

`_set_editable(enabled)` desabilita/habilita estes widgets quando orçamento está "Aprovado":

`input_produto`, `input_link_produto`, `combo_cliente`, `combo_impressora`, `input_prazo_entrega`, `input_observacoes`, `input_valor_venda_desconto`, `input_desconto_valor`, `input_desconto_percentual`, `botao_add_produto`, `botao_rem_produto`, `botao_adicionar_material`, `botao_itens_composicao`, `botao_salvar`, `botao_atualizar`, `check_custo_interno`.

**Sempre desabilitados (read-only):** `input_numero_orcamento`, `input_peso_total`, `input_tempo_total`, `input_valor_custo`, `input_total_material`, `input_total_operacional`, `input_total_investimento`, `input_valor_final`, `input_total_produtos`.

#### PDF (Exportar)

**Acesso:** Botão "📄 Exportar PDF"  
**Tecnologia:** ReportLab (SimpleDocTemplate, A4, margens 20/15mm)

**Fluxo:**
1. Seleciona linha na tabela de orçamentos
2. `QFileDialog.getSaveFileName` com nome padrão: `{numero}_{cliente}_{DDMMYYYY}.pdf`
3. Gera PDF com:
   - **Cabeçalho:** Logo (se houver) + dados da empresa (Config > Empresa)
   - **Informações:** Nº Orçamento, Cliente, Data Criação, **Validade (15 dias)**, Prazo Entrega
   - **Produtos:** Tabela com 4 colunas: Descrição, Qtd (quantidade real), Valor Unitário, Valor Total (com desconto individual se houver)
   - **Totais:** Desconto (vermelho, só se >0), Valor Final (verde)
   - **Observações**
   - **Footer:** Responsável, empresa, tel, email, website, data de geração
4. **Cópia automática** salva também em `~/Downloads/Orcamento_LetyStudio3D/`
5. Abre o PDF automaticamente com o visualizador padrão

**Validade:** `data_criacao + 15 dias corridos`. Exibida como "dd/mm/aaaa".

**Ágio (desconto negativo):** Se `Valor Venda c/ Desconto > Valor Final`, o desconto fica negativo. O PDF omite a linha de desconto quando `desc_valor = 0`. Para ágio, o desconto não é exibido (apenas o valor final ajustado).

#### 4.1.1 Resumo de Materiais por Orçamento

**Acesso:** Botão "Resumo Materiais" na tela de Orçamentos  
**Pré-requisito:** Orçamento selecionado na tabela com itens de material cadastrados

**Função:** Consolida todos os materiais necessários para o orçamento (de todos os produtos) e compara com o estoque atual, indicando se há material suficiente.

**Tabela (6 colunas):**

| Coluna | Descrição |
|--------|-----------|
| **Material** | Nome do material (Tipo + Cor) |
| **Total Necessário** | Soma do peso de todos os itens desse material em todos os produtos do orçamento |
| **Unidade** | Unidade do material (Kg, Gr, Un) |
| **Estoque Atual** | Quantidade em estoque (`materiais.estoque`) |
| **Status** | `OK` (estoque >= necessário) ou `Insuficiente` (estoque < necessário) — com cor verde/vermelha |
| **Sugestão Compra** | Quantidade sugerida para compra (`necessário - estoque`) — só aparece quando estoque insuficiente |

**Fluxo:**
1. Carrega todos os itens de material do orçamento (todos os produtos)
2. Agrega por material (soma pesos iguais)
3. Consulta estoque atual de cada material
4. Exibe tabela com status e sugestão de compra

**Útil para:** Verificar disponibilidade de matéria-prima antes de iniciar produção e planejar compras.

---

### 4.2 Pedidos

**Acesso:** Navbar > Operacional > Pedidos  
**Função:** Lista e gerencia orçamentos com foco em aprovação/cancelamento em lote.

#### Filtro

`QComboBox` com "Todos" + status de `get_status_orcamento()`. Mudar o filtro recarrega a tabela automaticamente.

#### Tabela

12 colunas: `""` (checkbox, 30px), `ID`, `Número`, `Cliente` (200px), `Status` (80px), `Alerta` (50px), `Produto` (150px), `Valor`, `Prazo Entrega`, `Data Criação`, `Data Aprovação`, `Produção` (stretch).

#### 4.2.1 Seleção por Clique em Pedidos

**Comportamento de seleção (v1.4.9):**
- **Clique simples** na linha → seleciona a linha (substitui seleção anterior)
- **Ctrl+clique** → adiciona/remove a linha da seleção múltipla
- **Checkbox removido** — seleção é feita diretamente pela linha da tabela
- Botões "Aprovar Selecionados" e "Cancelar Selecionados" funcionam com base nas linhas selecionadas

**Cores de Alerta (coluna "Alerta"):**
| Situação | Cor |
|----------|-----|
| Aprovado | Verde (`#d4edda`) |
| Cancelado | Cinza (`#e2e3e5`) |
| Prazo ≤ 20% restante (urgente) | Vermelho (`#f8d7da`) |
| Prazo 50-80% restante (atenção) | Amarelo (`#fff3cd`) |

#### Combo de Status Inline

Cada linha tem um `QComboBox` na coluna Status que só mostra **transições válidas**:

| Status Atual | Opções no Combo |
|-------------|-----------------|
| Aguardando Aprovação | Aguardando Aprovação, Aprovado, Cancelado |
| Aprovado | Aprovado, Cancelado |
| Cancelado | Apenas Cancelado (nenhuma transição) |

**Regra:** Combo exibe `[status_atual] + status_proximos_validos(TRANSICOES_ORCAMENTO, status_atual)`.

Mudar o combo → `_on_status_changed_inline`:
- Se **"Aprovado"**: mesmo fluxo dos outros pontos de aprovação (cria produção, pergunta 50%, verifica custo_interno)
- Se **outro status**: apenas atualiza o status no banco

#### Botões

| Botão | Ação |
|-------|------|
| **Aprovar Selecionados** | Itera orçamentos com checkbox marcado. Para cada:<br>• Multi-produto: aprova apenas se todos os produtos estiverem aprovados<br>• Verifica `custo_interno` — se sim, NÃO cria conta a receber<br>• Se não: pergunta 50% antes de criar contas<br>• Cria produção "AGUARDANDO" |
| **Cancelar Selecionados** | Itera selecionados. Para cada:<br>• Atualiza status para "Cancelado"<br>• **Cancelamento cascade:** cancela TODAS as produções vinculadas + TODAS as contas a receber<br>• Se produção estiver `FINALIZADO`: pergunta "Reverter estoque de matéria-prima?"<br>• Se não for custo_interno: chama `cancelar_contas_receber_por_orcamento()` — marca como "Cancelado" todas as Pendente/Vencido |

#### 4.2.2 Cancelamento Cascade de Pedidos

**Fluxo completo ao cancelar um pedido (v1.4.9):**

```
1. Usuário seleciona pedido(s) e clica "Cancelar Selecionados"
2. Para cada pedido:
   a. Busca todas as produções vinculadas (qualquer status)
   b. Para cada produção:
      - Se FINALIZADO: pergunta "Reverter estoque de matéria-prima?"
        • SIM: reverte estoque (deduz quantidade produzida)
        • NÃO: mantém estoque
      - Marca produção como "Cancelado"
   c. Cancela contas a receber (Pendente/Vencido → Cancelado)
   d. Atualiza orçamento para "Cancelado"
```

**Diferença do fluxo anterior:**
- **Antes:** Bloqueava cancelamento se produção estivesse ativa → "Cancele a produção antes"
- **Agora:** Cancela tudo em cascata automaticamente, sem necessidade de cancelar produções manualmente

---

### 4.3 Produção

**Acesso:** Navbar > Operacional > Produção  
**Função:** Gerenciar ordens de produção.

#### Tabela

15 colunas: `ID`, `Orçamento`, `Cliente` (180px), `Produto` (150px), `Status`, `Progresso`, `Data Início`, `Previsão`, `Prazo Entrega`, `Data Final`, `Valor`, `Link Produto` (180px), `Observações`.

#### 4.3.1 Baixa Automática de Material ao Iniciar Produção

**Ação:** Clique no botão "Iniciar Produção" (ou combo de status mudando para "Em Produção")

**Fluxo:**
1. Sistema calcula materiais necessários (itens de material do orçamento × quantidade do produto)
2. Abre diálogo `_ConfirmarBaixaDialog` mostrando:

| Coluna | Descrição |
|--------|-----------|
| Material | Nome do material (Tipo + Cor) |
| Necessário | Quantidade necessária (peso × quantidade_produto) |
| Estoque | Quantidade atual em estoque |
| Status | OK (verde) ou Insuficiente (vermelho) |

3. **Se estoque OK para todos:** Botão "Confirmar Baixa" habilitado
4. **Se estoque insuficiente:** Botão desabilitado, aviso vermelho "Estoque insuficiente para iniciar produção" — **BLOQUEIA o início**
5. Ao confirmar: deduz estoque automaticamente via `update_estoque(material_id, -quantidade)`

**Importante:** A baixa é obrigatória. Não é possível iniciar produção sem estoque suficiente.

#### 4.3.2 Rastreamento de Quantidade na Produção

**Campos por produção:**
- `quantidade` — total de unidades (vinda de `orcamento_produtos.quantidade`)
- `quantidade_produzida` — unidades já concluídas

**Tela principal — coluna "Progresso":**
- Exibe `"{produzido}/{total}"` (ex: "2/4")
- Indica visualmente o andamento da produção

**Diálogo "Ver Itens":**
- Acessível via botão na linha da produção
- Mostra progresso por item individual
- **Clique esquerdo** no progresso → incrementa +1 (`quantidade_produzida += 1`)
- **Clique direito** no progresso → decrementa -1 (`quantidade_produzida -= 1`)

**Automação de status:**
| Condição | Resultado |
|----------|-----------|
| `quantidade_produzida >= quantidade` | Status muda automaticamente para `FINALIZADO` |
| Decrementa de completo (ex: de 4/4 volta para 3/4) | Status volta para `EM_PRODUCAO` |
| Todos os itens de um pedido com `FINALIZADO` | Pedido muda automaticamente para "Finalizado" |

#### 4.3.3 Cancelamento de Produção

**Botão "Cancelar" na tela de Produção:**
- Cancela a produção individual
- Se produção estava `FINALIZADO`: pergunta "Reverter estoque de matéria-prima?"
- **Removido bloqueio:** Antes era necessário cancelar produção antes de cancelar pedido. Agora o cancelamento cascade nos Pedidos cuida disso automaticamente (ver seção 4.2.2)

#### Status e Transições

| Display | Código no BD | Transições Válidas |
|---------|-------------|-------------------|
| Aguardando | `AGUARDANDO` | Em Produção, Cancelado |
| Em Produção | `EM_PRODUCAO` | Pausado, Finalizado |
| Pausado | `PAUSADO` | Em Produção, Cancelado |
| Finalizado | `FINALIZADO` | (nenhuma) |
| Cancelado | Cancelado | (nenhuma) |

O combo de status em cada linha só exibe as transições válidas (mesma regra dos Pedidos).

#### Botões

| Botão | Ação |
|-------|------|
| **Iniciar Produção** | Abre `_ConfirmarBaixaDialog` para baixa de material (ver seção 4.3.1). Se confirmado: muda status para `EM_PRODUCAO`, registra `data_inicio = agora`, deduz estoque |
| **Pausar** | Muda para `PAUSADO` |
| **Finalizar** | Muda para `FINALIZADO`, registra `data_finalizacao = agora`. **Adiciona ao estoque automaticamente** se o orçamento tiver `custo_interno=1` |
| **Cancelar** | Cancela produção individual. Se `FINALIZADO`, pergunta reverter estoque |
| **Ver Itens** | Abre diálogo de rastreamento de progresso por item (ver seção 4.3.2) |
| **Ver Orçamento** | Abre orçamento em **modo leitura** (todos os campos visíveis, sem ações) |
| **Recarregar** | Atualiza tabela |

**Estoque automático:** Quando `FINALIZADO`, chama `add_producao_to_estoque(producao_id)` que:
1. Verifica se o orçamento tem `custo_interno=1`
2. Se sim, insere na tabela `estoque` com nome do produto e `valor_bruto` como custo

---

### 4.4 Módulo de Compras

**Acesso:** Navbar > Operacional > Compras  
**Função:** Gerenciar ordens de compra de materiais, com atualização automática de estoque e custo médio ponderado.

#### Criar Ordem de Compra

**Campos do cabeçalho:**

| Campo | Widget | Detalhes |
|-------|--------|----------|
| **Fornecedor** | `QComboBox` editável | Populado com `get_fornecedores()`. Com `QCompleter` |
| **Data da Compra** | `QDateEdit` | Default: data atual |
| **Data de Vencimento** | `QDateEdit` | Para criação de conta a pagar |
| **Observações** | `QLineEdit` | Texto livre |

#### Adicionar Itens

Cada item da compra:

| Campo | Widget | Detalhes |
|-------|--------|----------|
| **Material** | `QComboBox` | Lista de materiais cadastrados |
| **Quantidade** | `QLineEdit` | Quantidade comprada |
| **Valor Unitário** | `QLineEdit` | Custo por unidade |

**Botão "Novo Material":** Abre diálogo inline para criar material diretamente da tela de Compras:

| Campo | Obrigatório | Detalhes |
|-------|-------------|----------|
| Nome | Sim | Nome do material |
| Tipo | Sim | Combo editável (PLA, PETG, etc) |
| Cor | Não | Texto livre |
| Classificação | Sim | Combo editável (Filamento, Cola, etc) |
| Unidade | Sim | Combo (Kg, Gr, Un) |
| Fornecedor | Não | Combo editável |

Após salvar, o novo material aparece automaticamente no combo de materiais do item.

#### Salvar Compra

**Botão "Salvar":** Valida fornecedor, pelo menos 1 item, quantidades e valores. Salva cabeçalho + itens no banco.

#### Receber Compra

**Botão "Receber Compra":** Disponível após salvar. Executa:

1. **Atualiza estoque** de cada material: `update_estoque(material_id, +quantidade)`
2. **Recalcula custo médio ponderado (CMP)** para cada material:
   ```
   CMP = (estoque_atual × custo_atual + qtd_nova × custo_compra) / (estoque_atual + qtd_nova)
   ```
3. **Atualiza `materiais.custo_unitario`** com o CMP calculado
4. **Cria conta a pagar** com:
   - `descricao`: "Compra - {fornecedor} - {data}"
   - `valor`: soma total da compra
   - `data_vencimento`: vencimento informado no cabeçalho
   - `status`: "A Pagar"

**Após receber:** A compra fica marcada como "Recebida" e não pode ser reprocessada.

---

## 5. Estoque

**Acesso:** Navbar > Operacional > Estoque  
**Arquivo:** `tela_estoque.py` (168 linhas)  
**Função:** Gerenciar produtos produzidos internamente (custo interno) e vendê-los diretamente.

### Como o estoque é abastecido

```
Orçamento com Custo Interno → Aprovação (sem conta a receber) → Produção → Finalizar
    → add_producao_to_estoque() verifica custo_interno=1
    → Insere na tabela estoque com: nome, quantidade=1, custo=valor_bruto, producao_id, orcamento_id
    → Aparece na tela Estoque
```

### Tabela

7 colunas: `""` (checkbox, 30px), `Produto` (250px), `Quantidade` (80px), `Custo Unitário` (120px), `Valor Venda` (120px), `Data Entrada` (150px), `ID`.

Apenas itens com `status = 'disponivel'` são exibidos.

### Botão "Vender do Estoque"

1. Seleciona 1 ou mais itens via checkbox
2. Para cada item, busca dados completos com `get_estoque_by_id()`
3. Abre **VendaEstoqueDialog**:

| Campo | Widget | Detalhe |
|-------|--------|---------|
| **Produto(s)** | `QLabel` (bold) | Nome automático do(s) item(ns) selecionado(s) |
| **Cliente (opcional)** | `QLineEdit` | Placeholder "Opcional — nome do cliente". Se vazio, usa o nome da empresa (`nav_title_text` das Configurações) |
| **Valor da Venda** | `QLineEdit` | Obrigatório. Valor total (se múltiplos itens, dividido igualmente) |

4. Ao confirmar:
   - Para cada item: cria `conta_receber` com:
     - `orcamento_id` = orçamento original (do estoque)
     - `descricao` = "Venda Direta - {produto} - {cliente}"
     - `valor` = valor total ÷ quantidade de itens
     - `data_vencimento` = hoje
     - `cliente_nome` = nome digitado ou empresa
   - Marca item como `status = 'vendido'` → some da lista

### Exemplo no Financeiro

| Nº Pedido | Cliente | Descrição |
|-----------|---------|-----------|
| #456 | João | Venda Direta - Chaveiro PLA - João |
| #456 | Lety Studio 3D | Venda Direta - Chaveiro PLA - Lety Studio 3D |

### 5.1 Custo Médio Ponderado (CMP)

**Fórmula:**
```
CMP = (estoque_atual × custo_atual + qtd_nova × custo_compra) / (estoque_atual + qtd_nova)
```

**Quando é aplicado:**
- Ao **receber compra** via Módulo de Compras (seção 4.4)
- Ao **receber material** direto na tela de Materiais (botão "Receber Material")

**Impacto:** Atualiza automaticamente o campo `materiais.custo_unitario` com o novo custo médio ponderado.

**Exemplo:**
```
Estoque atual: 500g a R$ 0,12/g
Nova compra: 1000g a R$ 0,15/g

CMP = (500 × 0,12 + 1000 × 0,15) / (500 + 1000)
CMP = (60 + 150) / 1500
CMP = R$ 0,14/g  ← novo custo unitário do material
```

**Nota:** O CMP é calculado em tempo real. Após receber material, o custo exibido na tabela de Materiais e usado nos cálculos de orçamento já reflete o novo valor.

---

## 6. Financeiro

**Acesso:** Navbar > Financeiro > Financeiro  
**Arquivo:** `tela_financeiro.py` (598 linhas)  
**Três abas:** Contas a Receber | Contas a Pagar | Fluxo de Caixa

### 6.1 Contas a Receber

**Tabela (9 colunas):** `""` (checkbox), `ID`, `Pedido` (Nº Orçamento), `Cliente`, `Descrição`, `Valor`, `Vencimento`, `Status` (combo), `Data Pagamento`.

**Coluna "Cliente":** Usa `COALESCE(c.nome, cr.cliente_nome)`:
- Orçamentos normais → nome do cliente via JOIN com `clientes`
- Vendas do Estoque → nome informado na venda (ou empresa)
- **Nunca fica vazio**

**Coluna "Pedido":** Número do orçamento original (via `LEFT JOIN orcamentos`). Vendas do Estoque mostram o número do orçamento custo_interno original.

**Status possíveis:** Pendente, Vencido, Pago, Cancelado

**Transições válidas (combo inline):**
| De | Para |
|----|------|
| Pendente | Pago, Cancelado |
| Vencido | Pago |
| Pago | (nenhuma) |
| Cancelado | (nenhuma) |

**Botões:**
| Botão | Ação |
|-------|------|
| **Adicionar** | Abre diálogo: Descrição, Valor, Vencimento, Observações. `orcamento_id=NULL` |
| **Editar** | Seleciona exatamente 1 conta. Abre mesmo diálogo preenchido |
| **Receber Selecionados** | Marca como "Pago" + `data_pagamento = agora` |
| **Estornar** | Volta para "Pendente", limpa `data_pagamento` |
| **Recarregar** | Atualiza tabela |

### 6.2 Contas a Pagar

**Tabela (9 colunas):** `""` (checkbox), `ID`, `Descrição`, `Valor`, `Vencimento`, `Categoria`, `Status` (combo), `Data Pagamento`, `Observações`.

**Status possíveis:** A Pagar, Vencido, Pago

**Transições válidas:**
| De | Para |
|----|------|
| A Pagar | Pago |
| Vencido | Pago |
| Pago | (nenhuma) |

**Botões:**
| Botão | Ação |
|-------|------|
| **Adicionar** | Diálogo: Descrição, Valor, Vencimento, Categoria (combo editável com `get_categorias_despesa()` + "Outros"), Observações |
| **Editar** | Mesmo diálogo preenchido |
| **Pagar Selecionados** | Marca como "Pago" |
| **Estornar** | Volta para "A Pagar" |
| **Excluir** | Exclusão física |
| **Recarregar** | |

### 6.3 Fluxo de Caixa

Três cards com atualização automática ao entrar na aba:

| Card | Cor | Cálculo |
|------|-----|---------|
| **Total a Receber** | Verde `#27ae60` | `SUM(valor WHERE status IN ("Pendente","Vencido"))` |
| **Total a Pagar** | Vermelho `#e74c3c` | `SUM(valor WHERE status IN ("A Pagar","Vencido"))` |
| **Saldo Projetado** | Azul `#2c3e50` | Receber - Pagar (muda verde/vermelho conforme saldo) |

Botão "Atualizar" + atualização automática no `showEvent`.

---

## 7. Relatórios

**Acesso:** Navbar > Financeiro > Relatórios  
**Duas abas:** Extrato Financeiro | Pedidos por Período

### Filtros Compartilhados (ambas as abas)

| Filtro | Widget | Default |
|--------|--------|---------|
| **Data De** | `QDateEdit` | 3 meses atrás |
| **Data Até** | `QDateEdit` | 1 mês à frente |
| **Status** | `QComboBox` | Populado com status únicos de `get_orcamentos()` |
| **Cliente** | `QComboBox` editável | Populado com `get_clientes()`. Possui `QCompleter` |

### 7.1 Extrato Financeiro

**Tabela (6 colunas):** `Data`, `Descrição`, `Tipo` (Receita/Despesa), `Valor`, `Status`, `Vencimento`.

**Fonte de dados:** União de `get_contas_receber()` e `get_contas_pagar()`, filtrados por data.

**Rodapé:** `Total a Receber: R$ X,XX | Total a Pagar: R$ Y,YY | Saldo: R$ Z,ZZ`

### 7.2 Pedidos por Período

**Tabela (6 colunas):** `Nº`, `Cliente`, `Valor`, `Status`, `Criação`, `Vencimento`.

**Fonte de dados:** `get_orcamentos()`, filtrados por data_criacao, status, cliente.

**Rodapé:** `Total de Pedidos: N | Valor Total: R$ X.XXX,XX`

---

## 8. Configurações

**Acesso:** Navbar > Config  
**Arquivo:** `tela_configuracoes.py` (972 linhas)  
**5 páginas** navegadas por menu lateral (`QListWidget`).

### 8.1 Tabelas (Página 0)

**7 tabelas de referência com CRUD genérico:**

| Tabela | Conteúdo Padrão |
|--------|----------------|
| `ref_tipos_material` | PLA, PETG |
| `ref_classificacoes` | Filamento, Cola, Embalagem, Chaveiro, Acabamento, Outros |
| `ref_unidades` | Kg, Gr, Un |
| `ref_categorias_despesa` | Filamento, Energia, Aluguel, Manutenção, Embalagem, Frete, Marketing, Outros |
| `ref_status_orcamento` | Aguardando Aprovação, Aprovado, Cancelado |
| `ref_status_producao` | Aguardando, Em Produção, Pausado, Finalizado, Cancelado |
| `ref_status_financeiro` | Pendente, Pago, Cancelado |

**Interface:** Tabela com Nome + Ativo (checkbox). Botões:
- `+ Adicionar`: `QInputDialog.getText` → insere
- `✏ Editar`: `QInputDialog.getText` → atualiza nome
- `🔄 Ativar/Desativar`: alterna checkbox → `toggle_ref_item()`

### 8.2 Empresa (Página 3)

| Campo | Widget | Chave no Config | Detalhe |
|-------|--------|-----------------|---------|
| **Logo** | Preview 120×40 + "Alterar Logo" | `logo_path` | Filtra imagens PNG/JPG/BMP/GIF. Copia para `assets/logo.png` |
| **Nome Fantasia** | Botão (abre QInputDialog) | `nav_title_text` | Usado na navbar e como fallback no Financeiro |
| **Razão Social** | `QLineEdit` | `razao_social` | Nome jurídico |
| **CPF / CNPJ** | `QComboBox` (CPF/CNPJ) + `QLineEdit` com máscara | `cnpj` | Detecta tipo pelo tamanho ao carregar |
| **Endereço** | `QLineEdit` | `empresa_endereco` | |
| **Telefone** | `QLineEdit` com máscara `(00)00000-0000` | `empresa_telefone` | |
| **E-mail** | `QLineEdit` | `empresa_email` | |
| **Website** | `QLineEdit` | `empresa_website` | |
| **Nome do Usuário** | `QLineEdit` | `usuario_nome` | Responsável pelos orçamentos (aparece no PDF) |

### 8.3 Aparência (Página 1)

**Cor do Título:** Botão colorido → `QColorDialog` → salva como `nav_title_color`.

**7 Cores da Navbar configuráveis:**

| Chave | Descrição |
|-------|-----------|
| `nav_bg` | Fundo da barra (aceita gradiente CSS!) |
| `nav_text` | Cor do texto dos botões |
| `nav_hover_bg` | Fundo ao passar mouse |
| `nav_hover_text` | Texto ao passar mouse |
| `nav_active_bg` | Fundo do botão ativo |
| `nav_active_text` | Texto do botão ativo |
| `nav_active_border` | Borda lateral do ativo (sidebar) |

Cada cor abre `QColorDialog`. **Clique direito** abre menu:
- "Editor visual de gradiente..." → `DialogGradiente`
- "Inserir gradiente CSS (manual)..."
- "Remover gradiente"

**Botão "Resetar Cores":** Remove todas as chaves de cor do config.

### 8.4 Temas (Página 2)

**11 temas pré-definidos** com preview visual. Um clique aplica todas as 8 cores:

| # | Nome | Fundo Navbar |
|---|------|-------------|
| 1 | **Dark Elegance** | `#0f1724` (padrão) |
| 2 | **Midnight Purple** | Gradiente `#1a0533→#0d0a2e` |
| 3 | **Ocean Breeze** | `#0c2340` |
| 4 | **Emerald Modern** | `#064e3b` |
| 5 | **Ruby Fire** | `#2d0a0a` |
| 6 | **Slate Minimal** | `#1e293b` |
| 7 | **Tropical Teal** | `#0f3b3a` |
| 8 | **Amber Sunset** | `#2d1b05` |
| 9 | **Nordic Frost** | Gradiente `#0f2027→#203a43` |
| 10 | **Rose Garden** | `#2d1b24` |
| 11 | **Cyber Slate** | `#111827` |

### 8.5 Sobre (Página 4)

| Informação | Fonte |
|------------|-------|
| **Nome do App** | `__app_name__` = "Lety Studio 3D ERP" |
| **Versão** | `__version__` = "1.4.9" |
| **Data de Release** | `__release_date__` = "2026-06-14" |
| **Copyright** | "© 2026 Lety Studio 3D" |
| **Site** | `empresa_website` (se configurado) |
| **E-mail** | `empresa_email` (se configurado) |
| **Tipo de Banco** | Auto-detectado: SQLite (Local) ou Supabase PostgreSQL (Cloud) |
| **Stack** | "Python 3.14 + PySide6" |

### Editor Visual de Gradiente

Classe `DialogGradiente` (linhas 804-972).

**Preview:** QLabel 40px mostrando o gradiente em tempo real

**Direção (4 botões radio):**
| Botão | Coordenadas |
|-------|------------|
| → Horizontal | (0,0,1,0) |
| ↓ Vertical | (0,0,0,1) |
| ↘ Diagonal | (0,0,1,1) |
| ↙ Diagonal inversa | (1,0,0,1) |

**Paradas de cor (stops):** Mínimo 2. Cada stop tem: botão de cor (28×22px, abre `QColorDialog`), nome da cor, slider 0-100%, label percentual, botão "✕" (só remove se >2 stops). Botão "+" adiciona nova stop.

---

## 9. Cálculos de Orçamento

### Fórmulas

```
Custo Hora = Consumo_Watts / 1000 × Valor_kWh

Custo Material = Custo_Unitário × Quantidade
  Kg: custo/g = valor / (qtd × 1000)
  Gr: custo/g = valor / qtd
  Un: custo/un = valor / qtd

Custo Energia = (Consumo/1000) × kWh × (Tempo_min/60)
Depreciação = Valor_Impressora / (Vida_Util_h × 60) × Tempo_min
Custo Falhas = Total_Material × Taxa_Falha
Custo Acabamento = Total_Material × Taxa_Acabamento
Custo Manutenção = Total_Material × Taxa_Manutenção

Total Operacional = Modelagem + Energia + Depreciação + Falhas + Acabamento + Manutenção

Investimento = Valor_Impressora / (h/dia × 60 × d/mês × meses) × Tempo_min

Custo Produção = Total_Material + Total_Operacional + Total_Investimento
Valor Venda = Custo_Produção × (1 + Lucro%/100)

Desconto R$ = Valor_Venda - Valor_Com_Desconto
Desconto % = (Desconto_R$ / Base_Desconto) × 100
Base_Desconto = Valor_Final (single) ou Soma_Total_Produtos (multi-produto)

Desconto proporcional (multi-produto):
  desconto_produto = desconto_global × (valor_produto / soma_produtos)
```

### Pipeline completo

```
1. Peso Total = Σ(peso_gramas dos materiais) + Σ(qtd × peso_g da composição)
2. Tempo Total = Σ(tempo_min dos materiais) + Σ(qtd × tempo_min da composição)
3. Custo Filamento = Σ(preco_g × peso_g de cada material)
4. Total Material = Filamento + Σ(qtd × custo_unit da composição)
5. Custo Energia = (consumo/1000) × kWh × (tempo_total/60)
6. Depreciação = valor_impressora / (vida_util × 60) × tempo_total
7. Falhas = total_material × taxa_falha
8. Acabamento = total_material × taxa_acabamento
9. Manutenção = total_material × taxa_manutencao
10. Total Operacional = modelagem + energia + depreciação + falhas + acabamento + manutenção
11. Investimento = valor_impressora / (h/dia × 60 × d/mês × meses) × tempo_total
12. Custo Produção = material + operacional + investimento
13. Valor Venda = custo_produção × (1 + margem/100)
14. Se desconto informado: recalcula valor_final
```

### Origem dos Parâmetros

| Parâmetro | Onde é definido | Default |
|-----------|----------------|---------|
| Taxa Falha | Composição Padrão | 2% |
| Taxa Manutenção | Composição Padrão | 1% |
| Taxa Acabamento | Composição Padrão | 5% |
| Custo Modelagem | Composição Padrão | R$ 0,00 |
| Valor kWh | Composição Padrão | R$ 0,75 |
| h/dia | Composição Padrão | 8h |
| d/mês | Composição Padrão | 20 |
| Meses Retorno | Composição Padrão | 12 |
| Consumo Watts | Cadastro da Impressora | — |
| Valor Impressora | Cadastro da Impressora | — |
| Vida Útil | Cadastro da Impressora | — |
| Custo Material | Cadastro do Material | — |
| Margem Lucro | Diálogo Composição do Orçamento | 100% |

---

## 10. Navegação e Aparência

### Estrutura de Grupos (GRUPOS)

```python
[
    ("",             ["dashboard"]),              # Sem label
    ("Cadastros",    ["clientes", "materiais", "impressoras", "composicao"]),
    ("Operacional",  ["orcamentos", "pedidos", "producao", "estoque", "compras"]),
    ("Financeiro",   ["financeiro", "relatorios"]),
    ("",             ["configuracoes"]),           # Sem label
]
```

**13 chaves de navegação** com labels em Title Case.

### Classes de Navbar

| Classe | Altura | Layout | Logo max | Botões |
|--------|--------|--------|----------|--------|
| **SingleRow** | 92px | Horizontal única | 84px | Compactos, sem ícones |
| **TwoRow** | 130px | 2 linhas (título + botões) | 120px | Normais, com labels de grupo |
| **Sidebar** | 100% altura, 220px larg | Vertical com scroll | 210px | Com ícones Unicode, labels de grupo |

O título da empresa vem de `get_config("nav_title_text", "Lety Studio 3D")` e pode receber cor personalizada via `nav_title_color`.

### Recriação de Telas

Ao navegar, estas telas são **sempre recriadas** (garante dados frescos):
`financeiro`, `pedidos`, `orcamentos`, `producao`, `clientes`, `materiais`, `impressoras`, `estoque`

Telas com **instância única** (reaproveitadas):
`dashboard`, `composicao`, `relatorios`, `configuracoes`

### Ícone da Janela

O ícone `app.ico` é carregado de `resources/app.ico` e aplicado via `QIcon` + `setWindowIcon` no `QApplication` e na `JanelaPrincipal`.

### Modo Read-Only (Orçamentos)

Acessado via "Ver Orçamento" na Produção. Cria uma tela separada (chave `orcamento_readonly`, sem botão na navbar) com `TelaOrcamentos(read_only=True, voltar_callback=...)`. Desativa todos os campos de edição.

---

## 11. Fluxos E2E Completos

### Fluxo 1: Orçamento normal com pagamento 50%

```
1. CLIENTE
   Config > Clientes > Salvar [João Silva, (11)99999-9999]

2. MATERIAL
   Config > Materiais > Tipo: PLA, Cor: Azul, Class: Filamento,
   Qtd: 1, Un: Kg, Valor: 120,00 → Salvar (custo: R$ 0,12/g)

3. IMPRESSORA
   Config > Impressoras > Nome: Ender 3, Consumo: 500W,
   Valor: R$ 2.000, kWh: R$ 0,75 → Salvar

4. ORÇAMENTO
   Orçamentos > Novo Orçamento
   Cliente: João Silva
   Produto: "Chaveiro Personalizado"
   Impressora: Ender 3
   Material: PLA Azul, Peso: 5g, Tempo: 45min
   Itens da Composição > Ajustar % Lucro se necessário > Aplicar
   Salvar → "Aguardando Aprovação"

5. APROVAÇÃO (via Pedidos)
   Pedidos > Seleciona orçamento > Aprovar Selecionados
   → "Deseja registrar recebimento de 50%?"
   SIM: 1ª parcela Pago (R$ 25) + 2ª parcela Pendente (R$ 25)
   NÃO: 1 conta Pendente (R$ 50)
   → Produção criada como "Aguardando"

6. PRODUÇÃO
   Produção > Iniciar → "Em Produção"
   Imprime chaveiro
   Finalizar → "Finalizado"

7. RECEBIMENTO
   Financeiro > Contas a Receber > Receber
   → Status "Pago"
```

### Fluxo 2: Custo interno com venda no Estoque

```
1. ORÇAMENTO CUSTO INTERNO
   Orçamentos > Novo Orçamento
   Marca "Custo Interno (Produção para Estoque)"
   Preenche normalmente, Salvar

2. APROVAÇÃO
   Aprova → NÃO pergunta 50%, NÃO cria conta a receber
   → Cria produção "Aguardando"

3. PRODUÇÃO
   Produção > Iniciar → "Em Produção"
   Finalizar → "Finalizado" → produto ENTRA NO ESTOQUE

4. VENDA
   Estoque > Seleciona item > Vender do Estoque
   Valor: R$ 30,00
   Cliente: (opcional — se vazio, usa nome da empresa)
   → Cria conta a receber: Pendente, R$ 30, Nº Pedido = orçamento original
   → Item some da lista de estoque

5. RECEBIMENTO
   Financeiro > Contas a Receber > Receber
```

### Fluxo 3: Venda em feira/exposição

```
(Mesmo fluxo 2 até passo 3)

4. VENDA NA FEIRA
   Estoque > Vender do Estoque
   Deixa Cliente vazio → usa "Lety Studio 3D"
   Valor: R$ 25,00
   → Financeiro mostra: Nº #456 | Cliente: Lety Studio 3D
     | Descrição: Venda Direta - Chaveiro PLA - Lety Studio 3D
   → Recebe na hora se quiser (Financeiro > Receber)
```

### Fluxo 4: Cancelamento cascade (v1.4.9)

```
1. Orçamento aprovado, produção "Em Produção"
2. Pedidos > Seleciona pedido > Cancelar Selecionados
   → Cancelamento CASCADE:
     a. Busca todas as produções vinculadas
     b. Para cada produção: pergunta reverter estoque (se FINALIZADO)
     c. Cancela produções
     d. Cancela contas a receber (Pendente/Vencido → Cancelado)
     e. Orçamento → "Cancelado"
   → Tudo cancelado em um único clique
```

### Fluxo 5: Compra de material com CMP

```
1. COMPRA
   Compras > Nova Ordem de Compra
   Fornecedor: Filamentos BR
   Data: hoje, Vencimento: 30 dias
   Item: PLA Azul, 2000g, R$ 0,14/g
   Salvar

2. RECEBIMENTO
   Clica "Receber Compra"
   → Estoque PLA Azul: +2000g
   → CMP calculado: (500×0,12 + 2000×0,14) / (500+2000) = R$ 0,136/g
   → materiais.custo_unitario atualizado automaticamente
   → Conta a pagar criada: "Compra - Filamentos BR", R$ 280,00

3. FINANCEIRO
   Financeiro > Contas a Pagar > Pagar Selecionados
```

### Fluxo 6: Produção com baixa automática de material

```
1. PRÉ-REQUISITO
   Orçamento aprovado com material PLA Azul (5g por unidade, qtd 4)
   Estoque PLA Azul: 50g

2. INICIAR PRODUÇÃO
   Produção > Iniciar
   → Abre _ConfirmarBaixaDialog:
     PLA Azul | Necessário: 20g | Estoque: 50g | OK (verde)
   → "Confirmar Baixa" habilitado
   → Confirma → estoque PLA Azul: 50g → 30g

3. SE ESTOQUE INSUFICIENTE
   Se estoque PLA Azul fosse 10g:
   → Diálogo mostra: Necessário: 20g | Estoque: 10g | Insuficiente (vermelho)
   → Botão "Confirmar Baixa" DESABILITADO
   → Produção BLOQUEADA — precisa comprar material primeiro
```

### Fluxo 7: Rastreamento de progresso na produção

```
1. PRODUÇÃO EM ANDAMENTO
   Produção mostra: Progresso "0/4"

2. REGISTRAR PRODUÇÃO
   Clica "Ver Itens" → abre diálogo com itens
   Clique esquerdo no item → progresso "1/4"
   Repete → "2/4", "3/4", "4/4"

3. AUTO-FINALIZAÇÃO
   Ao atingir "4/4" → status muda automaticamente para FINALIZADO

4. CORREÇÃO
   Se precisar desfazer: clique direito → "3/4"
   → Status volta automaticamente para EM_PRODUCAO

5. PEDIDO COMPLETO
   Quando todos os itens FINALIZADOS → pedido muda para "Finalizado"
```

### Fluxo 8: Resumo de materiais antes de produzir

```
1. ORÇAMENTO COM 3 PRODUTOS
   Orçamentos > seleciona orçamento > "Resumo Materiais"
   → Abre diálogo com tabela:
     PLA Azul    | 150g | Gr | Estoque: 50g  | Insuficiente | Comprar: 100g
     PETG Preto  | 80g  | Gr | Estoque: 200g | OK           | -
     Cola XYZ    | 3un  | Un | Estoque: 10un | OK           | -

2. PLANEJAMENTO
   Usuário identifica que precisa comprar PLA Azul
   Vai em Compras > cria ordem para PLA Azul
```

---

## 12. Histórico de Versões

### v1.4.9 (14/06/2026)

**Novo — Módulo de Compras**
- Tela de Compras com criação de ordem de compra (fornecedor, data, vencimento)
- Adição de itens com seleção de material, quantidade e valor unitário
- Botão "Novo Material" para criar material inline (Nome, Tipo, Cor, Classificação, Unidade, Fornecedor)
- Botão "Receber Compra" que atualiza estoque, calcula custo médio ponderado (CMP) e cria conta a pagar

**Novo — Custo Médio Ponderado (CMP)**
- Fórmula: `(estoque_atual × custo_atual + qtd_nova × custo_compra) / (estoque_atual + qtd_nova)`
- Aplicado automaticamente ao receber compra ou receber material direto
- Atualiza `materiais.custo_unitario` automaticamente

**Novo — Resumo de Materiais por Orçamento**
- Botão "Resumo Materiais" na tela de Orçamentos
- Tabela com: Material, Total Necessário, Unidade, Estoque Atual, Status, Sugestão Compra
- Status OK/Insuficiente com cores verde/vermelha
- Sugestão de compra quando estoque < necessário

**Novo — Baixa Automática de Material ao Iniciar Produção**
- Diálogo `_ConfirmarBaixaDialog` ao clicar "Iniciar" na Produção
- Mostra materiais necessários com status de estoque
- Bloqueia início se estoque insuficiente (botão desabilitado + aviso vermelho)
- Deduz estoque automaticamente ao confirmar

**Novo — Rastreamento de Quantidade na Produção**
- Campo `quantidade_produzida` por produção
- Coluna "Progresso" na tela principal (ex: "2/4")
- Diálogo "Ver Itens" com progresso por item
- Clique esquerdo = +1, clique direito = -1
- Auto-finalização quando produzido >= quantidade
- Auto-volta para EM_PRODUCAO ao decrementar de completo
- Pedido muda para "Finalizado" quando todos itens FINALIZADOS

**Novo — Cancelamento Cascade**
- Cancelar pedido em Pedidos cancela TODAS as produções + contas a receber em cascata
- Se produção FINALIZADO: pergunta reverter estoque de matéria-prima
- Botão "Cancelar" individual na tela de Produção
- Removido bloqueio "Cancele a produção antes"

**Melhoria — Detalhes ao Excluir Material**
- Diálogo mostra lista de orçamentos vinculados (número, cliente, status)
- Mostra lista de produções vinculadas (ID, status, orçamento)

**Melhoria — Seleção por Clique em Pedidos/Produção**
- Checkboxes removidos
- Clique na linha seleciona
- Ctrl+clique para seleção múltipla
- Botões funcionam nas linhas selecionadas

### v1.4.8 (01/06/2026)

**Novo — Botão Ajuste CI**
- Botão "Ajuste CI" na tela de Orçamentos (sempre visível, mesmo em orçamentos Aprovados)
- Permite corrigir a flag de custo interno em orçamentos já aprovados
- Ao clicar, exibe diálogo com duas opções:
  - **Corrigir para Venda Normal**: cria conta a receber, remove de Produtos Acabados
  - **Corrigir para Custo Interno**: cancela contas, adiciona ao estoque se produção finalizada
- Correção segura: só altera registros Pendente/disponível, preserva contas já Recebidas e itens já Vendidos
- Bugs corrigidos:
  - `get_orcamentos()` não retornava `cliente_id` (apenas nome), causando falha no UPDATE
  - `COALESCE(data_pagamento, '')` quebrava no PostgreSQL (timestamp não aceita string)

**Melhoria — Ordenação Financeiro**
- Tabela de Contas a Receber agora ordenada por número do pedido decrescente

**Melhoria — Ícones na Navbar**
- Todos os módulos agora exibem ícone + texto nos 3 modos de navbar (linha única, duas linhas, sidebar)
- Ícones: 📊 Dashboard, 👥 Clientes, 📦 Estoque, 🖨 Impressoras, 📋 Orçamentos, 🔧 Composição, 📝 Pedidos, 🏭 Produção, 🏷 Produtos Acabados, 💰 Financeiro, 📈 Relatórios, ⚙ Config

### v1.4.7 (01/06/2026)
- Fix: contraste invertido no Fusion style + QtStyle hidden import no PyInstaller
- Fix: ícone Windows mult-size (16/32/48/256) + SetupIconFile na UI e installer
