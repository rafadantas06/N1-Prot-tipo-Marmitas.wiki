Integrantes do grupo:

*Rafael Dantas de Moraes - 10736655*

*João Pedro Pereira Monteiro - 10727509*

## Cenário 1
### Diagrama de Classes de Projeto:

```mermaid
classDiagram
    direction TB

    class FronteiraTelas1e2 {
        <<fronteira>>
        Fronteira (Telas 1 e 2)
    }

    class ControladorAcesso {
        <<controlador>>
        -assinantes: Assinantes
        -servicoSMS: ServicoSMS
        +solicitarCodigo(numeroCelular: String) :: void
        +validarCodigo(numeroCelular: String, codigo: String) :: boolean
    }

    class Assinantes {
        <<collection>>
        -lista: Assinante[]
        +obterOuCriar(numeroCelular: String) :: Assinante
        +buscarPorCelular(numeroCelular: String) :: Assinante
    }

    class ServicoSMS {
        <<servico>>
        +enviarSMS(numeroCelular: String, codigo: String) :: void
    }

    class Assinante {
        +nome: String
        +numeroCelular: String
        +gerarCodigo() :: String
        +validar(codigo: String) :: boolean
    }

    class CodigoConfirmacao {
        +codigo: String
        +dataHoraEnvio: DateTime
        +dataHoraExpiracao: DateTime
        +validado: boolean
        +CodigoConfirmacao()
        +validar(codigo: String) :: boolean
    }

    FronteiraTelas1e2 --> ControladorAcesso : chama
    ControladorAcesso --> Assinantes : usa
    ControladorAcesso --> ServicoSMS : usa
    ControladorAcesso ..> Assinante : usa
    Assinantes "1" o-- "0..*" Assinante : agrega
    Assinante "1" --> "0..*" CodigoConfirmacao : recebe
```

### Diagrama de Sequência:


<img width="1371" height="712" alt="image" src="https://github.com/user-attachments/assets/978f9405-6190-4b87-9ef6-0cfb6d37bb7f" />


## Cenário 2
### Diagrama de Classes de Projeto:

```mermaid
classDiagram
    direction TB

    class FronteiraTelas3e4 {
        <<fronteira>>
        Fronteira (Telas 3 e 4)
    }

    class ControladorContratacao {
        <<controlador>>
        -catalogo: Catalogo
        -assinante: Assinante
        -assinatura: Assinatura
        +listarPlanos() :: Plano[]
        +selecionarPlano(quantidadeDeRefeicoes: int) :: void
        +informarPreferencias(nomes: String[]) :: void
    }

    class Assinante {
        +nome: String
        +numeroCelular: String
        +criarAssinatura(plano: Plano) :: Assinatura
        +definirPreferencias(preferencias: PreferenciaAlimentar[]) :: void
    }

    class PreferenciaAlimentar {
        +nome: String
    }

    class Catalogo {
        <<collection>>
        -planos: Plano[]
        -preferencias: PreferenciaAlimentar[]
        +listarPlanos() :: Plano[]
        +buscarPlano(quantidadeDeRefeicoes: int) :: Plano
        +buscarPreferencias(nomes: String[]) :: PreferenciaAlimentar[]
    }

    class Assinatura {
        +status: String
        +proximaEntrega: Date
        +Assinatura(plano: Plano)
    }

    class Plano {
        +quantidadeDeRefeicoes: int
        +preco: Double
        +periodicidade: String
    }

    FronteiraTelas3e4 --> ControladorContratacao : chama
    ControladorContratacao --> Assinante : usa
    ControladorContratacao --> Catalogo : usa
    ControladorContratacao ..> PreferenciaAlimentar : usa
    ControladorContratacao ..> Plano : usa
    Assinante "1" --> "0..*" Assinatura : contrata
    Assinante ..> PreferenciaAlimentar : informa
    Assinante ..> Assinatura : usa
    Catalogo "1" o-- "0..*" PreferenciaAlimentar : agrega
    Catalogo "1" o-- "0..*" Plano : agrega
    Assinatura "0..*" --> "1" Plano : refere-se a
```

### Diagrama de Sequência:


<img width="1246" height="745" alt="image" src="https://github.com/user-attachments/assets/7068ca32-7f77-4154-b98c-772d246e206e" />


## Cenário 3
### Diagrama de Classes de Projeto:

```mermaid
classDiagram
    direction TB

    class Fronteira {
        <<fronteira>>
    }

    class ControladorContratacao {
        <<controlador>>
        -catalogo: Catalogo
        -assinatura: Assinatura
        +listarItens(tipo: String) :: ItemCardapio[]
        +adicionarItem(nomeItem: String, quantidade: int) :: void
    }

    class Catalogo {
        <<collection>>
        -cardapios: Cardapio[]
        +obterCardapioVigente() :: Cardapio
    }

    class Cardapio {
        +dataInicio: Date
        +dataFim: Date
        +listarItens(tipo: String) :: ItemCardapio[]
        +buscarItem(nomeItem: String) :: ItemCardapio
    }

    class Assinatura {
        +status: String
        +proximaEntrega: Date
        +obterPedido() :: Pedido
    }

    class Pedido {
        +protocolo: String
        +dataCriacao: DateTime
        +status: String
        +adicionarItem(item: ItemCardapio, quantidade: int) :: void
    }

    class ItemPedido {
        +quantidade: int
        +ItemPedido(item: ItemCardapio, quantidade: int)
    }

    class ItemCardapio {
        <<abstract>>
        +nome: String
        +descricao: String
    }

    class PratoPrincipal {
    }

    class Acompanhamento {
    }

    class Sobremesa {
    }

    Fronteira --> ControladorContratacao : chama
    ControladorContratacao --> Catalogo : usa
    ControladorContratacao --> Assinatura : usa
    ControladorContratacao ..> Cardapio : usa
    ControladorContratacao ..> Pedido : usa
    ControladorContratacao ..> ItemCardapio : usa

    Catalogo "1" o-- "0..*" Cardapio : agrega
    Cardapio "0..*" -- "1..*" ItemCardapio : reúne
    Assinatura "1" --> "1..*" Pedido : gera
    Pedido "1" *-- "1..*" ItemPedido : contém
    ItemPedido "0..*" --> "1" ItemCardapio : refere-se a

    ItemCardapio <|-- PratoPrincipal
    ItemCardapio <|-- Acompanhamento
    ItemCardapio <|-- Sobremesa
```

### Diagrama de Sequência:


<img width="1399" height="658" alt="image" src="https://github.com/user-attachments/assets/26622c74-60f2-4d11-8e06-2a5793b2f9fd" />


## Cenário 4
### Diagrama de Classes de Projeto:


```mermaid

classDiagram
direction TB

class FronteiraTela7 {
    <<fronteira>>
}

class ControladorContratacao {
    <<controlador>>
    -assinante: Assinante
    -assinatura: Assinatura
    +consultarResumo(): ItemPedido[]
    +informarEnderecoEntrega(dadosEndereco: DadosEndereco): void
}

class Assinante {
    +nome: String
    +numeroCelular: String
    +cadastrarEndereco(dadosEndereco: DadosEndereco): EnderecoEntrega
}

class Assinatura {
    +status: String
    +proximaEntrega: Date
    +obterPedido(): Pedido
    +definirEnderecoDoPedido(endereco: EnderecoEntrega): void
}

class Pedido {
    +protocolo: String
    +dataCriacao: DateTime
    +status: String
    +listarItens(): ItemPedido[]
    +definirEndereco(endereco: EnderecoEntrega): void
}

class ItemPedido {
    +quantidade: int
}

class EnderecoEntrega {
    +cep: String
    +rua: String
    +numero: String
    +complemento: String
    +bairro: String
    +cidade: String
    +EnderecoEntrega(dados: DadosEndereco)
}

class DadosEndereco {
    <<dto>>
    +cep: String
    +rua: String
    +numero: String
    +complemento: String
    +bairro: String
    +cidade: String
}

FronteiraTela7 --> ControladorContratacao : chama

ControladorContratacao --> Assinatura : usa
ControladorContratacao ..> Assinante : usa
ControladorContratacao ..> Pedido : usa
ControladorContratacao ..> EnderecoEntrega : usa
ControladorContratacao ..> DadosEndereco : usa

Assinante "1" --> "0..*" Assinatura : contrata
Assinante "1" --> "0..*" EnderecoEntrega : cadastra

Assinatura "1" --> "1..*" Pedido : gera
Pedido "1" *--> "1..*" ItemPedido : contém
Pedido "0..*" --> "1" EnderecoEntrega : é entregue em

EnderecoEntrega ..> DadosEndereco : usa
```

### Diagrama de Sequência:

<img width="1581" height="628" alt="image" src="https://github.com/user-attachments/assets/18477983-2ce6-48aa-b87f-c4b13bf9595e" />


## Cenário 5
### Diagrama de Classes de Projeto:


```mermaid
classDiagram
direction TB

class FronteiraCheckout {
    <<fronteira>>
}

class ControladorContratacao {
    <<controlador>>
    -assinatura: Assinatura
    -processador: ProcessadorPagamento
    +efetuarPagamento(dadosCartao: DadosCartao): void
}

class ProcessadorPagamento {
    <<processador>>
    -operadora: OperadoraCartaoCredito
    +processar(assinatura: Assinatura, dadosCartao: DadosCartao): Pagamento
}

class OperadoraCartaoCredito {
    +nome: String
    +autorizar(dadosCartao: DadosCartao, pagamento: Pagamento): RespostaAutorizacao
}

class RespostaAutorizacao {
    <<dto>>
    +aprovada: boolean
    +codigo: String
    +dataHora: DateTime
}

class Assinatura {
    +status: String
    +proximaEntrega: Date
    +registrarPagamento(dadosCartao: DadosCartao): Pagamento
    -calcularValorTotal(): Double
    +confirmarContratacao(): String
}

class Pagamento {
    +valor: Double
    +status: String
    +dataPagamento: DateTime
    +codigoAutorizacao: String
    +dataHoraAutorizacao: DateTime
    +Pagamento(valor: Double, dadosCartao: DadosCartao)
    +aprovar(codigo: String, dataHora: DateTime): void
    +recusar(): void
}

class Pedido {
    +protocolo: String
    +dataCriacao: DateTime
    +status: String
    +confirmar(): String
}

class DadosCartao {
    <<dto>>
    +numeroCartao: String
    +nomeImpresso: String
    +validade: String
    +cvv: String
}

FronteiraCheckout --> ControladorContratacao : chama
ControladorContratacao --> ProcessadorPagamento : usa
ControladorContratacao --> Assinatura : usa
ProcessadorPagamento --> OperadoraCartaoCredito : consulta

OperadoraCartaoCredito "1" --> "0..*" Pagamento : autoriza
OperadoraCartaoCredito ..> RespostaAutorizacao : retorna

ProcessadorPagamento ..> Assinatura : usa
ProcessadorPagamento ..> Pagamento : usa
ProcessadorPagamento ..> DadosCartao : usa

ControladorContratacao ..> DadosCartao : usa
Assinatura "1" --> "0..*" Pagamento : é paga por
Assinatura "1" --> "1..*" Pedido : gera

Assinatura ..> DadosCartao : usa
Pagamento ..> DadosCartao : usa
```


### Diagrama de Sequência:

<img width="1740" height="803" alt="image" src="https://github.com/user-attachments/assets/d69a495a-32ad-4057-98bf-7da25c8e23cd" />
