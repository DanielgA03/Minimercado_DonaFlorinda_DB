# 🏪 Sistema de Gestão de Banco de Dados para Minimercado "Dona Florinda"

## 🎯 Visão Geral e Propósito do Projeto

Este repositório contém o modelo lógico e os scripts de implementação SQL para o sistema de gestão de um pequeno minimercado. O projeto busca informatizar o controle de estoque, vendas e cadastro de clientes, substituindo controles manuais por um banco de dados relacional eficiente.

**Objetivos do Sistema:**
1. Gerenciar o estoque de produtos, monitorando níveis mínimos.
2. Otimizar o processo de vendas e registrar transações.
3. Facilitar o cadastro e a consulta de clientes.

## ⚙️ Configuração e Execução dos Scripts SQL

O banco de dados foi modelado para **MySQL/MariaDB**, mas é compatível com a maioria dos SGBDs.

### Passo a Passo:

1.  **Criação do Schema:** Crie um novo schema vazio (ex: `minimercado_db`).
2.  **Criação das Tabelas (DDL):** Execute `SQL/01_schema_ddl.sql`.
3.  **Povoamento dos Dados (DML):** Execute `SQL/02_data_dml_insert.sql`.
4.  **Manipulação dos Dados (DML):** Execute `SQL/04_manipulation_dml.sql` para testar comandos de UPDATE e DELETE.
5.  **Relatórios (DQL):** Explore as consultas em `SQL/03_queries_dql.sql`.

## 📌 Detalhes Técnicos

| Entidade | Chave Primária | Relacionamentos Chave | Forma Normal |
| :--- | :--- | :--- | :--- |
| **PRODUTO** | `id_produto` | `id_fornecedor` | 3FN |
| **VENDA** | `id_venda` | `id_cliente` (opcional), `id_funcionario` | 3FN |
| **ITEM_VENDA** | `id_item_venda` | `id_venda`, `id_produto` | 3FN |

## 📄 Documentação

Os documentos das Experiências Práticas (1, 2 e 3) estão na pasta `Documentation/`.

---
*Projeto desenvolvido para fins acadêmicos - Modelagem de Banco de Dados.*
