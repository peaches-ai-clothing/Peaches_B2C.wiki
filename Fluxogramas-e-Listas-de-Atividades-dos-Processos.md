# Cadastro/Login

![image](https://github.com/peaches-ai-clothing/Peaches_B2C/blob/main/fluxogramas/Cadastro_Login.png)
_Fluxograma do Processo (Cadastro/Login)_

## Lista de Atividades (Cadastro/Login)
### Cliente:
- Seleciona cadastro ou login.
- Se login: insere dados de login 
  - **Entrada** - e-mail e senha.
- Se cadastro: insere dados de cadastro e, depois, insere dados de login.
  - **Entrada** - nome, CPF, data de nascimento, e-mail, senha, etc.

### Peaches:
- Solicita dados de cadastro ou login (dependendo da escolha do usuário).
- Valida e-mail e senha.
- Exibe a tela inicial com a sessão do usuário.
  - **Saída** - Tela inicial.

# Escolha do produto

![image](https://github.com/peaches-ai-clothing/Peaches_B2C/blob/main/fluxogramas/Escolha_do_Produto.png)
_Fluxograma do Processo (Escolha do Produto)_

## Lista de Atividades (Escolha do Produto)
### Cliente:
- Visualiza o catálogo de produtos.
- Escolhe o produto.

### Peaches:
- Exibe catálogo de produtos.
- Prossegue para etapa de personalização.

# Personalização

![image](https://github.com/peaches-ai-clothing/Peaches_B2C/blob/main/fluxogramas/Personalização.png)
_Fluxograma do Processo (Personalização)_


## Lista de Atividades (Personalização)
### Cliente:
- Seleciona tamanho e cor do produto.
  - **Entrada** - Tamanho e cor.
- Insere descrição do estilo da estampa.
  - **Entrada** - Descrição.
- Seleciona estampa ou solicita mais opções de estampa.
  - **Entrada** - Estampas feitas pela IA Generativa.
  - **Saída** - Estampa escolhida.

### Peaches:
- Fornece opções de cor e tamanho para o produto.
- Solicita descrição do estilo da estampa.
- Solicita estampas para IA Generativa.
- Exibe as estampas geradas pela IA e solicita escolha da estampa para o usuário.
  - **Saída** - Estampas geradas pela IA.
- Se o usuário escolheu uma estampa:
  - Adiciona produto ao carrinho.
- Se o usuário solicitou mais opções de estampa:
  - Solicita estampas para IA Generativa (novamente).

### IA Generativa:
- Cria 5 estampas com a descrição dada.
  - **Saída** - 5 estampas.

# Confirmação do Pedido e Pagamento

![image](https://github.com/peaches-ai-clothing/Peaches_B2C/blob/main/fluxogramas/Confirmação_do_Pedido_e_Pagamento.png)
_Fluxograma do Processo (Confirmação do Pedido e Pagamento)_

## Lista de Atividades (Confirmação do Pedido e Pagamento)
### Cliente:
- Confirma os itens do carrinho e prossegue para pagamento.
- Insere dados de entrega.
  - **Entrada** - Endereço e nome do destinatário.
- Seleciona transportadora de sua preferência.
- Seleciona forma de pagamento.
- Insere dados de pagamento.
  - **Entrada** - Dados de pagamento.
- Recebe confirmação do pedido.

### Peaches:
- Exibe o carrinho de produtos.
- Solicita dados de entrega. 
  - **Saída** - Endereço e nome do destinatário.
- Calcula o frete nas transportadoras parceiras.
- Exibe opções de transportadoras com os valores dos fretes.
- Fornece opções de formas de pagamento.
- Envia dados de pagamento para a API de pagamento.
- Envia confirmação do pedido ao cliente.

### API de Pagamento:
- Envia resposta de validação da transação para a empresa.
  - **Saída** - Válido ou não válido.

# Envio e Rastreamento do Pedido

![image](https://github.com/peaches-ai-clothing/Peaches_B2C/blob/main/fluxogramas/Envio_Rastreamento.png)
_Fluxograma do Processo (Envio e Rastreamento do Pedido)_

## Lista de Atividades (Envio e Rastreamento do Pedido)
### Cliente:
- Visualiza as informações de rastreamento.
- Recebe o pedido da transportadora.

### Peaches:
- Confecciona o produto.
- Realiza a postagem na transportadora escolhida pelo cliente.
- Exibe informações de rastreamento ao cliente.
- Declara pedido como entregue.

### Transportadora:
- Recebe o produto e o endereço do destinatário.
- Fornece informações de rastreamento.
- Entrega o pedido no endereço do destinatário.
- Notifica que o produto foi entregue.

# Avaliação do Produto

![image](https://github.com/peaches-ai-clothing/Peaches_B2C/blob/main/fluxogramas/Avaliação.png)
_Fluxograma do Processo (Avaliação do Produto)_

## Lista de Atividades (Avaliação do Produto)
### Cliente:
- Escreve uma avaliação na página do produto.
  - **Entrada** - Avaliação do produto.

### Peaches:
- Solicita avaliação do produto ao cliente.
- Exibe a avaliação na página do produto.
  - **Saída** - Avaliação na página do produto.

