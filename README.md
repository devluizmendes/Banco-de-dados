# Laboratório SQL — Notas Fiscais (Projeto JMD)

Este repositório reúne os scripts e consultas SQL executados para validar, consultar e analisar dados persistidos a partir da aplicação **JMD** (desenvolvida em **Java** com **Spring Boot** no **IntelliJ IDEA**).

## 🔄 Fluxo da Arquitetura

1. **Aplicação (IntelliJ IDEA + Java / Spring Boot):** Responsável pela API e pelo envio dos dados de Notas Fiscais (incluindo um lote de **50 registros** testados via Postman) para o banco.
2. **Banco de Dados (PostgreSQL + pgAdmin):** Armazena as tabelas e os dados relacionais (como `tb_notafiscal` e `tb_cliente`).
3. **Consultas e Testes SQL (PopSQL):** Utilizado para conectar ao banco e executar as queries de análise, agregação, junção, paginação e administração de usuários.


---

## 🛠️ Tecnologias e Ferramentas

* **Java & Spring Boot** (desenvolvido no **IntelliJ IDEA**)
* **PostgreSQL** (gerenciado via **pgAdmin**)
* **PopSQL** (execução e organização das consultas SQL)

---

## 📌 O que foi testado e praticado nas consultas

* **Usuários e Permissões (`pg_roles`):** Criação de usuários (`CREATE USER`), alteração de senha (`ALTER USER`), criação de superusuário (`SUPERUSER`) e remoção (`DROP USER`).
  * *Nota:* No PostgreSQL, a troca de banco é feita na conexão/ambiente (não se usa `USE nome_do_banco;` como em outros bancos).
* **Visões (`CREATE VIEW`):** Criação de `VIEW` para reaproveitar consultas recorrentes (ex.: notas com `peso` acima de `20000`).
* **Subconsultas (`Subquery`):** Filtragem de registros comparando valores individuais com a média geral (`AVG`) da tabela.
* **Funções de Agregação:** Resumo de dados com `MAX`, `MIN`, `AVG`, `SUM` e `COUNT` usando apelidos (`AS`).
* **Relacionamentos, Filtros, Ordenação e Paginação:** Cruzamento de tabelas com `JOIN ... ON`, filtros com `LIKE`, `BETWEEN`, `<` e `AND`, ordenação com `ORDER BY ... ASC` e paginação com `LIMIT` / `OFFSET`.

