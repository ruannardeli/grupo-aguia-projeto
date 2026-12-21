# Projeto Grupo Águia — Análise Funcional e Gestão de Projetos

Estudo de caso prático de transformação digital para uma operação real de atacado de pronta entrega, conduzido com práticas de **Análise Funcional**, **Gestão de Projetos (Kanban/Scrumban)** e modelagem independente de plataforma.

## Visão Geral (Mini Project Charter)
* **Objetivo de Negócio:** Reduzir a dependência de memória, anotações em papel e retrabalho na operação diária do atacado, mantendo a simplicidade de uso na rua como requisito central.
* **Independência de Plataforma:** As regras de negócio são desenhadas de forma agnóstica (com o Salesforce atuando como laboratório de validação) para suportar futura implantação em uma plataforma financeiramente viável para um atacado pequeno.
* **Gestão e Ferramentas:** GitHub Issues + GitHub Projects (Kanban: `Backlog` → `Discovery` → `Refinamento` → `Em Desenvolvimento` → `Homologação` → `Concluído`) e Mermaid / Docs-as-Code (fluxogramas *TO-BE*).
* **Fora de Escopo (Fase Atual):** ERP completo, emissão fiscal interna (mantida externa no Emissor Sebrae) e módulo complexo de cotações com fornecedores.
* **Fora de Escopo (Fase Atual):** ERP completo, escrituração contábil/SPED (substituir o contador) e módulo complexo de cotações com fornecedores *(emissão automatizada de NF-e via API + Certificado A1 incorporada no `EP-08`)*.

---

## Status do Projeto
* **Estado Técnico (Org Salesforce):** Baseline de 11/09/2026 inalterada (Nova Venda, Financeiro/Recebimento, Cadastro CNPJ e Relatórios validados).
* **Estado Funcional (`EP-01`):** Especificação funcional, critérios de aceite, roteiros de teste e fluxogramas *TO-BE* concluídos *(pendente de implementação técnica e testes em sistema)*.
* **Estado Funcional (`EP-02`):** Especificação funcional, critérios de aceite, roteiros de teste e fluxogramas *TO-BE* concluídos *(pendente de implementação técnica e testes em sistema)*.
* **Estado Funcional (`EP-03`):** Especificação funcional, critérios de aceite, roteiros de teste e fluxogramas *TO-BE* concluídos *(pendente de implementação técnica e testes em sistema)*.
* **Estado Funcional (`EP-04`):** Especificação funcional, critérios de aceite, roteiros de teste e fluxogramas *TO-BE* concluídos *(pendente de implementação técnica e testes em sistema)*.
* **Estado Funcional (`EP-05`):** Especificação funcional, critérios de aceite, roteiros de teste e fluxogramas *TO-BE* concluídos *(pendente de implementação técnica e testes em sistema)*.
* **Estado Funcional (`EP-06`):** Especificação funcional, critérios de aceite, roteiros de teste e fluxogramas *TO-BE* concluídos *(pendente de implementação técnica e testes em sistema)*.
* **Estado Funcional (`EP-07`):** Especificação funcional, critérios de aceite, roteiros de teste e fluxogramas *TO-BE* concluídos *(pendente de implementação técnica e testes em sistema)*.
* **Estado Funcional (`EP-08`):** Especificação funcional, critérios de aceite, roteiros de teste e fluxogramas *TO-BE* concluídos *(pendente de implementação técnica e testes em sistema)*.
* **Estado Funcional (`EP-09`):** Especificação funcional, critérios de aceite, roteiros de teste e fluxogramas *TO-BE* concluídos *(pendente de implementação técnica e testes em sistema)*.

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

## Épico EP-03: Conciliação de PIX e Integração Bancária CNPJ

### Histórias de Usuário Especificadas
* **`[US-07]` Regras de Recebimento por Meio de Pagamento (Dinheiro, Cheque e PIX):** Baixa imediata no `Saldo Devedor` para **Dinheiro** e **Cheque** (cheques mantidos manuais por poderem ser repassados), enquanto pagamentos via **PIX** nascem como `PIX Informado (Pendente)` ou `PIX Agendado` (com data prevista obrigatória) **sem abater a dívida na confiança**. Exibe aviso transparente na `Account`, dispara alertas distintos ao Gestor (> 24h para informado na hora; após data prevista para agendado) e restringe ao perfil **Admin/Gestor** a ação auditável **"Confirmar PIX (Exceção / Conta Antiga)"**.
* **`[US-08]` Integração Bancária CNPJ e Baixa Automática de PIX:** Leitura automática de entradas PIX na conta CNPJ com proteção contra duplicidade (`Id_Transacao_Banco__c`), conciliação automática de lançamentos pendentes/agendados (ou criação direta em PIX avulsos) abatendo vendas em aberto via **FIFO (mais antiga → mais recente)**, fila **"PIX a Identificar"** com memória de pagadores terceiros (`Pagador_Autorizado__c`) e tratamento auditável de divergências (**a menor:** manter no saldo devedor ou quitar por acerto externo/abatimento; **a maior/sobra:** manter crédito **Em Haver** ou encerrar sobra externamente).
* **`[US-09]` Evolução do Painel Financeiro — Saldo Líquido Bancário (CNPJ) e Movimento em Dinheiro/Cheque:** Integração bancária estritamente **somente leitura** (entradas e saídas reais — PIX e boletos), card fixo de **Saldo Atual Real da Conta CNPJ** com **Extrato Bancário Simples** sob demanda, **Fluxo Bancário do Período** (Hoje/Semana/Mês) com semáforo de 3 estados (**🟢 Verde** `> 0`, **⚪ Neutro** `= 0`, **🔴 Vermelho** `< 0`), bloco separado com linhas distintas para **Dinheiro** e **Cheque**, indicador condicional de **Créditos de Clientes (Em Haver)** sem inflar o Faturamento e privacidade restrita ao perfil **Dono/Gestor**.

### Fluxogramas Funcionais (TO-BE)

#### 8. Regras de Recebimento por Meio de Pagamento e Alertas (`US-07`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Operador: Registra recebimento do cliente"]):::operador
    B{"Operador: Qual o Meio de Pagamento?"}:::operador

    D1["Sistema: Salva como 'Confirmado' e abate<br/>imediatamente o Saldo Devedor na Account"]:::sistema
    D2(["Sistema: Recebimento físico concluído"]):::sistema

    P1{"Operador: PIX foi pago na hora<br/>ou agendado?"}:::operador
    P2["Sistema: Salva como 'PIX Informado (Pendente)'<br/>NÃO abate Saldo Devedor e exibe aviso na Account"]:::sistema
    P3{"Sistema: Data Prevista informada?"}:::sistema
    P4["Sistema: Bloqueia e exige Data Prevista"]:::alerta
    P5["Sistema: Salva como 'PIX Agendado'<br/>NÃO abate Saldo Devedor e exibe aviso na Account"]:::sistema

    M1{"Sistema (Monitoramento): Confirmado pelo banco<br/>em até 24h (Informado) ou até a Data Prevista (Agendado)?"}:::sistema
    M2(["Sistema: Conciliado pelo banco<br/>(conecta ao Fluxo 9)"]):::sistema
    M3["Sistema: Dispara alerta de PIX não recebido<br/>na fila do Gestor"]:::alerta

    E1{"Sistema: Usuário tenta confirmar PIX manualmente.<br/>Possui perfil Admin/Gestor?"}:::sistema
    E2(["Sistema: Ação bloqueada<br/>(operador comum não confirma PIX)"]):::alerta
    E3["Operador (Gestor): Aciona 'Confirmar PIX (Exceção / Conta Antiga)'<br/>e informa motivo obrigatório"]:::operador
    E4(["Sistema: Muda para 'PIX Confirmado (Exceção)',<br/>abate Saldo Devedor e limpa aviso pendente"]):::sistema

    A --> B
    B -->|"Dinheiro ou Cheque"| D1 --> D2
    B -->|"PIX"| P1

    P1 -->|"Pago na hora"| P2 --> M1
    P1 -->|"Agendado"| P3
    P3 -->|"Não"| P4 --> P1
    P3 -->|"Sim"| P5 --> M1

    M1 -->|"Sim"| M2
    M1 -->|"Não (prazo vencido)"| M3 --> E1

    E1 -->|"Não (Vendedor comum)"| E2
    E1 -->|"Sim (Admin/Gestor)"| E3 --> E4
```

#### 9. Integração Bancária CNPJ, Baixa Automática FIFO e Divergências (`US-08`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Sistema: Lê entrada via PIX na conta bancária CNPJ"]):::sistema
    B{"Sistema: Id_Transacao_Banco__c<br/>já foi processado antes?"}:::sistema
    B1(["Sistema: Ignora transação<br/>(proteção anti-duplicidade)"]):::sistema

    C{"Sistema: CPF/CNPJ pagador bate com Account<br/>ou Pagador_Autorizado__c?"}:::sistema
    T1["Sistema: Envia transação para fila 'PIX a Identificar'"]:::alerta
    T2["Operador (Gestor): Vincula à Account correta e (opcional)<br/>marca 'Salvar como Pagador Autorizado'"]:::operador

    D["Sistema: Concilia PIX Informado/Agendado para 'PIX Conferido (Banco)'<br/>(ou cria recebimento confirmado se PIX avulso) e abate valor REAL<br/>recebido nas vendas em aberto via FIFO (mais antiga -> mais recente)"]:::sistema

    E{"Sistema: Há divergência de valor<br/>(a menor que o informado ou maior que a dívida total)?"}:::sistema
    E0(["Sistema: Baixa concluída e Saldo Devedor atualizado<br/>(se houver outras notas, FIFO absorve excedente)"]):::sistema

    L1{"Operador/Gestor (Divergência A MENOR):<br/>Qual ação sobre a diferença?"}:::operador
    L2(["Sistema: Mantém diferença no Saldo Devedor<br/>com aviso visível na Account"]):::sistema
    L3(["Sistema: Quita diferença por Acerto Externo / Abatimento<br/>com registro auditável (sem alterar valor real do banco)"]):::sistema

    G1{"Operador/Gestor (Sobra A MAIOR que a dívida total):<br/>Qual destino da sobra?"}:::operador
    G2(["Sistema: Registra Saldo_Credito_Em_Haver__c na Account<br/>para abatimento em compras futuras"]):::sistema
    G3(["Sistema: Encerra sobra externamente (devolução/troco)<br/>sem gerar crédito e grava auditoria"]):::sistema

    A --> B
    B -->|"Sim"| B1
    B -->|"Não"| C

    C -->|"Não (Terceiro)"| T1 --> T2 --> D
    C -->|"Sim"| D

    D --> E
    E -->|"Não"| E0
    E -->|"Recebido a Menor"| L1
    E -->|"Maior que Dívida Total"| G1

    L1 -->|"Manter no Saldo Devedor"| L2
    L1 -->|"Quitar Diferença (Acerto Externo)"| L3

    G1 -->|"Manter Crédito (Em Haver)"| G2
    G1 -->|"Encerrar Sobra (Devolução/Externo)"| G3
```

#### 10. Evolução do Painel Financeiro — Caixa Bancário CNPJ e Movimento Físico (`US-09`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef verde fill:#166534,stroke:#4ade80,color:#ffffff
    classDef vermelho fill:#b91c1c,stroke:#fca5a5,color:#ffffff
    classDef neutro fill:#4b5563,stroke:#d1d5db,color:#ffffff

    A(["Sistema (Integração Read-Only): Sincroniza saldo real,<br/>entradas e saídas da conta CNPJ (PIX e boletos)<br/>sem permissão de movimentação e sem duplicidade"]):::sistema
    B["Operador: Acessa o Painel Financeiro"]:::operador
    C{"Sistema: Usuário possui perfil<br/>Dono/Gestor?"}:::sistema
    C1(["Sistema: Oculta/bloqueia Saldo Bancário,<br/>Fluxo CNPJ e Extrato Bancário"]):::vermelho

    D1["Sistema (Card Fixo - independente do filtro):<br/>Exibe Saldo Atual Real da Conta CNPJ + indicador condicional<br/>'Créditos de Clientes (Em Haver)' se > 0 (sem inflar Faturamento)"]:::sistema
    D2["Sistema (Bloco Físico do Período - separado do banco):<br/>Exibe Total em Dinheiro e Total em Cheque em linhas distintas<br/>(gastos em dinheiro vivo fora do cálculo)"]:::sistema

    E["Operador: Seleciona período (Mês Atual, Semana Atual ou Hoje)"]:::operador
    F["Sistema (Fluxo Bancário do Período): Soma Entradas confirmadas<br/>(ignora PIX Informado/Agendado) e Saídas reais CNPJ<br/>e calcula Saldo Líquido (Entradas - Saídas)"]:::sistema

    G{"Sistema: Qual o sinal do<br/>Saldo Líquido do Período?"}:::sistema
    S1["Sistema: Exibe em VERDE (> 0)"]:::verde
    S2["Sistema: Exibe SEM COR / NEUTRO (= 0)"]:::neutro
    S3["Sistema: Exibe em VERMELHO (< 0)"]:::vermelho

    H{"Operador: Clica em Entradas ou Saídas<br/>para conferir lançamentos?"}:::operador
    H1(["Operador: Consulta gerencial concluída"]):::operador
    H2(["Sistema: Abre Extrato Bancário Simples sob demanda<br/>(Data, Tipo, Descrição/Favorecido e Valor)"]):::sistema

    A --> B --> C
    C -->|"Não (Vendedor comum)"| C1
    C -->|"Sim (Dono/Gestor)"| D1
    C -->|"Sim (Dono/Gestor)"| D2
    C -->|"Sim (Dono/Gestor)"| E --> F --> G

    G -->|"> 0"| S1 --> H
    G -->|"= 0"| S2 --> H
    G -->|"< 0"| S3 --> H

    H -->|"Não"| H1
    H -->|"Sim"| H2
```

---

## Épico EP-04: Estornos, Correções e Trocas (Venda e Financeiro)

### Histórias de Usuário Especificadas
* **`[US-10]` Cancelamento de Venda (Estoque, Reposição do Carro e Financeiro):** Vendas fechadas (`Order`) nunca são editadas ou excluídas pelo vendedor comum. O cancelamento exige motivo obrigatório, altera o status para `Cancelada` (bloqueando duplicidade), devolve o estoque automaticamente via movimentação inversa no *Ledger* (`Movimentacao_Estoque__c`), limpa os itens da **Lista de Reposição do Carro** quando ainda pendentes (`Reposto_no_Carro__c = false`), estorna o impacto em Faturamento/Custo/Resultado (`US-05`) e `Saldo Devedor`, e oferece escolha flexível para valores já pagos (**Crédito Em Haver** ou **Devolução em Dinheiro/PIX** sem duplicar saídas bancárias). Vendedores comuns cancelam apenas vendas do mesmo dia (`HOJE`); cancelamentos retroativos e correções excepcionais de `Account` (cliente errado) ficam restritos ao perfil **Admin/Gestor**.
* **`[US-11]` Devolução Parcial e Troca de Mercadoria (Repor no Estoque vs. Perdido/Avaria):** Ação rápida **"Registrar Troca / Devolução"** direto na `Account` (vínculo à `Order` opcional) com escolha obrigatória do estado do item devolvido: **Repor no Estoque** (entrada no *Ledger* na Unidade-Base) ou **Perdido / Avaria** (não soma ao estoque vendável e grava *Snapshot* de custo em **`Perdas / Avarias`** abatendo o Resultado no Painel Financeiro). Na troca, valida saldo do item novo, lança saída no *Ledger* + Lista de Reposição do Carro e fecha diferenças financeiras sem pontas soltas (`Novo > Devolvido`: Fiado, Dinheiro/Cheque ou PIX Informado/Agendado; `Devolvido > Novo`: abatimento FIFO + sobra em **Crédito Em Haver** ou **Devolução em Dinheiro/PIX**). Vendedor possui permissão mínima (`Create`/`Read` em `Troca_Devolucao__c`, sem editar/excluir nem controlar estoque manualmente).
* **`[US-12]` Estorno de Recebimentos (Dinheiro/Cheque) e Reatribuição de PIX Confirmado:** Bloqueia edição e exclusão de `Recebimento__c` para vendedores comuns. Permite estorno auditável de **Dinheiro/Cheque** (desfazendo o FIFO, reabrindo notas, recompondo `Saldo Devedor` e removendo do bloco físico do painel) e cancelamento de **PIX Informado/Agendado** errado (limpando o aviso pendente na `Account`), restritos ao mesmo dia (`HOJE`) para vendedores e livres para **Admin/Gestor**. Para `PIX Conferido (Banco)` (imutável no caixa bancário CNPJ), libera exclusivamente ao **Admin/Gestor** a ação **"Reatribuir Cliente"**, com recálculo FIFO automático da conta incorreta para a correta, atualização instantânea do Painel Financeiro e checkbox preventivo para remover/atualizar `Pagador_Autorizado__c`.

### Fluxogramas Funcionais (TO-BE)

#### 11. Cancelamento de Venda — Estoque, Reposição e Financeiro (`US-10`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Operador: Aciona 'Cancelar Venda' na Order<br/>(edição e exclusão bloqueadas para Vendedor)"]):::operador
    B{"Sistema: Venda já está<br/>com status 'Cancelada'?"}:::sistema
    B1(["Sistema: Bloqueia cancelamento duplicado"]):::alerta

    C{"Sistema: Data da venda é HOJE<br/>ou usuário é Admin/Gestor?"}:::sistema
    C1(["Sistema: Bloqueia cancelamento retroativo<br/>(orienta solicitar ao Admin/Gestor)"]):::alerta

    D["Operador: Informa Motivo_Cancelamento__c obrigatório"]:::operador
    E["Sistema: Gera movimentações inversas no Ledger<br/>(devolve saldo na Unidade-Base)"]:::sistema

    F{"Sistema: Itens ainda pendentes na<br/>Lista de Reposição do Carro?"}:::sistema
    F1["Sistema: Remove itens da Lista de Reposição<br/>do Carro automaticamente"]:::sistema
    F2["Sistema: Mantém ciclo atual do carro<br/>(devolve apenas ao estoque geral)"]:::sistema

    G["Sistema: Muda status para 'Cancelada' com auditoria,<br/>estorna Faturamento/Custo/Resultado e reduz Saldo Devedor"]:::sistema

    H{"Sistema: Venda já possuía valor pago<br/>aplicado (parcial ou total)?"}:::sistema
    H0(["Sistema: Cancelamento concluído"]):::sistema

    I{"Operador: Qual o destino<br/>do valor já pago?"}:::operador
    I1(["Sistema: Soma valor em Saldo_Credito_Em_Haver__c<br/>na Account"]):::sistema
    I2(["Sistema: Registra auditoria de Devolução (Dinheiro/PIX)<br/>sem duplicar saída bancária (PIX entra via US-09)"]):::sistema

    A --> B
    B -->|"Sim"| B1
    B -->|"Não"| C

    C -->|"Não (Vendedor retroativo)"| C1
    C -->|"Sim"| D --> E --> F

    F -->|"Sim (Reposto = false)"| F1 --> G
    F -->|"Não (ciclo já concluído)"| F2 --> G

    G --> H
    H -->|"Não"| H0
    H -->|"Sim"| I

    I -->|"Crédito Em Haver"| I1
    I -->|"Devolvido ao Cliente"| I2
```

#### 12. Devolução Parcial e Troca de Mercadoria (`US-11`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Operador: Aciona 'Registrar Troca / Devolução' na Account<br/>(vínculo à Order opcional; Vendedor apenas Create/Read)"]):::operador
    B["Operador: Informa Item Devolvido, Quantidade,<br/>Motivo obrigatório e Condição do Item"]:::operador

    C{"Operador: Qual o destino físico<br/>do item devolvido?"}:::operador
    C1["Sistema: Gera entrada automática no Ledger<br/>(soma na Unidade-Base vendável)"]:::sistema
    C2["Sistema: NÃO repõe estoque vendável; grava Snapshot<br/>de custo em 'Perdas / Avarias' (abate Resultado US-05)"]:::sistema

    D{"Operador: Cliente levará<br/>item novo na troca?"}:::operador
    D1{"Sistema: Item novo possui saldo<br/>suficiente na Unidade-Base?"}:::sistema
    D2(["Sistema: Bloqueia troca por estoque insuficiente"]):::alerta
    D3["Sistema: Gera saída no Ledger e acumula<br/>item novo na Lista de Reposição do Carro (US-03)"]:::sistema

    E["Sistema: Calcula Diferença = Valor Novo - Valor Devolvido"]:::sistema
    F{"Sistema: Qual o sinal<br/>da Diferença Financeira?"}:::sistema

    F0(["Sistema: Salva Troca_Devolucao__c<br/>sem etapa financeira (= R$ 0,00)"]):::sistema

    P1{"Operador (Diferença a Pagar > 0):<br/>Escolhe forma de fechamento"}:::operador
    P2(["Sistema: A Prazo (Fiado) soma no Saldo Devedor;<br/>Dinheiro/Cheque baixa na hora; PIX segue US-07/US-08"]):::sistema

    R1["Sistema (Diferença a Favor do Cliente < 0):<br/>Se Saldo Devedor > 0, abate notas via FIFO"]:::sistema
    R2{"Sistema: Restou sobra a restituir<br/>(ou cliente já estava zerado)?"}:::sistema
    R3(["Sistema: Devolução/Troca concluída"]):::sistema
    R4{"Operador: Qual o destino<br/>da sobra ao cliente?"}:::operador
    R5(["Sistema: Registra em Saldo_Credito_Em_Haver__c na Account"]):::sistema
    R6(["Sistema: Grava auditoria de Devolução (Dinheiro/PIX);<br/>reembolso PIX reflete automaticamente no extrato US-09"]):::sistema

    A --> B --> C
    C -->|"Repor no Estoque"| C1 --> D
    C -->|"Perdido / Avaria"| C2 --> D

    D -->|"Não (Devolução)"| E
    D -->|"Sim (Troca)"| D1
    D1 -->|"Não"| D2
    D1 -->|"Sim"| D3 --> E

    E --> F
    F -->|"= 0"| F0
    F -->|"> 0"| P1 --> P2
    F -->|"< 0"| R1 --> R2

    R2 -->|"Não"| R3
    R2 -->|"Sim"| R4
    R4 -->|"Crédito Em Haver"| R5
    R4 -->|"Devolvido ao Cliente"| R6
```

#### 13. Estorno de Recebimentos e Reatribuição de PIX Confirmado (`US-12`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Operador/Gestor: Seleciona Recebimento__c salvo<br/>(edição e exclusão direta bloqueadas para Vendedor)"]):::operador
    B{"Sistema: Qual o tipo/status<br/>do recebimento?"}:::sistema

    P1{"Sistema: Data é HOJE ou<br/>usuário é Admin/Gestor?"}:::sistema
    P2(["Sistema: Bloqueia e orienta solicitar ao Admin/Gestor"]):::alerta
    P3["Operador: Informa motivo obrigatório"]:::operador
    P4(["Sistema: Muda para 'Cancelado', limpa aviso pendente<br/>na Account e evita alertas falsos"]):::sistema

    D0{"Sistema: Já está Estornado?"}:::sistema
    D1(["Sistema: Bloqueia estorno duplicado"]):::alerta
    D2{"Sistema: Data é HOJE ou<br/>usuário é Admin/Gestor?"}:::sistema
    D3(["Sistema: Bloqueia estorno retroativo<br/>(solicitar ao Admin/Gestor com justificativa)"]):::alerta
    D4["Operador: Informa motivo obrigatório"]:::operador
    D5(["Sistema: Muda para 'Estornado' (sem apagar), desfaz FIFO<br/>reabrindo notas, recompõe Saldo Devedor e remove do bloco físico"]):::sistema

    X1{"Sistema: PIX Conferido (Banco) é imutável no caixa.<br/>Usuário possui perfil Admin/Gestor?"}:::sistema
    X2(["Sistema: Ação bloqueada para Vendedor comum"]):::alerta
    X3["Operador (Gestor): Aciona 'Reatribuir Cliente', informa<br/>Cliente B, motivo e (opcional) limpa/atualiza Pagador_Autorizado__c"]:::operador
    X4["Sistema: Desfaz FIFO ou Crédito Em Haver no Cliente A<br/>(recompondo saldo devedor exato anterior)"]:::sistema
    X5["Sistema: Aplica valor no Cliente B via FIFO<br/>(se exceder dívida, abre escolha Em Haver vs. Encerrar Sobra)"]:::sistema
    X6(["Sistema: Atualiza Painel Financeiro (Devedores, Total a Receber<br/>e Em Haver) mantendo Saldo Atual Real CNPJ intacto"]):::sistema

    A --> B
    B -->|"PIX Informado / Agendado"| P1
    P1 -->|"Não (retroativo)"| P2
    P1 -->|"Sim"| P3 --> P4

    B -->|"Dinheiro / Cheque Confirmado"| D0
    D0 -->|"Sim"| D1
    D0 -->|"Não"| D2
    D2 -->|"Não (retroativo)"| D3
    D2 -->|"Sim"| D4 --> D5

    B -->|"PIX Conferido (Banco)"| X1
    X1 -->|"Não"| X2
    X1 -->|"Sim"| X3 --> X4 --> X5 --> X6
```
---

## Épico EP-05: Rotas de Visita (Semanais, Quinzenais e Sob Demanda)

### Histórias de Usuário Especificadas
* **`[US-13]` Cadastro de Rotas Flexíveis, Frequência de Clientes e Montagem da Rota do Dia:** Rotas nomeadas livremente (sem calendário fixo rígido) com relacionamento muitos-para-muitos via *Junction Object* (`Rota__c` × `Item_Rota__c` × `Account`), permitindo que clientes semanais participem de múltiplas rotas (ex.: Rota X e Rota Y) com ordens próprias (`Ordem_Visita__c`) enquanto clientes quinzenais ficam apenas na sua respectiva rota. Inclui a fila **"A Visitar (Sob Demanda)"** (`Solicitacao_Visita__c`) para encaixe em 1 toque na montagem da Rota do Dia, dispensa prévia caso o cliente avise no WhatsApp que não compra hoje e restrição de cadastro/edição estrutural das rotas fixas ao perfil **Admin/Gestor**.
* **`[US-14]` Execução da Rota do Dia, Entregas de WhatsApp ("Apenas Entregar") e Visitas sem Venda:** Lista enxuta na ordem cadastrada (exibindo endereço/bairro/referência da `Account` e tags discretas de `Saldo Devedor > 0` ou `PIX Agendado` vencendo hoje) com liberdade para atender fora de ordem e conclusão automática da parada ao registrar venda presencial, recebimento ou troca. Pedidos antecipados de WhatsApp (`Pedido_Antecipado_Entregar__c = true`) destacam a parada na cor **`Apenas Entregar`** até 1 toque em **"Confirmar Entrega"**. Visitas sem venda gravam horário automático e motivo (*Estava fechado*, *Comprador não estava*, *Abastecido*) com escolha entre **"Voltar depois"** (mantém na rota) e **"Não voltar hoje"** (encerra a parada), aparecendo no histórico recolhido da própria `Account` sem painel extra. À meia-noite, paradas não atendidas encerram como `Não Visitado` (sem poluir o histórico do cliente) e devolvem solicitações não atendidas à fila `"A Visitar"`.

### Fluxogramas Funcionais (TO-BE)

#### 14. Cadastro de Rotas N:N, Fila "A Visitar" e Montagem da Rota do Dia (`US-13`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Admin/Gestor: Mantém rotas flexíveis N:N<br/>Rota__c + Item_Rota__c com Ordem_Visita__c<br/>(bloqueia duplicidade e edição por Vendedor)"]):::operador
    B["Operador/Gestor: Cliente sem rota fixa chama no WhatsApp<br/>e entra na fila 'A Visitar' (Solicitacao_Visita__c = Pendente)"]:::operador

    C["Operador: Inicia o dia e escolhe qual Rota__c vai rodar"]:::operador
    D["Sistema: Gera Rota_Dia__c e carrega Parada_Rota_Dia__c<br/>na ordem exata cadastrada com endereço da Account"]:::sistema

    E{"Sistema: Existem clientes Pendentes<br/>na fila 'A Visitar'?"}:::sistema
    E1["Operador: Vê alerta discreto com bairro/cidade e puxa<br/>em 1 toque os clientes que fazem sentido no trajeto"]:::operador
    E2["Sistema: Inclui clientes puxados na Rota do Dia<br/>(não selecionados seguem Pendentes na fila)"]:::sistema

    F{"Operador: Algum cliente avisou no WhatsApp<br/>antes de sair que não comprará hoje?"}:::operador
    F1["Operador: Marca 'Dispensado / Não compra hoje'"]:::operador
    F2["Sistema: Remove cliente dos pendentes do dia<br/>e registra dispensa no histórico da Account"]:::sistema

    G(["Sistema: Rota do Dia pronta para execução na rua<br/>(conecta ao Fluxo 15)"]):::sistema

    A --> C --> D --> E
    B -.-> E
    E -->|"Sim"| E1 --> E2 --> F
    E -->|"Não"| F
    F -->|"Sim"| F1 --> F2 --> G
    F -->|"Não"| G
```

#### 15. Execução da Rota do Dia, "Apenas Entregar", Visitas sem Venda e Virada do Dia (`US-14`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef destaque fill:#b45309,stroke:#fcd34d,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Operador: Abre Rota do Dia na ordem cadastrada<br/>(vê endereço + tags discretas de Saldo Devedor / PIX Hoje;<br/>pode atender qualquer cliente fora de sequência)"]):::operador

    W{"Sistema: Cliente tem venda marcada como<br/>'Pedido antecipado (Apenas Entregar)'?"}:::sistema
    W1["Sistema: Destaca parada na cor 'Apenas Entregar'<br/>(NÃO pula o cliente na rota)"]:::destaque
    W2["Operador: Chega ao local e toca em 'Confirmar Entrega'<br/>(com atalho rápido de pagamento)"]:::operador

    B{"Operador: O que aconteceu<br/>no atendimento na porta?"}:::operador
    B1["Sistema: Conclui parada automaticamente<br/>e marca 'A Visitar' como Atendida (se aplicável)"]:::sistema

    S1["Operador: Aciona 'Sem Venda', escolhe motivo<br/>(Fechado / Comprador ausente / Abastecido)<br/>e sistema grava hora automaticamente"]:::operador
    S2{"Operador: Voltar depois<br/>ou Não voltar hoje?"}:::operador
    S3["Sistema: Mantém parada na Rota do Dia<br/>com status 'Voltar Depois'"]:::destaque
    S4["Sistema: Encerra parada, remove dos pendentes<br/>e exibe registro no Histórico recolhido da Account"]:::sistema

    M1{"Sistema (Virada 00:00): Sobraram paradas<br/>Pendentes / Voltar Depois / Apenas Entregar?"}:::sistema
    M2(["Sistema: Rota do Dia encerrada com tudo concluído"]):::sistema
    M3["Sistema: Marca sobras como 'Não Visitado'<br/>(sem poluir Histórico da Account se não houve tentativa)<br/>e devolve clientes da fila 'A Visitar' para Pendente"]:::alerta

    A --> W
    W -->|"Sim (WhatsApp)"| W1 --> W2 --> B1
    W -->|"Não"| B

    B -->|"Venda presencial / Recebimento / Troca"| B1 --> M1
    B -->|"Sem venda"| S1 --> S2

    S2 -->|"Voltar depois"| S3 --> M1
    S2 -->|"Não voltar hoje"| S4 --> M1

    M1 -->|"Não"| M2
    M1 -->|"Sim"| M3
```
---

## Épico EP-06: Emissão Assistida de Pedidos de Compra

### Histórias de Usuário Especificadas
* **`[US-15]` Cadastro Enxuto de Fornecedores e Montagem Assistida de Pedido de Compra (WhatsApp):** Novo objeto `Fornecedor__c` (Nome, WhatsApp/Telefone, Observação e Ativo), evoluindo `Fornecedor_Principal__c` (`US-03`) para sugestão livre sem impedir comprar qualquer produto de outro fornecedor (inclusive dividindo compras entre múltiplos fornecedores). O pedido nasce como `Rascunho` persistido (editável e excluível), puxa itens dos Lembretes de Compra com embalagem de compra (`Compra`/`Ambos`) e exibe o **Valor Estimado Interno** pelo último custo (fora do texto enviado), com Trava Suave de `+20%` sobre `Estoque_Padrao__c` para compras estratégicas. Ao acionar **"Gerar / Enviar no WhatsApp"**, monta mensagem limpa (com estrutura preparada para futuro PDF), muda para `Aguardando Entrega` (bloqueando exclusão física) e retira os itens dos Lembretes — oferecendo **"Sem estoque / Cortar item"** para devolver produtos em falta aos Lembretes. Acesso restrito ao perfil **Dono/Gestor**.
* **`[US-16]` Acompanhamento e Recebimento do Pedido de Compra (Integração com Entrada `US-02`):** Fila simples de pedidos em `Rascunho` e `Aguardando Entrega` (com histórico de `Recebido`, `Recebido Parcial` e `Cancelado`). A ação **"Receber Pedido"** abre a Entrada por Compra (`US-02`) pré-preenchida com itens ativos, embalagens e último custo, permitindo ajustar quantidades entregues, atualizar custo e usar o botão discreto **"+ Adicionar item extra"** (exclusivo desta tela, protegendo o custo padrão em bonificações de `R$ 0,00`). A confirmação grava entradas imutáveis no *Ledger* vinculadas ao pedido, aplica a Trava Suave de `+20%`, recalcula `Proxima_Data_Pedido__c` nos itens de Ciclo Fixo e encerra entregas menores de forma limpa como `Recebido Parcial` (devolvendo déficits aos Lembretes). Inclui **"Cancelar Pedido"** com motivo obrigatório (descritivo de `Outro` opcional), devolvendo itens ativos aos Lembretes. Acesso restrito ao perfil **Dono/Gestor**.

### Fluxogramas Funcionais (TO-BE)

#### 16. Montagem Assistida de Pedido de Compra, WhatsApp e Corte de Item (`US-15`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Dono/Gestor: Inicia novo Pedido de Compra<br/>(a partir dos Lembretes US-03 ou avulso)"]):::operador
    B{"Sistema: Usuário possui perfil Dono/Gestor?"}:::sistema
    B1(["Sistema: Módulo oculto/bloqueado<br/>(Vendedor sem acesso a custos/compras)"]):::alerta

    C["Operador: Seleciona Fornecedor e monta itens<br/>(puxa dos Lembretes e/ou adiciona qualquer produto,<br/>mesmo de outro fornecedor principal)"]:::operador
    D["Sistema: Salva como 'Rascunho' editável e calcula<br/>Valor Estimado Interno pelo último custo"]:::sistema
    E{"Operador: Qual ação no Rascunho?"}:::operador

    R1["Operador: Salva para continuar depois"]:::operador
    R1F(["Sistema: Rascunho mantido persistido<br/>(itens seguem visíveis nos Lembretes)"]):::sistema

    R2["Operador: Clica em 'Descartar / Apagar Rascunho'<br/>e confirma"]:::operador
    R2F(["Sistema: Rascunho excluído sem impacto<br/>em estoque ou Lembretes"]):::sistema

    V1{"Sistema: Pedido possui itens e<br/>Fornecedor possui WhatsApp?"}:::sistema
    V1N["Sistema: Bloqueia envio e orienta correção"]:::alerta

    S1{"Sistema: Algum item com Saldo + Pedido<br/>ultrapassa Estoque Padrão em > 20%?"}:::sistema
    S2{"Operador: Alerta Trava Suave (+20%):<br/>Confirma compra estratégica?"}:::operador

    E1["Sistema: Gera atalho/mensagem limpa p/ WhatsApp<br/>(sem valores em R$; estrutura pronta p/ futuro PDF),<br/>muda status para 'Aguardando Entrega' e<br/>retira itens ativos dos Lembretes (US-03)"]:::sistema

    F1{"Fornecedor avisou falta de algum item<br/>antes da entrega?"}:::operador
    F2["Operador: Abre pedido e aciona<br/>'Sem estoque / Cortar item' no produto"]:::operador
    F3["Sistema: Marca item como 'Cortado', recalcula<br/>Valor Estimado Total e devolve o produto<br/>imediatamente aos Lembretes (US-03)"]:::sistema
    F4(["Sistema: Pedido segue 'Aguardando Entrega'<br/>(conecta ao Fluxo 17 - Recebimento)"]):::sistema

    A --> B
    B -->|"Não"| B1
    B -->|"Sim"| C --> D --> E

    E -->|"Continuar depois"| R1 --> R1F
    E -->|"Apagar Rascunho"| R2 --> R2F
    E -->|"Gerar / Enviar no WhatsApp"| V1

    V1 -->|"Não"| V1N --> C
    V1 -->|"Sim"| S1
    S1 -->|"Não"| E1
    S1 -->|"Sim"| S2
    S2 -->|"Não (ajustar)"| C
    S2 -->|"Sim"| E1

    E1 --> F1
    F1 -->|"Sim"| F2 --> F3 --> F4
    F1 -->|"Não"| F4
```

#### 17. Acompanhamento, Recebimento Integrado (`US-02`) e Cancelamento de Pedido (`US-16`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Dono/Gestor: Abre pedido em 'Aguardando Entrega'"]):::operador
    B{"Operador: Qual ação deseja executar?"}:::operador

    C1["Operador: Clica em 'Cancelar Pedido'"]:::operador
    C2{"Sistema: Selecionou Motivo obrigatório?<br/>(Texto descritivo de 'Outro' é opcional)"}:::sistema
    C2N["Sistema: Bloqueia e exige escolha do motivo"]:::alerta
    C3["Sistema: Altera status para 'Cancelado' (mantém histórico)<br/>e devolve todos os itens ativos aos Lembretes (US-03)"]:::sistema
    C4(["Sistema: Pedido cancelado com auditoria"]):::sistema

    R1["Operador: Clica em 'Receber Pedido'"]:::operador
    R2["Sistema: Abre tela de entrada (US-02) pré-preenchida<br/>com itens ativos, embalagens e último custo"]:::sistema
    R3["Operador: Confere/ajusta quantidades recebidas e custos<br/>(opcional: '+ Adicionar item extra' / bonificação R$ 0,00)"]:::operador

    T1{"Sistema: Algum item com Saldo + Entrada<br/>ultrapassa Estoque Padrão em > 20%?"}:::sistema
    T2{"Operador: Alerta Trava Suave (+20%):<br/>Confirma entrada mesmo assim?"}:::operador

    P1["Sistema: Gera entradas imutáveis no Ledger (US-02)<br/>vinculadas ao pedido, soma na Unidade-Base,<br/>atualiza custo padrão (se > R$ 0,00) e recalcula<br/>Próxima Data de Pedido nos itens de Ciclo Fixo"]:::sistema

    P2{"Sistema: Todos os itens ativos chegaram<br/>na quantidade pedida?"}:::sistema
    P3["Sistema: Encerra pedido como 'Recebido'"]:::sistema
    P4["Sistema: Encerra pedido como 'Recebido Parcial'<br/>(sem pendência presa; itens ainda abaixo da meta<br/>retornam automaticamente aos Lembretes US-03)"]:::sistema
    P5(["Sistema: Estoque e histórico de compras atualizados"]):::sistema

    A --> B
    B -->|"Cancelar Pedido"| C1 --> C2
    C2 -->|"Não"| C2N --> C1
    C2 -->|"Sim"| C3 --> C4

    B -->|"Receber Pedido"| R1 --> R2 --> R3 --> T1
    T1 -->|"Não"| P1
    T1 -->|"Sim"| T2
    T2 -->|"Não (corrigir)"| R3
    T2 -->|"Sim"| P1

    P1 --> P2
    P2 -->|"Sim"| P3 --> P5
    P2 -->|"Não (falta parcial/zerado)"| P4 --> P5
```

---

## Épico EP-07: Geração Opcional de QR Code PIX Dinâmico (Cobrança com `txid`)

### Histórias de Usuário Especificadas
* **`[US-17]` Geração Opcional de Cobrança PIX Dinâmica (QR Code e Copia e Cola) no Recebimento:** Opção secundária/opcional no fluxo de Recebimento ao selecionar **PIX** (mantendo o fluxo padrão da `US-07` sempre disponível). Gera cobrança imediata (`Cobranca_PIX__c`) com validade padrão de **24 horas** (sem agendamento de data futura, sem juros e sem multa), travando conta destino CNPJ, `Account`, valor exato e `Txid__c` único. Valor pré-preenchido com o `Saldo Devedor` (aceita parciais, bloqueia `<= 0` e aplica **Trava Suave** avisando sobre **Crédito Em Haver** quando exceder o saldo ou em adiantamento). Exibe QR Code na hora + atalhos **"Copiar código PIX"**, **"Enviar cobrança no WhatsApp"** e **"Cancelar cobrança"** (invalida o `txid`), sem abater o saldo antes do pagamento e com resiliência total offline (sem internet/API, avisa e cai limpo na `US-07` sem disparo tardio em segundo plano).
* **`[US-18]` Conciliação Instantânea via `txid`, Convivência com `US-08` e Expiração Automática (24h):** Ao receber a confirmação bancária, identifica a `Account` diretamente pelo `Txid__c` — mesmo quando pago por CPF/conta de terceiro — pulando a fila `"PIX a Identificar"` (`US-08`) e **sem** gravar o terceiro em `Pagador_Autorizado__c`. Exibe **"PIX Confirmado!"** em tempo real se a tela do QR Code estiver aberta ou conclui automaticamente no servidor em segundo plano (refletindo ao voltar o sinal quando o operador estiver offline). Cria `Recebimento__c` como `PIX Conferido (Banco)` com `Id_Transacao_Banco__c` único (garantindo anti-duplicidade com a leitura de extrato da `US-08`), aplica baixa via **FIFO** (e converte eventual sobra autorizada em `Saldo_Credito_Em_Haver__c`), exibe linha discreta na `Account` apenas enquanto `Ativa` e expira silenciosamente após 24h mantendo o `Saldo Devedor` intacto na `Account`, Lista de Devedores (`US-05`) e Rota do Dia (`US-14`).

### Fluxogramas Funcionais (TO-BE)

#### 18. Geração Opcional de QR Code PIX Dinâmico no Recebimento (`US-17`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Operador: Abre Recebimento do cliente e escolhe PIX"]):::operador
    B{"Operador: Deseja gerar QR Code / Copia e Cola<br/>(opcional) ou usar modo padrão?"}:::operador
    B0(["Sistema: Segue fluxo padrão da US-07<br/>(PIX Informado / PIX Agendado)"]):::sistema

    C["Sistema: Pré-preenche valor com Saldo Devedor atual<br/>(Cobrança Imediata 24h; sem agendamento/juros/multa)"]:::sistema
    D["Operador: Confirma ou altera o valor da cobrança"]:::operador

    V1{"Sistema: Valor > R$ 0,00?"}:::sistema
    V1N["Sistema: Bloqueia e exige valor positivo"]:::alerta

    V2{"Sistema: Valor excede Saldo Devedor atual<br/>(ou cliente está zerado p/ adiantamento)?"}:::sistema
    V2S{"Operador: Trava Suave — confirma que a diferença<br/>entrará como Crédito (Em Haver) após pago?"}:::operador

    N1{"Sistema: Dispositivo online e<br/>API bancária disponível?"}:::sistema
    N1N(["Sistema: Exibe aviso amigável e cai imediatamente<br/>para o fluxo padrão US-07 (nunca trava a visita;<br/>não envia cobrança automática depois)"]):::alerta

    G1["Sistema: Registra cobrança imediata na API CNPJ (24h),<br/>salva Cobranca_PIX__c (Status = Ativa, Txid__c único)<br/>e exibe QR Code + Copiar + Enviar no WhatsApp<br/>(NÃO abate Saldo Devedor ainda)"]:::sistema

    X1{"Operador: Cliente mudou de ideia<br/>e clicou em 'Cancelar cobrança'?"}:::operador
    X2["Sistema: Invalida txid na API, muda status para 'Cancelada'<br/>e limpa aviso na Account"]:::sistema
    X3(["Sistema: Cobrança ativa aguardando pagamento<br/>(conecta ao Fluxo 19)"]):::sistema

    A --> B
    B -->|"Modo padrão (US-07)"| B0
    B -->|"Gerar QR Code / Copia e Cola"| C --> D --> V1

    V1 -->|"Não"| V1N --> D
    V1 -->|"Sim"| V2

    V2 -->|"Não"| N1
    V2 -->|"Sim"| V2S
    V2S -->|"Não (ajustar)"| D
    V2S -->|"Sim"| N1

    N1 -->|"Não (Offline / Falha API)"| N1N
    N1 -->|"Sim"| G1 --> X1

    X1 -->|"Sim"| X2 --> A
    X1 -->|"Não"| X3
```

#### 19. Conciliação Instantânea via `txid`, Anti-Duplicidade e Expiração 24h (`US-18`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Sistema: Cobranca_PIX__c com Status = 'Ativa'<br/>(Account exibe aviso discreto abaixo do Saldo Devedor)"]):::sistema
    B{"Sistema: Banco confirmou pagamento<br/>dentro do prazo de 24 horas?"}:::sistema

    E1["Sistema (Job 24h): Muda cobrança silenciosamente<br/>para 'Expirada' (sem alerta falso na fila do Gestor)"]:::sistema
    E2(["Sistema: Remove aviso de cobrança ativa e mantém<br/>Saldo Devedor intacto na Account, Devedores e Rota<br/>(liberado para gerar novo QR Code)"]):::sistema

    I1{"Sistema (Anti-Duplicidade): Id_Transacao_Banco__c<br/>já foi processado antes?"}:::sistema
    I2(["Sistema: Ignora transação<br/>(convivência segura com leitura de extrato US-08)"]):::alerta

    P1["Sistema: Localiza Account diretamente pelo Txid__c<br/>(mesmo pago por CPF de terceiro — pula 'PIX a Identificar'<br/>e NÃO cadastra terceiro em Pagador_Autorizado__c)"]:::sistema
    P2["Sistema: Muda cobrança para 'Paga', cria Recebimento__c<br/>como 'PIX Conferido (Banco)' com Id_Transacao_Banco__c,<br/>abate notas via FIFO (sobra autorizada -> Em Haver),<br/>atualiza Painel Financeiro e limpa aviso na Account"]:::sistema

    T1{"Sistema: Operador está online com a tela<br/>do QR Code aberta?"}:::sistema
    T2(["Sistema: Exibe aviso instantâneo 'PIX Confirmado!'<br/>com o saldo atualizado na hora"]):::sistema
    T3(["Sistema: Baixa concluída no servidor em segundo plano<br/>(reflete no celular assim que voltar conexão)"]):::sistema

    A --> B
    B -->|"Não (passou 24h)"| E1 --> E2
    B -->|"Sim (Webhook / Sincronização)"| I1

    I1 -->|"Sim"| I2
    I1 -->|"Não"| P1 --> P2 --> T1

    T1 -->|"Sim"| T2
    T1 -->|"Não (tela fechada / offline)"| T3
```

---

## Épico EP-08: Módulo Fiscal (Emissão Automatizada de NF-e e Abatimento de Impostos)

### Histórias de Usuário Especificadas
* **`[US-19]` Pré-Marcação Fiscal na `Account` e Emissão Automatizada de NF-e (Certificado A1):** Novos campos na `Account` (`Exige_Nota_Fiscal__c`, `Inscricao_Estadual__c`, `Indicador_IE__c` e `Email_Fiscal__c`) pré-marcando automaticamente a emissão nas vendas de clientes que exigem nota, com padrão fiscal configurável no Produto (`Codigo_Fiscal__c`, `NCM__c`, `CSOSN__c`, `CFOP_Padrao__c` coerentes em par `5102/0102` e `5405/0500`, e `Unidade_Fiscal__c` invisíveis na venda). Vendas marcadas ficam na fila `Aguardando Emissão` (permitindo edição/correção manual ou remoção pelo **Admin/Gestor** antes do disparo) até o lote comercial diário configurável (padrão `08:00` da manhã seguinte, com disparo antecipado às `18:00` no último dia do mês e botão opcional **"Emitir Agora"**). Ao autorizar na SEFAZ via API Fiscal + Certificado A1, envia DANFE + XML automaticamente por e-mail ao cliente (com atalho de 1 toque no WhatsApp) e dispara no dia 1º de cada mês o pacote `.ZIP` com todos os XMLs autorizados/cancelados ao contador. Garante resiliência offline (enfileira ao sincronizar sem perder notas), fila legível para rejeições SEFAZ, integração automática com cancelamentos da `US-10` e acesso administrativo restrito ao perfil **Dono/Gestor**.
* **`[US-20]` Abatimento de Impostos no Painel Financeiro (Estimativa Simples Nacional + Fechamento Real do DAS):** Configuração de alíquotas efetivas estimadas do Simples Nacional diferenciando itens sem ST (`5102/0102`) de itens com ST (`5405/0500`, sem ICMS). Durante o mês (Hoje, Semana Atual e Mês Atual), o Painel Financeiro (`US-05`) calcula automaticamente **`Impostos (Estimado)`** apenas sobre vendas com NF-e marcada/autorizada, ignorando vendas sem nota e retirando imediatamente notas canceladas ou ajustadas antes do lote. Todo dia 10, exibe lembrete discreto pro Gestor lançar a guia real do **DAS** (`Guia_Imposto__c`, com leitura automática do PDF ou entrada manual), substituindo a estimativa por **`Impostos (DAS Real)`** na competência correta (sem distorcer o mês do pagamento e sem duplicar saídas bancárias da `US-09`), com sugestão de calibração de alíquota, edição auditável pelo Admin, anti-duplicidade por competência, consulta histórica de meses fechados e acesso exclusivo ao perfil **Dono/Gestor**.

### Fluxogramas Funcionais (TO-BE)

#### 20. Pré-Marcação Fiscal, Lote Automático NF-e (08h / A1) e Fechamento ao Contador (`US-19`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Operador: Fecha venda na rua (online ou offline)"]):::operador
    B{"Sistema: Account tem Exige_Nota_Fiscal__c = true<br/>(ou operador marcou manualmente)?"}:::sistema
    B0(["Sistema: Venda segue normal sem NF-e"]):::sistema

    C["Sistema: Enfileira Nota_Fiscal__c em 'Aguardando Emissão'<br/>(se offline, sincroniza e enfileira assim que voltar sinal)"]:::sistema

    E1{"Admin/Gestor (antes das 08h): Precisa editar/corrigir<br/>nota pendente ou venda foi cancelada (US-10)?"}:::operador
    E2["Admin/Gestor: Edita dados/itens da nota na fila<br/>(ou cancela venda removendo da fila sem ir à SEFAZ)"]:::operador

    L1["Sistema (Lote 08:00 comercial | 18:00 último dia do mês<br/>ou botão 'Emitir Agora'): Envia payload via API Fiscal + A1<br/>usando NCM, CSOSN/CFOP (5102/5405) e IE da Account"]:::sistema

    S1{"SEFAZ: Nota autorizada?"}:::sistema
    S2["Sistema: Muda para 'Erro na Emissão' com motivo claro<br/>(não perde a venda nem trava o restante do lote)"]:::alerta
    S3["Admin/Gestor: Corrige cadastro/item e aciona 'Reenviar'"]:::operador

    OK["Sistema: Grava 'Autorizada' + Chave + DANFE/XML,<br/>envia e-mail automático ao cliente e libera<br/>botão 1 toque 'Enviar DANFE no WhatsApp'"]:::sistema

    M1(["Sistema (Job Dia 1º do Mês): Compacta XMLs autorizados<br/>e cancelados do mês anterior em .ZIP e envia<br/>automaticamente ao e-mail do Contador"]):::sistema

    A --> B
    B -->|"Não"| B0
    B -->|"Sim"| C --> E1

    E1 -->|"Sim (Editar/Corrigir)"| E2 --> L1
    E1 -->|"Não"| L1

    L1 --> S1
    S1 -->|"Rejeitada"| S2 --> S3 --> L1
    S1 -->|"Autorizada"| OK --> M1
```

#### 21. Estimativa Simples Nacional (`5102` vs. `5405`) e Fechamento Real do DAS (`US-20`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Dono/Gestor: Acessa Painel Financeiro (US-05)"]):::operador
    P0{"Sistema: Usuário possui perfil<br/>Dono/Gestor?"}:::sistema
    P1(["Sistema: Oculta/bloqueia linha Impostos,<br/>alíquotas e guias fiscais (Vendedor sem acesso)"]):::alerta

    M1{"Sistema: Existe Guia_Imposto__c (DAS Real)<br/>fechada para a competência consultada?"}:::sistema

    E1["Sistema (Mês aberto / Hoje / Semana): Filtra somente vendas<br/>com NF-e ativa (exclui sem nota e NF-es canceladas)<br/>e aplica Alíquota Normal (5102) + Alíquota ST (5405)"]:::sistema
    E2(["Sistema: Exibe 'Impostos (Estimado)' e abate no Resultado<br/>(Faturamento - Custo - Perdas/Avarias - Impostos)"]):::sistema

    R1(["Sistema: Exibe 'Impostos (DAS Real)' pelo Valor_Real__c<br/>da competência fechada (sem distorcer mês do pagamento<br/>e sem duplicar saída bancária da US-09)"]):::sistema

    D1(["Sistema (Todo dia 10): Exibe lembrete discreto<br/>'Lançar DAS do mês anterior' para o Gestor"]):::sistema
    D2["Admin/Gestor: Sobe PDF do DAS (leitura automática de<br/>Competência, Vencimento e Valor) ou edita/lança manualmente"]:::operador
    D3{"Sistema: Já existe guia DAS para<br/>a mesma competência (novo cadastro)?"}:::sistema
    D4(["Sistema: Bloqueia duplicidade<br/>(orienta editar a guia existente)"]):::alerta
    D5["Sistema: Salva Guia_Imposto__c com auditoria,<br/>substitui estimativa da competência pelo valor real<br/>e compara real vs. estimado sugerindo calibrar alíquota"]:::sistema

    A --> P0
    P0 -->|"Não"| P1
    P0 -->|"Sim"| M1
    M1 -->|"Não"| E1 --> E2
    M1 -->|"Sim"| R1

    D1 --> D2 --> D3
    D3 -->|"Sim"| D4
    D3 -->|"Não (ou edição pelo Admin)"| D5 --> R1
```

---

## Épico EP-09: Controle de Despesas Operacionais

### Histórias de Usuário Especificadas
* **`[US-21]` Cadastro de Contas Fixas, Classificação de Saídas CNPJ e Despesas Avulsas:** Cadastro enxuto de contas recorrentes (`Conta_Fixa__c`) mensais (ex.: Mensalidade do Contador R$ 450,00; DARF INSS Pró-labore R$ 209,11; futura mensalidade do sistema) e anuais (ex.: Renovação Certificado A1 R$ 200,00) com lembrete diário disparado **somente no dia do vencimento e apenas se ainda não paga**. Integra-se às saídas bancárias da `US-09` (`Movimentacao_Bancaria__c`) classificando cada débito com memória automática por favorecido (`Regra_Classificacao_Banco__c`) para evitar dupla contagem: **Despesa Operacional** (*Contabilidade*, *INSS Pró-labore*, *Combustível*, *Manutenção do Veículo*, *Sistema / Certificado Digital*, *Outros*), **Compra de Mercadoria** (custo já apurado via *Snapshot* na `US-05`), **Imposto (DAS)** (já abatido por competência na `US-20`) e **Transferência / Retirada**. Realiza baixa automática de contas fixas correspondentes (anti-duplicidade por movimentação bancária única), lança despesas anuais/esporádicas inteiras no mês do pagamento e permite registrar despesas avulsas pagas fora do banco (ex.: combustível em dinheiro) sem exigir CNPJ. Acesso 100% restrito ao perfil **Dono/Gestor**.
* **`[US-22]` Evolução do Painel Financeiro — Despesas Operacionais e Lucro Líquido Real:** Evolui o bloco gerencial do Painel Financeiro (`US-05`) exibindo a escada completa: **Resultado das Vendas** (linha neutra de referência), **(-) Despesas Operacionais** e **(=) Lucro Líquido Real** com semáforo de 3 estados alinhado à `US-09` (**🟢 Verde** `> 0`, **⚪ Neutro** `= 0`, **🔴 Vermelho** `< 0`). Funciona em **Hoje** e **Semana Atual** (somando apenas despesas pagas naquele recorte, sem rateio artificial), **Mês Atual** (padrão) e consulta de **meses anteriores fechados** (`US-20`). Clicar em `Despesas Operacionais` abre o detalhamento por categoria e itens individuais; quando houver saídas pendentes em `"Saídas a Classificar"` (`US-21`) ou contas fixas vencidas sem baixa, exibe aviso discreto ao lado da linha com atalho em 1 clique (sumindo automaticamente quando tudo estiver resolvido). Acesso restrito ao perfil **Dono/Gestor**.

### Fluxogramas Funcionais (TO-BE)

#### 22. Contas Fixas, Classificação de Saídas CNPJ e Despesas Avulsas (`US-21`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff

    A(["Dono/Gestor ou Sincronização Bancária (US-09)"]):::operador
    P0{"Sistema: Acesso administrativo?<br/>(Módulo restrito ao Dono/Gestor)"}:::sistema
    P1(["Sistema: Bloqueado/oculto para perfil Vendedor"]):::alerta

    O{"Origem da despesa / evento?"}:::sistema

    B1["Sistema: Recebe nova saída da conta CNPJ<br/>(Movimentacao_Bancaria__c)"]:::sistema
    B2{"Sistema: Existe regra de memória<br/>em Regra_Classificacao_Banco__c?"}:::sistema
    B3["Sistema: Envia para fila 'Saídas a Classificar'"]:::alerta
    B4["Dono/Gestor: Classifica saída e (opcional)<br/>salva regra de memória para o favorecido"]:::operador

    T1{"Sistema: Qual o Tipo de Saída?"}:::sistema
    T2(["Sistema: Ignora em Despesas Operacionais<br/>(evita dupla contagem com Snapshot US-05 ou DAS US-20)"]):::sistema
    T3["Sistema: Cria Despesa_Operacional__c integral na data<br/>(anti-duplicidade por Movimentacao_Bancaria__c)<br/>e marca Conta_Fixa__c correspondente como 'Paga'"]:::sistema

    M1["Dono/Gestor: Lança despesa avulsa fora do banco<br/>(Categoria, Valor, Data e Descrição opcional; sem CNPJ)"]:::operador
    M2["Sistema: Grava Despesa_Operacional__c integral<br/>no mês do pagamento"]:::sistema

    L1["Sistema (Job 08h): Verifica Conta_Fixa__c<br/>com vencimento HOJE"]:::sistema
    L2{"Sistema: Conta já consta como 'Paga'<br/>na competência atual?"}:::sistema
    L3(["Sistema: Nenhum alerta exibido (sem ruído)"]):::sistema
    L4(["Sistema: Dispara lembrete de vencimento<br/>ao Dono/Gestor até a baixa"]):::alerta

    F(["Sistema: Despesas atualizadas em tempo real<br/>(conecta ao Fluxo 23 - Painel Financeiro)"]):::sistema

    A --> P0
    P0 -->|"Não"| P1
    P0 -->|"Sim"| O

    O -->|"Saída na Conta CNPJ"| B1 --> B2
    B2 -->|"Não"| B3 --> B4 --> T1
    B2 -->|"Sim"| T1

    T1 -->|"Compra Mercadoria / DAS / Retirada"| T2
    T1 -->|"Despesa Operacional"| T3 --> F

    O -->|"Despesa Avulsa (Dinheiro/Fora do Banco)"| M1 --> M2 --> F

    O -->|"Rotina Diária de Vencimentos"| L1 --> L2
    L2 -->|"Sim"| L3
    L2 -->|"Não"| L4
```

#### 23. Evolução do Painel Financeiro — Despesas Operacionais e Lucro Líquido Real (`US-22`)
```mermaid
flowchart TD
    classDef operador fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    classDef sistema fill:#15803d,stroke:#86efac,color:#ffffff
    classDef alerta fill:#b91c1c,stroke:#fca5a5,color:#ffffff
    classDef verde fill:#166534,stroke:#4ade80,color:#ffffff
    classDef vermelho fill:#b91c1c,stroke:#fca5a5,color:#ffffff
    classDef neutro fill:#4b5563,stroke:#d1d5db,color:#ffffff

    A(["Dono/Gestor: Abre Painel Financeiro (US-05)"]):::operador
    P0{"Sistema: Usuário possui perfil Dono/Gestor?"}:::sistema
    P1(["Sistema: Oculta/bloqueia Despesas Operacionais,<br/>pendências e Lucro Líquido Real (Vendedor sem acesso)"]):::alerta

    F1["Dono/Gestor: Seleciona período<br/>(Mês Atual padrão, Hoje, Semana Atual ou Mês Anterior fechado)"]:::operador
    C1["Sistema: Calcula Resultado das Vendas (linha neutra)<br/>Faturamento - Custo Snapshot - Perdas/Avarias - Impostos (US-20)"]:::sistema
    C2["Sistema: Soma Despesa_Operacional__c pagas no período<br/>(sem rateio artificial em Hoje/Semana)<br/>e calcula Lucro Líquido Real = Resultado das Vendas - Despesas"]:::sistema

    W1{"Sistema: Existem 'Saídas a Classificar' ou<br/>Contas Fixas vencidas sem baixa no período?"}:::sistema
    W2["Sistema: Exibe aviso discreto ao lado de Despesas Operacionais<br/>com atalho em 1 clique para resolução (lucro provisório)"]:::alerta
    W3["Sistema: Oculta aviso de pendências (tela limpa)"]:::sistema

    S1{"Sistema: Qual o sinal do<br/>Lucro Líquido Real?"}:::sistema
    S2["Sistema: Exibe em VERDE (> 0)"]:::verde
    S3["Sistema: Exibe SEM COR / NEUTRO (= 0)"]:::neutro
    S4["Sistema: Exibe em VERMELHO (< 0)"]:::vermelho

    D1{"Dono/Gestor: Clica em 'Despesas Operacionais'<br/>para analisar categorias?"}:::operador
    D2(["Dono/Gestor: Análise gerencial concluída"]):::operador
    D3(["Sistema: Abre detalhamento agrupado por Categoria<br/>+ lista de lançamentos individuais do período"]):::sistema

    A --> P0
    P0 -->|"Não"| P1
    P0 -->|"Sim"| F1 --> C1 --> C2 --> W1

    W1 -->|"Sim"| W2 --> S1
    W1 -->|"Não"| W3 --> S1

    S1 -->|"> 0"| S2 --> D1
    S1 -->|"= 0"| S3 --> D1
    S1 -->|"< 0"| S4 --> D1

    D1 -->|"Não"| D2
    D1 -->|"Sim"| D3
```

---

## Backlog Priorizado (Próxima Etapa — Pré Go-Live)
1. **Saneamento e Carga de Dados** (levantamento real de catálogo, fatores de conversão, metas de estoque, custos, exceções de preço `Y`, contas fixas mensais/anuais e validação fiscal de `NCM`/`CSOSN`/`CFOP` com o contador pré *Go-Live*)
