# Manual do Usuário — ERP Lety Studio 3D

**Versão:** 1.4.2
**Última atualização:** Junho 2026

---

## Sumário

1. [Primeiros Passos](#capítulo-1--primeiros-passos)
2. [Cadastros](#capítulo-2--cadastros)
3. [Compras](#capítulo-3--compras)
4. [Orçamentos](#capítulo-4--orçamentos)
5. [Pedidos](#capítulo-5--pedidos)
6. [Produção](#capítulo-6--produção)
7. [Produtos Acabados](#capítulo-7--produtos-acabados)
8. [Financeiro](#capítulo-8--financeiro)
9. [Relatórios](#capítulo-9--relatórios)
10. [Configurações](#capítulo-10--configurações)

---

# Capítulo 1 — Primeiros Passos

## 1.1 O que é o ERP Lety Studio 3D

O ERP Lety Studio 3D é um sistema de gestão completo para estúdios de impressão 3D. Ele permite gerenciar:

- **Clientes** — cadastro e histórico
- **Matéria-prima** — filamentos, resinas e insumos
- **Impressoras 3D** — cadastro com cálculo automático de custo/hora
- **Fornecedores** — contatos e compras
- **Orçamentos** — cálculo automático de custos com composição de materiais
- **Pedidos** — aprovação e acompanhamento
- **Produção** — controle de progresso com baixa de estoque
- **Produtos acabados** — estoque de itens prontos
- **Financeiro** — contas a receber, a pagar e fluxo de caixa
- **Relatórios** — extrato financeiro e pedidos por período

## 1.2 Como Abrir o Sistema

1. Localize o ícone **Lety Studio 3D** na área de trabalho ou no menu Iniciar.
2. **Clique duas vezes** no ícone para abrir o sistema.
3. O sistema abrirá diretamente no **Dashboard** (painel principal).

> **Dica:** Você pode fixar o sistema na barra de tarefas clicando com o botão direito no ícone e selecionando "Fixar na barra de tarefas".

## 1.3 Dashboard — Painel Principal

O Dashboard é a primeira tela que aparece ao abrir o sistema. Ele mostra um resumo geral do seu negócio com **10 cartões de indicadores**:

```
┌─────────────────────────────────────────────────────────────────────┐
│                          DASHBOARD                                  │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐                                │
│  │ Total        │  │ Total        │                                │
│  │ Produtos     │  │ Insumos      │                                │
│  │     📦       │  │     🔩       │                                │
│  │      12      │  │      45      │                                │
│  └──────────────┘  └──────────────┘                                │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ Orçamentos   │  │ Orçamentos   │  │ Produção em  │              │
│  │ Aguardando   │  │ Aprovados    │  │ Andamento    │              │
│  │     📋       │  │     ✅       │  │     ⚙       │              │
│  │       3      │  │       8      │  │       2      │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ Contas a     │  │ Contas a     │  │ Saldo        │              │
│  │ Receber      │  │ Pagar        │  │ Projetado    │              │
│  │     💰       │  │     💸       │  │     📊       │              │
│  │  R$ 5.000    │  │  R$ 1.200    │  │  R$ 3.800    │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐                                │
│  │ Faturamento  │  │ Faturamento  │                                │
│  │ Mensal       │  │ Total        │                                │
│  │     📅       │  │     📈       │                                │
│  │  R$ 8.500    │  │  R$ 45.000   │                                │
│  └──────────────┘  └──────────────┘                                │
│                                                                     │
│                    [ Atualizar ]                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Explicação dos 10 cartões:**

| Cartão | O que mostra |
|--------|-------------|
| Total Produtos | Quantidade de produtos cadastrados |
| Total Insumos | Quantidade de materiais/insumos cadastrados |
| Orçamentos Aguardando | Orçamentos com status "Aguardando Aprovação" |
| Orçamentos Aprovados | Orçamentos já aprovados |
| Produção em Andamento | Ordens de produção ativas |
| Contas a Receber | Soma dos valores pendentes a receber |
| Contas a Pagar | Soma dos valores pendentes a pagar |
| Saldo Projetado | Diferença entre receber e pagar |
| Faturamento Mensal | Total pago no mês atual |
| Faturamento Total | Total geral de valores já pagos |

> **Dica:** Clique no botão **Atualizar** no final da página para atualizar todos os valores.

## 1.4 Navegação — Barra Lateral

O sistema usa uma **barra lateral** (sidebar) à esquerda para navegação. Ela está organizada em grupos com ícones:

```
┌──────────────────┐
│  [Logo]          │
│  Lety Studio 3D  │
│                  │
│  📊 Dashboard    │
│──────────────────│
│  CADASTROS       │
│  👥 Clientes     │
│  📦 Estoque      │
│  🖨 Impressoras  │
│  🏢 Fornecedores │
│  🔧 Composição   │
│──────────────────│
│  OPERACIONAL     │
│  🛒 Compras      │
│  📋 Orçamentos   │
│  📝 Pedidos      │
│  🏭 Produção     │
│  🏷 Prod. Acab.  │
│──────────────────│
│  FINANCEIRO      │
│  💰 Financeiro   │
│  📈 Relatórios   │
│──────────────────│
│  ⚙ Config        │
│                  │
│  🎨 Trocar Estilo│
└──────────────────┘
```

Para navegar, basta **clicar** no item desejado na barra lateral. O item ativo fica destacado com uma cor diferente.

> **Dica:** Você pode mudar o visual da barra lateral em Configurações > Temas ou clicando em "Trocar Estilo" no final da barra.

---

# Capítulo 2 — Cadastros

## 2.1 Clientes

A tela de cadastro de clientes permite cadastrar, editar e excluir clientes do seu estúdio.

### Layout da Tela

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Cadastro de Clientes                             │
│                                                                     │
│  Nome do Cliente                                                    │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Telefone              Email                                        │
│  ┌──────────────────┐  ┌──────────────────────────────────────┐   │
│  │ (11)99999-9999   │  │                                      │   │
│  └──────────────────┘  └──────────────────────────────────────┘   │
│                                                                     │
│  Endereço                                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  CPF / CNPJ                                                        │
│  ┌──────────┐ ┌──────────────────────────────────────────────┐    │
│  │ CPF  ▼   │ │ 000.000.000-00                               │    │
│  └──────────┘ └──────────────────────────────────────────────┘    │
│                                                                     │
│  Observações                                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  [ Salvar ] [ Excluir ] [ Carregar ] [ Atualizar ]                 │
│                                                                     │
│  ┌────┬──────────┬───────────┬──────────┬──────────┬──────────┐   │
│  │ ID │ Nome     │ Telefone  │ Email    │ Endereço │ CPF/CNPJ │   │
│  ├────┼──────────┼───────────┼──────────┼──────────┼──────────┤   │
│  │0001│ João     │ 119999... │ joao@... │ Rua A... │ 123...   │   │
│  │0002│ Maria    │ 119888... │ maria@.. │ Rua B... │ 456...   │   │
│  └────┴──────────┴───────────┴──────────┴──────────┴──────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### Campos

| Campo | Descrição |
|-------|-----------|
| Nome do Cliente | Nome completo (obrigatório) |
| Telefone | Formato automático: (00)00000-0000 |
| Email | Endereço de email |
| Endereço | Endereço completo |
| CPF/CNPJ | Selecione CPF ou CNPJ no combo; a máscara é aplicada automaticamente |
| Observações | Notas livres sobre o cliente |

### Botões

| Botão | O que faz |
|-------|----------|
| **Salvar** | Cria um novo cliente com os dados preenchidos |
| **Carregar** | Preenche o formulário com os dados do cliente selecionado na tabela |
| **Atualizar** | Salva as alterações do cliente carregado |
| **Excluir** | Remove o cliente selecionado |

### Tabela

A tabela mostra todos os clientes cadastrados com as colunas: ID, Nome, Telefone, Email, Endereço, CPF/CNPJ, Observações e Data de Cadastro.

### Como Cadastrar um Cliente

1. Preencha o campo **Nome** (obrigatório).
2. Preencha os demais campos desejados.
3. Clique em **Salvar**.
4. Uma mensagem de sucesso será exibida.

### Como Editar um Cliente

1. **Clique** na linha do cliente na tabela.
2. Clique em **Carregar**. Os campos serão preenchidos automaticamente.
3. Altere os campos desejados.
4. Clique em **Atualizar**.

### Como Excluir um Cliente

1. **Clique** na linha do cliente na tabela.
2. Clique em **Excluir**.
3. Confirme a exclusão na janela que aparece.

> **Atenção:** Não é possível excluir um cliente que possua orçamentos ativos (não cancelados). Cancele os orçamentos primeiro.

---

## 2.2 Estoque (Matéria-Prima)

A tela de Estoque gerencia todos os materiais usados na produção: filamentos, resinas, embalagens, etc.

### Layout da Tela

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Estoque                                     │
│                                                                     │
│  Nome do Material                                                   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Auto-preenchido (Tipo + Cor)                               │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Tipo                     Cor                                      │
│  ┌──────────────────┐[+][Editar][Excluir] ┌──────────────────┐    │
│  │ Filamento    ▼   │                      │ Preto            │    │
│  └──────────────────┘                      └──────────────────┘    │
│                                                                     │
│  Classificação           Qtd. Inicial      Unidade                 │
│  ┌──────────────────┐  ┌──────────────┐  ┌──────────┐             │
│  │ Filamento    ▼   │  │ 50           │  │ Kg   ▼   │             │
│  └──────────────────┘  └──────────────┘  └──────────┘             │
│                                                                     │
│  Valor Inicial (R$)                                                │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 75,00                                                      │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Custo Unitário (atual)                                            │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ R$ 1,50/g                    (calculado automaticamente)    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  Fornecedor          Observação                                     │
│  ┌──────────────┐  ┌───────────────────────────────────────────┐  │
│  │          ▼   │  │                                           │  │
│  └──────────────┘  └───────────────────────────────────────────┘  │
│                                                                     │
│  ☑ Material Ativo                                                  │
│                                                                     │
│  [ Salvar ] [ Carregar ] [ Atualizar ] [ Excluir ] [ Importar CSV ]│
│  [ Receber Material ] [ Dar Baixa ]                                │
│                                                                     │
│  ┌────┬──────────┬──────┬─────┬────┬─────┬──────┬──────┬──────┐  │
│  │ ID │ Nome     │ Tipo │ Cor │Clas│Qtd  │Valor │Custo │Estoq │  │
│  ├────┼──────────┼──────┼─────┼────┼─────┼──────┼──────┼──────┤  │
│  │0001│PLA Pret  │Filam │Pret │Fil │  50 │75,00 │1,50/g│45,000│  │
│  └────┴──────────┴──────┴─────┴────┴─────┴──────┴──────┴──────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Campos

| Campo | Descrição |
|-------|-----------|
| Nome do Material | Preenchido automaticamente (Tipo + Cor). Somente leitura. |
| Tipo | Tipo do material (ex: Filamento, Resina). Combo editável com autocomplete. |
| Cor | Cor do material (ex: Preto, Azul). |
| Classificação | Categoria do material (ex: Filamento, Resina). Combo editável. |
| Qtd. Inicial | Quantidade da primeira compra. Para novas compras, use o módulo Compras. |
| Unidade | Kg, Gr ou Un. |
| Valor Inicial (R$) | Valor total pago na primeira compra. |
| Custo Unitário | **Calculado automaticamente** pelo sistema (valor / quantidade). |
| Fornecedor | Selecione um fornecedor cadastrado. |
| Observação | Notas livres. |
| Material Ativo | Desmarque para desativar o material (não aparece em orçamentos). |

### Botões

| Botão | O que faz |
|-------|----------|
| **Salvar Material** | Cria um novo material |
| **Carregar Material** | Preenche o formulário com o item clicado na tabela (duplo-clique) |
| **Atualizar Material** | Salva as alterações do material carregado |
| **Excluir Material** | Remove o material (se não estiver em uso) |
| **Importar CSV** | Importa materiais de um arquivo CSV ou Excel (.xlsx) |
| **Receber Material** | Abre diálogo para entrada de estoque com atualização de custo |
| **Dar Baixa** | Abre diálogo para redução manual de estoque |

### Como Cadastrar um Material

1. Selecione o **Tipo** (ex: Filamento) e preencha a **Cor** (ex: Preto).
2. O campo **Nome** será preenchido automaticamente como "Filamento Preto".
3. Selecione a **Classificação**.
4. Preencha a **Qtd. Inicial** e o **Valor Inicial**.
5. O **Custo Unitário** será calculado automaticamente.
6. Clique em **Salvar Material**.

### Como Receber Material (Entrada de Estoque)

O botão **Receber Material** abre um diálogo para dar entrada em estoque:

```
┌─────────────────────────────────────────────────────────────┐
│              Receber Material                                │
│                                                             │
│  Selecione o material e informe a quantidade:               │
│                                                             │
│  ┌────┬──────────────┬───────────────┬──────────┬────────┐ │
│  │ ID │ Nome         │ Estoque Atual │ Classe   │ Custo  │ │
│  ├────┼──────────────┼───────────────┼──────────┼────────┤ │
│  │0001│ PLA Preto    │ 45,000 Kg     │ Filamento│ R$1,50 │ │
│  │0002│ ABS Branco   │ 20,000 Kg     │ Filamento│ R$2,00 │ │
│  └────┴──────────────┴───────────────┴──────────┴────────┘ │
│                                                             │
│  Quantidade:    [ __________ ]                              │
│  Valor Unit. (R$): [ __________ ]                           │
│                                                             │
│  [ Confirmar ]  [ Cancelar ]                                │
└─────────────────────────────────────────────────────────────┘
```

1. **Selecione** o material na tabela.
2. Informe a **Quantidade** recebida.
3. Informe o **Valor Unitário** da compra (ou deixe vazio para usar o custo atual).
4. Clique em **Confirmar**.

> **Dica:** O sistema calcula automaticamente o **custo médio ponderado**. Se você compra 50g a R$1,00/g e já tinha 50g a R$1,50/g, o novo custo será R$1,25/g.

### Como Dar Baixa no Estoque

1. Clique em **Dar Baixa**.
2. Selecione o material na tabela.
3. Informe a quantidade a ser reduzida.
4. Clique em **Confirmar**.

### Importar CSV

O botão **Importar CSV** aceita arquivos `.csv` ou `.xlsx`. O sistema:
- Detecta automaticamente as colunas (Nome, Tipo, Cor, Classificação, etc.)
- Calcula o custo unitário
- Ignora materiais duplicados
- Exibe um relatório com o resultado

> **Atenção:** Materiais vinculados a orçamentos ou produções não podem ser excluídos. Remova os vínculos primeiro.

---

## 2.3 Impressoras

Cadastro de impressoras 3D com cálculo automático de custo por hora.

### Layout da Tela

```
┌─────────────────────────────────────────────────────────────────────┐
│                  Cadastro de Impressoras                            │
│                                                                     │
│  Nome                Modelo                                         │
│  ┌──────────────────┐ ┌──────────────────────────────────────┐    │
│  │ Ender 3 Pro      │ │ Creality                             │    │
│  └──────────────────┘ └──────────────────────────────────────┘    │
│                                                                     │
│  Consumo (Watts)     Custo por hora                                │
│  ┌──────────────────┐ ┌──────────────────────────────────────┐    │
│  │ 360              │ │ R$ 0,27          (auto)              │    │
│  └──────────────────┘ └──────────────────────────────────────┘    │
│                                                                     │
│  Velocidade média    Valor da impressora                           │
│  ┌──────────────────┐ ┌──────────────────────────────────────┐    │
│  │ 60               │ │ 2.500,00                             │    │
│  └──────────────────┘ └──────────────────────────────────────┘    │
│                                                                     │
│  Vida útil (horas)   Valor do kWh                                  │
│  ┌──────────────────┐ ┌──────────────────────────────────────┐    │
│  │ 5000             │ │ 0,75                                 │    │
│  └──────────────────┘ └──────────────────────────────────────┘    │
│                                                                     │
│  ☑ Impressora Ativa                                                │
│                                                                     │
│  [ Salvar ] [ Excluir ] [ Carregar ] [ Atualizar ]                 │
│                                                                     │
│  ┌────┬──────────┬────────┬──────┬────────┬────────┬───────┐     │
│  │ ID │ Nome     │ Modelo │Watts │Custo/H │Velocid │ Ativa │     │
│  └────┴──────────┴────────┴──────┴────────┴────────┴───────┘     │
└─────────────────────────────────────────────────────────────────────┘
```

### Campos

| Campo | Descrição |
|-------|-----------|
| Nome | Nome identificador da impressora |
| Modelo | Modelo/fabricante |
| Consumo (Watts) | Consumo de energia em watts |
| Custo por hora | **Calculado automaticamente** a partir do consumo e valor do kWh |
| Velocidade média | Velocidade de impressão (mm/s ou similar) |
| Valor da impressora | Preço de compra da máquina |
| Vida útil (horas) | Tempo estimado de vida útil |
| Valor do kWh | Custo do quilowatt-hora na sua região |
| Impressora Ativa | Desmarque para desativar |

> **Dica:** O campo "Custo por hora" é calculado automaticamente quando você preenche o Consumo e o Valor do kWh. Não é necessário preenchê-lo manualmente.

### Como Cadastrar uma Impressora

1. Preencha **Nome** e **Modelo**.
2. Informe o **Consumo em Watts** e o **Valor do kWh**.
3. O **Custo por hora** será calculado automaticamente.
4. Preencha **Valor da impressora** e **Vida útil**.
5. Clique em **Salvar**.

---

## 2.4 Fornecedores

Cadastro de fornecedores de materiais.

### Layout da Tela

```
┌─────────────────────────────────────────────────────────────────────┐
│                  Cadastro de Fornecedores                           │
│                                                                     │
│  [ Salvar ] [ Carregar ] [ Atualizar ] [ Excluir ] [ Recarregar ]  │
│  [ Novo ]                                                          │
│                                                                     │
│  ┌────┬──────────┬───────────┬──────────┬──────────┬──────────┐   │
│  │ ID │ Nome     │ CNPJ      │ Telefone │ Email    │ Contato  │   │
│  ├────┼──────────┼───────────┼──────────┼──────────┼──────────┤   │
│  │0001│ Filament │ 12.345... │ 11999... │ fil@...  │ João     │   │
│  └────┴──────────┴───────────┴──────────┴──────────┴──────────┘   │
│                                                                     │
│  Nome:                                                             │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│  CNPJ:                Telefone:                                    │
│  ┌──────────────────┐ ┌──────────────────────────────────────┐    │
│  │                  │ │                                      │    │
│  └──────────────────┘ └──────────────────────────────────────┘    │
│  Email:               Contato:                                    │
│  ┌──────────────────┐ ┌──────────────────────────────────────┐    │
│  │                  │ │                                      │    │
│  └──────────────────┘ └──────────────────────────────────────┘    │
│  Endereço:                                                         │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│  Observações:                                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                                                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### Campos

| Campo | Descrição |
|-------|-----------|
| Nome | Nome do fornecedor (obrigatório) |
| CNPJ | Cadastro Nacional de Pessoa Jurídica |
| Telefone | Telefone de contato |
| Email | Email de contato |
| Endereço | Endereço completo |
| Contato | Pessoa de contato no fornecedor |
| Observações | Notas livres |

### Como Cadastrar

1. Clique em **Novo** para limpar o formulário.
2. Preencha o **Nome** (obrigatório) e os demais campos.
3. Clique em **Salvar**.

### Como Editar

1. **Clique** na linha do fornecedor na tabela (ou dê dois cliques).
2. Os campos serão preenchidos automaticamente.
3. Altere o que precisar.
4. Clique em **Atualizar**.

> **Atenção:** Fornecedores vinculados a compras não podem ser excluídos.

---

## 2.5 Composição Padrão

A Composição Padrão define os itens e parâmetros que entram automaticamente em todo orçamento. É como um "modelo base" para os cálculos de custo.

### O que é a Composição?

A composição é formada por duas partes:

1. **Itens** — produtos/serviços que compõem o custo (ex: embalagem, cola, acabamento)
2. **Parâmetros** — percentuais e valores usados nos cálculos

### Layout da Tela

```
┌─────────────────────────────────────────────────────────────────────┐
│        Composição Padrão — Base para Orçamentos                    │
│                                                                     │
│  Itens da Composição                                               │
│  (Itens que compõem o custo base de todo orçamento)                │
│                                                                     │
│  ┌────────────────┬──────┬─────────┬──────────┬──────────┐        │
│  │ Descrição      │ Qtde │ Peso(g) │Tempo(min)│Custo(R$) │        │
│  ├────────────────┼──────┼─────────┼──────────┼──────────┤        │
│  │ Embalagem      │  1   │   10    │    5     │  0,50    │        │
│  │ Cola quente    │  1   │    5    │    3     │  0,30    │        │
│  │ Acabamento     │  1   │    0    │   10     │  1,00    │        │
│  └────────────────┴──────┴─────────┴──────────┴──────────┘        │
│                                                                     │
│  [ Adicionar do Estoque ] [ Adicionar Manualmente ]                │
│  [ Editar Item ] [ Remover Item ]                                  │
│                                                                     │
│  Parâmetros Padrão                                                 │
│  Taxa de Falhas (%):       [ 2,00 ]                                │
│  Taxa de Manutenção (%):   [ 1,00 ]                                │
│  Taxa de Acabamento (%):   [ 5,00 ]                                │
│  Custo de Modelagem (R$):  [ 0,00 ]                                │
│  Valor kWh (R$):           [ 0,75 ]                                │
│  Horas Trabalho/Dia:       [ 8 ]                                   │
│  Dias Trabalho/Mês:        [ 20 ]                                  │
│  Meses para Retorno:       [ 12 ]                                  │
│                                                                     │
│  [ Salvar Composição Padrão ]                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Parâmetros Explicados

| Parâmetro | O que significa |
|-----------|----------------|
| Taxa de Falhas (%) | Percentual adicionado ao custo para cobrir falhas de impressão |
| Taxa de Manutenção (%) | Percentual para custos de manutenção das impressoras |
| Taxa de Acabamento (%) | Percentual para custos de acabamento (lixamento, pintura) |
| Custo de Modelagem (R$) | Valor fixo de modelagem 3D |
| Valor kWh (R$) | Custo do quilowatt-hora |
| Horas Trabalho/Dia | Horas produtivas por dia |
| Dias Trabalho/Mês | Dias úteis por mês |
| Meses para Retorno | Meses para payback do investimento na impressora |

### Como Adicionar um Item

**Do Estoque:**
1. Clique em **Adicionar do Estoque**.
2. Selecione um material na tabela.
3. Preencha quantidade, peso, tempo e custo.
4. Clique em **Confirmar**.

**Manualmente:**
1. Clique em **Adicionar Manualmente**.
2. Preencha descrição, quantidade, peso, tempo e custo.
3. Clique em **Salvar**.

> **Dica:** Os itens da composição padrão são carregados automaticamente ao criar um novo orçamento. Você pode personalizar a composição individualmente em cada orçamento.

---

# Capítulo 3 — Compras

A tela de Compras gerencia pedidos de compra para fornecedores. Quando uma compra é recebida, o estoque é atualizado automaticamente e uma conta a pagar é criada.

### Layout da Tela

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Compras                                     │
│                                                                     │
│  [ Nova Compra ] [ Carregar ] [ Salvar ] [ Receber ] [ Excluir ]   │
│  [ Recarregar ]                                                     │
│                                                                     │
│  ┌────┬──────────────┬──────────┬──────────┬──────────┬──────────┐ │
│  │ ID │ Fornecedor   │ Data     │ Total    │ Status   │ Vencim.  │ │
│  ├────┼──────────────┼──────────┼──────────┼──────────┼──────────┤ │
│  │0001│ Filamentos   │2026-06-01│ R$450,00 │ Pendente │2026-07-01│ │
│  │0002│ Resinas SA   │2026-05-15│ R$200,00 │ Recebido │2026-06-15│ │
│  └────┴──────────────┴──────────┴──────────┴──────────┴──────────┘ │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Fornecedor: [ Filamentos Ltda ▼ ] [Novo Forn] [Editar Forn]│   │
│  │                                                             │   │
│  │ Data Compra:  [ 01/06/2026 ]    Vencimento: [ 01/07/2026 ] │   │
│  │                                                             │   │
│  │ Observações:  [ _________________________________ ]         │   │
│  │                                                             │   │
│  │ ┌── Itens da Compra ──────────────────────────────────┐    │   │
│  │ │ [ Adicionar Item ] [ Remover Item ]                 │    │   │
│  │ │ ┌────┬──────────────┬──────────┬──────────┬───────┐ │    │   │
│  │ │ │ ID │ Material     │ Qtd      │ Valor Un │ Total │ │    │   │
│  │ │ ├────┼──────────────┼──────────┼──────────┼───────┤ │    │   │
│  │ │ │    │ PLA Preto    │ 2        │ R$85,00  │R$170  │ │    │   │
│  │ │ │    │ ABS Branco   │ 1        │ R$90,00  │R$90   │ │    │   │
│  │ │ └────┴──────────────┴──────────┴──────────┴───────┘ │    │   │
│  │ │                                                     │    │   │
│  │ │ Total: R$ 260,00                                    │    │   │
│  │ └─────────────────────────────────────────────────────┘    │   │
│  │                                                             │   │
│  │ Status: Pendente                                            │   │
│  │ Conta Pagar: —                                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### Como Criar uma Compra

1. Clique em **Nova Compra**.
2. Selecione o **Fornecedor** (ou crie um novo com "Novo Forn").
3. Ajuste a **Data da Compra** e o **Vencimento**.
4. Clique em **Adicionar Item** para cada material.
5. No diálogo de item:
   - Selecione o material (ou clique em **Novo Material** para criar).
   - Informe a **Quantidade** e o **Valor Unitário**.
   - Clique em **Adicionar**.
6. Clique em **Salvar**.

### Botão "Novo Material"

O botão **Novo Material** no diálogo de item permite criar um material rapidamente sem sair da tela de compras:

```
┌─────────────────────────────────────┐
│         Novo Material               │
│                                     │
│  Nome: [ Auto-preenchido ]          │
│  Tipo: [ Filamento ▼ ]              │
│  Cor:  [ Preto ]                    │
│  Classificação: [ Filamento ▼ ]     │
│  Unidade: [ Kg ▼ ]                  │
│                                     │
│  [ Criar ]  [ Cancelar ]            │
└─────────────────────────────────────┘
```

### Como Receber uma Compra

1. **Carregue** a compra clicando na tabela.
2. Clique em **Receber**.
3. Confirme a operação.

O sistema irá:
- **Atualizar o estoque** dos materiais (quantidade + custo médio ponderado)
- **Criar uma Conta a Pagar** no módulo Financeiro
- Alterar o status para **Recebido**

> **Atenção:** Apenas compras com status "Pendente" podem ser recebidas. Compras já recebidas não podem ser alteradas.

### Status da Compra

| Status | Significado |
|--------|------------|
| Pendente | Compra registrada, aguardando recebimento |
| Recebido | Material recebido, estoque atualizado |

---

# Capítulo 4 — Orçamentos

A tela de Orçamentos é a mais complexa do sistema. Ela calcula automaticamente o custo de produção e o preço de venda de cada produto.

### Layout da Tela

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Cadastro de Orçamentos                           │
│                                                                     │
│  Nº Orçamento    Cliente                    Impressora              │
│  ┌────────────┐  ┌────────────────────────┐ ┌──────────────────┐   │
│  │ 0001       │  │ João Silva (0001)  ▼   │ │ Ender 3 Pro  ▼  │   │
│  └────────────┘  └────────────────────────┘ └──────────────────┘   │
│                         [Novo Cliente]                              │
│                                                                     │
│  Produtos                                                          │
│  ┌────────────────────────────────────────────┐ [+][-]             │
│  │ Caneca Personalizada x2                    │                    │
│  │ Caneca Personalizada x1                    │                    │
│  └────────────────────────────────────────────┘                    │
│  Total Produtos: [ R$ 450,00 ]              [+ Produtos]           │
│                                                                     │
│  Produto         Qtd  Link                                          │
│  ┌─────────────┐ ┌──┐ ┌──────────────────────────────────────┐    │
│  │ Caneca Pers │ │ 2│ │ https://...                          │    │
│  └─────────────┘ └──┘ └──────────────────────────────────────┘    │
│                                                                     │
│  Material              Peso(g)  Tempo    Valor g                   │
│  ┌───────────────────┐ ┌──────┐ ┌──────┐ ┌──────────┐ [Remover]  │
│  │ PLA Preto     ▼   │ │  50  │ │ 120  │ │ R$1,50/g │             │
│  └───────────────────┘ └──────┘ └──────┘ └──────────┘             │
│                                                                     │
│  [ Adicionar Material ] [ Itens da Composição ] [ Calculadora ]    │
│                                                                     │
│  Peso Total  Tempo Total  Valor de Custo                           │
│  ┌────────┐  ┌─────────┐  ┌──────────────┐                        │
│  │ 100    │  │ 240     │  │ R$ 150,00    │                        │
│  └────────┘  └─────────┘  └──────────────┘                        │
│                                                                     │
│  Total Material   Total Operacional  Total Investimento            │
│  ┌─────────────┐  ┌───────────────┐  ┌─────────────────┐          │
│  │ R$ 75,00    │  │ R$ 25,00      │  │ R$ 10,00        │          │
│  └─────────────┘  └───────────────┘  └─────────────────┘          │
│                                                                     │
│  Valor Final  Valor Venda c/ Desc.  Desconto   % Desc.            │
│  ┌──────────┐  ┌─────────────────┐  ┌────────┐ ┌──────┐          │
│  │ R$300,00 │  │ R$270,00        │  │ R$30,00│ │10,00%│          │
│  └──────────┘  └─────────────────┘  └────────┘ └──────┘          │
│                                                                     │
│  Prazo Entrega          Observações     ☐ Custo Interno            │
│  ┌──────────────────┐  ┌──────────────────────────────────────┐   │
│  │ 2026-07-15       │  │                                      │   │
│  └──────────────────┘  └──────────────────────────────────────┘   │
│                                                                     │
│  [ Salvar ] [ Atualizar ] [ Carregar ] [ Novo Orçamento ]         │
│  [ Excluir ] [ Exportar PDF ] [ Ajuste CI ] [ Resumo Materiais ]  │
│                                                                     │
│  ┌──┬────┬────────┬────────┬────────┬──────┬──────┬──────┐       │
│  │  │ ID │ Nº     │ Cliente│ Status │Custo │Desc. │Final │       │
│  ├──┼────┼────────┼────────┼────────┼──────┼──────┼──────┤       │
│  │+ │0001│ 0001   │ João   │Aguard. │R$150 │R$30  │R$270 │       │
│  └──┴────┴────────┴────────┴────────┴──────┴──────┴──────┘       │
└─────────────────────────────────────────────────────────────────────┘
```

### Campos Principais

| Campo | Descrição |
|-------|-----------|
| Nº do Orçamento | Gerado automaticamente |
| Cliente | Selecione um cliente cadastrado (combo com autocomplete) |
| Impressora | Selecione a impressora que será usada |
| Produto | Nome do produto (ex: "Caneca Personalizada") |
| Qtd | Quantidade de unidades |
| Link | Link de referência do produto (opcional) |
| Material | Material do estoque (apenas filamentos) |
| Peso (g) | Peso em gramas por unidade |
| Tempo | Tempo de impressão em minutos ou HH:MM |
| Custo Interno | Marque para produção interna (não gera conta a receber) |

### Múltiplos Produtos

Um orçamento pode conter **vários produtos**. Use os botões **+** e **-** ao lado da lista de produtos para adicionar ou remover. Cada produto tem seus próprios materiais, quantidades e descontos.

### Diálogo "Itens da Composição"

O botão **Itens da Composição** abre um diálogo detalhado com:

```
┌─────────────────────────────────────────────────────────────────┐
│         Composição do Orçamento — 0001                          │
│                                                                 │
│  Itens da Composição                                            │
│  ┌────────────────┬────┬───────┬───────┬────────┬───────┐     │
│  │ Descrição      │Qtd │Peso(g)│Tempo  │Custo Un│Subtot │     │
│  ├────────────────┼────┼───────┼───────┼────────┼───────┤     │
│  │ PLA Preto      │ 1  │  50   │ 120   │ R$1,50 │R$75   │     │
│  │ Embalagem      │ 1  │  10   │   5   │ R$0,50 │R$0,50 │     │
│  └────────────────┴────┴───────┴───────┴────────┴───────┘     │
│                                                                 │
│  Falhas: [2]%  Manut.: [1]%  Acab.: [5]%  kWh: [0,75]        │
│  h/dia: [8]  d/mês: [20]    [Habilitar Edição]                │
│                                                                 │
│  % Lucro: [100]    C. Modelagem: [R$ 0,00]                    │
│                                                                 │
│  ┌─ Consolidado de Custos ──────────────────────────────────┐  │
│  │ Total Material: R$ 75,50                                 │  │
│  │ Total Operacional: R$ 25,30                              │  │
│  │ Total Investimento: R$ 10,00                             │  │
│  │                                                          │  │
│  │ Custo Produção: R$ 110,80                                │  │
│  │ Lucro (100%): R$ 110,80                                  │  │
│  │ Valor Final: R$ 221,60                                   │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  [ Aplicar ]  [ Cancelar ]                                      │
└─────────────────────────────────────────────────────────────────┘
```

> **Dica:** Os parâmetros (falhas, manutenção, etc.) são carregados da Composição Padrão, mas podem ser editados individualmente clicando em "Habilitar Edição".

### "Resumo Materiais"

O botão **Resumo Materiais** mostra um resumo de todos os materiais necessários para o orçamento e verifica se o estoque é suficiente.

### Exportar PDF

1. Selecione um orçamento na tabela.
2. Clique em **Exportar PDF**.
3. Escolha onde salvar o arquivo.
4. O PDF será gerado e aberto automaticamente.

### Aprovar um Orçamento

Para aprovar um orçamento, vá até a tela de **Pedidos** (Capítulo 5).

Ao aprovar:
- O status muda para "Aprovado"
- Uma **ordem de produção** é criada automaticamente
- Uma **conta a receber** é criada no Financeiro (exceto para custo interno)
- O orçamento fica **bloqueado para edição**

> **Atenção:** Orçamentos aprovados não podem ser excluídos. Cancele-os primeiro pela tela de Pedidos.

### Status do Orçamento

| Status | Significado |
|--------|------------|
| Aguardando Aprovação | Orçamento criado, aguardando aprovação do cliente |
| Aprovado | Aprovado — gera produção e conta a receber |
| Cancelado | Cancelado — não pode ser aprovado |

---

# Capítulo 5 — Pedidos

A tela de Pedidos mostra todos os orçamentos em formato de tabela, permitindo filtrar, aprovar e cancelar.

### Layout da Tela

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Pedidos                                     │
│                                                                     │
│  Filtrar Status: [ Todos ▼ ]                                       │
│                                                                     │
│  ┌──┬────┬────────┬──────────┬────────────┬───┬──────────┬──────┐ │
│  │  │ ID │ Nº     │ Cliente  │ Status     │ ! │ Produto  │Valor │ │
│  ├──┼────┼────────┼──────────┼────────────┼───┼──────────┼──────┤ │
│  │  │0001│ 0001   │ João     │[Aguard.▼] │   │ Caneca   │R$270 │ │
│  │  │0002│ 0002   │ Maria    │[Aprovado▼]│ ✅│ Vaso     │R$150 │ │
│  │  │0003│ 0003   │ Pedro    │[Cancel.▼] │   │ Action   │R$500 │ │
│  └──┴────┴────────┴──────────┴────────────┴───┴──────────┴──────┘ │
│                                                                     │
│  [ Aprovar ] [ Cancelar ] [ Recarregar ] [ Ver Itens ]             │
└─────────────────────────────────────────────────────────────────────┘
```

### Colunas da Tabela

| Coluna | Descrição |
|--------|-----------|
| (checkbox) | Para seleção (não visível — selecione clicando na linha) |
| ID | Identificador do orçamento |
| Nº | Número do orçamento |
| Cliente | Nome do cliente |
| Status | Combo dropdown para alterar status diretamente |
| Alerta | ✅ para aprovados, ⚠️ para prazo vencido |
| Produto | Nome(s) do(s) produto(s) |
| Valor | Valor final do pedido |
| Prazo Entrega | Data prevista |
| Data Criação | Data de criação |
| Data Aprovação | Data em que foi aprovado |
| Produção | "Sim" se existe ordem de produção |

### Como Aprovar Pedidos

1. **Selecione** um ou mais pedidos na tabela (clique na linha).
2. Clique em **Aprovar**.
3. Confirme a operação.

O sistema irá:
- Alterar o status para "Aprovado"
- Criar ordens de produção
- Criar contas a receber (exceto para custo interno)

### Como Cancelar Pedidos

1. **Selecione** um ou mais pedidos.
2. Clique em **Cancelar**.
3. Confirme a operação.

O sistema irá:
- Cancelar todas as produções vinculadas
- Cancelar todas as contas a receber vinculadas
- Se houver produção finalizada, perguntar se deseja reverter o estoque

### Botão "Ver Itens"

O botão **Ver Itens** abre um diálogo mostrando todos os produtos do pedido:

```
┌─────────────────────────────────────────────────────────────┐
│          Itens do Pedido #0001 — João Silva                 │
│                                                             │
│  ┌────┬──────────────────┬──────────┬──────────────┬────┐  │
│  │ #  │ Produto          │ Valor    │ Status       │Link│  │
│  ├────┼──────────────────┼──────────┼──────────────┼────┤  │
│  │0001│ Caneca Personal. │ R$150,00 │[Aprovado ▼]  │http│  │
│  │0002│ Caneca Personal. │ R$120,00 │[Aguard.  ▼]  │    │  │
│  └────┴──────────────────┴──────────┴──────────────┴────┘  │
│                                                             │
│  Status Geral: Em Processo                                  │
│  Valor Total: R$ 270,00                                     │
│                                                             │
│  [ Fechar ]                                                 │
└─────────────────────────────────────────────────────────────┘
```

> **Dica:** Você pode alterar o status de cada produto individualmente pelo diálogo "Ver Itens".

### Cores de Status

As linhas da tabela podem ter cores diferentes:
- **Verde** — Pedido aprovado
- **Amarelo** — Prazo se aproximando (≥50% do tempo decorrido)
- **Vermelho** — Prazo muito próximo ou vencido (≥80%)
- **Cinza** — Pedido cancelado

---

# Capítulo 6 — Produção

A tela de Produção gerencia as ordens de produção. Aqui você inicia, acompanha o progresso e finaliza a produção.

### Layout da Tela

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Produção                                    │
│                                                                     │
│  ┌──┬────┬────────┬──────────┬──────────┬──────────┬────────────┐ │
│  │  │ ID │ Orçam. │ Cliente  │ Produto  │ Status   │ Progresso  │ │
│  ├──┼────┼────────┼──────────┼──────────┼──────────┼────────────┤ │
│  │  │0001│ 0001   │ João     │ Caneca   │Em Produção│   2/4     │ │
│  │  │0002│ 0002   │ Maria    │ Vaso     │Aguardando │   0/1     │ │
│  │  │0003│ 0003   │ Pedro    │ Action   │Finalizado │   3/3     │ │
│  └──┴────┴────────┴──────────┴──────────┴──────────┴────────────┘ │
│                                                                     │
│  [ Iniciar ] [ Pausar ] [ Retomar ] [ Finalizar ] [ Cancelar ]    │
│  [ Ver Orçamento ] [ Recarregar ] [ Ver Itens ]                    │
└─────────────────────────────────────────────────────────────────────┘
```

### Colunas da Tabela

| Coluna | Descrição |
|--------|-----------|
| ID | Identificador do orçamento vinculado |
| Orçamento | Número do orçamento |
| Cliente | Nome do cliente |
| Produto | Nome(s) do(s) produto(s) |
| Status | Status geral da produção |
| Progresso | Unidades produzidas / total (ex: 2/4) |
| Data Início | Quando a produção foi iniciada |
| Previsão | Data prevista de conclusão |
| Prazo Entrega | Prazo combinado com o cliente |
| Data Final | Data de finalização |
| Valor | Valor total do pedido |
| Link Produto | Link de referência |
| Observações | Notas da produção |

### Status da Produção

| Status | Significado |
|--------|------------|
| Aguardando | Produção criada, aguardando início |
| Em Produção | Em andamento |
| Pausado | Temporariamente pausado |
| Finalizado | Concluído |
| Cancelado | Cancelado |

### Como Iniciar uma Produção

1. **Selecione** a produção na tabela.
2. Clique em **Iniciar**.
3. O sistema exibirá o diálogo de **Confirmar Baixa de Material**:

```
┌─────────────────────────────────────────────────────────────┐
│        Confirmar Baixa de Material — Pedido #0001           │
│                                                             │
│  ┌──────────────────┬───────────┬──────────┬─────┬────────┐│
│  │ Material         │ Necessário│ Estoque  │ Unid│ Status ││
│  ├──────────────────┼───────────┼──────────┼─────┼────────┤│
│  │ PLA Preto        │ 100,000   │ 150,000  │ Kg  │  OK    ││
│  │ ABS Branco       │  50,000   │  30,000  │ Kg  │Faltam  ││
│  └──────────────────┴───────────┴──────────┴─────┴────────┘│
│                                                             │
│  ⚠ Estoque insuficiente. Realize a compra antes de iniciar.│
│                                                             │
│  [ Confirmar Baixa ]  [ Cancelar ]                          │
└─────────────────────────────────────────────────────────────┘
```

4. Revise os materiais e quantidades.
5. Se houver estoque insuficiente, o botão "Confirmar Baixa" ficará desabilitado.
6. Se tudo estiver OK, clique em **Confirmar Baixa**.

> **Atenção:** A baixa de estoque é **obrigatória** ao iniciar a produção. O sistema bloqueia se não houver material suficiente.

### Botões de Controle

| Botão | O que faz | Status necessário |
|-------|----------|------------------|
| **Iniciar** | Inicia a produção + baixa estoque | Aguardando |
| **Pausar** | Pausa a produção | Em Produção |
| **Retomar** | Retoma uma produção pausada | Pausado |
| **Finalizar** | Marca como concluída | Em Produção ou Pausado |
| **Cancelar** | Cancela todas as produções do pedido | Qualquer |

### Botão "Ver Itens" — Controle de Progresso

O botão **Ver Itens** abre o diálogo mais importante da produção:

```
┌─────────────────────────────────────────────────────────────┐
│        Itens da Produção — Pedido #0001 — João Silva        │
│                                                             │
│  ┌────┬──────────────────┬──────────────┬──────────┬──────┐│
│  │ #  │ Produto          │ Status       │ Progresso│Prev. ││
│  ├────┼──────────────────┼──────────────┼──────────┼──────┤│
│  │0001│ Caneca Personal. │ Em Produção  │  2/4     │07/15 ││
│  │0002│ Caneca Personal. │ Aguardando   │  0/2     │07/15 ││
│  └────┴──────────────────┴──────────────┴──────────┴──────┘│
│                                                             │
│  Dica: clique esquerdo no progresso = +1 | clique direito=-1│
│                                                             │
│  Status Geral: Em Produção                                  │
│  [ Fechar ]                                                 │
└─────────────────────────────────────────────────────────────┘
```

**Como usar o progresso:**
- **Clique esquerdo** na coluna "Progresso" → incrementa +1 unidade
- **Clique direito** na coluna "Progresso" → decrementa -1 unidade
- Quando o progresso atinge o alvo (ex: 4/4), o status muda automaticamente para "Finalizado"
- Se você decrementar de um status "Finalizado", ele volta para "Em Produção"

> **Dica:** O progresso é por produto individual. Se um pedido tem 2 produtos com quantidades diferentes, cada um tem seu próprio contador.

### Cancelar Produção

1. Selecione a produção.
2. Clique em **Cancelar**.
3. Se houver produções finalizadas, o sistema perguntarar se deseja **reverter o estoque** de matéria-prima.

> **Atenção:** O cancelamento é em cascata — cancela todas as produções vinculadas ao pedido.

---

# Capítulo 7 — Produtos Acabados

A tela de Produtos Acabados mostra os produtos que foram finalizados na produção e entraram no estoque de produtos prontos.

### Layout da Tela

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Produtos Acabados                                │
│                                                                     │
│  ┌──┬──────────────────┬──────────┬──────────────┬──────────┬────┐│
│  │  │ Produto          │ Qtd      │ Custo Unit.  │Valor Vend│Data││
│  ├──┼──────────────────┼──────────┼──────────────┼──────────┼────┤│
│  │  │ Caneca Personal. │ 4        │ R$ 35,00     │ R$ 70,00 │06/0││
│  │  │ Vaso Decorativo  │ 2        │ R$ 25,00     │ R$ 50,00 │06/0││
│  └──┴──────────────────┴──────────┴──────────────┴──────────┴────┘│
│                                                                     │
│  [ Vender ] [ Recarregar ]                                         │
└─────────────────────────────────────────────────────────────────────┘
```

### Como um Produto Chega Aqui?

Quando uma produção é **finalizada** na tela de Produção, o produto automaticamente entra no estoque de Produtos Acabados.

### Como Vender um Produto

1. **Selecione** o produto na tabela.
2. Clique em **Vender**.
3. Informe a quantidade e o valor da venda.
4. O sistema criará automaticamente uma **conta a receber** no Financeiro.

---

# Capítulo 8 — Financeiro

A tela Financeiro possui **3 abas**: Contas a Receber, Contas a Pagar e Fluxo de Caixa.

### Layout da Tela

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Financeiro                                   │
│                                                                     │
│  ┌──────────────────┬──────────────────┬──────────────────┐        │
│  │ Contas a Receber │ Contas a Pagar   │ Fluxo de Caixa   │        │
│  └──────────────────┴──────────────────┴──────────────────┘        │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ (Conteúdo da aba selecionada)                               │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

## 8.1 Contas a Receber

```
┌─────────────────────────────────────────────────────────────────────┐
│  ┌──┬────┬────────┬──────────┬──────────────┬──────────┬────────┐ │
│  │  │ ID │ Pedido │ Cliente  │ Descrição    │ Valor    │ Venc.  │ │
│  ├──┼────┼────────┼──────────┼──────────────┼──────────┼────────┤ │
│  │☐ │0001│ 0001   │ João     │ Pedido 0001  │ R$270,00 │07/15   │ │
│  │☐ │0002│ 0002   │ Maria    │ Pedido 0002  │ R$150,00 │07/20   │ │
│  └──┴────┴────────┴──────────┴──────────────┴──────────┴────────┘ │
│                                                                     │
│  [ Adicionar ] [ Editar ] [ Receber Selecionados ] [ Estornar ]    │
│  [ Recarregar ]                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Colunas

| Coluna | Descrição |
|--------|-----------|
| (checkbox) | Marque para selecionar |
| ID | Identificador da conta |
| Pedido | Número do orçamento vinculado |
| Cliente | Nome do cliente |
| Descrição | Descrição da conta |
| Valor | Valor a receber |
| Vencimento | Data de vencimento |
| Status | Combo para alterar status (Pendente, Pago, Vencido, Cancelado) |
| Data Pagamento | Data em que foi pago |

### Status das Contas a Receber

| Status | Transições válidas |
|--------|-------------------|
| Pendente | → Pago, Vencido, Cancelado |
| Vencido | → Pago, Cancelado |
| Pago | → Pendente (estorno) |
| Cancelado | (nenhuma) |

### Operações

| Botão | O que faz |
|-------|----------|
| **Adicionar** | Cria uma nova conta a receber manualmente |
| **Editar** | Altera os dados da conta selecionada |
| **Receber Selecionados** | Marca as contas selecionadas como "Pago" |
| **Estornar** | Reverte contas "Pago" para "Pendente" |

> **Dica:** As contas a receber são criadas automaticamente ao aprovar orçamentos. Normalmente não é necessário criar manualmente.

## 8.2 Contas a Pagar

```
┌─────────────────────────────────────────────────────────────────────┐
│  ┌──┬────┬──────────────┬──────────┬──────────┬──────────┬──────┐ │
│  │  │ ID │ Descrição    │ Valor    │ Vencim.  │Categoria │Status│ │
│  ├──┼────┼──────────────┼──────────┼──────────┼──────────┼──────┤ │
│  │☐ │0001│ Filamento PLA│ R$85,00  │07/01     │Material  │[A Pa]│ │
│  │☐ │0002│ Aluguel      │R$800,00  │06/05     │Fixa      │[Paga]│ │
│  └──┴────┴──────────────┴──────────┴──────────┴──────────┴──────┘ │
│                                                                     │
│  [ Adicionar ] [ Editar ] [ Pagar Selecionados ] [ Estornar ]      │
│  [ Excluir ] [ Recarregar ]                                        │
└─────────────────────────────────────────────────────────────────────┘
```

### Status das Contas a Pagar

| Status | Transições válidas |
|--------|-------------------|
| A Pagar | → Pago, Vencido, Cancelado |
| Vencido | → Pago, Cancelado |
| Pago | → A Pagar (estorno) |
| Cancelado | (nenhuma) |

> **Dica:** As contas a pagar são criadas automaticamente ao **receber compras** no módulo Compras.

## 8.3 Fluxo de Caixa

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ Total a      │  │ Total a      │  │ Saldo        │              │
│  │ Receber      │  │ Pagar        │  │ Projetado    │              │
│  │     💰       │  │     💸       │  │     📊       │              │
│  │  R$ 5.000    │  │  R$ 1.200    │  │  R$ 3.800    │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
│                                                                     │
│  [ Atualizar ]                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

O Fluxo de Caixa mostra:
- **Total a Receber** — soma de contas Pendentes e Vencidas
- **Total a Pagar** — soma de contas "A Pagar" e Vencidas
- **Saldo Projetado** — diferença entre receber e pagar

O saldo fica **verde** quando positivo e **vermelho** quando negativo.

---

# Capítulo 9 — Relatórios

A tela de Relatórios possui **2 abas**: Extrato Financeiro e Pedidos por Período.

### Layout da Tela

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Relatórios                                   │
│                                                                     │
│  De: [ 01/03/2026 ]  Até: [ 15/07/2026 ]                          │
│  Status: [ Todos ▼ ]  Cliente: [ Todos ▼ ]                        │
│  [ Filtrar ]                                                        │
│                                                                     │
│  ┌──────────────────────┬──────────────────────┐                   │
│  │ Extrato Financeiro   │ Pedidos por Período   │                   │
│  └──────────────────────┴──────────────────────┘                   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ (Conteúdo da aba selecionada)                               │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

## 9.1 Extrato Financeiro

Mostra a união de todas as contas a receber e a pagar no período filtrado.

```
┌─────────────────────────────────────────────────────────────────────┐
│  ┌──────────┬──────────────────┬──────────┬──────────┬──────────┐  │
│  │ Data     │ Descrição        │ Tipo     │ Valor    │ Status   │  │
│  ├──────────┼──────────────────┼──────────┼──────────┼──────────┤  │
│  │2026-06-01│ Pedido 0001      │ Receber  │ R$270,00 │ Pendente │  │
│  │2026-06-01│ Filamento PLA    │ Pagar    │ R$ 85,00 │ A Pagar  │  │
│  │2026-06-05│ Aluguel          │ Pagar    │ R$800,00 │ Pago     │  │
│  └──────────┴──────────────────┴──────────┴──────────┴──────────┘  │
│                                                                     │
│  Total a Receber: R$ 270,00 | Total a Pagar: R$ 885,00 |          │
│  Saldo: R$ -615,00                                                  │
└─────────────────────────────────────────────────────────────────────┘
```

## 9.2 Pedidos por Período

Mostra os orçamentos filtrados por data de criação, status e cliente.

```
┌─────────────────────────────────────────────────────────────────────┐
│  ┌────────┬──────────┬──────────┬──────────┬──────────┬──────────┐ │
│  │ Nº     │ Cliente  │ Valor    │ Status   │ Criação  │ Vencim.  │ │
│  ├────────┼──────────┼──────────┼──────────┼──────────┼──────────┤ │
│  │ 0001   │ João     │ R$270,00 │ Aprovado │2026-06-01│2026-07-15│ │
│  │ 0002   │ Maria    │ R$150,00 │ Aguard.  │2026-06-10│2026-07-20│ │
│  └────────┴──────────┴──────────┴──────────┴──────────┴──────────┘ │
│                                                                     │
│  Total de Pedidos: 2 | Valor Total: R$ 420,00                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Filtros

| Filtro | Descrição |
|--------|-----------|
| De / Até | Intervalo de datas |
| Status | Filtra por status do orçamento |
| Cliente | Filtra por nome do cliente |

---

# Capítulo 10 — Configurações

A tela de Configurações possui **5 páginas** acessíveis pelo menu à esquerda.

### Layout da Tela

```
┌─────────────────────────────────────────────────────────────────────┐
│                      Configurações                                  │
│                                                                     │
│  ┌──────────────┬────────────────────────────────────────────────┐ │
│  │ Menu         │                                                │ │
│  │              │                                                │ │
│  │ Tipos de     │  (Conteúdo da página selecionada)             │ │
│  │ Material     │                                                │ │
│  │              │                                                │ │
│  │ Classifi-    │                                                │ │
│  │ cações       │                                                │ │
│  │              │                                                │ │
│  │ Unidades     │                                                │ │
│  │              │                                                │ │
│  │ Categorias   │                                                │ │
│  │              │                                                │ │
│  │ Status       │                                                │ │
│  │ Orçamento    │                                                │ │
│  │              │                                                │ │
│  │ Status       │                                                │ │
│  │ Produção     │                                                │ │
│  │              │                                                │ │
│  │ 🎨 Aparência │                                                │ │
│  │ 🎭 Temas     │                                                │ │
│  │ 🏢 Empresa   │                                                │ │
│  │ ℹ Sobre      │                                                │ │
│  └──────────────┴────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

## 10.1 Tabelas de Referência

As tabelas de referência são listas usadas em combos pelo sistema. Você pode adicionar, editar e ativar/desativar itens.

| Tabela | O que gerencia |
|--------|---------------|
| Tipos de Material | Tipos de filamento/resina (ex: PLA, ABS, PETG) |
| Classificações | Categorias de material (ex: Filamento, Resina) |
| Unidades | Unidades de medida (Kg, Gr, Un) |
| Categorias de Despesa | Categorias para contas a pagar |
| Status de Orçamento | Status possíveis para orçamentos |
| Status de Produção | Status possíveis para produções |
| Formas de Pagamento | Formas de pagamento |

### Como Adicionar um Item

1. Selecione a tabela no menu à esquerda.
2. Clique em **+ Adicionar**.
3. Digite o nome e confirme.

### Como Editar um Item

1. Selecione o item na tabela.
2. Clique em **✏ Editar**.
3. Altere o nome e confirme.

### Como Ativar/Desativar um Item

1. Selecione o item na tabela.
2. Clique em **🔄 Ativar / Desativar**.
3. Ou clique diretamente na coluna "Ativo" da tabela.

> **Dica:** Itens desativados não aparecem nos combos, mas continuam existindo no banco de dados.

## 10.2 Aparência

A página de Aparência permite personalizar as cores da barra de navegação.

```
┌─────────────────────────────────────────────────────────────────────┐
│  Cor do Título                                                      │
│  [■] Clique para escolher a cor                                     │
│                                                                     │
│  Cores da Barra de Navegação                                        │
│  [■] Fundo da Barra        [■] Fundo (hover)                       │
│  [■] Texto dos Botões      [■] Texto (hover)                       │
│  [■] Fundo (ativo)         [■] Texto (ativo)                       │
│  [■] Borda (ativo)                                                 │
│                                                                     │
│  [↺ Resetar Cores (padrão de fábrica)]                              │
└─────────────────────────────────────────────────────────────────────┘
```

- **Clique** em um botão de cor para abrir o seletor de cores.
- **Clique com o botão direito** para opções de gradiente.
- Use **Resetar Cores** para voltar ao padrão de fábrica.

## 10.3 Temas

A página de Temas oferece **11 temas pré-definidos**:

| Tema | Descrição |
|------|-----------|
| Dark Elegance | Escuro profissional com detalhes azuis (padrão) |
| Midnight Purple | Gradiente roxo escuro |
| Ocean Breeze | Azul marinho clean |
| Emerald Modern | Verde escuro natural |
| Ruby Fire | Vermelho escuro intenso |
| Slate Minimal | Cinza charcoal minimalista |
| Tropical Teal | Teal vibrante |
| Amber Sunset | Laranja queimado quente |
| Nordic Frost | Azul gelado claro |
| Rose Garden | Rosa dusty suave |
| Cyber Slate | Azul cobalto escuro |

Para aplicar um tema, basta **clicar** no card desejado.

## 10.4 Empresa

A página Empresa permite configurar os dados que aparecem nos PDFs e na interface.

```
┌─────────────────────────────────────────────────────────────────────┐
│  Logo da Empresa                                                    │
│  [Logo Preview]  [ Alterar Logo ]                                   │
│                                                                     │
│  Nome Fantasia                                                      │
│  [ Lety Studio 3D ]                                                │
│                                                                     │
│  Razão Social                                                       │
│  [ ________________________________________________ ]               │
│                                                                     │
│  CPF / CNPJ                                                         │
│  [ CNPJ ▼ ] [ 00.000.000/0000-00 ]                                │
│                                                                     │
│  Endereço                                                           │
│  [ ________________________________________________ ]               │
│                                                                     │
│  Telefone                                                           │
│  [ (11)99999-9999 ]                                                │
│                                                                     │
│  E-mail                                                             │
│  [ contato@letystudio.com.br ]                                     │
│                                                                     │
│  Website                                                            │
│  [ www.letystudio.com.br ]                                         │
│                                                                     │
│  Nome do Usuário (responsável pelos orçamentos)                    │
│  [ João da Silva ]                                                 │
└─────────────────────────────────────────────────────────────────────┘
```

| Campo | Descrição |
|-------|-----------|
| Logo | Imagem que aparece na barra lateral e nos PDFs |
| Nome Fantasia | Nome exibido na barra lateral |
| Razão Social | Nome legal da empresa |
| CPF/CNPJ | Documento da empresa |
| Endereço | Endereço completo |
| Telefone | Telefone de contato |
| E-mail | Email de contato |
| Website | Site da empresa |
| Nome do Usuário | Nome de quem assina os orçamentos |

## 10.5 Sobre

A página Sobre exibe informações sobre o sistema:

- **Nome:** Lety Studio 3D ERP
- **Versão:** versão atual do sistema
- **Release:** data da última atualização
- **Tipo de banco:** SQLite (Local) ou Supabase PostgreSQL (Cloud)
- **Stack:** Python 3.14 + PySide6

---

## Glossário

| Termo | Significado |
|-------|------------|
| Orçamento | Proposta de preço para um cliente |
| Pedido | Orçamento aprovado |
| Produção | Ordem de fabricação de um produto |
| Composição | Conjunto de itens e parâmetros que formam o custo |
| Custo Interno | Orçamento para produção interna (estoque), sem venda |
| Baixa de Estoque | Redução da quantidade de material |
| Receber Material | Entrada de material no estoque |
| Custo Médio Ponderado | Método de cálculo de custo: (estoque_antigo × custo_antigo + nova_qtd × novo_custo) / total |
| Cascata | Operação que afeta registros vinculados (ex: cancelar orçamento cancela produção e contas) |

---

## Atalhos e Dicas Gerais

1. **Duplo-clique** em tabelas geralmente carrega o item no formulário.
2. Use **Recarregar** quando a tabela parecer desatualizada.
3. O sistema salva localmente — não é necessário "salvar" manualmente, exceto nos formulários.
4. Campos marcados como "auto" ou "calculado" não devem ser editados manualmente.
5. Antes de excluir qualquer registro, verifique se ele não está vinculado a outros registros.
6. O botão **Exportar PDF** na tela de Orçamentos gera um arquivo profissional para enviar ao cliente.

---

*Manual do Usuário — ERP Lety Studio 3D — Versão 1.4.2*
