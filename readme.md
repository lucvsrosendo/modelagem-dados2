# Desafio de Projeto: Esquema Conceitual para Oficina Mecânica

Este repositório contém o modelo conceitual de um sistema de controle e gerenciamento de execução de ordens de serviço (OS) em uma oficina mecânica, desenvolvido como desafio de projeto para a DIO.

## 📝 Narrativa e Contexto

O sistema visa controlar o fluxo de manutenção de veículos de clientes por equipes de mecânicos:
1. **Clientes** possuem **Veículos**, que são levados para consertos ou revisões.
2. Cada veículo é designado a uma **Equipe de Mecânicos**.
3. A equipe avalia o veículo, identifica os **Serviços** necessárias (consultando uma tabela de referência de mão-de-obra) e as **Peças** que precisam ser trocadas.
4. Uma **Ordem de Serviço (OS)** é preenchida com o número, data de emissão, valor total (serviços + peças), status e data de conclusão.
5. O cliente autoriza a execução, e a mesma equipe executa o trabalho.

## 🔍 Pontos de Extensão (Decisões de Modelagem)
Como a narrativa deixa alguns pontos em aberto, foram tomadas as seguintes decisões para o modelo:
* **Entidade Equipe:** Criada para agrupar os mecânicos (Relacionamento 1:N com Mecânico), permitindo associar a equipe inteira diretamente à OS.
* **Tabelas Associativas (OS_Servico e OS_Peca):** Essenciais para permitir que uma única OS contenha múltiplas peças e múltiplos serviços cadastrados, registrando a quantidade de cada item utilizado.

---

## 📊 Diagrama de Entidade-Relacionamento (Mermaid)

```mermaid
erDiagram
    Cliente {
        int id_cliente PK
        string nome
        string telefone
        string endereco
    }

    Veiculo {
        int id_veiculo PK
        string placa
        string modelo
        string marca
        int ano
        int id_cliente FK
    }

    Mecanico {
        int id_mecanico PK
        string nome
        string endereco
        string especialidade
        int id_equipe FK
    }

    Equipe {
        int id_equipe PK
        string nome_equipe
    }

    Ordem_Servico {
        int num_os PK
        date data_emissao
        float valor_total
        string status
        date data_conclusao
        int id_veiculo FK
        int id_equipe FK
    }

    Servico {
        int id_servico PK
        string descricao
        float valor_mao_de_obra
    }

    Peca {
        int id_peca PK
        string descricao
        float valor_unitario
    }

    OS_Servico {
        int num_os FK
        int id_servico FK
        int quantidade
    }

    OS_Peca {
        int num_os FK
        int id_peca FK
        int quantidade
    }

    %% Relacionamentos
    Cliente ||--|{ Veiculo : "possui"
    Veiculo ||--|{ Ordem_Servico : "recebe"
    Equipe ||--|{ Mecanico : "contem"
    Equipe ||--|{ Ordem_Servico : "avalia_e_executa"
    Ordem_Servico ||--|{ OS_Servico : "contem"
    Servico ||--|{ OS_Servico : "esta_em"
    Ordem_Servico ||--|{ OS_Peca : "inclui"
    Peca ||--|{ OS_Peca : "esta_em"
```
*(Nota: O GitHub renderiza este diagrama automaticamente)*git init