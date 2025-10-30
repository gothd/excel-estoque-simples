
# 📘 EXCEL ESTOQUE SIMPLES - GUIA RÁPIDO (Versão Final)

Bem-vindo ao seu sistema de gestão automatizada. Basta seguir estas 3 etapas no seu dia a dia.

## 📌 As 3 Regras de Ouro (O que NUNCA fazer)

1.  **NÃO** altere ou apague o conteúdo das **colunas de fundo colorido**. Elas contêm fórmulas automáticas.
2.  **NÃO** renomeie as abas (`Cadastro`, `Movimentações`, `Fornecedores`, etc.).
3.  **NÃO** insira novos produtos **diretamente** na aba `Movimentações`. Cadastre-os primeiro na aba `Cadastro`.

---

## 🟢 FLUXO DE TRABALHO: 3 ETAPAS SIMPLES

### ETAPA 1: CADASTRO INICIAL (Abas `Cadastro` e `Fornecedores`)

* **Para Produtos (Aba `Cadastro`):**
    * Preencha o **NOME DO PRODUTO** (Obrigatório), **PREÇO CUSTO (UNID)** e **PREÇO VENDA**.
* **Para Fornecedores (Aba `Fornecedores`):**
    * Preencha a coluna **`NOME DO FORNECEDOR`** (Obrigatório).
    * Os campos ENDEREÇO, TELEFONE, CNPJ e E-MAIL são opcionais.

---

### ETAPA 2: REGISTRAR COMPRAS E VENDAS (Aba `Movimentações`)

Esta é a aba de trabalho diário.

1.  **DATA e QTDE.:** Insira a data e a quantidade.
2.  **TIPO:** Use a **Lista Suspensa** para escolher **COMPRA** ou **VENDA**.
3.  **PRODUTO:** Use a **Lista Suspensa** para selecionar o produto.
4.  **FORNECEDOR (Novo Recurso!):**
    * **Se TIPO for COMPRA:** A **Lista Suspensa de Fornecedores aparecerá**. Selecione o nome ou deixe o campo vazio (se o fornecedor não for rastreado).
    * **Se TIPO for VENDA:** O campo **ficará inativo** e deve ser deixado em branco.

---

### ETAPA 3: ANALISAR RESULTADOS (Abas `Painel` e `Relatório Mensal`)

Todos os resultados são atualizados automaticamente.

* **Aba `Painel`:**
    * Visão geral de lucro, custo e a **Tabela de Alerta** (produtos com estoque baixo).
* **Aba `Relatório Mensal`:**
    * Acompanhe o resumo financeiro por mês.
    * **Relatório de Compras por Fornecedor:**
        * **Para pesquisar:** Na coluna `NOME DO FORNECEDOR`, use a **Lista Suspensa** para selecionar um fornecedor.
        * A coluna `TOTAL COMPRADO (R$)` será atualizada automaticamente com os custos totais.

---

## 🔒 COMO ENVIAR PARA A CONTABILIDADE

1.  **CRIAR CÓPIA:** Duplique o arquivo Excel original e chame a cópia de `Relatorio_Contador_Mês.xlsx`.
2.  **COLAR VALORES:** Na cópia, crie uma aba `EXPORTAR - CONTADOR`. Copie o conteúdo da aba **`Relatório Mensal`** e cole na nova aba usando **Colar Especial > Valores** (isso remove as fórmulas de custo e estoque).
3.  **LIMPAR:** Exclua as abas `Painel`, `Cadastro`, `Movimentações` e `Fornecedores` da cópia.
4.  **ENVIAR:** Salve e envie o arquivo seguro.

***