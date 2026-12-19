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
![Fluxo 1 - Entrada por Compra](docs/fluxos/01-entrada-compra.png)

#### 2. Nova Venda e Reposição do Carro (`US-01` + `US-02` + `US-03`)
![Fluxo 2 - Venda e Reposição do Carro](docs/fluxos/02-venda-reposicao-carro.png)

#### 3. Lembretes e Sugestão de Compra (`US-03`)
![Fluxo 3 - Lembretes de Compra](docs/fluxos/03-lembretes-compra.png)

#### 4. Ajuste Manual e Estorno (`US-02`)
![Fluxo 4 - Ajuste Manual e Estorno](docs/fluxos/04-ajuste-estorno.png)

---

## Backlog Priorizado (Próximos Épicos)
1. **Conta Corrente na Account + Evolução do Painel Gerencial**
2. **Conciliação de PIX** (separar informado vs. conferido)
3. **Estornos, Correções e Trocas (Venda e Financeiro)**
4. **Rotas de Visita** (semanais, quinzenais e sob demanda)
5. **Emissão Assistida de Pedidos de Compra** (geração de pedido para WhatsApp/PDF a partir da sugestão)
6. **Saneamento e Carga de Dados** (levantamento real de catálogo, fatores e estoques padrão pré *Go-Live*)
