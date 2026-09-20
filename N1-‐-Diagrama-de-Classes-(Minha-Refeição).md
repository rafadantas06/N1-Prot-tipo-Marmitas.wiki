# Diagrama de Classes de Domínio

## 1 - Imagem do Diagrama

<img width="697" height="609" alt="image" src="https://github.com/user-attachments/assets/660ba34e-ab1f-4929-83ff-6bd9242e8391" />

### Passo a passo de como visualizar o diagrama:

1 - Acessar o link https://drive.google.com/drive/u/1/folders/1FAF9yTkXGIWW1G5JSrWw8sU5u7XIVkRv

2 - Clicar no documento diagramaDeClasse.drawio

## 2 - Dicionário de Classes

<html>
<body>
<!--StartFragment-->
Classe | Descrição
-- | --
Cliente | Pessoa que utiliza o app, identificada por telefone
Assinatura | Vínculo ativo do cliente a um plano, com status e data da próxima entrega
Plano | Oferta comercial de refeições semanais (item de catálogo)
PreferenciaAlimentar | Restrição ou estilo alimentar do cliente
Pedido | Solicitação de um ciclo de entrega, com protocolo e status próprios
ItemPedido | Classe de associação entre Pedido e ItemCardapio, contendo a quantidade escolhida
ItemCardapio | Superclasse de qualquer item que pode compor um pedido
PratoPrincipal / Acompanhamento / Sobremesa | Especializações de ItemCardapio, conforme a categoria do item
EnderecoEntrega | Endereço cadastrado pelo cliente e usado na entrega de um pedido
Pagamento | Tentativa de cobrança referente a um pedido
CartaoCredito | Cartão utilizado em um pagamento

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

