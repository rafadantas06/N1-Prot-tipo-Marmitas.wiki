<img width="3483" height="4723" alt="sequencia_unica (1)" src="https://github.com/user-attachments/assets/0fb86918-5530-4899-866d-cf5d05e78151" />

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

    rect rgb(245, 245, 245)
        note right of Assinante: Identificar o assinante (Telas 1 e 2)
        Assinante->>Fronteira: Solicitar código de acesso
        Fronteira->>ControladorContratacao: solicitarCodigoAcesso(numeroCelular)
        ControladorContratacao->>Assinantes: obterOuCadastrar(numeroCelular)
        Assinantes-->>ControladorContratacao: assinante
        ControladorContratacao->>Assinante: gerarCodigoAcesso()
        Assinante->>CodigoConfirmacao: create()
        Assinante-->>ControladorContratacao: codigo
        ControladorContratacao->>ServicoSMS: enviarSMS(numeroCelular, codigo)
        Fronteira-->>Assinante: código enviado

        Assinante->>Fronteira: Validar código de acesso
        Fronteira->>ControladorContratacao: validarCodigoAcesso(numeroCelular, codigo)
        ControladorContratacao->>Assinantes: buscarPorCelular(numeroCelular)
        Assinantes-->>ControladorContratacao: assinante
        ControladorContratacao->>Assinante: validarCodigo(codigo)
        Assinante->>CodigoConfirmacao: validar(codigo)
        CodigoConfirmacao-->>Assinante: valido
        Assinante-->>ControladorContratacao: valido

        alt Código válido
            ControladorContratacao-->>Fronteira: acesso liberado
        else Código inválido ou expirado
            ControladorContratacao-->>Fronteira: código recusado, permitir reenvio
        end
    end

    rect rgb(240, 240, 255)
        note right of Assinante: Escolher o plano (Tela 3)
        Assinante->>Fronteira: Consultar planos disponíveis
        Fronteira->>ControladorContratacao: consultarPlanosDisponiveis()
        ControladorContratacao->>Catalogo: listarPlanos()
        Catalogo-->>ControladorContratacao: lista de planos
        Fronteira-->>Assinante: planos com preço

        Assinante->>Fronteira: Escolher plano
        Fronteira->>ControladorContratacao: escolherPlano(quantidadeDeRefeicoes)
        ControladorContratacao->>Catalogo: buscarPlano(quantidadeDeRefeicoes)
        Catalogo-->>ControladorContratacao: plano
        ControladorContratacao->>Assinante: contratarPlano(plano)
        Assinante->>Assinatura: create(plano)
        Assinante-->>ControladorContratacao: assinatura
        Fronteira-->>Assinante: plano escolhido
    end

    rect rgb(245, 245, 245)
        note right of Assinante: Definir preferências alimentares (Tela 4)
        Assinante->>Fronteira: Definir preferências alimentares
        Fronteira->>ControladorContratacao: definirPreferenciasAlimentares(nomes)
        ControladorContratacao->>Catalogo: buscarPreferencias(nomes)
        Catalogo-->>ControladorContratacao: lista de preferências
        ControladorContratacao->>Assinante: definirPreferencias(preferencias)
        Fronteira-->>Assinante: preferências registradas
    end

    rect rgb(240, 240, 255)
        note right of Assinante: Montar o pedido (Telas 5, 6, 6b e 6c)
        Assinante->>Fronteira: Consultar cardápio por tipo de item
        Fronteira->>ControladorContratacao: consultarCardapio(tipoItem)
        ControladorContratacao->>Catalogo: obterCardapioVigente()
        Catalogo-->>ControladorContratacao: cardapio
        ControladorContratacao->>Catalogo: listarItens(tipoItem)
        Catalogo-->>ControladorContratacao: lista de itens
        Fronteira-->>Assinante: itens e contador

        Assinante->>Fronteira: Selecionar item do cardápio
        Fronteira->>ControladorContratacao: selecionarItem(nomeItem, quantidade)
        ControladorContratacao->>Catalogo: buscarItem(nomeItem)
        Catalogo-->>ControladorContratacao: item
        ControladorContratacao->>Assinatura: adicionarItemAoPedido(item, quantidade)

        opt Primeiro item selecionado
            Assinatura->>Pedido: create()
        end

        Assinatura->>ItemCardapio: getTipo()
        ItemCardapio-->>Assinatura: tipo
        Assinatura->>Pedido: contarItens(tipo)
        Pedido-->>Assinatura: quantidadeAtual
        Assinatura->>Plano: getLimite(tipo)
        Plano-->>Assinatura: limite

        alt Dentro do limite do plano
            Assinatura->>Pedido: adicionarItem(item, quantidade)
            Pedido->>ItemPedido: create(item, quantidade)
            Assinatura-->>ControladorContratacao: itemPedido
            Fronteira-->>Assinante: contador atualizado
        else Limite do plano excedido
            Assinatura-->>ControladorContratacao: limite excedido
            Fronteira-->>Assinante: limite atingido
        end

        opt Ajustar o pedido (Tela 6c)
            alt Remover item
                Assinante->>Fronteira: Remover item do pedido
                Fronteira->>ControladorContratacao: removerItem(nomeItem)
                ControladorContratacao->>Assinatura: removerItemDoPedido(nomeItem)
                Assinatura->>Pedido: removerItem(nomeItem)
            else Alterar quantidade de item
                Assinante->>Fronteira: Alterar quantidade de item
                Fronteira->>ControladorContratacao: alterarQuantidadeItem(nomeItem, novaQuantidade)
                ControladorContratacao->>Assinatura: alterarQuantidadeDoItem(nomeItem, novaQuantidade)
                Assinatura->>Pedido: alterarQuantidade(nomeItem, novaQuantidade)
                Pedido->>ItemPedido: setQuantidade(novaQuantidade)
            end
            Fronteira-->>Assinante: pedido atualizado
        end
    end

    rect rgb(245, 245, 245)
        note right of Assinante: Conferir o pedido e cadastrar a entrega (Tela 7)
        Assinante->>Fronteira: Conferir resumo do pedido
        Fronteira->>ControladorContratacao: conferirResumoPedido()
        ControladorContratacao->>Assinatura: obterPedido()
        Assinatura-->>ControladorContratacao: pedido
        ControladorContratacao->>Pedido: listarItens()

        loop Para cada item do pedido
            Pedido->>ItemCardapio: descrever()
            ItemCardapio->>ItemCardapio: getNome()
            ItemCardapio-->>ItemCardapio: nome
            ItemCardapio-->>Pedido: descricao
        end

        Pedido-->>ControladorContratacao: lista de ItemPedido
        Fronteira-->>Assinante: composição do pedido

        Assinante->>Fronteira: Cadastrar endereço de entrega
        Fronteira->>ControladorContratacao: cadastrarEnderecoEntrega(cep, rua, numero, complemento, bairro, cidade)
        ControladorContratacao->>EnderecoEntrega: cadastrarEndereco(cep, rua, numero, complemento, bairro, cidade)
        EnderecoEntrega-->>ControladorContratacao: endereco
        ControladorContratacao->>Assinatura: definirEnderecoDoPedido(endereco)
        Assinatura->>Pedido: definirEndereco(endereco)
        Fronteira-->>Assinante: endereço registrado
    end

    rect rgb(240, 240, 255)
        note right of Assinante: Pagar e confirmar a assinatura (Telas 8 a 11)
        Assinante->>Fronteira: Consultar valor da assinatura
        Fronteira->>ControladorContratacao: consultarValorAssinatura()
        ControladorContratacao->>Assinatura: calcularValorTotal()
        Assinatura->>Plano: getPreco()
        Plano-->>Assinatura: preco
        Assinatura-->>ControladorContratacao: valorTotal
        Fronteira-->>Assinante: valor total

        Assinante->>Fronteira: Efetuar pagamento da assinatura
        Fronteira->>ControladorContratacao: efetuarPagamento(numeroCartao, nomeImpresso, validade, cvv)
        Fronteira-->>Assinante: validando pagamento
        ControladorContratacao->>ProcessadorPagamento: processarPagamento(assinatura, numeroCartao, nomeImpresso, validade, cvv)

        ProcessadorPagamento->>Assinatura: calcularValorTotal()
        Assinatura-->>ProcessadorPagamento: valor
        ProcessadorPagamento->>CartaoCredito: create(numeroCartao, nomeImpresso, validade)
        ProcessadorPagamento->>Assinatura: registrarPagamento(valor, cartao)
        Assinatura->>Pagamento: create(valor, cartao)
        Assinatura-->>ProcessadorPagamento: pagamento

        ProcessadorPagamento->>OperadoraCartaoCredito: autorizar(numeroCartao, validade, cvv, valor)
        OperadoraCartaoCredito-->>ProcessadorPagamento: respostaAutorizacao

        alt Pagamento aprovado
            ProcessadorPagamento->>Pagamento: aprovar(codigoAutorizacao, dataHoraAutorizacao)
            ProcessadorPagamento->>Assinatura: confirmarAssinatura()
            Assinatura->>Assinatura: confirmar()
            Assinatura->>Assinatura: gerarProtocolo()
            Assinatura->>Entrega: create(previsaoPrimeiraEntrega)
            Assinatura-->>ProcessadorPagamento: protocolo
            ProcessadorPagamento-->>ControladorContratacao: pagamento aprovado
            Fronteira-->>Assinante: assinatura confirmada com protocolo, plano, endereço e previsão da 1a entrega
        else Pagamento recusado
            ProcessadorPagamento->>Pagamento: recusar()
            ProcessadorPagamento-->>ControladorContratacao: pagamento recusado
            Fronteira-->>Assinante: pagamento não aprovado, tentar novamente ou trocar forma de pagamento
        end
    end