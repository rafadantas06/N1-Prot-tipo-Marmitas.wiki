# Diagrama de Classes de Domínio

## 1 - Imagem do diagrama

<img width="697" height="609" alt="image" src="https://github.com/user-attachments/assets/660ba34e-ab1f-4929-83ff-6bd9242e8391" />

### Passo a passo de como visualizar o diagrama:

1 - Acessar o link https://drive.google.com/drive/u/1/folders/1FAF9yTkXGIWW1G5JSrWw8sU5u7XIVkRv

2 - Clicar no documento diagramaDeClasse.drawio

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


