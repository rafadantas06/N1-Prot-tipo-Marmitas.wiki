<img width="2500" height="1200" alt="classes_unico (1)" src="https://github.com/user-attachments/assets/684aaf3b-500a-47c4-bc8d-369b62686e36" />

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
        + conferirResumoPedido(): String
        + consultarValorAssinatura(): Decimal
        + efetuarPagamento(numeroCartao: String, nomeImpresso: String, validade: String, cvv: String): Pagamento
    }

    class Assinantes {
        + obterOuCadastrar(numeroCelular: String): Assinante
        + buscarPorCelular(numeroCelular: String): Assinante
    }

    class ServicoSMS {
        + enviarSMS(numeroCelular: String, codigo: String): void
    }

    class Catalogo {
        + listarPlanos(): Plano[]
        + buscarPlano(quantidadeDeRefeicoes: int): Plano
        + buscarPreferencias(nomes: String[]): PreferenciaAlimentar[]
        + obterCardapioVigente(): Cardapio
        + listarItens(tipoItem: String): ItemCardapio[]
        + buscarItem(nomeItem: String): ItemCardapio
    }

    class ProcessadorPagamento {
        + processarPagamento(assinatura: Assinatura, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String): Pagamento
    }

    class Assinante {
        - celular: String
        - dataAceiteTermos: Date
        + Assinante(celular: String)
        + registrarAceiteTermos(data: Date): void
        + gerarCodigoConfirmacao(): CodigoConfirmacao
        + validarCodigo(codigo: String): boolean
        + tentativasEsgotadas(): boolean
        + encerrarCodigo(): void
        + adicionarPreferencia(pref: PreferenciaAlimentar): void
    }

    class CodigoConfirmacao {
        - codigo: String
        - expiracao: DateTime
        - tentativas: int
        + validar(codigo: String): boolean
    }

    class PreferenciaAlimentar {
        - nome: String
    }

    class Assinatura {
        - diaSemanaEntrega: String
        - dataPrimeiraEntrega: Date
        - renovacaoAutomatica: Boolean
        - status: StatusAssinatura
        + Assinatura(assinante: Assinante, plano: Plano)
        + definirDiaSemanaEntrega(frequencia: String): void
        + gerarPedido(): Pedido
        + getPlano(): Plano
        + aguardarPagamento(): void
        + registrarPagamento(valor: Decimal, cartao: CartaoCredito): Pagamento
        + ativar(): void
        + calcularDataPrimeiraEntrega(): Date
        + gerarProtocolo(): Protocolo
        + cancelar(): void
    }

    class Plano {
        - nome: String
        - quantidadeRefeicoes: Integer
        - frequenciaEntrega: String
        - valor: Decimal
        + getFrequenciaEntrega(): String
        + getQuantidadeRefeicoes(): Integer
        + getValor(): Decimal
        + getLimite(tipo: String): int
    }

    class Pedido {
        + adicionarItem(item: ItemCardapio, quantidade: int): void
        + removerItem(nomeItem: String): void
        + alterarQuantidade(nomeItem: String, novaQuantidade: int): void
        + contarItens(tipo: String): int
        + listarItens(): ItemPedido[]
        + getPreco(): Decimal
    }

    class ItemPedido {
        - quantidade: int
        + setQuantidade(novaQuantidade: int): void
    }

    class ItemCardapio {
        - nome: String
        - descricao: String
        - tipo: String
        + getTipo(): String
        + getNome(): String
        + descrever(): String
    }

    class EnderecoEntrega {
        - cep: String
        - rua: String
        - numero: String
        - complemento: String
        - bairro: String
        - cidade: String
    }

    class CartaoCredito {
        - numeroCartao: String
        - nomeImpresso: String
        - validade: String
    }

    class Pagamento {
        - valor: Decimal
        - status: String
    }

    Fronteira --> ControladorContratacao
    ControladorContratacao --> Assinantes
    ControladorContratacao --> ServicoSMS
    ControladorContratacao --> Catalogo
    ControladorContratacao --> ProcessadorPagamento
    ControladorContratacao --> Assinante
    ControladorContratacao --> Assinatura
    Assinantes "1" *-- "*" Assinante
    Assinante "1" *-- "0..1" CodigoConfirmacao
    Assinante "*" --> "*" PreferenciaAlimentar
    Assinatura --> Plano
    Assinatura "1" *-- "1" Pedido
    Assinatura "1" *-- "0..1" EnderecoEntrega
    Assinatura "1" *-- "0..1" Pagamento
    Pedido "1" *-- "*" ItemPedido
    ItemPedido "*" --> "1" ItemCardapio
    Catalogo "1" *-- "*" Plano
    Catalogo "1" *-- "*" ItemCardapio
    Pagamento --> CartaoCredito
