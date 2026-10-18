Integrantes do grupo:

*Rafael Dantas de Moraes - 10736655*

*João Pedro Pereira Monteiro - 10727509*


# Diagrama de Classes de Domínio

## 1 - Imagem do diagrama

<img width="846" height="660" alt="image" src="https://github.com/user-attachments/assets/416e2f6b-8de7-40f7-bb1d-209950fe1800" />

### Passo a passo de como visualizar o diagrama:

1 - Acessar o link https://drive.google.com/drive/u/1/folders/1FAF9yTkXGIWW1G5JSrWw8sU5u7XIVkRv

2 - Clicar no documento diagramaDeClasse11.drawio

## 2 - Dicionário de classes

| Classe | Descrição |
|---|---|
| **Cliente** | Pessoa que utiliza o app, identificada por telefone |
| **Assinatura** | Vínculo ativo do cliente a um plano, com status e data da próxima entrega |
| **Plano** | Oferta comercial de refeições semanais (item de catálogo) |
| **PreferenciaAlimentar** | Restrição ou estilo alimentar do cliente |
| **Pedido** | Solicitação de um ciclo de entrega, com protocolo e status próprios |
| **ItemPedido** | Classe de associação entre Pedido e ItemCardapio, contendo a quantidade escolhida |
| **ItemCardapio** | Superclasse de qualquer item que pode compor um pedido |
| **PratoPrincipal / Acompanhamento / Sobremesa** | Especializações de ItemCardapio, conforme a categoria do item |
| **EnderecoEntrega** | Endereço cadastrado pelo cliente e usado na entrega de um pedido |
| **Pagamento** | Tentativa de cobrança referente a um pedido |
| **CartaoCredito** | Cartão utilizado em um pagamento |

## 3 - Especificação de atributos

**Cliente**

| Atributo | Tipo | Descrição |
|---|---|---|
| numeroTelefone | String | Identificador de contato/login do cliente |
| nome | String | Nome do cliente |


**Assinatura**

| Atributo | Tipo | Descrição |
|---|---|---|
| status | String | Situação da assinatura (ex.: ativa, pausada) |
| proximaEntrega | Date | Data da próxima entrega prevista |


**Plano**

| Atributo | Tipo | Descrição |
|---|---|---|
| quantidadeDeRefeicoes | int | Número de refeições incluídas no plano (5, 10, 15) |
| preco | Double | Valor cobrado pelo plano |
| periodicidade | String | Frequência de cobrança/entrega (ex.: semanal) |


**PreferenciaAlimentar**

| Atributo | Tipo | Descrição |
|---|---|---|
| nome | String | Categoria da preferência (ex.: Vegano, Low Carb, Fit) |


**Pedido**

| Atributo | Tipo | Descrição |
|---|---|---|
| protocolo | String | Código único de identificação do pedido |
| dataCriacao | DateTime | Data e hora em que o pedido foi criado |
| status | String | Situação do pedido (aguardando pagamento, confirmado, em preparo, saiu para entrega, entregue) |


**ItemPedido**

| Atributo | Tipo | Descrição |
|---|---|---|
| quantidade | int | Quantidade escolhida daquele item no pedido |


**ItemCardapio**

| Atributo | Tipo | Descrição |
|---|---|---|
| nome | String | Nome do prato/item |
| descricao | String | Descrição/ingredientes do item |


**EnderecoEntrega**

| Atributo | Tipo | Descrição |
|---|---|---|
| cep | String | Código postal |
| rua | String | Logradouro |
| numero | String | Número do imóvel |
| complemento | String | Complemento (apto, bloco, etc.) |
| bairro | String | Bairro |
| cidade | String | Cidade |


**Pagamento**

| Atributo | Tipo | Descrição |
|---|---|---|
| valor | Double | Valor cobrado nessa tentativa de pagamento |
| status | String | Resultado da cobrança (aprovado, recusado, pendente) |
| dataPagamento | DateTime | Data e hora da transação |


**CartaoCredito**

| Atributo | Tipo | Descrição |
|---|---|---|
| numeroMascarado | String | Número do cartão com dígitos ocultos |
| nomeImpresso | String | Nome impresso no cartão |
| validade | String | Data de validade do cartão |
| numeroCartao | String | Número completo do cartão |

## 4 - Especificação de Associaçôes

| Associação | Classes envolvidas | Multiplicidade | Tipo | Descrição |
|---|---|---|---|---|
| Possui | Cliente → Assinatura | 1 — 0..1 | Associação | Um cliente pode ou não ter uma assinatura ativa no momento |
| Refere-se a | Assinatura → Plano | 0..* — 1 | Associação | Cada assinatura aponta para exatamente um plano; um plano pode ser referenciado por várias assinaturas |
| Define | Cliente → PreferenciaAlimentar | 1 — 0..* | Associação | Um cliente pode definir zero ou mais preferências alimentares |
| Cadastra | Cliente → EnderecoEntrega | 1 — 0..* | Associação | Um cliente pode cadastrar vários endereços |
| Realiza | Cliente → Pedido | 1 — 0..* | Associação | Um cliente pode realizar vários pedidos ao longo do tempo |
| Entregue em | Pedido → EnderecoEntrega | 0..* — 1 | Associação | Um endereço cadastrado pode ser reaproveitado em várias entregas |
| Contém | Pedido → ItemPedido | 1 — 1..* | Composição | Um pedido deve ter pelo menos um item, e os itens não existem sem o pedido |
| Refere-se a | ItemPedido → ItemCardapio | 1 — 1 | Associação | Cada item do pedido refere-se a exatamente um item de cardápio |
| Generalização | ItemCardapio ← PratoPrincipal / Acompanhamento / Sobremesa | — | Generalização | As três categorias são especializações de ItemCardapio |
| É pago por | Pedido → Pagamento | 1 — 0..* | Associação | Um pedido pode ter zero pagamentos ou várias tentativas |
| Usa | Pagamento → CartaoCredito | 1 — 1 | Associação | Cada pagamento utiliza exatamente um cartão |



