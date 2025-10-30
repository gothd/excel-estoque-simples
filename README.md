# 📘 GUIA DO USUÁRIO: SISTEMA DE GESTÃO DE VAREJO

**Versão:** 1.2 (Compatível com Excel 365 / Excel Online)

Este guia orienta sobre como utilizar e configurar seu sistema automatizado de controle de estoque, compras e vendas.

## 1. INÍCIO RÁPIDO E IMPORTAÇÃO

### A. Para Usuários do Excel 365 / Excel Online:

1.  **Acessar:** Faça login no seu portal Microsoft 365.
2.  **Abrir Arquivo:** Clique em **`Arquivo > Abrir`** (ou **`Carregar`**) e selecione este arquivo `.xlsx`.
3.  **Sincronização:** O Excel Online garantirá que todas as fórmulas dinâmicas e Validações de Dados funcionem corretamente.

### B. Regras Essenciais (Para evitar erros):

* **NÃO** altere ou apague o conteúdo das **colunas de fundo colorido** nas abas de movimentação (elas contêm fórmulas automáticas).
* **NÃO** use a tecla `Delete` nas colunas de fórmula (mesmo que a célula esteja vazia). Para limpar dados, use `Delete` **apenas** nas colunas de entrada (brancas).
* **NÃO** insira novos produtos **diretamente** na aba `Movimentações`. Cadastre-os primeiro na aba `Cadastro`.

---

## 2. CONFIGURAÇÃO INICIAL (Aba `Painel`)

A aba **`Painel`** contém as duas variáveis mestras que controlam o sistema:

| Variável | Célula | Objetivo |
| :--- | :--- | :--- |
| **`MargemLucroGeral`** | **A2** | Define o Retorno sobre o Investimento (ROI) desejado. (Ex: Digite `0,45` para 45%). Este valor calcula a **`SUGESTÃO DE VENDA`** em Movimentações. |
| **`EstoqueMinimo`** | **K2** | Define o limite mínimo de estoque para disparo do alerta. Se o saldo de um produto cair abaixo deste número, ele aparecerá em **`⚠️ PRODUTOS EM ALERTA DE REPOSIÇÃO`**. |

---

## 3. FLUXO DE TRABALHO DIÁRIO (Aba `Movimentações`)

### A. Validações e Automações

| Coluna | Nome | Função | Alerta de Erro |
| :--- | :--- | :--- | :--- |
| **TIPO (B)** | `TIPO` | Lista Suspensa. Escolha **COMPRA** ou **VENDA**. | N/A |
| **FORNECEDOR (D)** | `FORNECEDOR` | Lista Suspensa. **Aparece somente** se o `TIPO` for **COMPRA**. | Permite deixar em branco para flexibilidade. |
| **QTDE. (E)** | `Quantidade` | **AVISO DE SEGURANÇA:** Se o `TIPO` for **VENDA** e você digitar uma quantidade **menor** que o **`ÚLTIMO CUSTO`** (Coluna I), a célula ficará destacada. *Lembre-se: O custo não pode ser maior que a venda, e a quantidade não deve ser menor que o custo unitário (Se for uma venda completa).* | Destaca a célula se a venda é menor que o custo unitário. |
| **CUSTO UNIT. (F)** | `CUSTO UNIT.` | Se o `TIPO` for **COMPRA**, alerta (destaque amarelo) se o custo digitado for **diferente** do valor na aba `Cadastro`. | Destaca a célula. |
| **SUGESTÃO DE VENDA (J)** | `SUGESTÃO` | **CÁLCULO AUTOMÁTICO.** Não edite. Retorna o `CUSTO UNIT.` + `MargemLucroGeral`. | N/A |
| **FORMA PAGAMENTO (N)** | `PAGAMENTO` | Lista Suspensa de opções fixas. | **Bloqueia** a entrada se o valor não estiver na lista. |

---

### B. Lógica da Formatação Condicional (Corrigida)

A FC na coluna **`QTDE.`** (F) foi corrigida para usar as referências relativas.

**Fórmula Aplicada:** `=E($B2="VENDA"; $F2<$I2)`

* **O que significa:** Se você registra uma **VENDA** (`$B2="VENDA"`) e a **`QTDE.`** (F2) for **menor** que o valor do **`ÚLTIMO CUSTO`** (I2), a célula em F2 será destacada.

---

## 4. RELATÓRIOS E FECHAMENTO

* **Aba `Cadastro`:** Mantenha os preços e informações dos produtos atualizados.
* **Aba `Relatório Mensal`:** Use a **Lista Suspensa** na coluna **`NOME DO FORNECEDOR`** para filtrar os custos e compras totais por fornecedor.

### 🔒 ENVIO PARA CONTABILIDADE

1.  **CRIAR CÓPIA:** Salve uma cópia do arquivo.
2.  **COLAR VALORES:** Copie o conteúdo da aba **`Relatório Mensal`** e cole como **Valores** em uma nova aba para remover todas as fórmulas.
3.  **LIMPAR:** Exclua as abas não necessárias (ex: `Movimentações`, `Cadastro`) da cópia.
4.  **ENVIAR:** Envie o arquivo seguro com apenas dados de fechamento.