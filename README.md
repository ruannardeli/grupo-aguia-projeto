# Projeto Grupo Águia — Análise Funcional e Gestão de Projetos

Estudo de caso prático de transformação digital para uma operação real de atacado de pronta entrega, conduzido com práticas de **Análise Funcional**, **Gestão de Projetos (Kanban/Scrumban)** e modelagem independente de plataforma.

## Visão Geral (Mini Project Charter)
* **Objetivo de Negócio:** Reduzir a dependência de memória, anotações em papel e retrabalho na operação diária do atacado, mantendo a simplicidade de uso na rua como requisito central.
* **Independência de Plataforma:** As regras de negócio são desenhadas de forma agnóstica (com o Salesforce atuando como laboratório de validação) para suportar futura implantação em uma plataforma financeiramente viável para um atacado pequeno.
* **Gestão e Ferramentas:** GitHub Issues + GitHub Projects (Kanban: `Backlog` → `Discovery` → `Refinamento` → `Em Desenvolvimento` → `Homologação` → `Concluído`) e Miro (fluxogramas *TO-BE*).
* **Fora de Escopo (Fase Atual):** ERP completo, emissão fiscal interna (mantida externa no Emissor Sebrae) e módulo complexo de cotações com fornecedores.

---

## Status do Projeto
* **Estado Técnico (Org Salesforce):** Baseline de 11/09/2026 inalterada (Nova Venda, Financeiro/Recebimento, Cadastro CNPJ e Relatórios validados).
* **Estado Funcional (`EP-01`):** Especificação funcional, critérios de aceite, roteiros de teste e fluxogramas *TO-BE* concluídos *(pendente de implementação técnica e testes em sistema)*.
* **Estado Funcional (EP-02):** Especificação funcional, critérios de aceite, roteiros de teste e fluxogramas *TO-BE* concluídos *(pendente de implementação técnica e testes em sistema)*.
---

## Épico EP-01: Produtos, Embalagens e Estoque

### Histórias de Usuário Especificadas
* **`[US-01]` Modelagem de Produtos, Unidade-Base e Embalagens:** Controle de estoque inteiro na Unidade-Base, visualização no **Formato A** (ex.: `4 Fardos + 77 un`), embalagens configuráveis por uso (Compra/Venda), pré-seleção de embalagem padrão na venda e *Soft Block* de ±15% no preço.
* **`[US-02]` Movimentações de Estoque (*Ledger*):** Saldo somente leitura atualizado via extrato de movimentações (Entrada por Compra, Saída por Venda automática, Ajuste restrito ao Gerente/Dono e Estorno auditável), custo pré-preenchido e *Soft Block* de entrada baseado no `Estoque_Padrao__c` (+20%).
* **`[US-03]` Reposição do Carro e Lembretes de Compra:** Lista acumulada de reposição do veículo (com botão único de conclusão e histórico da última reposição, sem alterar saldo) e painel de lembretes de compra por **Ciclo Fixo** ou **Estoque Baixo** exibindo o déficit exato.

### Fluxogramas Funcionais (TO-BE)

#### 1. Entrada por Compra (`US-02`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff

    A(["Operador: Início - Chegou mercadoria do fornecedor"]):::operador
    B["Operador: Abre tela 'Entrada por Compra'<br/>e escolhe o Produto"]:::operador
    C["Sistema: Filtra embalagens de Compra e<br/>pré-preenche o último Preço de Custo"]:::sistema
    D["Operador: Informa Embalagem, Quantidade<br/>e (se mudou) o novo Custo"]:::operador
    E{"Sistema: Saldo + Entrada ultrapassa<br/>Estoque Padrão em > 20%?"}:::sistema
    F["Sistema: Exibe Alerta de Confirmação (Soft Block)"]:::sistema
    G{"Operador: Confirma mesmo assim?"}:::operador
    H["Sistema: Converte p/ Unidade-Base, cria Movimentação<br/>de Entrada, soma no Saldo e atualiza Custo (se alterado)"]:::sistema
    I(["Sistema: Fim - Estoque atualizado (Formato A)"]):::sistema

    A --> B --> C --> D --> E
    E -->|"Sim"| F --> G
    E -->|"Não (ou sem Estoque Padrão)"| H
    G -->|"Não (editar quantidade)"| D
    G -->|"Sim"| H
    H --> I
```

#### 2. Nova Venda e Reposição do Carro (`US-01` + `US-02` + `US-03`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff

    A(["Operador: Inicia Nova Venda para o cliente<br/>e seleciona o Produto"]):::operador
    B["Sistema: Pré-seleciona Embalagem Padrão<br/>de Venda e Preço Padrão"]:::sistema
    C["Operador: Confirma ou altera Embalagem,<br/>Quantidade e Preço Praticado"]:::operador
    D{"Sistema: Estoque suficiente na Unidade-Base?"}:::sistema
    E["Sistema: Bloqueia e exibe alerta<br/>de estoque insuficiente"]:::sistema
    F{"Sistema: Preço varia mais de 15% do padrão?"}:::sistema
    G["Sistema: Exibe alerta de confirmação (Soft Block)"]:::sistema
    H{"Operador: Confirma preço?"}:::operador
    I["Sistema: Conclui venda, converte p/ Unidade-Base,<br/>cria Movimentação de Saída, abate Saldo e acumula item<br/>na Lista de Reposição do Carro"]:::sistema
    J["Operador: Ao recarregar o veículo, acessa a lista<br/>e clica em 'Concluir Reposição'"]:::operador
    K{"Operador: Confirma conclusão da reposição?"}:::operador
    L["Sistema: Cancela e mantém lista aberta"]:::sistema
    M(["Sistema: Fim - Zera lista atual (sem alterar saldo<br/>de estoque) e salva em 'Última Reposição Concluída'"]):::sistema

    A --> B --> C --> D
    D -->|"Não"| E --> C
    D -->|"Sim"| F
    F -->|"Não"| I
    F -->|"Sim"| G --> H
    H -->|"Não"| C
    H -->|"Sim"| I
    I --> J --> K
    K -->|"Não"| L
    K -->|"Sim"| M
```

#### 3. Lembretes e Sugestão de Compra (`US-03`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff

    A(["Sistema: Monitoramento automático<br/>(virada do dia ou baixa de estoque)"]):::sistema
    B{"Sistema: Qual o Tipo de Gatilho de Compra<br/>do produto?"}:::sistema
    C{"Sistema: Chegou a data prevista de pedido?"}:::sistema
    C1(["Sistema: Nenhuma ação<br/>(segue monitorando)"]):::sistema
    D{"Sistema: Saldo atual <= Estoque Mínimo?"}:::sistema
    D1(["Sistema: Nenhuma ação<br/>(segue monitorando)"]):::sistema
    E["Sistema: Calcula déficit exato (Estoque Padrão - Saldo Atual<br/>no Formato A) e exibe alerta no painel 'Lembretes de Compra'"]:::sistema
    F["Operador: Acessa painel 'Lembretes de Compra'<br/>e (opcional) filtra por Fornecedor Principal"]:::operador
    G["Operador: Analisa o déficit exato e decide<br/>a quantidade real a pedir"]:::operador
    H(["Operador: Realiza pedido ao fornecedor<br/>(aguarda entrega para iniciar Fluxo 1 - Entrada por Compra)"]):::operador

    A --> B
    B -->|"Ciclo Fixo"| C
    C -->|"Não"| C1
    C -->|"Sim"| E
    B -->|"Estoque Baixo"| D
    D -->|"Não"| D1
    D -->|"Sim"| E
    E --> F --> G --> H
```

#### 4. Ajuste Manual e Estorno (`US-02`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff

    A(["Operador: Identifica divergência no estoque físico<br/>ou erro em movimentação já salva"]):::operador
    B{"Operador: Qual tipo de correção precisa fazer?"}:::operador

    E1["Operador: Abre movimentação salva<br/>(edição/exclusão bloqueadas) e clica em 'Estornar'"]:::operador
    E2{"Sistema: Movimentação já foi estornada antes?"}:::sistema
    E3(["Sistema: Bloqueia estorno duplicado"]):::sistema
    E4["Operador: Informa Motivo e confirma estorno"]:::operador
    E5["Sistema: Cria Movimentação inversa vinculada à original,<br/>marca como estornada e atualiza Saldo"]:::sistema
    E6(["Sistema: Lançamento estornado com histórico auditável"]):::sistema

    A1{"Sistema: Usuário tem perfil Gerente/Dono?"}:::sistema
    A2(["Sistema: Ação bloqueada/oculta (acesso negado)"]):::sistema
    A3["Operador: Informa Produto, Embalagem,<br/>Diferença e Motivo"]:::operador
    A4["Sistema: Converte p/ Unidade-Base, cria Movimentação<br/>de Ajuste e atualiza Saldo"]:::sistema
    A5(["Sistema: Estoque ajustado com histórico auditável"]):::sistema

    A --> B
    B -->|"Estornar Lançamento"| E1 --> E2
    E2 -->|"Sim"| E3
    E2 -->|"Não"| E4 --> E5 --> E6
    B -->|"Ajuste Manual (Avaria/Perda)"| A1
    A1 -->|"Não"| A2
    A1 -->|"Sim"| A3 --> A4 --> A5
```

## Backlog Priorizado (Próximos Épicos)
1. **Conta Corrente na Account + Evolução do Painel Gerencial**
2. **Conciliação de PIX** (separar informado vs. conferido)
3. **Estornos, Correções e Trocas (Venda e Financeiro)**
4. **Rotas de Visita** (semanais, quinzenais e sob demanda)
5. **Emissão Assistida de Pedidos de Compra** (geração de pedido para WhatsApp/PDF a partir da sugestão)
6. **Saneamento e Carga de Dados** (levantamento real de catálogo, fatores e estoques padrão pré *Go-Live*)

---

## Épico EP-02: Conta Corrente na Account + Evolução do Painel Gerencial

### Histórias de Usuário Especificadas
* **`[US-04]` Conta Corrente Limpa na Account, Produtos Frequentes e Exceção de Preço por Cliente:** Bloco de Saldo Devedor e Vendas em Aberto com visibilidade condicional (aparece em destaque no topo apenas quando `Saldo Devedor > 0` e desaparece completamente quando quitado), Histórico Financeiro recolhido em aba secundária, priorização automática dos produtos comprados nos últimos 90 dias e modelo de **Preço Padrão Global (`X`) + Exceção por Cliente (`Y`)** (`Preco_Cliente__c`), mantendo o campo editável na venda e a Trava Suave (±15%) sobre o preço-base carregado.
* **`[US-05]` Painel Financeiro Gerencial (Devedores, Faturamento e Resultado):** Abertura padrão no **Mês Atual** (com filtros rápidos para **Hoje** e **Semana Atual** + gráfico de vendas por dia), totais consolidados de Faturamento, Custo dos Produtos Vendidos, **Resultado Binário (Verde `> 0` / Vermelho `<= 0`)** preparado para futuro módulo fiscal (`Impostos = 0`), **Total Recebido** como observação de caixa, congelamento automático do custo na venda (*Snapshot* — `Custo_Unitario_Epoca__c`) e bloco geral de Devedores independente do filtro de período.
* **`[US-06]` Painel Geral de Estoque com Semáforo Visual:** Visão unificada de todos os produtos ativos no **Formato A** com sinalização automática (**🔴 Vermelho** `<= Mínimo`, **🟡 Amarelo** entre Mínimo e Padrão, **🟢 Verde** `>= Padrão` e **Sem cor/Neutro** para produtos sem metas), ordenação padrão por criticidade com desempate alfabético (A–Z), filtros por Cor/Fornecedor, busca por nome, alternância para A–Z e detalhamento comercial (Custo, Venda Padrão, Ganho em R$ e % de Margem) + extrato *Ledger* ao clicar no item.

### Fluxogramas Funcionais (TO-BE)

#### 5. Conta Corrente na Account, Produtos Frequentes e Preço (`US-04` + Snapshot `US-05`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff

    A(["Operador: Abre cadastro do cliente (Account)"]):::operador
    B{"Sistema: Saldo Devedor > 0?"}:::sistema
    C["Sistema: Exibe Saldo Devedor e Vendas em Aberto no topo<br/>(Histórico Financeiro segue recolhido na aba secundária)"]:::sistema
    D["Sistema: Oculta completamente o bloco de cobrança<br/>(Tela limpa; Histórico Financeiro segue recolhido na aba)"]:::sistema
    E{"Operador: Qual ação deseja fazer?"}:::operador

    H1["Operador: Abre aba recolhida 'Histórico Financeiro'"]:::operador
    H2(["Sistema: Exibe vendas anteriores, valores praticados,<br/>recebimentos e aplicações"]):::sistema

    V1["Sistema: Busca compras dos últimos 90 dias e ordena<br/>Produtos Frequentes no topo (cliente novo vê lista padrão)"]:::sistema
    V2["Operador: Seleciona Produto e Embalagem"]:::operador
    V3{"Sistema: Existe preço diferenciado ativo (Y)<br/>para este cliente + embalagem?"}:::sistema
    V4["Sistema: Pré-preenche preço Y (Preço-Base = Y)<br/>mantendo o campo editável"]:::sistema
    V5["Sistema: Pré-preenche Preço Padrão global X (Preço-Base = X)<br/>mantendo o campo editável"]:::sistema
    V6["Operador: Mantém o preço ou edita só para esta venda<br/>(sem alterar cadastro fixo X ou Y)"]:::operador
    V7{"Sistema: Preço final varia mais de ±15%<br/>do Preço-Base carregado?"}:::sistema
    V8{"Operador: Alerta Trava Suave (±15%):<br/>Confirma o preço digitado?"}:::operador
    V9["Sistema: Conclui venda e grava Snapshot automático do custo<br/>vigente no item (Custo_Unitario_Epoca__c)"]:::sistema
    V10(["Sistema: Venda concluída com preço validado<br/>e custo histórico congelado"]):::sistema

    A --> B
    B -->|"Sim"| C --> E
    B -->|"Não (= 0)"| D --> E

    E -->|"Consultar Histórico"| H1 --> H2
    E -->|"Iniciar Nova Venda"| V1 --> V2 --> V3

    V3 -->|"Sim"| V4 --> V6
    V3 -->|"Não"| V5 --> V6

    V6 --> V7
    V7 -->|"Não"| V9 --> V10
    V7 -->|"Sim"| V8
    V8 -->|"Sim"| V9
    V8 -->|"Não"| V6
```

#### 6. Painel Financeiro Gerencial (`US-05`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef verde fill:#166534,stroke:#4ade80,color:#ffffff
    classDef vermelho fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Operador: Abre Painel Financeiro Gerencial"]):::operador
    B["Sistema: Carrega período padrão 'Mês Atual'"]:::sistema
    C["Operador: Mantém 'Mês Atual' ou alterna filtro<br/>para 'Hoje (Diário)' ou 'Semana Atual'"]:::operador

    D1["Sistema (Bloco do Período): Calcula totais consolidados<br/>Faturamento, Custo com Snapshot, Total Recebido (observação)<br/>e Gráfico de Vendas por Dia"]:::sistema
    D2["Sistema (Bloco Geral - independente do filtro):<br/>Carrega Total a Receber + Lista de Devedores (Saldo > 0)"]:::sistema

    E{"Sistema: Resultado Consolidado > 0?<br/>(Faturamento - Custo - Impostos, com Impostos = 0)"}:::sistema
    F1["Sistema: Exibe Resultado em VERDE<br/>(sem faixa amarela)"]:::verde
    F2["Sistema: Exibe Resultado em VERMELHO<br/>(sem faixa amarela)"]:::vermelho

    G{"Operador: Deseja abrir o cadastro<br/>de algum cliente devedor?"}:::operador
    H1(["Operador: Análise gerencial concluída"]):::operador
    H2["Operador: Clica no cliente na Lista de Devedores"]:::operador
    H3(["Sistema: Abre direto a Account do cliente<br/>(conecta ao Fluxo 5)"]):::sistema

    A --> B --> C
    C --> D1 --> E
    C --> D2 --> G

    E -->|"Sim"| F1 --> G
    E -->|"Não (<= 0)"| F2 --> G

    G -->|"Não"| H1
    G -->|"Sim"| H2 --> H3
```

#### 7. Painel Geral de Estoque com Semáforo Visual (`US-06`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef vermelho fill:#b91c1c,stroke:#fca5a5,color:#ffffff
    classDef amarelo fill:#a16207,stroke:#fde047,color:#ffffff
    classDef verde fill:#166534,stroke:#4ade80,color:#ffffff
    classDef neutro fill:#4b5563,stroke:#d1d5db,color:#ffffff

    A(["Operador: Abre Painel Geral de Estoque"]):::operador
    B["Sistema: Carrega todos os produtos ativos em tela única<br/>no Formato A + Estoque Mínimo e Estoque Padrão"]:::sistema
    C{"Sistema: Produto tem Estoque Mínimo<br/>e Estoque Padrão configurados?"}:::sistema

    S0["Sistema: Classifica SEM COR (Neutro)<br/>no final da lista"]:::neutro
    D{"Sistema: Qual a faixa do saldo atual?"}:::sistema
    S1["Sistema: VERMELHO (Crítico)<br/>Saldo <= Estoque Mínimo"]:::vermelho
    S2["Sistema: AMARELO (Atenção)<br/>Entre Mínimo e Padrão"]:::amarelo
    S3["Sistema: VERDE (Abastecido)<br/>Saldo >= Estoque Padrão"]:::verde

    E["Sistema: Ordena por padrão em Cor/Criticidade<br/>(Vermelho -> Amarelo -> Verde -> Sem cor)<br/>com desempate Alfabético (A-Z) dentro de cada faixa"]:::sistema
    F["Operador: Analisa painel (opcional: busca por nome,<br/>filtra por Cor/Fornecedor ou alterna ordem para A-Z)<br/>e clica em um produto"]:::operador
    G["Sistema: Abre tela detalhada do produto<br/>Resumo Comercial: Custo, Venda Padrão, Ganho R$ e Margem %<br/>+ Extrato de Movimentações (Ledger) e atalhos Entrada/Ajuste"]:::sistema
    H(["Operador: Avalia necessidade de reajuste de preço<br/>ou movimentação de estoque"]):::operador

    A --> B --> C
    C -->|"Não"| S0 --> E
    C -->|"Sim"| D
    D -->|"Saldo <= Mínimo"| S1 --> E
    D -->|"Entre Mínimo e Padrão"| S2 --> E
    D -->|"Saldo >= Padrão"| S3 --> E

    E --> F --> G --> H
```

---

## Backlog Priorizado (Próximos Épicos)
1. **Conciliação de PIX e Integração Bancária CNPJ** (separar informado vs. conferido + leitura da conta PJ para entradas/saídas via PIX e Saldo Líquido)
2. **Estornos, Correções e Trocas (Venda e Financeiro)**
3. **Rotas de Visita** (semanais, quinzenais e sob demanda, incluindo ordenação de clientes por rota)
4. **Emissão Assistida de Pedidos de Compra** (geração de pedido para WhatsApp/PDF a partir dos lembretes)
5. **Módulo Fiscal / Abatimento de Impostos** (inclusão de valores de nota fiscal na fórmula de resultado)
6. **Controle de Despesas Operacionais** (contas fixas e pagamentos avulsos via PIX/dinheiro)
7. **Saneamento e Carga de Dados** (levantamento real de catálogo, fatores, metas de estoque, custos e exceções de preço `Y` pré *Go-Live*)
