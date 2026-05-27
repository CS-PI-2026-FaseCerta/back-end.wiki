```mermaid
classDiagram
    direction TB
 
    class Cliente {
        +UUID id
 
        %% Identificação
        +Enum tipoPessoa
 
        %% Pessoa Física
        +String nomeCompleto
        +String cpf
 
        %% Pessoa Jurídica
        +String razaoSocial
        +String cnpj
        +String inscEstadual
        +String inscMunicipal
 
        %% Dados Compartilhados
        +String telefone
        +String email
 
        %% Endereço
        +String cep
        +String logradouro
        +String numero
        +String complemento
        +String bairro
        +String cidade
        +String estado
 
        %% Extras
        +Text anotacoes
 
        %% Auditoria
        +UUID createdBy FK
        +UUID updatedBy FK
        +Timestamp createdAt
        +Timestamp updatedAt
        +Timestamp deletedAt
    }
 
    class Usuario {
        +UUID id
 
        %% Acesso
        +String email
        +String senhaHash
        +Enum perfil
 
        %% Segurança
        +Boolean ativo
        +Timestamp ultimoLoginAt
 
        %% Auditoria
        +Timestamp createdAt
        +Timestamp updatedAt
        +Timestamp deletedAt
 
        +autenticar()
    }
 
    class Servico {
        +UUID id
 
        %% Dados principais
        +String nome
        +Text descricao
        +String categoria
 
        %% Precificação
        +Enum tipoCobranca
        +Decimal valorBase
 
        %% Auditoria
        +UUID createdBy FK
        +UUID updatedBy FK
        +Timestamp createdAt
        +Timestamp updatedAt
        +Timestamp deletedAt
    }
 
    class OrdemServico {
        +UUID id
 
        %% Identificação
        +String numeroOs
 
        %% Relacionamentos
        +UUID clienteId FK
        +UUID createdBy FK
        +UUID updatedBy FK
 
        %% Financeiro
        +Decimal valorSubtotal
        +Enum descontoTipo
        +Decimal descontoDigitado
        +Decimal valorDescontoCalculado
        +Decimal valorAdicional
        +Decimal valorTotal
 
        %% Status
        +Enum statusOs
 
        %% Observações
        +Text observacaoGeral
 
        %% Auditoria
        +Timestamp createdAt
        +Timestamp updatedAt
        +Timestamp deletedAt
 
        +calcularTotal()
        +gerarPDF()
    }
 
    class OSServico {
        +UUID id
 
        %% Relacionamentos
        +UUID ordemServicoId FK
        +UUID servicoId FK
 
        %% Execução
        +Decimal quantidade
 
        %% Congelamento financeiro
        +Decimal valorUnitarioCobrado
        +Decimal taxaCambioUtilizada
        +Decimal valorTotalItem
 
        %% Observações
        +Text observacao
 
        %% Auditoria
        +Timestamp createdAt
    }
 
    class Pagamento {
        +UUID id
 
        %% Relacionamentos
        +UUID ordemServicoId FK
        +UUID createdBy FK
        +UUID updatedBy FK
 
        %% Financeiro
        +Decimal valorParcela
 
        %% Controle
        +Enum metodoPagamento
        +Enum statusPagamento
        +Integer numeroParcela
 
        %% Datas
        +Timestamp dataVencimento
        +Timestamp dataPagamento
 
        %% Auditoria
        +Timestamp createdAt
        +Timestamp updatedAt
        +Timestamp deletedAt
    }
 
    %% Relacionamentos
    Usuario "1" --> "*" Cliente : cadastra
    Usuario "1" --> "*" Servico : cadastra
    Usuario "1" --> "*" OrdemServico : registra
    Usuario "1" --> "*" Pagamento : registra
 
    Cliente "1" --> "*" OrdemServico : possui
 
    OrdemServico "1" --> "*" OSServico : contém
    Servico "1" --> "*" OSServico : referencia
 
    OrdemServico "1" --> "1..*" Pagamento : gera
```

# Visão Geral do Diagrama de Classes

Este diagrama representa a estrutura central do sistema de back-end, modelando entidades relacionadas à gestão de clientes, usuários, catálogo de serviços, Ordens de Serviço e processamento financeiro. O modelo foi projetado com foco em integridade estrutural, rastreabilidade, precisão monetária e preservação histórica dos dados operacionais.

A arquitetura segue princípios de Programação Orientada a Objetos (POO), separação de responsabilidades e modelagem orientada a domínio, utilizando entidades especializadas, auditoria e tabelas associativas ricas para suportar regras críticas do negócio.

---

# Classe `Cliente`

Representa clientes do sistema, permitindo o cadastro unificado de Pessoa Física (PF) e Pessoa Jurídica (PJ) em uma única estrutura.

## Identificação
- `id`: Identificador único global (UUID)
- `tipo_pessoa`: Define se o cliente é `PF` ou `PJ`

## Dados de Pessoa Física
Utilizados exclusivamente quando `tipo_pessoa = PF`:
- `nome_completo`
- `cpf`

## Dados de Pessoa Jurídica
Utilizados exclusivamente quando `tipo_pessoa = PJ`:
- `razao_social`
- `cnpj`
- `insc_estadual`
- `insc_municipal`

## Dados Compartilhados
Informações comuns entre PF e PJ:
- `telefone`

## Endereço
- `cep`
- `logradouro`
- `numero`
- `complemento`
- `bairro`
- `cidade`
- `estado`

## Informações Extras
- `anotacoes`: Campo livre para observações administrativas

## Auditoria
- `created_by`: Usuário responsável pelo cadastro
- `created_at`: Data de criação
- `updated_at`: Data da última atualização

## Regras Estruturais
- O sistema impede CPFs duplicados.
- O sistema impede CNPJs duplicados.
- O banco garante coerência entre `tipo_pessoa` e os documentos fiscais através de `CHECK CONSTRAINTS`.
- Campos exclusivos de PF/PJ aceitam `NULL` de forma controlada.
- Todo cliente possui rastreabilidade obrigatória do usuário responsável pelo cadastro.

---

# Classe `Usuario`

Representa os usuários autenticáveis do sistema (administradores, gestores, técnicos, etc).

## Atributos
- `id`: Identificador único (UUID)
- `email`: Login único do sistema
- `senha_hash`: Senha criptografada de forma irreversível
- `perfil`: Perfil de acesso (`ADMIN`, `GESTOR`, `TECNICO`, etc)

## Métodos
- `autenticar()`: Responsável pela validação de credenciais e emissão de autenticação

## Regras Estruturais
- Senhas nunca são armazenadas em texto puro.
- O e-mail possui unicidade obrigatória.
- O controle de acesso é baseado em RBAC (Role-Based Access Control).

---

# Classe `Servico`

Representa o catálogo oficial de mão de obra e serviços oferecidos pela empresa.

## Dados Principais
- `id`: Identificador único (UUID)
- `nome`: Nome do serviço
- `descricao`: Descrição detalhada
- `categoria`: Categoria organizacional do serviço

## Precificação
- `tipo_cobranca`: Tipo de cobrança (`REAL` ou `US`)
- `valor_base`: Valor padrão oficial do catálogo

## Auditoria
- `created_by`: Usuário responsável pela criação do serviço
- `created_at`
- `updated_at`

## Regras Estruturais
- Valores financeiros utilizam tipos `DECIMAL/NUMERIC`.
- O sistema impede arredondamentos imprecisos.
- Apenas usuários autorizados podem alterar o catálogo.

---

# Classe `OrdemServico`

Representa a entidade central do sistema, responsável por consolidar o trabalho executado, seus serviços, cálculos financeiros e faturamento.

## Identificação
- `id`: Identificador único (UUID)
- `numero_os`: Código visual único da Ordem de Serviço

## Relacionamentos
- `cliente_id`: Cliente associado à OS
- `created_by`: Usuário responsável pela criação

## Financeiro
- `valor_subtotal`: Soma bruta dos itens
- `desconto_tipo`: Tipo do desconto (`VALOR` ou `PERCENTUAL`)
- `desconto_digitado`: Valor originalmente informado
- `valor_desconto_calculado`: Valor real abatido
- `valor_adicional`: Custos adicionais
- `valor_total`: Resultado financeiro consolidado

## Status
- `status_os`: Estado atual da OS (`ABERTA`, `EM_EXECUCAO`, `FINALIZADA`, `CANCELADA`, etc)

## Auditoria
- `created_at`
- `updated_at`

## Métodos
- `calcularTotal()`: Executa toda a lógica financeira da OS
- `gerarPDF()`: Responsável pela geração documental

## Regras Estruturais
- O valor total nunca pode ser informado manualmente pelo usuário.
- O sistema executa todos os cálculos no back-end.
- Ordens finalizadas ou canceladas não podem ser alteradas.
- Toda criação/edição utiliza transações de banco (`Database Transactions`).

---

# Classe `OSServico`

Representa a tabela associativa rica entre `OrdemServico` e `Servico`.

Esta entidade deixou de ser apenas uma tabela de junção simples e passou a armazenar informações críticas de execução e congelamento financeiro.

## Relacionamentos
- `ordem_servico_id`
- `servico_id`

## Execução
- `quantidade`

## Congelamento Financeiro
- `valor_unitario_cobrado`: Valor efetivamente praticado no momento da OS
- `valor_total_item`: Total consolidado daquele item

## Observações
- `observacao`: Anotações específicas daquele serviço executado

## Auditoria
- `created_at`

## Regras Estruturais
- O valor cobrado é congelado permanentemente.
- Alterações futuras no catálogo não afetam OS antigas.
- Cada item da OS pode possuir observações independentes.

---

# Classe `Pagamento`

Representa o controle financeiro das parcelas e recebimentos relacionados à Ordem de Serviço.

## Relacionamentos
- `ordem_servico_id`

## Financeiro
- `valor_parcela`

## Controle
- `metodo_pagamento`
- `status_pagamento`
- `numero_parcela`

## Datas
- `data_vencimento`
- `data_pagamento`

## Auditoria
- `created_at`

---

# Relacionamentos Entre Classes

## Usuário e Cliente
- Um `Usuario` pode cadastrar vários `Clientes`
- Todo `Cliente` possui um usuário responsável pelo cadastro

## Usuário e Serviço
- Um `Usuario` pode cadastrar vários `Servicos`

## Usuário e Ordem de Serviço
- Um `Usuario` pode registrar várias `OrdensServico`

## Cliente e Ordem de Serviço
- Um `Cliente` pode possuir várias `OrdensServico`
- Cada `OrdemServico` pertence a um único cliente

## Ordem de Serviço e Serviços Executados
- Uma `OrdemServico` possui vários registros em `OSServico`
- Um `Servico` pode participar de várias Ordens de Serviço
- `OSServico` atua como entidade intermediária rica responsável por congelamento financeiro e observações operacionais

## Ordem de Serviço e Pagamentos
- Uma `OrdemServico` pode gerar uma ou mais parcelas/pagamentos

---

# Modelo ERD (Entity Relationship Diagram)

```mermaid
erDiagram

    USUARIO ||--o{ CLIENTE : cadastra
    USUARIO ||--o{ SERVICO : cadastra
    USUARIO ||--o{ ORDEM_SERVICO : registra

    CLIENTE ||--o{ ORDEM_SERVICO : possui

    ORDEM_SERVICO ||--o{ OS_SERVICOS : contem
    SERVICO ||--o{ OS_SERVICOS : referencia

    ORDEM_SERVICO ||--o{ PAGAMENTOS : gera

    USUARIO {
        uuid id
        string email
        string senha_hash
        string perfil
    }

    CLIENTE {
        uuid id

        string tipo_pessoa

        string nome_completo
        string cpf

        string razao_social
        string cnpj

        string insc_estadual
        string insc_municipal

        string telefone

        string cep
        string logradouro
        string numero
        string complemento
        string bairro
        string cidade
        string estado

        text anotacoes

        uuid created_by

        timestamp created_at
        timestamp updated_at
    }

    SERVICO {
        uuid id

        string nome
        text descricao
        string categoria

        string tipo_cobranca
        decimal valor_base

        uuid created_by

        timestamp created_at
        timestamp updated_at
    }

    ORDEM_SERVICO {
        uuid id

        uuid cliente_id
        uuid created_by

        string numero_os

        decimal valor_subtotal
        string desconto_tipo
        decimal desconto_digitado
        decimal valor_desconto_calculado
        decimal valor_adicional
        decimal valor_total

        string status_os

        timestamp created_at
        timestamp updated_at
    }

    OS_SERVICOS {
        uuid id

        uuid ordem_servico_id
        uuid servico_id

        decimal quantidade

        decimal valor_unitario_cobrado
        decimal valor_total_item

        text observacao

        timestamp created_at
    }

    PAGAMENTOS {
        uuid id

        uuid ordem_servico_id

        decimal valor_parcela

        string metodo_pagamento
        string status_pagamento

        int numero_parcela

        timestamp data_vencimento
        timestamp data_pagamento

        timestamp created_at
    }
```