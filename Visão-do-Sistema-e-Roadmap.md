```mermaid
flowchart LR
    %% Atores
    Gestor([Gestor / Admin])
    Tecnico([Técnico em Campo])

    %% Casos de Uso (Ações)
    Login((Fazer Login seguro))
    GerenciarCli((Gerenciar Clientes\nPF e PJ))
    GerenciarCat((Gerenciar Catálogo\nServiços e Peças))
    GerenciarOS((Gerenciar Ordens\nde Serviço))
    GerenciarFin((Gerenciar Financeiro\nContas a Receber e Fluxo))
    Exportar((Exportar Dados\nCSV/Excel))

    %% Relacionamentos Gestor
    Gestor --> Login
    Gestor --> GerenciarCli
    Gestor --> GerenciarCat
    Gestor --> GerenciarOS
    Gestor --> GerenciarFin
    Gestor --> Exportar

    %% Relacionamentos Técnico (Acesso Limitado)
    Tecnico --> Login
    Tecnico --> GerenciarOS
    
    %% Linhas pontilhadas indicam leitura/dependência (Includes/Extends)
    Tecnico -.->|Visualiza para usar na OS| GerenciarCat
    Tecnico -.->|Visualiza para usar na OS| GerenciarCli
    GerenciarOS -.->|Gera lançamentos para| GerenciarFin
```

*Nota de Arquitetura: A emissão de OS com valor total descritivo em PDF pertence à Sprint 2. O módulo de 'Gerenciar Financeiro' (Contas a Receber/Fluxo de Caixa) está mapeado na arquitetura, mas seu desenvolvimento técnico está agendado exclusivamente para a Fase 3*.