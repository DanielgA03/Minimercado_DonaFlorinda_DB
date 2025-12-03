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

-- DROP TABLES IF EXISTS (Opcional, para refazer o schema)
DROP TABLE IF EXISTS ITEM_VENDA;
DROP TABLE IF EXISTS VENDA;
DROP TABLE IF EXISTS PRODUTO;
DROP TABLE IF EXISTS CLIENTE;
DROP TABLE IF EXISTS FUNCIONARIO;
DROP TABLE IF EXISTS FORNECEDOR;

-- Tabela: FORNECEDOR
CREATE TABLE FORNECEDOR (
    id_fornecedor INT PRIMARY KEY AUTO_INCREMENT,
    nome_fornecedor VARCHAR(100) NOT NULL,
    cnpj VARCHAR(14) UNIQUE NOT NULL,
    telefone VARCHAR(15)
);

-- Tabela: FUNCIONARIO
CREATE TABLE FUNCIONARIO (
    id_funcionario INT PRIMARY KEY AUTO_INCREMENT,
    nome_funcionario VARCHAR(100) NOT NULL,
    cargo VARCHAR(50),
    cpf VARCHAR(11) UNIQUE NOT NULL
);

-- Tabela: CLIENTE
CREATE TABLE CLIENTE (
    id_cliente INT PRIMARY KEY AUTO_INCREMENT,
    nome_cliente VARCHAR(100) NOT NULL,
    cpf VARCHAR(11) UNIQUE,
    endereco VARCHAR(255),
    telefone VARCHAR(15)
);

-- Tabela: PRODUTO
CREATE TABLE PRODUTO (
    id_produto INT PRIMARY KEY AUTO_INCREMENT,
    nome_produto VARCHAR(100) NOT NULL,
    cod_barras VARCHAR(20) UNIQUE NOT NULL,
    preco_venda DECIMAL(10, 2) NOT NULL,
    estoque_atual INT NOT NULL DEFAULT 0,
    estoque_minimo INT NOT NULL DEFAULT 5,
    id_fornecedor INT,
    FOREIGN KEY (id_fornecedor) REFERENCES FORNECEDOR(id_fornecedor)
);

-- Tabela: VENDA
CREATE TABLE VENDA (
    id_venda INT PRIMARY KEY AUTO_INCREMENT,
    data_hora DATETIME NOT NULL,
    valor_total DECIMAL(10, 2) NOT NULL,
    id_cliente INT,
    id_funcionario INT NOT NULL,
    FOREIGN KEY (id_cliente) REFERENCES CLIENTE(id_cliente),
    FOREIGN KEY (id_funcionario) REFERENCES FUNCIONARIO(id_funcionario)
);

-- Tabela: ITEM_VENDA
CREATE TABLE ITEM_VENDA (
    id_item_venda INT PRIMARY KEY AUTO_INCREMENT,
    id_venda INT NOT NULL,
    id_produto INT NOT NULL,
    quantidade_vendida INT NOT NULL,
    preco_unitario_vendido DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (id_venda) REFERENCES VENDA(id_venda),
    FOREIGN KEY (id_produto) REFERENCES PRODUTO(id_produto)
);

-- DML: Inserir Fornecedores
INSERT INTO FORNECEDOR (nome_fornecedor, cnpj, telefone) VALUES 
('Laticínios Alvorada', '11223344000155', '5511987654321'),
('Distribuidora de Grãos Bom Sabor', '66778899000100', '5511912345678'),
('Embalagens Plásticas Z', '00011122233344', '551155554444'); -- Fornecedor extra para DELETE

-- DML: Inserir Funcionários
INSERT INTO FUNCIONARIO (nome_funcionario, cargo, cpf) VALUES 
('Maria da Silva', 'Gerente', '12345678900'),
('João Pereira', 'Operador de Caixa', '09876543211');

-- DML: Inserir Clientes
INSERT INTO CLIENTE (nome_cliente, cpf, endereco) VALUES 
('Ana Souza', '11122233344', 'Rua das Flores, 100'),
('Carlos Lima', '55566677788', 'Av. Central, 50'),
('Cliente Anonimo', NULL, NULL); -- Cliente temporário para ser excluído

-- DML: Inserir Produtos
INSERT INTO PRODUTO (nome_produto, cod_barras, preco_venda, estoque_atual, id_fornecedor) VALUES 
('Leite Integral 1L', '7891001234567', 5.50, 50, 1),      -- ID 1
('Arroz Tio João 5kg', '7892009876543', 25.00, 15, 2),     -- ID 2
('Iogurte Morango 500g', '7893005554443', 7.90, 30, 1),    -- ID 3
('Saco de Lixo 30L', '7894001112223', 3.50, 100, 3);       -- ID 4

-- DML: Simulação de Vendas

-- Venda 1: Cliente 1 (Ana Souza)
INSERT INTO VENDA (data_hora, valor_total, id_cliente, id_funcionario) VALUES (NOW(), 40.80, 1, 2); 
SET @Venda1ID = LAST_INSERT_ID(); 
INSERT INTO ITEM_VENDA (id_venda, id_produto, quantidade_vendida, preco_unitario_vendido) VALUES 
(@Venda1ID, 2, 1, 25.00), -- Arroz
(@Venda1ID, 3, 2, 7.90);  -- Iogurte
UPDATE PRODUTO SET estoque_atual = estoque_atual - 1 WHERE id_produto = 2; -- Arroz
UPDATE PRODUTO SET estoque_atual = estoque_atual - 2 WHERE id_produto = 3; -- Iogurte

-- Venda 2: Cliente Anônimo
INSERT INTO VENDA (data_hora, valor_total, id_cliente, id_funcionario) VALUES (NOW(), 16.50, NULL, 2);
SET @Venda2ID = LAST_INSERT_ID(); 
INSERT INTO ITEM_VENDA (id_venda, id_produto, quantidade_vendida, preco_unitario_vendido) VALUES 
(@Venda2ID, 1, 3, 5.50); -- Leite
UPDATE PRODUTO SET estoque_atual = estoque_atual - 3 WHERE id_produto = 1; -- Leite

-- DQL: Consultas para Relatórios e Extração de Informação

-- 1. Relatório de Produtos com Estoque Baixo (WHERE, JOIN)
-- Identifica quais produtos precisam ser repostos e quem os fornece.
SELECT 
    P.nome_produto, 
    P.estoque_atual, 
    P.estoque_minimo,
    F.nome_fornecedor
FROM 
    PRODUTO P
JOIN 
    FORNECEDOR F ON P.id_fornecedor = F.id_fornecedor
WHERE 
    P.estoque_atual <= P.estoque_minimo
ORDER BY
    P.estoque_atual ASC;

-- 2. Detalhamento de Vendas (JOINs Múltiplos para Vendas e Itens)
-- Lista o que foi vendido, para quem e por qual funcionário (incluindo vendas anônimas).
SELECT
    V.id_venda,
    V.data_hora,
    COALESCE(C.nome_cliente, 'Anônimo') AS cliente, -- COALESCE para clientes NULL
    FN.nome_funcionario AS caixa,
    P.nome_produto,
    IV.quantidade_vendida
FROM 
    VENDA V
JOIN 
    ITEM_VENDA IV ON V.id_venda = IV.id_venda
JOIN 
    PRODUTO P ON IV.id_produto = P.id_produto
LEFT JOIN 
    CLIENTE C ON V.id_cliente = C.id_cliente
JOIN 
    FUNCIONARIO FN ON V.id_funcionario = FN.id_funcionario
ORDER BY
    V.data_hora DESC;

-- 3. Total de Faturamento Agrupado por Funcionário (GROUP BY, SUM, ORDER BY)
-- Exibe a performance de vendas dos operadores de caixa.
SELECT
    FN.nome_funcionario,
    COUNT(V.id_venda) AS total_vendas,
    SUM(V.valor_total) AS faturamento_total
FROM
    VENDA V
JOIN
    FUNCIONARIO FN ON V.id_funcionario = FN.id_funcionario
GROUP BY
    FN.nome_funcionario
ORDER BY
    faturamento_total DESC;

-- 4. Lista de Clientes "VIP" (Com mais de R$ 50,00 em compras) (GROUP BY, HAVING)
SELECT
    C.nome_cliente,
    SUM(V.valor_total) AS total_gasto
FROM
    CLIENTE C
JOIN
    VENDA V ON C.id_cliente = V.id_cliente
GROUP BY
    C.nome_cliente
HAVING
    total_gasto > 50.00;

-- 5. Produtos Mais Vendidos em Quantidade (LIMIT)
SELECT
    P.nome_produto,
    SUM(IV.quantidade_vendida) AS total_vendido
FROM
    ITEM_VENDA IV
JOIN
    PRODUTO P ON IV.id_produto = P.id_produto
GROUP BY
    P.nome_produto
ORDER BY
    total_vendido DESC
LIMIT 3;

-- DML: Comandos de UPDATE e DELETE com Condições

-- ### UPDATES (3 comandos) ###

-- 1. Aumentar o preço de venda do 'Leite Integral 1L' (ID 1) em 10%
-- Condição: id_produto = 1
UPDATE PRODUTO 
SET preco_venda = preco_venda * 1.10 
WHERE id_produto = 1;

-- 2. Atualizar o cargo do funcionário João Pereira para 'Supervisor de Caixa'
-- Condição: nome_funcionario = 'João Pereira'
UPDATE FUNCIONARIO 
SET cargo = 'Supervisor de Caixa' 
WHERE nome_funcionario = 'João Pereira';

-- 3. Corrigir o endereço do cliente Ana Souza (ID 1)
-- Condição: id_cliente = 1
UPDATE CLIENTE 
SET endereco = 'Rua das Flores, 100 - Bloco B' 
WHERE id_cliente = 1;


-- ### DELETES (3 comandos) ###

-- 1. Excluir o Cliente 'Cliente Anonimo' (ID 3)
-- Este cliente foi inserido, mas não possui vendas associadas, garantindo que o DELETE não viole a FK da tabela VENDA.
DELETE FROM CLIENTE 
WHERE id_cliente = 3;

-- 2. Excluir o Fornecedor 'Embalagens Plásticas Z' (ID 3)
-- ATENÇÃO: Se um produto ainda estiver ligado a este fornecedor (id_fornecedor = 3), este comando falhará (Foreign Key Constraint).
-- Para fins deste script, assumimos que o produto ID 4 foi removido ou reassociado em um cenário real.
DELETE FROM PRODUTO WHERE id_produto = 4; -- Removendo produto dependente
DELETE FROM FORNECEDOR 
WHERE id_fornecedor = 3; 

-- 3. Excluir uma venda completa (ID 2), incluindo seus itens associados.
-- É necessário deletar os itens da venda primeiro para não violar a FK em VENDA.
DELETE FROM ITEM_VENDA 
WHERE id_venda = 2;
DELETE FROM VENDA 
WHERE id_venda = 2;
