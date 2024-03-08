# Cadastro/Login

![image](https://github.com/peaches-ai-clothing/Peaches_B2C/blob/main/fluxogramas/Cadastro_Login.png)
_Fluxograma do Processo (Cadastro/Login)_

## Lista de Atividades (Cadastro/Login)
### Cliente:
- Seleciona cadastro ou login.
  - **Entrada** - Se login: insere dados de login (e-mail e senha).
  - **Entrada** - Se cadastro: insere dados de cadastro (nome, CPF, data de nascimento, e-mail, senha, etc.) e, depois, insere dados de login.

### Peaches:
- Solicita dados de cadastro ou login (dependendo da escolha do usuário).
- Valida e-mail e senha.
- **Saída** - Exibe a tela inicial com a sessão do usuário.

# Escolha do produto

![image](https://github.com/peaches-ai-clothing/Peaches_B2C/blob/main/fluxogramas/Escolha_do_Produto.png)
_Fluxograma do Processo (Escolha do Produto)_

## Lista de Atividades (Escolha do Produto)
### Cliente:
- Visualiza o catálogo de produtos.
- **Entrada** - Escolhe o produto.

### Peaches:
- **Saída** - Exibe catálogo de produtos.
- **Saída** - Prossegue para etapa de personalização.

# Personalização

![image](https://github.com/peaches-ai-clothing/Peaches_B2C/blob/main/fluxogramas/Personalização.png)
_Fluxograma do Processo (Personalização)_


## Lista de Atividades (Personalização)
### Cliente:
- Seleciona tamanho e cor do produto.
- Insere descrição do estilo da estampa.
- Seleciona estampa ou solicita mais opções de estampa.
  - **Entrada** - Estampas feitas pela IA Generativa.
  - **Saída** - Estampa escolhida.

### Peaches:
- **Saída** - Fornece opções de cor e tamanho para o produto.
- **Saída** - Solicita descrição do estilo da estampa.
- **Entrada** - Solicita estampas para IA Generativa.
- **Saída** - Exibe as estampas geradas pela IA e solicita escolha da estampa para o usuário.
- Se o usuário escolheu uma estampa:
  - **Saída** - Adiciona produto ao carrinho.
- Se o usuário solicitou mais opções de estampa:
  - **Entrada** - Solicita estampas para IA Generativa (novamente).

### IA Generativa:
- **Saída** - Cria 5 estampas com a descrição dada.

# Confirmação do Pedido e Pagamento

![image](https://github.com/peaches-ai-clothing/Peaches_B2C/blob/main/fluxogramas/Confirmação_do_Pedido_Pagamento.png)
_Fluxograma do Processo (Confirmação do Pedido e Pagamento)_

## Lista de Atividades (Confirmação do Pedido e Pagamento)
### Cliente:
- **Entrada** - Confirma os itens do carrinho e prossegue para pagamento.
- **Entrada** - Insere dados de entrega (endereço e nome do destinatário).
- **Entrada** - Seleciona transportadora de sua preferência.
- **Entrada** - Seleciona forma de pagamento.
- **Entrada** - Insere dados de pagamento.
- Recebe confirmação do pedido.

### Peaches:
- **Saída** - Exibe o carrinho de produtos.
- **Saída** - Solicita dados de entrega (endereço e nome do destinatário).
- Calcula o frete nas transportadoras parceiras.
- **Saída** - Exibe opções de transportadoras com os valores dos fretes.
- **Saída** - Fornece opções de formas de pagamento.
- **Entrada** - Envia dados de pagamento para a API de pagamento.
- **Saída** - Envia confirmação do pedido ao cliente.

### API de Pagamento:
- **Saída** - Envia resposta de validação da transação (válido ou não válido) para a empresa.

# Envio e Rastreamento do Pedido

![image](https://github.com/peaches-ai-clothing/Peaches_B2C/blob/main/fluxogramas/Envio_Rastreamento.png)
_Fluxograma do Processo (Envio e Rastreamento do Pedido)_

## Lista de Atividades (Envio e Rastreamento do Pedido)
### Cliente:
- Visualiza as informações de rastreamento.
- Recebe o pedido da transportadora.

### Peaches:
- Confecciona o produto.
- **Saída** - Realiza a postagem na transportadora escolhida pelo cliente.
- **Saída** - Exibe informações de rastreamento ao cliente.
- **Saída** - Declara pedido como entregue.

### Transportadora:
- **Entrada** - Recebe o produto e o endereço do destinatário.
- **Saída** - Fornece informações de rastreamento.
- Entrega o pedido no endereço do destinatário.
- **Saída** - Notifica que o produto foi entregue.

# Avaliação do Produto

![image](https://github.com/peaches-ai-clothing/Peaches_B2C/blob/main/fluxogramas/Avaliação.png)
_Fluxograma do Processo (Avaliação do Produto)_

## Lista de Atividades (Avaliação do Produto)
### Cliente:
- **Entrada** - Escreve uma avaliação na página do produto.

### Peaches:
- **Saída** - Solicita avaliação do produto ao cliente.
- Exibe a avaliação na página do produto.


