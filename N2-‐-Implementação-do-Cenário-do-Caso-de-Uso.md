Integrantes do grupo:

* Rafael Dantas de Moraes - 10736655
* João Pedro Pereira Monteiro - 10727509

---

## 1. Vídeo de Apresentação e Demonstração

Link do vídeo:

---

## 2. Introdução

Nesta entrega o modelo dinâmico (o **Diagrama de Sequência** do caso de uso *Contratar Assinatura de Refeições*) foi traduzido para **Java (JDK 17+)**. A implementação segue rigorosamente o **Diagrama de Classes de Projeto**: as mesmas classes, os mesmos estereótipos, os mesmos métodos (nome, parâmetros e retorno) e os mesmos relacionamentos. O sistema roda no console, percorrendo as **Telas 1 a 11** do protótipo, operando em memória e simulando integrações externas de SMS e operadora de cartão de crédito.

| Requisito da entrega | Como foi atendido |
| :--- | :--- |
| **Implementar o cenário a partir do diagrama de sequência** | Cada mensagem do diagrama virou uma chamada de método no código com assinatura idêntica (seção 5) |
| **Correspondência entre os modelos de análise/design e o Java** | Mesmas classes, atributos, métodos, multiplicidades e associações do diagrama de classes de projeto (seções 3 e 4) |
| **Objetos de fronteira, controle e entidade** | Pacotes `fronteira`, `controle` e `dominio`, além de `colecoes` e `servicos` |
| **Tratamento de fluxos alternativos (`alt` / `opt`)** | Validação de SMS com reenvio, `LimitePlanoExcedidoException`, edição do pedido (Tela 6c) e retentativa de pagamento |

---

## 3. Arquitetura: do diagrama para os pacotes Java

Cada estereótipo do diagrama de classes de projeto virou um pacote Java. A `Fronteira` apenas recebe os estímulos do ator (`Assinante`) e exibe os resultados no console; o `ControladorContratacao` coordena o caso de uso; o `ProcessadorPagamento` isola a lógica de cobrança; e as entidades de `dominio` guardam os dados e as regras de negócio.

```mermaid
flowchart LR
    Ator((Assinante)) --> Fronteira

    subgraph fronteira ["fronteira «fronteira»"]
        Fronteira["Fronteira\n(+ Main)"]
    end

    subgraph controle ["controle «controlador» / «processador»"]
        ControladorContratacao["ControladorContratacao"]
        ProcessadorPagamento["ProcessadorPagamento"]
    end

    subgraph colecoes ["colecoes «collection»"]
        Assinantes["Assinantes"]
        Catalogo["Catalogo"]
    end

    subgraph servicos ["servicos «serviço»"]
        ServicoSMS["ServicoSMS"]
    end

    subgraph dominio ["dominio «entidade» / «dto»"]
        Entidades["Assinante, CodigoConfirmacao,\nPlano, PreferenciaAlimentar,\nCardapio, ItemCardapio,\nAssinatura, Pedido, ItemPedido,\nEnderecoEntrega, Entrega,\nCartaoCredito, Pagamento"]
        Operadora["OperadoraCartaoCredito\n«sistema externo simulado»"]
        DTO["RespostaAutorizacao «dto»"]
    end

    Fronteira --> ControladorContratacao
    ControladorContratacao --> Assinantes
    ControladorContratacao --> Catalogo
    ControladorContratacao --> ServicoSMS
    ControladorContratacao --> ProcessadorPagamento
    ControladorContratacao --> Entidades
    ProcessadorPagamento --> Entidades
    ProcessadorPagamento --> Operadora
    Operadora -.-> DTO
