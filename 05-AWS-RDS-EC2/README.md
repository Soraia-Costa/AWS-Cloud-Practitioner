# Laboratório 04 – Criação e conexão de banco de dados Amazon RDS com EC2

## 1. Objetivo

O objetivo deste laboratório foi criar uma instância de banco de dados relacional utilizando o Amazon RDS com mecanismo MySQL e estabelecer a comunicação entre o banco de dados e uma aplicação web hospedada em uma instância Amazon EC2.

## 2. Serviços e tecnologias utilizados

- Amazon EC2
- Amazon RDS
- MySQL
- Amazon VPC
- Security Groups

## 3. Configurações realizadas

**Banco de dados – Amazon RDS**

- Identificador: `lab-db`
- Mecanismo: MySQL Community
- Versão: 8.4.11
- Classe da instância: `db.t3.micro`
- Armazenamento: 50 GiB – General Purpose SSD (gp2)
- Banco de dados inicial: `lab`
- Usuário: `main`
- Porta de conexão: TCP 3306
- Acesso público: desabilitado
- Criptografia: habilitada

**Infraestrutura de rede**

- Região AWS: `us-west-2`
- VPC: Lab VPC
- Grupo de segurança do banco: Security Group
- Regra de entrada: MySQL/Aurora – TCP 3306
- Origem permitida: Web Security Group, associado ao servidor EC2.

## 4. Atividades desenvolvidas

Durante o laboratório, foram realizadas as seguintes atividades:

1. Acesso ao console de gerenciamento da AWS.
2. Criação de uma instância de banco de dados Amazon RDS com mecanismo MySQL.
3. Configuração dos parâmetros de banco de dados, armazenamento e rede.
4. Configuração do Security Group para permitir a comunicação entre o servidor EC2 e o banco RDS pela porta TCP 3306.
5. Verificação da disponibilidade da instância RDS.
6. Acesso à aplicação web hospedada no servidor EC2.
7. Preenchimento dos dados de conexão utilizando o endpoint do RDS, nome do banco, usuário e senha.
8. Verificação da conexão por meio da aplicação Address Book.

## 5. Resultado obtido

A conexão entre a instância EC2 e o banco de dados Amazon RDS foi estabelecida com sucesso.

A aplicação Address Book carregou os registros armazenados no banco de dados MySQL, demonstrando a comunicação entre os serviços e a capacidade da aplicação de consultar informações no banco.

## 6. Principais aprendizados

- Criação e configuração de bancos de dados relacionais na AWS.
- Conhecimento prático do Amazon RDS com MySQL.
- Compreensão da comunicação entre EC2 e RDS.
- Configuração de regras de acesso utilizando Security Groups.
- Importância de restringir o acesso ao banco de dados por meio de regras de rede.
- Utilização de endpoint para estabelecer a conexão com um banco de dados gerenciado.

## 7. Conclusão

O laboratório proporcionou uma experiência prática na integração entre serviços da AWS, permitindo compreender como uma aplicação hospedada em uma instância EC2 pode utilizar um banco de dados gerenciado pelo Amazon RDS.

A atividade contribuiu para ampliar os conhecimentos sobre bancos de dados relacionais, conectividade, segurança de rede e infraestrutura em nuvem.

---

**Serviços estudados:** Amazon EC2 | Amazon RDS | MySQL | Amazon VPC | Security Groups.
