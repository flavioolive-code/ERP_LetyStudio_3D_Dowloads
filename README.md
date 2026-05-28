# ERP Lety Studio 3D — Instalador v1.4.5

Sistema ERP para gestão de estúdio de impressão 3D.

## Download

Baixe o instalador em [Releases](https://github.com/flavioolive-code/ERP_LetyStudio_3D_Dowloads/releases) ou use o arquivo na pasta `installer/`.

## Documentação

- `docs/manual-funcional-e2e.md` — Manual funcional completo (Markdown)
- `docs/manual-funcional-e2e.pdf` — Manual funcional completo (PDF)

## Requisitos

- Windows 10 ou superior (64 bits)
- 4 GB RAM mínimo
- 500 MB espaço em disco

## Instalação

1. Execute `LetyStudio3D-Setup-v1.4.5.exe`
2. Siga as instruções do instalador
3. O banco de dados SQLite será criado automaticamente na primeira execução

## Versão

**v1.4.5** (28/05/2026)

## Changelog

### v1.4.5
- Bugfix: Valor Venda c/ Desconto não auto-preenche mais ao limpar/tabular campos de desconto
- `_obter_base_desconto()` retorna valor fresco × quantidade
- Campos de desconto vazios não mais disparam re-preenchimento

### v1.4.4
- Bugfix: Remoção de produto liberada em orçamentos "Aguardando Aprovação"
- Cascade delete nos itens vinculados ao remover o produto
