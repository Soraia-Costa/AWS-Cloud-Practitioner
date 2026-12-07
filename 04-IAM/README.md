# Projeto 04 — Gerenciamento de acessos com AWS IAM

## Sobre o projeto

Este projeto foi desenvolvido durante uma atividade prática do AWS Academy / AWS re/Start, com o objetivo de compreender e aplicar o gerenciamento de identidades e permissões na AWS utilizando o serviço IAM (Identity and Access Management).

Durante o laboratório, pratiquei a criação de usuários, grupos e políticas de acesso, aplicando permissões específicas de acordo com as responsabilidades de cada usuário.

## Serviços e tecnologias utilizados

- AWS IAM (Identity and Access Management)
- Amazon EC2
- Amazon S3
- AWS Managed Policies
- IAM Policies
- AWS Academy

## Etapas realizadas

### 1. Criação dos usuários

Foram criados três usuários IAM:

- `user-1`
- `user-2`
- `user-3`

### 2. Criação dos grupos

Foram criados três grupos para organizar e administrar as permissões:

- `EC2-Admin`
- `EC2-Support`
- `S3-Support`

### 3. Configuração das políticas de acesso

Foram associadas políticas aos grupos, de acordo com as permissões necessárias:

- **EC2-Support:** política `AmazonEC2ReadOnlyAccess`, permitindo visualizar informações das instâncias EC2.
- **S3-Support:** política `AmazonS3ReadOnlyAccess`, permitindo visualizar informações e listar buckets do Amazon S3.
- **EC2-Admin:** política personalizada `EC2-Admin-Policy`, permitindo visualizar instâncias EC2 e executar ações de iniciar e parar instâncias.

### 4. Associação dos usuários aos grupos

Os usuários foram associados aos respectivos grupos:

| Usuário | Grupo | Permissões |
|---|---|---|
| user-1 | S3-Support | Leitura no Amazon S3 |
| user-2 | EC2-Support | Leitura no Amazon EC2 |
| user-3 | EC2-Admin | Visualização, inicialização e parada de instâncias EC2 |

### 5. Testes de permissões

Foram realizados testes de acesso para validar as políticas configuradas:

- **user-1:** conseguiu visualizar os buckets do S3, mas não teve permissão para acessar as instâncias EC2.
- **user-2:** conseguiu visualizar as instâncias EC2, mas não teve permissão para interromper instâncias nem listar buckets do S3.
- **user-3:** conseguiu visualizar e interromper uma instância EC2, conforme as permissões concedidas.

## Resultado obtido

Os testes demonstraram que as permissões foram aplicadas corretamente, respeitando as funções definidas para cada grupo.

Foi possível validar tanto os acessos permitidos quanto as restrições de acesso aos serviços, demonstrando a importância do princípio do menor privilégio no gerenciamento de identidades e acessos.

## Conhecimentos praticados

- Criação e gerenciamento de usuários IAM.
- Criação e organização de grupos.
- Associação de políticas gerenciadas pela AWS.
- Criação de política personalizada.
- Controle de permissões para serviços AWS.
- Aplicação do princípio do menor privilégio.
- Testes de acesso e validação de permissões.
- Diferença entre permissões de leitura e permissões administrativas.

## Conclusão

Este laboratório proporcionou uma experiência prática com o serviço AWS IAM, permitindo compreender como usuários, grupos e políticas trabalham em conjunto para controlar o acesso aos recursos da nuvem.

A atividade também reforçou a importância de conceder somente as permissões necessárias para cada usuário, contribuindo para a segurança e o gerenciamento adequado dos recursos na AWS.

A atividade foi realizada em ambiente de laboratório AWS Academy, com finalidade educacional.
