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

```mermaid
sequenceDiagram
    autonumber
    actor Assinante
    participant Fronteira
    participant ControladorContratacao
    participant Assinantes
    participant ServicoSMS
    participant CodigoConfirmacao
    participant Catalogo
    participant Plano
    participant ItemCardapio
    participant Assinatura
    participant Pedido
    participant ItemPedido
    participant EnderecoEntrega
    participant ProcessadorPagamento
    participant CartaoCredito
    participant Pagamento
    participant OperadoraCartaoCredito
    participant Entrega

    %% Identificar o assinante (Telas 1 e 2)
    rect rgb(245, 245, 245)
        note right of Assinante: Identificar o assinante (Telas 1 e 2)
        Assinante->>Fronteira: 1. Solicitar código de acesso
        Fronteira->>ControladorContratacao: 2. solicitarCodigoAcesso(numeroCelular)
        ControladorContratacao->>Assinantes: 3. obterOuCadastrar(numeroCelular)
        Assinantes->>Assinante: 4. assinante
        Assinantes->>CodigoConfirmacao: 5. gerancarCodigoAcesso()
        CodigoConfirmacao-->>ControladorContratacao: 6. create()
        ControladorContratacao->>CodigoConfirmacao: 7. codigo
        ControladorContratacao->>ServicoSMS: 8. enviarSMS(numeroCelular, codigo)
        ServicoSMS-->>Fronteira: 9. código enviado
        
        Assinante->>Fronteira: 10. Validar código de acesso
        Fronteira->>ControladorContratacao: 11. validarCodigoAcesso(numeroCelular, codigo)
        ControladorContratacao->>Assinantes: 12. buscarPorCelular(numeroCelular)
        Assinantes-->>ControladorContratacao: 13. assinante
        ControladorContratacao->>CodigoConfirmacao: 14. validarCodigo(codigo)
        CodigoConfirmacao-->>ControladorContratacao: 15. validar(codigo)
        ControladorContratacao-->>Fronteira: 16. válido
        Fronteira-->>Assinante: 17. válido

        alt Código válido
            Note over Fronteira, ControladorContratacao: Acesso liberado
        else Código inválido ou expirado
            Note over Fronteira, ControladorContratacao: 19. Código recusado, permitir reenvio
        end
    end

    %% Escolher o plano (Tela 3)
    rect rgb(240, 240, 255)
        note right of Assinante: Escolher o plano (Tela 3)
        Assinante->>Fronteira: 20. Consultar planos disponíveis
        Fronteira->>ControladorContratacao: 21. consultarPlanosDisponiveis()
        ControladorContratacao->>Catalogo: 22. listarPlanos()
        Catalogo-->>ControladorContratacao: 23. Plano[]
        Fronteira-->>Assinante: 24. Planos com preço

        Assinante->>Fronteira: 25. Escolher plano
        Fronteira->>ControladorContratacao: 26. escolherPlano(quantidadeDeRefeicoes)
        ControladorContratacao->>Catalogo: 27. buscarPlano(quantidadeDeRefeicoes)
        Catalogo-->>ControladorContratacao: 28. plano
        ControladorContratacao->>Assinatura: 29. contratarPlano(plano)
        Assinatura-->>ControladorContratacao: 30. create(plano)
        ControladorContratacao-->>Fronteira: 31. assinatura
        Fronteira-->>Assinante: 32. plano escolhido
    end

    %% Definir preferências alimentares (Tela 4)
    rect rgb(245, 245, 245)
        note right of Assinante: Definir preferências alimentares (Tela 4)
        Assinante->>Fronteira: 33. Definir preferências alimentares
        Fronteira->>ControladorContratacao: 34. definirPreferenciasAlimentares(nomes)
        ControladorContratacao->>Catalogo: 35. buscarPreferencias(nomes)
        Catalogo-->>ControladorContratacao: 36. PreferenciaAlimentar[]
        ControladorContratacao->>Assinatura: 37. definirPreferencias(preferencias)
        Assinatura-->>Fronteira: 38. preferências registradas
    end

    %% Montar o pedido (Telas 5, 6, 6b & 6c)
    rect rgb(240, 240, 255)
        note right of Assinante: Montar o pedido (Telas 5, 6, 6b & 6c)
        Assinante->>Fronteira: 39. Consultar cardápio por tipo de item
        Fronteira->>ControladorContratacao: 40. consultarCardapio(iparam)
        ControladorContratacao->>Catalogo: 41. obterCardapioVigente()
        Catalogo-->>ControladorContratacao: 42. cardapio
        ControladorContratacao->>Catalogo: 43. listarItens(iparam)
        Catalogo-->>ControladorContratacao: 44. ItemCardapio[]
        Fronteira-->>Assinante: 45. Itens e contador
        
        Assinante->>Fronteira: 46. Selecionar item do cardápio
        Fronteira->>ControladorContratacao: 47. selecionarItem(nomeItem, quantidade)
        ControladorContratacao->>Catalogo: 48. buscarItem(nomeItem)
        Catalogo-->>ControladorContratacao: 49. item
        ControladorContratacao->>Pedido: 50. adicionarItem(item, quantidade)

        opt Primeio item selecionado
            Pedido->>Pedido: 51. create()
        end

        Pedido->>ItemCardapio: 52. getTipo()
        ItemCardapio-->>Pedido: 53. tipo
        Pedido->>Pedido: 54. contarItens(tipo)
        Pedido-->>Pedido: 55. quantidadeAtual
        Pedido->>Plano: 56. getLimite(tipo)
        Plano-->>Pedido: 57. limite

        alt Dentro do limite do plano
            Pedido->>Pedido: 58. adicionarItem(item, quantidade)
            Pedido-->>ControladorContratacao: 59. create(item, quantidade)
            ItemPedido-->>Pedido: 60. ItemPedido
            ControladorContratacao-->>Fronteira: 61. contador atualizado
        else Limite do plano excedido
            Pedido-->>ControladorContratacao: 62. limite excedido
            ControladorContratacao-->>Fronteira: 63. limite atingido
        end

        opt Ajustar o pedido (Tela 6c)
            alt Remover item
                Assinante->>Fronteira: 64. Remover item do pedido
                Fronteira->>ControladorContratacao: 65. removerItem(nomeItem)
                ControladorContratacao->>Pedido: 66. removerItemDoPedido(nomeItem)
                Pedido-->>ControladorContratacao: 67. removerItem(nomeItem)
            else Alterar quantidade
                Assinante->>Fronteira: 68. Alterar quantidade de item
                Fronteira->>ControladorContratacao: 69. alterarQuantidadeItem(nomeItem, novaQuantidade)
                ControladorContratacao->>Pedido: 70. alterarQuantidadeDoItem(nomeItem, novaQuantidade)
                Pedido->>ItemPedido: 71. alterarQuantidade(nomeItem, novaQuantidade)
                ItemPedido-->>Pedido: 72. setQuantidade(novaQuantidade)
                Pedido-->>ControladorContratacao: 73. pedido atualizado
            end
        end
    end

    %% Conferir o pedido e cadastrar a entrega (Tela 7)
    rect rgb(245, 245, 245)
        note right of Assinante: Conferir o pedido e cadastrar a entrega (Tela 7)
        Assinante->>Fronteira: 74. Conferir resumo do pedido
        Fronteira->>ControladorContratacao: 75. conferirResumoPedido()
        ControladorContratacao->>Assinatura: 76.