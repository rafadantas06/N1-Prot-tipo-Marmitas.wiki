Integrantes do grupo:

*Rafael Dantas de Moraes - 10736655*

*João Pedro Pereira Monteiro - 10727509*

## Sequência de navegação do fluxo principal
**Sequência de Navegação**

**Tela 1 — Boas-vindas / Onboarding**

O sistema apresenta a proposta do serviço de assinatura de refeições. O assinante pode iniciar o cadastro ou, caso já possua conta, seguir direto para o login.


**Tela 2 — Login por SMS**

O assinante informa seu número de celular para receber o código de acesso e insere o código recebido para validação.


**Tela 3 — Seleção do Plano**

O sistema apresenta os planos disponíveis (5, 10 ou 15 refeições semanais, com respectivo preço) e o assinante seleciona o plano desejado.


**Tela 4 — Preferências Alimentares**

O assinante seleciona suas preferências alimentares (tradicional, vegetariana, vegana, sem lactose, low carb, sem glúten ou fitness) para personalizar as opções de cardápio.


**Tela 5 — Seleção dos Pratos Principais**

O sistema apresenta os pratos principais disponíveis, filtráveis por categoria, e o assinante seleciona os que deseja incluir, respeitando o limite do plano.


**Tela 6 — Seleção dos Acompanhamentos**

O sistema apresenta os acompanhamentos disponíveis e o assinante seleciona aqueles que deseja receber.


**Tela 6b — Seleção das Sobremesas**

O sistema apresenta as sobremesas disponíveis e o assinante seleciona as que deseja incluir no pedido.


**Tela 6c — Edição do Pedido**

O sistema apresenta a composição atual do pedido (pratos, acompanhamentos e sobremesas, com quantidades) e permite ajustar ou remover itens antes de prosseguir.


**Tela 7 — Resumo do Pedido e Endereço de Entrega**

O sistema apresenta a composição completa do pedido para conferência, e o assinante informa o endereço onde deseja receber as refeições.


**Tela 8 — Pagamento**

O sistema apresenta o valor total da assinatura e o assinante informa os dados do cartão de crédito para realizar o pagamento.


**Tela 9 — Processamento do Pagamento**

O sistema valida os dados do cartão junto à operadora de pagamento.


**Tela 10 — Confirmação da Assinatura**

Após a aprovação do pagamento, o sistema apresenta a confirmação do pedido, com protocolo, itens selecionados, plano contratado, endereço de entrega e previsão da primeira entrega.


**Tela 11 — Pagamento Recusado (fluxo alternativo)**

Caso o pagamento não seja aprovado, o sistema informa a recusa e permite que o assinante tente novamente ou troque a forma de pagamento, retornando à Tela 8.


**Tela 13 — Acompanhamento da Entrega**

O assinante acompanha o status do pedido (confirmado, em preparação, saiu para entrega, entregue) e visualiza a localização da entrega em um mapa.


**Tela 14 — Minha Conta**

O assinante visualiza e gerencia seus dados de perfil, plano ativo, preferências alimentares, endereços cadastrados e formas de pagamento, podendo também pausar a assinatura.

### Fluxo principal

**Boas-vindas → Login (SMS) → Plano → Preferências → Pratos Principais → Acompanhamentos → Sobremesas → Edição do Pedido → Resumo e Endereço → Pagamento → Processamento → Confirmação**

### Fluxo alternativo (pagamento recusado)

**Pagamento → Processamento → Pagamento Recusado → (tentar novamente ou trocar forma de pagamento) → Pagamento**


## Sequência de telas (Figma)
<img width="1192" height="832" alt="marmita1-3" src="https://github.com/user-attachments/assets/5ca3f57c-4967-4b36-89ec-6f21d293c15a" />
<img width="1194" height="828" alt="Mar4-6" src="https://github.com/user-attachments/assets/e5a625e0-af2b-4d8d-ba3f-77bc037e4413" />
<img width="1189" height="832" alt="image" src="https://github.com/user-attachments/assets/e65e3337-f1d6-44f2-80f5-537822f927b0" />
<img width="1194" height="830" alt="image" src="https://github.com/user-attachments/assets/ea703720-e9e1-4c38-b531-e57a357279bb" />
<img width="1194" height="826" alt="image" src="https://github.com/user-attachments/assets/3504267b-ce71-4d30-b1ea-84373858215b" />


## Vídeo explicativo - distribuição de responsabilidades
Link do vídeo: https://youtu.be/RrC3xlqpdkw?si=ZW3tJCGxSn1v1hBE


| Integrante | Responsabilidades |
|---|---|
| João Pedro | Design das telas 1 a 7: Boas-vindas, Login por SMS, Seleção do Plano, Preferências Alimentares, Seleção dos Pratos Principais, Acompanhamentos, Sobremesas e Resumo do Pedido/Endereço de Entrega. Vídeo explicativo e Wiki |
| Rafael | Design das telas 8 a 14: Pagamento, Processamento, Confirmação da Assinatura, Pagamento Recusado, Acompanhamento da Entrega e Minha Conta. Vídeo explicativo e Wiki |

## Listas de classes candidatas identificadas
| Classe Candidata | Responsabilidade |
|---|---|
| Cliente | Manter os dados de identificação do assinante e gerenciar seu perfil, preferências e endereços |
| Assinatura | Controlar o vínculo do cliente com um plano, seu status (ativa/pausada) e a data da próxima entrega |
| Plano | Definir a oferta de assinatura contratada (quantidade de refeições, preço e periodicidade) |
| Preferência Alimentar | Registrar as restrições e estilos alimentares do cliente, usados para filtrar o cardápio |
| Item de Cardápio | Representar um item disponível para compor um pedido (nome, descrição e categoria) |
| Prato Principal | Especializar um item de cardápio da categoria de prato principal |
| Acompanhamento | Especializar um item de cardápio da categoria de acompanhamento |
| Sobremesa | Especializar um item de cardápio da categoria de sobremesa |
| Pedido | Consolidar os itens escolhidos, o endereço e o pagamento de um ciclo de entrega |
| Item de Pedido | Registrar a quantidade de um item de cardápio dentro de um pedido específico |
| Endereço de Entrega | Armazenar o local onde o pedido deve ser entregue |
| Pagamento | Processar e registrar o resultado de uma tentativa de cobrança do pedido |
| Cartão de Crédito | Armazenar os dados do cartão usado para realizar um pagamento |
| Protocolo | Identificar de forma única um pedido confirmado, para consulta e rastreamento |

## Lista de objetos identificados

| Objeto | Instância |
|---|---|
| Marina Silva | Cliente |
| Plano de 5 refeições / 10 refeições / 15 refeições | Plano |
| Tradicional, Vegetariano, Vegano, Sem Lactose, Low Carb, Sem Glúten, Fitness | PreferenciaAlimentar |
| Frango mediterrâneo, Salmão cítrico, Carne com legumes, Risoto integral | PratoPrincipal |
| Arroz integral com ervas, Legumes assados, Purê de batata-doce, Feijão temperado | Acompanhamento |
| Mousse de cacau 70%, Cheesecake de frutas vermelhas, Pudim de chia e manga | Sobremesa |
| Pedido #NB-2024-08741 | Pedido |
| Rua das Flores, 128 — Vila Nova, CEP 04538-132 | EnderecoEntrega |
| Cartão Visa final 4242 | CartaoCredito |
