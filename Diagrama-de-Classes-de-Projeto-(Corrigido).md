```mermaid
classDiagram
    direction TB

    class Fronteira {
    }

    class ControladorContratacao {
        - assinantes: Assinantes
        - servicoSMS: ServicoSMS
        - catalogo: Catalogo
        - processador: ProcessadorPagamento
        - assinante: Assinante
        - assinatura: Assinatura
        + solicitarCodigoAcesso(numeroCelular: String): void
        + validarCodigoAcesso(numeroCelular: String, codigo: String): boolean
        + consultarPlanosDisponiveis(): Plano[]
        + escolherPlano(quantidadeDeRefeicoes: int): void
        + definirPreferenciasAlimentares(nomes: String[]): void
        + consultarCardapio(tipoItem: String): ItemCardapio[]
        + selecionarItem(nomeItem: String, quantidade: int): void
        + removerItem(nomeItem: String): void
        + alterarQuantidadeItem(nomeItem: String, novaQuantidade: int): void
        + definirPreferenciasEntrega(cep: String, rua: String, numero: String, complemento: String, bairro: String, cidade: String): void
        + cadastrarEnderecoEntrega(cep: String, rua: String, numero: String, complemento: String, bairro: String, cidade: String): void
        + consultarValorAssinatura(): Double
        + efetuarPagamento(numeroCartao: String, nomeImpresso: String, validade: String, cvv: String): void
    }

    class Assinantes {
        - lista: Assinante[]
        + obterOuCadastrar(numeroCelular: String): Assinante
        + buscarPorCelular(numeroCelular: String): Assinante
    }

    class Assinante {
        - nome: String
        - numeroCelular: String
        + gerarCodigoAcesso(): String
        + validarCodigo(codigo: String): boolean
        + contratarPlano(plano: Plano): Assinatura
        + definirPreferencias(preferencias: PreferenciaAlimentar[]): void
        + cadastrarEndereco(cep: String, rua: String, numero: String, complemento: String, bairro: String, cidade: String): EnderecoEntrega
    }

    class Catalogo {
        - planos: Plano[]
        - preferencias: PreferenciaAlimentar[]
        - cardapios: Cardapio[]
        + listarPlanos(): Plano[]
        + buscarPlano(quantidadeDeRefeicoes: int): Plano
        + buscarPreferencias(nomes: String[]): PreferenciaAlimentar[]
        + obterCardapioVigente(): Cardapio
    }

    class Plano {
        + quantidadeDeRefeicoes: int
        + preco: Double
        + periodicidade: String
        + getPreco(): Double
        + getLimite(tipo: String): int
    }

    class PreferenciaAlimentar {
        + nome: String
    }

    class Cardapio {
        + dataInicio: Date
        + dataFim: Date
        + listarItens(tipoItem: String): ItemCardapio[]
        + buscarItem(nomeItem: String): ItemCardapio
    }

    class ItemCardapio {
        <<abstract>>
        + nome: String
        + descricao: String
        + getTipol(): String
        + getNome(): String
    }

    class PratoPrincipal {
    }

    class Acompanhamento {
    }

    class Sobremesa {
    }

    class CodigoConfirmacao {
        + codigo: String
        + dataHoraEnvio: DateTime
        + dataHoraExpiracao: DateTime
        + validado: boolean
        + validar(codigo: String): boolean
    }

    class Assinatura {
        + status: String
        + proximaEntrega: Date
        + Assinatura(plano: Plano)
        + adicionarItemAoPedido(item: ItemCardapio, quantidade: int): ItemPedido
        + removerItemDoPedido(nomeItem: String): void
        + alterarQuantidadeDoItem(nomeItem: String, novaQuantidade: int): void
        + obterPedido(): Pedido
        + definirEnderecoDePedido(endereco: EnderecoEntrega): void
        + calcularValorTotal(): Double
        + registrarPagamento(valor: Double, cartao: CartaoCredito): Pagamento
        + confirmarAssinatura(): String
    }

    class Pedido {
        + protocolo: String
        + dataCriacao: DateTime
        + status: String
        + adicionarItem(item: ItemCardapio, quantidade: int): ItemPedido
        + removerItem(nomeItem: String): void
        + alterarQuantidade(nomeItem: String, novaQuantidade: int): void
        + contarItens(tipo: String): int
        + listarItens(): ItemPedido[]
        + definirEndereco(endereco: EnderecoEntrega): void
        + confirmar(): String
        + gerarProtocolo(): String
    }

    class ItemPedido {
        + quantidade: int
        + descrever(): String
        + setQuantidade(quantidade: int): void
    }

    class EnderecoEntrega {
        + cep: String
        + rua: String
        + numero: String
        + complemento: String
        + bairro: String
        + cidade: String
    }

    class Entrega {
        + statusEntrega: String
        + previsaoHorario: DateTime
        + latitudeAtual: Double
        + longitudeAtual: Double
    }

    class ProcessadorPagamento {
        - operadora: OperadoraCartaoCredito
        + processarPagamento(assinatura: Assinatura, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String): Pagamento
    }

    class OperadoraCartaoCredito {
        + nome: String
        + autorizar(numeroCartao: String, validade: String, CVV: String, valor: Double): RespostaAutorizacao
    }

    class RespostaAutorizacao {
        <<dto>>
        + aprovada: boolean
        + codigoAutorizacao: String
        + dataHora: DateTime
    }

    class Pagamento {
        + valor: Double
        + status: String
        + dataPagamento: DateTime
        + codigoAutorizacao: String
        + dataHoraAutorizacao: DateTime
        + aprovar(codigoAutorizacao: String, dataHoraAutorizacao: DateTime): void
        + recusar(): void
    }

    class CartaoCredito {
        + numeroMascarado: String
        + nomeImpresso: String
        + validade: String
        + numeroCartao: String
    }

    class ServicoSMS {
        + enviarSMS(numeroCelular: String, codigo: String): void
    }

    %% Relacionamentos e Heranças
    Fronteira --> ControladorContratacao : chama
    ControladorContratacao --> Assinantes : usa
    ControladorContratacao --> Assinante : usa
    ControladorContratacao --> Catalogo : usa
    ControladorContratacao --> ProcessadorPagamento : usa
    ControladorContratacao --> Assinatura : usa
    ControladorContratacao --> ServicoSMS : usa
    ControladorContratacao --> CodigoConfirmacao : usa
    ControladorContratacao --> ItemCardapio : usa
    ControladorContratacao --> EnderecoEntrega : usa
    
    Assinantes "1" *-- "0..*" Assinante : agrega
    Assinante "1" --> "0..*" CodigoConfirmacao : gera
    Assinante "1" --> "0..*" Assinatura : contrata
    Assinante "1" --> "0..*" PreferenciaAlimentar : informa
    Assinante "1" --> "0..*" EnderecoEntrega : cadastra
    
    Catalogo "1" *-- "0..*" Plano : agrega
    Catalogo "1" *-- "0..*" PreferenciaAlimentar : agrega
    Catalogo "1" *-- "0..*" Cardapio : agrega
    
    Cardapio "1" --> "0..*" ItemCardapio : refere-se a
    
    ItemCardapio <|-- PratoPrincipal
    ItemCardapio <|-- Acompanhamento
    ItemCardapio <|-- Sobremesa
    
    Assinatura "1" --> "1" Pedido : gera
    Assinatura "1" --> "1" EnderecoEntrega : define
    Assinatura "1" --> "0..*" Pagamento : é paga por
    
    Pedido "1" --> "0..*" ItemPedido : contém
    Pedido "0..1" --> "1" EnderecoEntrega : é entregue em
    Pedido "0..1" --> "1" Entrega : origina
    
    ItemPedido "1" --> "1" ItemCardapio : refere-se a
    
    ProcessadorPagamento "1" --> "1" OperadoraCartaoCredito : consulta
    ProcessadorPagamento ..> RespostaAutorizacao : <<create>>
    
    OperadoraCartaoCredito "1" --> "0..*" RespostaAutorizacao : retoma``
    
    Pagamento "1" --> "1" OperadoraCartaoCredito : autoriza
    Pagamento "1" --> "0..*" CartaoCredito : é realizado com




