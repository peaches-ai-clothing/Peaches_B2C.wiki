### UC-06 Visualizar carrinho de produtos
| Identificação | UC-07 Visualizar carrinho de produtos |
|--|--|
| Função | Permitir que o cliente visualize todos os produtos que adicionou em seu carrinho |
| Atores | Cliente |
| Pré-condição | Não há |
| Pós-condição | Não há |
| Fluxo Principal | 1- O cliente, a partir de qualquer página, seleciona o ícone de carrinho.<br>2- O sistema carrega a página de carrinho do cliente, exibindo todos os produtos que ele adicionou em seu carrinho e seu valor total (em reais). |
| Fluxo Alternativo | Não há |
| Fluxo de Exceção | 1- O cliente, a partir de qualquer página, seleciona o ícone de carrinho.<br>2- Caso nenhum produto tenha sido adicionado ao carrinho previamente, ou seja, caso o carrinho esteja vazio, o sistema notifica o cliente com a mensagem: “O carrinho está vazio”, e não muda de página.<br><br>1- O cliente, a partir de qualquer página, seleciona o ícone de carrinho.<br>2- Caso o cliente tenha perdido a conexão com o site, será exibida a mensagem de erro: “Não foi possível carregar o carrinho! Tente novamente mais tarde.” |

### UC-07 Concluir pedido
| Identificação | UC-08 Concluir pedido |
|--|--|
| Função | Coletar os dados de entrega do cliente e realizar a cobrança financeira do pedido |
| Atores | Cliente, API Pagamento |
| Pré-condição | Estar logado; Cliente ter adicionado pelo menos um produto em seu carrinho |
| Pós-condição | Status do pedido atualizado para “concluído”; Pedido é inserido na fila de confecção |
| Fluxo Principal | 1- Na página de carrinho do cliente, o cliente seleciona a opção de “Prosseguir para os dados de entrega”.<br>2- O sistema fornece um formulário para preenchimento dos dados de entrega (endereço e destinatário).<br>3- O cliente preenche o formulário com seus dados de endereço (CEP, rua, número, cidade, estado, país e complemento) e destinatário (nome da pessoa que receberá o pedido).<br>4- O sistema fornece algumas opções de transportadoras, com seus respectivos valores de frete, para o cliente.<br>5- O cliente escolhe a opção de frete de sua preferência.<br>6- O sistema atualiza o valor (em reais) do pedido para incluir o valor do frete escolhido pelo cliente.<br>7- O cliente, com seu cursor, seleciona a opção “Prosseguir para dados de pagamento”.<br>8- O sistema carrega a janela da API de Pagamento, que fornece a escolha de algumas formas de pagamento ao cliente (cartão de crédito, boleto ou PIX).<br>9- O cliente seleciona a forma de pagamento de sua preferência.<br>10- A API de pagamento fornece um formulário para preenchimento dos dados de pagamento (cartão de crédito) ou código de barras (boleto ou PIX).<br>11- O cliente preenche o formulário com seus dados de pagamento (cartão de crédito) ou realiza o pagamento através do código de barras (boleto ou PIX).<br>12- A API de pagamento valida a transação, realiza a cobrança na forma de pagamento selecionada pelo cliente e notifica o sistema de que o pagamento foi efetuado com sucesso.<br>13- O sistema exibe uma mensagem de confirmação para o cliente: “Pedido concluído com sucesso”. |
| Fluxo Alternativo | Não há |
| Fluxo de Exceção | A partir do passo 3 do fluxo principal:<br>4- O sistema identifica que o CEP inserido é invalido e exibe uma mensagem de erro para o cliente: “O CEP inserido é inválido. Verifique o CEP inserido e tente novamente”.<br>5- Retorna ao passo 2 do fluxo principal.<br><br>A partir do passo 11 do fluxo principal:<br>12- A API de pagamento não consegue validar a transação, pois os dados de pagamento são inválidos, e notifica o sistema de que não foi possível efetuar o pagamento.<br>13- O sistema exibe uma mensagem de erro para o cliente: “Não foi possível efetuar o pagamento. Verifique os dados inseridos e tente novamente”.<br>14- Retorna ao passo 10 do fluxo principal. |

### UC-09 Avaliar o produto
| Identificação | UC-09 Avaliar o produto |
|--|--|
| Função | Avaliar um produto após a compra |
| Atores | Cliente |
| Pré-condição | Estar logado; Ter recebido o produto |
| Pós-condição | Pop-up na tela e um e-mail de agradecimento pela avaliação |
| Fluxo Principal | 1- O cliente seleciona a página do produto comprado.<br>2- O sistema exibe a página do produto.<br>3. O cliente seleciona a opção de avaliar o produto.<br>4- O sistema solicita uma descrição sobre a experiência.<br>5- O cliente preenche o campo de descrição solicitado e envia sua avaliação.<br>6- O sistema recebe a avaliação e exibe a avaliação na página do produto. |
| Fluxo Alternativo | 1- O cliente seleciona a página meus pedidos.<br>2- O sistema exibe a página dos pedidos.<br>3- O cliente seleciona o pedido que deseja avaliar.<br>4- O sistema retorna informações sobre o produto e solicita uma avaliação.<br>5- O cliente seleciona a opção de avaliar o produto.<br>6- O sistema solicita uma descrição sobre a experiência.<br>7- O cliente preenche o campo de descrição solicitado e envia sua avaliação.<br>8- O sistema recebe a avaliação e exibe a avaliação na página do produto. |
| Fluxo de Exceção | 1- O cliente seleciona a página do produto comprado.<br>2- O sistema exibe a página do produto.<br>3- O cliente seleciona a opção de avaliar o produto.<br>4- O sistema solicita uma descrição sobre a experiencia.<br>5- O cliente preenche o campo de descrição solicitado e envia sua avaliação.<br>6- Caso o cliente tenha perdido a conexão com o site, será exibida a mensagem de erro: “Não foi enviar sua avaliação! Tente novamente mais tarde.” |