# 🏭 TechMaricá - Sistema de Controle de Produção

![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=for-the-badge&logo=mysql&logoColor=white)
![Status](https://img.shields.io/badge/STATUS-CONCLUÍDO-green?style=for-the-badge)

> Projeto de Banco de Dados Relacional desenvolvido para simular o controle operacional de uma indústria de equipamentos eletrônicos.

## 📋 Sobre o Projeto

A **TechMaricá Indústria Eletrônica S.A.** está em processo de modernização e necessitava de um sistema centralizado para gerenciar sua linha de produção de sensores, placas e módulos inteligentes.

Este projeto consiste na modelagem e implementação de um banco de dados **MySQL** completo, focado em resolver problemas de rastreabilidade de ordens de produção, gestão de ativos (máquinas) e controle de equipe técnica.

O objetivo acadêmico foi demonstrar domínio avançado em SQL, cobrindo desde a estruturação (DDL) até a automação de regras de negócio (Triggers e Procedures).

---

## 🎯 Competências Demonstradas

O projeto foi construído para validar os seguintes conhecimentos:

-   **DDL (Data Definition Language):** Criação de tabelas com integridade referencial (PK/FK), restrições de unicidade (`UNIQUE`), checagem (`CHECK`) e valores padrão (`DEFAULT`).
-   **DML (Data Manipulation Language):** Inserção e manipulação de dados em massa para testes de estresse.
-   **Consultas Avançadas (DQL):**
    -   Uso intensivo de `JOINS` (Inner e Left).
    -   Funções de agregação (`COUNT`, `SUM`, `AVG`).
    -   Manipulação de datas (`TIMESTAMPDIFF`, `DATE_FORMAT`) e texto (`UPPER`, `CONCAT`).
    -   Lógica condicional com `CASE` e `COALESCE`.
    -   Filtros de agrupamento com `HAVING`.
-   **Automação e Abstração:**
    -   **Views:** Relatórios consolidados para gerência.
    -   **Stored Procedures:** Padronização de inserção de dados.
    -   **Triggers:** Automação de status baseada em eventos de atualização.

---

## 🗂️ Estrutura do Banco de Dados

O sistema é composto pelas seguintes entidades principais:

1.  **Produtos:** Catálogo de eletrônicos (sensores, placas) com controle de custos e responsável técnico.
2.  **Maquinas:** Inventário do maquinário da fábrica (ex: Insersoras SMD, Fornos).
3.  **Funcionarios:** Cadastro de operadores e engenheiros, com controle de status (Ativo/Inativo).
4.  **OrdensProducao:** Tabela fato que registra o ciclo de vida da produção (quem autorizou, qual máquina usou, quando iniciou e quando terminou).

### Diagrama Simplificado

```mermaid
erDiagram
    FUNCIONARIOS ||--o{ ORDENSPRODUCAO : autoriza
    MAQUINAS ||--o{ ORDENSPRODUCAO : executa
    PRODUTOS ||--o{ ORDENSPRODUCAO : gera

    FUNCIONARIOS {
        int id PK
        string nome
        string status
    }
    PRODUTOS {
        int id PK
        string codigo_interno
        decimal custo
    }
    ORDENSPRODUCAO {
        int id PK
        datetime data_inicio
        datetime data_conclusao
        string status
    }