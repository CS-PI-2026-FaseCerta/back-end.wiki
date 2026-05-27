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
- `tipoPessoa`: Define se o cliente é `PF` ou `PJ`
## Dados de Pessoa Física
Utilizados exclusivamente quando `tipoPessoa = PF`:
- `nomeCompleto`
- `cpf`
## Dados de Pessoa Jurídica
Utilizados exclusivamente quando `tipoPessoa = PJ`:
- `razaoSocial`
- `cnpj`
- `inscEstadual`
- `inscMunicipal`
## Dados Compartilhados
Informações comuns entre PF e PJ:
- `telefone`
- `email`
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
- `createdBy`: Usuário responsável pelo cadastro
- `updatedBy`: Usuário responsável pela última edição
- `createdAt`: Data de criação
- `updatedAt`: Data da última atualização
- `deletedAt`: Data de remoção lógica
## Regras Estruturais
- O sistema impede CPFs duplicados.
- O sistema impede CNPJs duplicados.
- O sistema impede e-mails duplicados entre clientes.
- O banco garante coerência entre `tipoPessoa` e os documentos fiscais através de `CHECK CONSTRAINTS`.
- Campos exclusivos de PF/PJ aceitam `NULL` de forma controlada.
- Todo cliente possui rastreabilidade obrigatória do usuário responsável pelo cadastro e pela última edição.
---
 
# Classe `Usuario`
 
Representa os usuários autenticáveis do sistema (administradores, gestores, técnicos, etc).
 
## Atributos
- `id`: Identificador único (UUID)
- `email`: Login único do sistema
- `senhaHash`: Senha criptografada de forma irreversível
- `perfil`: Perfil de acesso (`ADMIN`, `GESTOR`, `TECNICO`, etc)
- `ativo`: Indica se a conta está habilitada
- `ultimoLoginAt`: Timestamp do último acesso autenticado
## Auditoria
- `createdAt`
- `updatedAt`
- `deletedAt`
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
- `tipoCobranca`: Tipo de cobrança (`REAL` ou `US`)
- `valorBase`: Valor padrão oficial do catálogo
## Auditoria
- `createdBy`: Usuário responsável pela criação do serviço
- `updatedBy`: Usuário responsável pela última edição
- `createdAt`
- `updatedAt`
- `deletedAt`
## Regras Estruturais
- Valores financeiros utilizam tipos `DECIMAL/NUMERIC`.
- O sistema impede arredondamentos imprecisos.
- Apenas usuários autorizados podem alterar o catálogo.
---
 
# Classe `OrdemServico`
 
Representa a entidade central do sistema, responsável por consolidar o trabalho executado, seus serviços, cálculos financeiros e faturamento.
 
## Identificação
- `id`: Identificador único (UUID)
- `numeroOs`: Código visual único da Ordem de Serviço
## Relacionamentos
- `clienteId`: Cliente associado à OS
- `createdBy`: Usuário responsável pela criação
- `updatedBy`: Usuário responsável pela última edição
## Financeiro
- `valorSubtotal`: Soma bruta dos itens
- `descontoTipo`: Tipo do desconto (`VALOR` ou `PERCENTUAL`)
- `descontoDigitado`: Valor originalmente informado
- `valorDescontoCalculado`: Valor real abatido
- `valorAdicional`: Custos adicionais
- `valorTotal`: Resultado financeiro consolidado
## Status
- `statusOs`: Estado atual da OS (`ABERTA`, `EM_EXECUCAO`, `FINALIZADA`, `CANCELADA`, etc)
## Observações
- `observacaoGeral`: Campo livre para notas gerais da OS
## Auditoria
- `createdAt`
- `updatedAt`
- `deletedAt`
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
- `ordemServicoId`
- `servicoId`
## Execução
- `quantidade`
## Congelamento Financeiro
- `valorUnitarioCobrado`: Valor efetivamente praticado no momento da OS
- `taxaCambioUtilizada`: Taxa de câmbio vigente no momento da OS, congelada permanentemente
- `valorTotalItem`: Total consolidado daquele item
## Observações
- `observacao`: Anotações específicas daquele serviço executado
## Auditoria
- `createdAt`
## Regras Estruturais
- O valor cobrado é congelado permanentemente.
- A taxa de câmbio é congelada no momento da criação da OS e nunca recalculada.
- Alterações futuras no catálogo ou na cotação não afetam OS antigas.
- Cada item da OS pode possuir observações independentes.
---
 
# Classe `Pagamento`
 
Representa o controle financeiro das parcelas e recebimentos relacionados à Ordem de Serviço.
 
## Relacionamentos
- `ordemServicoId`
- `createdBy`: Usuário responsável pelo registro do pagamento
- `updatedBy`: Usuário responsável pela última edição
## Financeiro
- `valorParcela`
## Controle
- `metodoPagamento`
- `statusPagamento`
- `numeroParcela`
## Datas
- `dataVencimento`
- `dataPagamento`
## Auditoria
- `createdAt`
- `updatedAt`
- `deletedAt`
---
 
# Relacionamentos Entre Classes
 
## Usuário e Cliente
- Um `Usuario` pode cadastrar vários `Clientes`
- Todo `Cliente` possui rastreabilidade do usuário responsável pelo cadastro e pela última edição
## Usuário e Serviço
- Um `Usuario` pode cadastrar vários `Servicos`
## Usuário e Ordem de Serviço
- Um `Usuario` pode registrar várias `OrdensServico`
## Usuário e Pagamento
- Um `Usuario` pode registrar vários `Pagamentos`
## Cliente e Ordem de Serviço
- Um `Cliente` pode possuir várias `OrdensServico`
- Cada `OrdemServico` pertence a um único cliente
## Ordem de Serviço e Serviços Executados
- Uma `OrdemServico` possui vários registros em `OSServico`
- Um `Servico` pode participar de várias Ordens de Serviço
- `OSServico` atua como entidade intermediária rica responsável por congelamento financeiro, congelamento de taxa de câmbio e observações operacionais
## Ordem de Serviço e Pagamentos
- Uma `OrdemServico` pode gerar uma ou mais parcelas/pagamentos
---
 
# Modelo ERD (Entity Relationship Diagram)
 
```mermaid
erDiagram
    USUARIO ||--o{ CLIENTE : cadastra
    USUARIO ||--o{ SERVICO : cadastra
    USUARIO ||--o{ ORDEM_SERVICO : registra
    USUARIO ||--o{ PAGAMENTOS : registra
    CLIENTE ||--o{ ORDEM_SERVICO : possui
    ORDEM_SERVICO ||--o{ OS_SERVICOS : contem
    SERVICO ||--o{ OS_SERVICOS : referencia
    ORDEM_SERVICO ||--o{ PAGAMENTOS : gera
 
    USUARIO {
        uuid id
        string email
        string senha_hash
        string perfil
        boolean ativo
        timestamp ultimo_login_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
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
        string email
        string cep
        string logradouro
        string numero
        string complemento
        string bairro
        string cidade
        string estado
        text anotacoes
        uuid created_by
        uuid updated_by
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
 
    SERVICO {
        uuid id
        string nome
        text descricao
        string categoria
        string tipo_cobranca
        decimal valor_base
        uuid created_by
        uuid updated_by
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
 
    ORDEM_SERVICO {
        uuid id
        uuid cliente_id
        uuid created_by
        uuid updated_by
        string numero_os
        decimal valor_subtotal
        string desconto_tipo
        decimal desconto_digitado
        decimal valor_desconto_calculado
        decimal valor_adicional
        decimal valor_total
        string status_os
        text observacao_geral
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
 
    OS_SERVICOS {
        uuid id
        uuid ordem_servico_id
        uuid servico_id
        decimal quantidade
        decimal valor_unitario_cobrado
        decimal taxa_cambio_utilizada
        decimal valor_total_item
        text observacao
        timestamp created_at
    }
 
    PAGAMENTOS {
        uuid id
        uuid ordem_servico_id
        uuid created_by
        uuid updated_by
        decimal valor_parcela
        string metodo_pagamento
        string status_pagamento
        int numero_parcela
        timestamp data_vencimento
        timestamp data_pagamento
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
```
 