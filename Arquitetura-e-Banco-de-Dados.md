```mermaid
classDiagram
    direction TB

    class Cliente {
        +UUID id
        +Enum tipo_pessoa

        %% Pessoa Física
        +String nome_completo
        +String cpf

        %% Pessoa Jurídica
        +String razao_social
        +String cnpj
        +String insc_estadual
        +String insc_municipal

        %% Dados Compartilhados
        +String telefone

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
        +UUID created_by
        +Timestamp created_at
        +Timestamp updated_at
    }

    class Usuario {
        +UUID id
        +String email
        +String senha_hash
        +Enum perfil
        +autenticar()
    }

    class Servico {
        +UUID id
        +String nome
        +String categoria
        +Enum tipo_cobranca
        +Decimal valor_base
    }

    class OrdemServico {
        +UUID id
        +String numero_os
        +Date data_criacao
        +Decimal valor_subtotal
        +Enum desconto_tipo
        +Decimal desconto_digitado
        +Decimal valor_desconto_calculado
        +Decimal valor_adicional
        +Decimal valor_total
        +Enum status_os
        +calcularTotal()
        +gerarPDF()
    }

    class Pagamento {
        +UUID id
        +Decimal valor_parcela
        +String metodo_pagamento
        +String status_pagamento
        +Date data_vencimento
        +Date data_pagamento
    }

    %% Relacionamentos
    Usuario "1" --> "*" Cliente : cadastra
    Usuario "1" --> "*" OrdemServico : registra
    Cliente "1" --> "*" OrdemServico : possui
    OrdemServico "*" --> "*" Servico : contém
    OrdemServico "1" --> "1..*" Pagamento : gera
``` 

# Visão Geral do Diagrama de Classes

Este diagrama representa a estrutura central do sistema de back-end, modelando entidades relacionadas à gestão de clientes, usuários e ordens de serviço. Ele segue princípios de Programação Orientada a Objetos (POO), como herança, encapsulamento e associação entre classes.

## Classe Abstrata: `Cliente`
- `id`: Identificador único (UUID)
- `telefone`: Contato
- `cep`: Código postal
- `endereco`: Endereço completo

### Especializações de Cliente
`PessoaFisica`
Representa pessoas naturais:
- `nome_completo`
- `cpf`

`PessoaJuridica`
Representa empresas:
- `razao_social`
- `cnpj`
- `insc_estadual`

#### Herança
Ambas as classes herdam de `Cliente`, reutilizando seus atributos e estendendo com informações específicas.

## Classe `Usuario`
Representa os usuários do sistema (ex: funcionários, administradores):
- `id`: Identificador único (UUID)
- `email`: Login
- `senha_hash`: Senha criptografada
- `perfil`: Tipo de usuário (enum)
- `autenticar()`: Método de autenticação

## Classe `Servico`
Define os serviços oferecidos no catálogo:
- `id`: Identificador único (UUID)
- `nome`: Descrição do serviço
- `categoria`: Categoria do serviço
- `tipo_cobranca`: Forma de cobrança (ex: REAL, US)
- `valor_base`: Valor padrão de tabela

## Classe `OrdemServico`
É a entidade central do sistema, representando uma ordem de serviço e seu fechamento financeiro:
- `id`: Identificador único (UUID)
- `numero_os`: Identificador visual da OS
- `data_criacao`: Data em que a OS foi criada
- `valor_subtotal`: Soma limpa dos serviços
- `desconto_tipo`: Define se o desconto foi em Valor (R$) ou Percentual (%)
- `desconto_digitado`: O número que o usuário digitou no campo de desconto
- `valor_desconto_calculado`: O valor exato em Reais abatido do subtotal
- `valor_adicional`: Taxas extras (ex: deslocamento)
- `valor_total`: Valor final da OS após todos os cálculos
- `status_os`: Estado atual (enum: Aberto, Finalizado, etc)
- `calcularTotal()`: Método responsável por processar o subtotal, aplicar o desconto, somar o adicional e fechar o valor total.

## Relacionamentos entre Classes
### Ordem de Serviço e Cliente
- Uma `OrdemServico` pertence a um único cliente
- Um `Cliente` pode ter várias ordens de serviço

### Ordem de Serviço e Serviço
- Uma `OrdemServico` pode conter vários serviços
- Um `Servico` pode estar listado em várias ordens

### Usuário e Ordem de Serviço
- Um `Usuario` pode registrar várias ordens de serviço
- Cada `OrdemServico` é registrada por um usuário

# Tabelas Associativas (N:N)
Para resolver o relacionamento de muitos-para-muitos entre Ordens de Serviço e Serviços, o banco de dados utilizará a tabela associativa `os_servicos`. A função principal dela não é apenas ligar as chaves estrangeiras, mas também exercer duas regras de negócio cruciais:
1. Congelar os preços unitários no exato dia da criação da OS, assegurando que mudanças futuras no catálogo base não corrompam o histórico financeiro.
2. Armazenar anotações exclusivas, permitindo que o técnico insira uma observação específica (ex: "Instalação feita a 3 metros de altura") que pertence apenas àquela OS, sem alterar o serviço original.

```mermaid
erDiagram
    USUARIO ||--o{ ORDEM_SERVICO : "registra"
    ORDEM_SERVICO ||--o{ OS_SERVICOS : "contém"
    SERVICO ||--o{ OS_SERVICOS : "é listado em"
    
    ORDEM_SERVICO ||--o{ OS_PECAS : "contém"
    PECA ||--o{ OS_PECAS : "é utilizada em"

    ORDEM_SERVICO ||--o{ PAGAMENTOS : "possui"

    USUARIO {
        uuid id PK
        string email
        string senha_hash
        string perfil
    }

    ORDEM_SERVICO {
        uuid id PK
        uuid usuario_id FK
        string numero_os
        decimal valor_total_os
        string status
    }

    SERVICO {
        uuid id PK
        string nome
        decimal valor_base
    }

    PECA {
        uuid id PK
        string nome
        decimal preco_venda_base
    }

    OS_SERVICOS {
        uuid os_id FK
        uuid servico_id FK
        decimal quantidade
        decimal valor_unitario_cobrado
    }

    OS_PECAS {
        uuid os_id FK
        uuid peca_id FK
        decimal quantidade
        decimal valor_unitario_cobrado
    }

    PAGAMENTOS {
        uuid id PK
        uuid os_id FK
        decimal valor_parcela
        string metodo_pagamento "Ex: Pix, Cartão, Boleto"
        string status_pagamento "Ex: Pendente, Pago"
        int numero_parcela "Para controle de parcelado"
        date data_vencimento
        date data_pagamento
    }
```

