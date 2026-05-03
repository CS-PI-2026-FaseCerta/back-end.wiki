```mermaid
classDiagram
    direction TB

    class Cliente {
        <<Abstract>>
        +UUID id
        +String telefone
        +String endereco
    }

    class PessoaFisica {
        +String nome_completo
        +String cpf
    }

    class PessoaJuridica {
        +String razao_social
        +String cnpj
    }

    Cliente <|-- PessoaFisica : Herança
    Cliente <|-- PessoaJuridica : Herança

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
        +Decimal valor
    }

    class Peca {
        +UUID id
        +String nome
        +Decimal preco_venda
    }

    class OrdemServico {
        +UUID id
        +String numero_os
        +Decimal valor_total
        +Enum status_os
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
    Usuario "1" --> "*" OrdemServico : registra
    OrdemServico "*" --> "1" Cliente : pertence a
    OrdemServico "*" --> "*" Servico : contém
    OrdemServico "*" --> "*" Peca : utiliza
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

`Pessoa Física`
Representa pessoas naturais:

- `nome_completo`
- `cpf`

`PessoaJuridica`
Representa empresas

- `razao_social`
- `cnpj`
- ìnsc_estadual`

### Herança
Ambas as classes herdam de `Cliente`, reutilizando seus atributos e estendendo com informações específicas.

## Classe `Usuario`
Representa os usuários do sistema (ex: funcionários, administradores):

- `id`: Identificador único (UUID)
- `email`: Login
- `senha_hash`: Senha criptografada
- `perfil`: Tipo de usuário (enum)
- `autenticar()`: Método de autentificação

## Classe `Servico`
Define os serviços oferecidos:

- `id`: Identificador único (UUID)
- `nome`
- `categoria`: Categoria do serviço
- `tipo_cobranca`: Forma de cobrança (ex: fixo, por hora)
- `valor`

## Classe `Peca`
Representa peças ou produtos utilizados no serviços:

- `id`: Identificador único (UUID)
- `nome`
- `custo`: Valor pago da peça
- `preco_venda`: Preço que a peça será vendida
- `quantidade_estoque`:

## Classe `OrdemServico`
É a entidade central do sistema, representando uma ordem de serviço:

- `id`: Identificador único (UUID)
- `numero_os`: Identificador da OS
- `data_criacao`: Data em que a OS foi criada
- `status`: Estado atual (enum)
- `calcularTotal()`: Método responsável por calcular o valor total da ordem

## Relacionamentos entre Classes
### Ordem de Serviço e Cliente
- Uma `OdemServico` pertence a **um único cliente**
- Um `Cliente` pode ter **várias ordens de serviço**

### Ordem de Serviço e Serviço
- Uma `OrdemServico` pode conter **vários serviços**
- Um `Servico`Pode estar em **várias ordens**

## Ordem de Serviço e Peça
- Uma `OrdemServico` pode utilizar **várias peças**
- Uma `Peca` pode ser usada em **várias ordens**

## Usuário e Ordem de Serviço
- Um `Usuario` pode registrar **várias ordens de serviço**
- Cada `OrdemServico` é registrada por **um usuário**

# Tabelas Associativas (N:N)

Para questões de muitos-para-muitos do Diagrama de Classes, o banco de dados utilizará as tabelas associativas `os_servicos` e `os_pecas`. A função principal delas não é apenas ligar as chaves estrangeiras, mas também guardar as entidades e **congelar os preços unitários** no exato dia da criação da OS, assegurando que mudanças futuras no catálogo base não corrompam o histórico financeiro das Ordens de Serviços antigas.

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

