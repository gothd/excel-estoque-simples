# 📘 EXCEL ESTOQUE SIMPLES - GUIA RÁPIDO (Versão Final)

## 📌 As 3 Regras de Ouro (O que NUNCA fazer)

1.  **NÃO** altere ou apague o conteúdo das **colunas de fundo colorido**. Elas contêm fórmulas automáticas.
2.  **NÃO** renomeie as abas.
3.  **NÃO** insira novos produtos **diretamente** na aba `Movimentações`.

---

## 🟢 FLUXO DE TRABALHO: 3 ETAPAS SIMPLES

### ETAPA 1: CONFIGURAÇÃO E CADASTRO

#### **Configuração (Aba `Painel`):**

1.  **Margem de Lucro (ROI):** Na célula **A2**, ajuste a **Margem de Lucro Geral** (ROI) que você deseja (Ex: digite `0,5` para 50%).
    * *Esta margem (nomeada `MargemLucroGeral`) calcula a **`SUGESTÃO DE VENDA`** na aba Movimentações.*
2.  **Estoque Mínimo (Alerta):** Na célula **K2** (próximo ao título **`⚠️ PRODUTOS EM ALERTA DE REPOSIÇÃO`**), defina o **Estoque Mínimo** desejado (Ex: `5` unidades).
    * *Este valor (nomeado `EstoqueMinimo`) define o limite que dispara o alerta na lista de reposição.*

#### **Cadastros:**
* **Produtos (Aba `Cadastro`):** Preencha **`NOME DO PRODUTO`** e preços.
* **Fornecedores (Aba `Fornecedores`):** Preencha **`NOME DO FORNECEDOR`**.

---

### ETAPA 2: REGISTRAR COMPRAS E VENDAS (Aba `Movimentações`)

1.  **TIPO:** Use a Lista Suspensa para escolher **COMPRA** ou **VENDA**.
2.  **PRODUTO:** Use a Lista Suspensa para selecionar o produto.
3.  **FORNECEDOR:** A **Lista Suspensa** só aparece se o **`TIPO`** for **COMPRA**.
4.  **`SUGESTÃO DE VENDA`:** Coluna preenchida automaticamente com o preço de venda recomendado (ROI).
5.  **`FORMA PAGAMENTO`:** Escolha uma opção da Lista Suspensa. Não é permitido digitar valores inválidos.

---

### ETAPA 3: ANALISAR RESULTADOS (Abas `Painel` e `Relatório Mensal`)

* **Aba `Painel`:**
    * Visualize o lucro, estoque e as duas variáveis de configuração (**Margem de Lucro Geral** e **Estoque Mínimo**).
    * Consulte a lista **`⚠️ PRODUTOS EM ALERTA DE REPOSIÇÃO`** para saber quais itens estão abaixo do limite configurado em K2.
* **Aba `Relatório Mensal`:** Acompanhe o resumo financeiro por mês e o relatório de custos por fornecedor.

---

## 🔒 COMO ENVIAR PARA A CONTABILIDADE

1.  **CRIAR CÓPIA:** Duplique o arquivo.
2.  **COLAR VALORES:** Copie o conteúdo da aba **`Relatório Mensal`** e cole como **Valores** em uma nova aba.
3.  **LIMPAR:** Exclua as outras abas da cópia.
4.  **ENVIAR:** Salve e envie o arquivo.