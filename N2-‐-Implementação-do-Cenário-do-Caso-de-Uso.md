Integrantes do grupo:

* Rafael Dantas de Moraes - 10736655
* João Pedro Pereira Monteiro - 10727509

---
### Distribuição de Responsabilidades:

**Rafael** - Vídeo explicativo Diagrama de Classes de Projeto e código - fluxo de navegação (caminho normal), implementação JAVA, testes e wiki.

**João** - Vídeo explicativo Diagrama de Sequência e código - fluxo de navegação (caminho alternativo), implementação JAVA, testes e wiki. 


**Código-fonte:** https://github.com/rafadantas06/N1-Prot-tipo-Marmitas/tree/main/ProjetoFinal/MarmitasJava

**Como executar:** https://github.com/rafadantas06/N1-Prot-tipo-Marmitas/blob/main/README.md

## 1. Vídeo de Apresentação e Demonstração

Link do vídeo: https://youtu.be/eBrEPi5XkbQ?is=IS8LPL3F8wL6P4_E

---

## 2. Introdução

Nesta entrega o modelo dinâmico foi traduzido para **Java (JDK 17+)**. A implementação segue rigorosamente o **Diagrama de Classes de Projeto**: as mesmas classes, os mesmos estereótipos, os mesmos métodos (nome, parâmetros e retorno) e os mesmos relacionamentos. O sistema roda no console, percorrendo as telas do protótipo, operando em memória e simulando integrações externas de SMS e operadora de cartão de crédito.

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
```

| Pacote | Estereótipo | Classes |
| :--- | :--- | :--- |
| `fronteira` | `«fronteira»` | `Fronteira` (cada método público = 1 estímulo do ator), `Main` (injeção de dependências e inicialização) |
| `controle` | `«controlador»` / `«processador»` | `ControladorContratacao`, `ProcessadorPagamento` |
| `colecoes` | `«collection»` | `Assinantes`, `Catalogo` (monta planos, preferências e cardápio vigente via `Catalogo.padrao()`) |
| `servicos` | `«serviço»` | `ServicoSMS` (simula o envio do código OTP de 6 dígitos no console) |
| `dominio` | `«entidade»` / `«dto»` / Exceção | `Assinante`, `CodigoConfirmacao`, `Plano`, `PreferenciaAlimentar`, `Cardapio`, `ItemCardapio` (abstrata) com `PratoPrincipal`, `Acompanhamento` e `Sobremesa`, `Assinatura`, `Pedido`, `ItemPedido`, `EnderecoEntrega`, `Entrega`, `CartaoCredito`, `Pagamento`, `OperadoraCartaoCredito`, `RespostaAutorizacao` (`«dto»`), `LimitePlanoExcedidoException` |
| `teste` | Suíte de verificação | `TesteCenarioPrincipal` (execução sem dependências externas) |

---

## 4. Mapeamento UML → Java

| Elemento da UML | Como aparece no Java | Exemplo no código |
| :--- | :--- | :--- |
| **Classe com estereótipo** | Classe organizada no pacote correspondente ao estereótipo | `controle.ControladorContratacao`, `colecoes.Catalogo` |
| **Atributo privado** (`-numeroCelular: String`) | Campo `private final` ou `private` com *getter* quando necessário | `Assinante.numeroCelular`, `Plano.preco` |
| **Constantes de estado / domínio** | `public static final` (`String` ou `long`) | `Assinatura.STATUS_ATIVA`, `ItemCardapio.TIPO_PRATO_PRINCIPAL` |
| **`«create»` no diagrama de sequência** | Instanciação `new` dentro da classe criadora (Padrão GRASP **Criador**) | `Assinante.contratarPlano()` faz `new Assinatura(plano)` |
| **Tipos do diagrama** (`Double`, `Date`, `DateTime`, `T[]`) | `double`, `LocalDate`, `LocalDateTime`, `List<T>` | `Assinatura.proximaEntrega` (`LocalDate`), `Pedido.itens` (`List<ItemPedido>`) |
| **Associação navegável** (`A --> B`) | Campo do tipo `B` (ou `List<B>` para `0..*`) dentro de `A` | `Assinatura` possui `plano`, `pedidos` e `pagamentos` |
| **Composição** (`*--`) | Objetos criados e gerenciados exclusivamente pelo todo (`Pedido`) | `Pedido.adicionarItem()` cria e encapsula `ItemPedido` |
| **Generalização** (`ItemCardapio <\|-- PratoPrincipal`) | `public abstract class` + `extends` com método polimórfico `getTipo()` | `ItemCardapio` especializada em `PratoPrincipal`, `Acompanhamento`, `Sobremesa` |
| **Fragmento `alt` / `opt`** | Estruturas condicionais `if / else` ou blocos `try / catch` | `Assinatura.validarLimite()` lança `LimitePlanoExcedidoException` |

---

## 5. Rastreabilidade: diagrama de sequência → código

As tabelas abaixo seguem rigorosamente a ordem cronológica das mensagens no diagrama `sequencia_unica`.

### Etapa 1 — Identificar o Assinante (Telas 1 e 2)

| Mensagem no diagrama | Código Java |
| :--- | :--- |
| `Assinante ->> Fronteira: Solicitar código de acesso` | `Fronteira.solicitarCodigoDeAcesso()` |
| `Fronteira ->> ControladorContratacao: solicitarCodigoAcesso(numeroCelular)` | `ControladorContratacao.solicitarCodigoAcesso(String)` |
| `Controlador ->> Assinantes: obterOuCadastrar(numeroCelular)` | `Assinantes.obterOuCadastrar(String)` (normaliza DDD/DDI e cria `Assinante` se novo) |
| `Controlador ->> Assinante: gerarCodigoAcesso() -> «create» CodigoConfirmacao` | `Assinante.gerarCodigoAcesso()` instancia `new CodigoConfirmacao()` (6 dígitos, validade 5 min) |
| `Controlador ->> ServicoSMS: enviarSMS(numeroCelular, codigo)` | `ServicoSMS.enviarSMS(String, String)` |
| `Assinante ->> Fronteira: Validar código de acesso` | `Fronteira.validarCodigoDeAcesso()` |
| `Fronteira ->> Controlador: validarCodigoAcesso(numeroCelular, codigo)` | `ControladorContratacao.validarCodigoAcesso(String, String)` |
| `Controlador ->> Assinantes: buscarPorCelular(numeroCelular)` | `Assinantes.buscarPorCelular(String)` |
| `Controlador ->> Assinante: validarCodigo(codigo) -> Cod: validar(codigo)` | `Assinante.validarCodigo(String)` → `CodigoConfirmacao.validar(String)` |

### Etapa 2 — Escolher o Plano e Definir Preferências (Telas 3 e 4)

| Mensagem no diagrama | Código Java |
| :--- | :--- |
| `Assinante ->> Fronteira: Consultar planos disponíveis` | `Fronteira.consultarPlanosDisponiveis()` |
| `Fronteira ->> Controlador: consultarPlanosDisponiveis() -> Catalogo: listarPlanos()` | `ControladorContratacao.consultarPlanosDisponiveis()` → `Catalogo.listarPlanos()` |
| `Assinante ->> Fronteira: Escolher plano` | `Fronteira.escolherPlano()` |
| `Fronteira ->> Controlador: escolherPlano(quantidadeDeRefeicoes)` | `ControladorContratacao.escolherPlano(int)` |
| `Controlador ->> Catalogo: buscarPlano(quantidadeDeRefeicoes)` | `Catalogo.buscarPlano(int)` (5, 10 ou 15 refeições) |
| `Controlador ->> Assinante: contratarPlano(plano) -> «create» Assinatura(plano)` | `Assinante.contratarPlano(Plano)` cria `new Assinatura(plano)` (`Em contratação`) |
| `Assinante ->> Fronteira: Definir preferências alimentares` | `Fronteira.definirPreferenciasAlimentares()` |
| `Fronteira ->> Controlador: definirPreferenciasAlimentares(nomes)` | `ControladorContratacao.definirPreferenciasAlimentares(List<String>)` |

### Etapa 3 — Montar e Ajustar o Pedido (Telas 5, 6, 6b e 6c)

| Mensagem no diagrama | Código Java |
| :--- | :--- |
| `Assinante ->> Fronteira: Consultar cardápio por tipo de item` | `Fronteira.consultarCardapioPorTipoDeItem(String)` |
| `Fronteira ->> Controlador: consultarCardapio(tipoItem)` | `ControladorContratacao.consultarCardapio(String)` |
| `Controlador ->> Catalogo: obterCardapioVigente() -> Cardapio: listarItens(tipoItem)` | `Catalogo.obterCardapioVigente()` → `Cardapio.listarItens(String)` |
| `Assinante ->> Fronteira: Selecionar item do cardápio` | `Fronteira.selecionarItemDoCardapio()` |
| `Fronteira ->> Controlador: selecionarItem(nomeItem, quantidade)` | `ControladorContratacao.selecionarItem(String, int)` |
| `Controlador ->> Cardapio: buscarItem(nomeItem)` | `Cardapio.buscarItem(String)` |
| `Controlador ->> Assinatura: adicionarItemAoPedido(item, quantidade)` | `Assinatura.adicionarItemAoPedido(ItemCardapio, int)` |
| `opt [Primeiro item selecionado] «create» Pedido` | `Assinatura.obterOuCriarPedido()` instancia `new Pedido()` |
| `alt [Dentro do limite] Pedido: adicionarItem -> «create» ItemPedido` | `Pedido.adicionarItem(ItemCardapio, int)` cria `new ItemPedido(item, quantidade)` |
| `alt [Limite do plano excedido]` | `Assinatura.validarLimite()` lança `LimitePlanoExcedidoException` |
| `opt [Ajustar pedido] alt [Remover / Alterar quantidade]` | `Fronteira.removerItemDoPedido()` / `alterarQuantidadeDeItem()` |

### Etapa 4 — Conferir Resumo e Cadastrar Endereço de Entrega (Tela 7)

| Mensagem no diagrama | Código Java |
| :--- | :--- |
| `Assinante ->> Fronteira: Conferir resumo do pedido` | `Fronteira.conferirResumoDoPedido()` |
| `Fronteira ->> Controlador: conferirResumoPedido() -> Assinatura: obterPedido()` | `ControladorContratacao.conferirResumoPedido()` → `Assinatura.obterPedido()` |
| `Controlador ->> Pedido: descreverItens() -> loop ItemPedido: descrever()` | `Pedido.descreverItens()` chama `ItemPedido.descrever()` |
| `Assinante ->> Fronteira: Cadastrar endereço de entrega` | `Fronteira.cadastrarEnderecoDeEntrega()` |
| `Fronteira ->> Controlador: cadastrarEnderecoEntrega(...)` | `ControladorContratacao.cadastrarEnderecoEntrega(...)` |
| `Controlador ->> Assinante: cadastrarEndereco(...) -> «create» EnderecoEntrega` | `Assinante.cadastrarEndereco(...)` instancia `new EnderecoEntrega(...)` |

### Etapa 5 — Pagar e Confirmar a Assinatura (Telas 8 a 11)

| Mensagem no diagrama | Código Java |
| :--- | :--- |
| `Assinante ->> Fronteira: Consultar valor da assinatura` | `Fronteira.consultarValorDaAssinatura()` |
| `Fronteira ->> Controlador: consultarValorAssinatura() -> Assinatura: calcularValorTotal()` | `ControladorContratacao.consultarValorAssinatura()` → `Plano.getPreco()` |
| `Assinante ->> Fronteira: Efetuar pagamento da assinatura` | `Fronteira.efetuarPagamentoDaAssinatura()` |
| `Fronteira ->> Controlador: efetuarPagamento(numeroCartao, nomeImpresso, validade, cvv)` | `ControladorContratacao.efetuarPagamento(...)` |
| `Controlador ->> ProcessadorPagamento: processarPagamento(assinatura, ...)` | `ProcessadorPagamento.processarPagamento(...)` |
| `Processador ->> CartaoCredito: «create»(numeroCartao, nomeImpresso, validade)` | `new CartaoCredito(...)` |
| `Processador ->> Assinatura: registrarPagamento(valor, cartao) -> «create» Pagamento` | `Assinatura.registrarPagamento(double, CartaoCredito)` |
| `Processador ->> OperadoraCartaoCredito: autorizar(...)` | `OperadoraCartaoCredito.autorizar(...)` (valida Luhn, CVV e recusa `0002`) |
| `alt [Pagamento aprovado] Assinatura: confirmarAssinatura() -> Pedido: confirmar()` | Gera protocolo, cria `new Entrega(previsao)` e ativa a `Assinatura` |
| `alt [Pagamento recusado] Pagamento: recusar()` | `Pagamento.recusar()` e exibe Tela 11 |

---

## 6. Persistência de Dados (`dados/*.csv`)

O sistema lê e grava os dados de forma automatizada e transparente em arquivos CSV separados por ponto e vírgula (`;`) na pasta `dados/` (criada automaticamente na primeira execução):

* **`dados/planos.csv`** — Planos de assinatura disponíveis no catálogo.
* **`dados/preferencias.csv`** — Opções de preferências e restrições alimentares.
* **`dados/cardapio.csv`** — Itens vigentes do cardápio (pratos, acompanhamentos e sobremesas).
* **`dados/assinantes.csv`** — Celulares cadastrados, nomes, preferências e endereços de entrega.
* **`dados/assinaturas.csv`** — Histórico de planos contratados, itens dos pedidos, protocolos e status de pagamento.
