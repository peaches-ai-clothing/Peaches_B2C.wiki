## Requisitos Funcionais ##
| ID  | Descrição do Requisito |
| ------------- | ------------- |
| RF01 | O sistema deve realizar o cadastro do cliente |
| RF02 | O sistema deve realizar a checagem do login do cliente |
| RF03 | O sistema deve exibir o catálogo de produtos |
| RF04 | O sistema deve ordenar os produtos de acordo com sua popularidade/procura |
| RF05 | O sistema deve exibir a página do produto selecionado pelo cliente |
| RF06 | O sistema deve fornecer opções de tamanho e cor para o produto |
| RF07 | O sistema deve solicitar a descrição do estilo da estampa |
| RF08 | O sistema deve solicitar para IA Generativa as estampas com a descrição fornecida pelo cliente |
| RF09 | O sistema deve exibir as estampas geradas pela IA Generativa e solicitar a escolha para o cliente |
| RF10 | O sistema deve adicionar o produto ao carrinho |
| RF11 | O sistema deve exibir novas estampas caso o cliente solicite |
| RF12 | O sistema deve exibir o carrinho de produtos do cliente |
| RF13 | O sistema deve solicitar os dados de entrega do cliente |
| RF14 | O sistema deve fornecer opções de frete das transportadoras parceiras |
| RF15 | O sistema deve fornecer opções de formas de pagamento |
| RF16 | O sistema deve validar a transação e debitar da forma de pagamento selecionada |
| RF17 | O sistema deve enviar a confirmação do pedido ao cliente  |
| RF18 | O sistema deve enviar a lista de pedidos para a equipe de confecção |
| RF19 | O sistema deve exibir as informações de rastreamento ao cliente |
| RF20 | O sistema deve declarar o pedido como entregue ao cliente |
| RF21 | O sistema deve solicitar para o cliente uma avaliação do produto |
| RF22 | O sistema deve exibir as avaliações dos clientes na página do produto |

## Requisitos Não Funcionais ##
| ID  | Descrição do Requisito |
| ------------- | ------------- |
| RNF01 | Usuários do sistema devem se autenticar com login e senha para comprar um produto |
| RNF02 | O sistema deve ser multiplataforma e funcionar em diversos sistemas operacionais (Windows, Linux, Android, IOS) |
| RNF03 | Todas as telas devem ser carregadas em até 4 segundos |
| RNF04 | O sistema deve estar disponível 24/7 |
| RNF05 | A descrição da estampa fornecida pelo usuário deve ter, no máximo, 200 caracteres |
| RNF06 | O sistema será hospedado em uma máquina virtual Oracle Cloud |
| RNF07 | As páginas web devem ser implementadas usando as linguagens de marcação HTML e CSS e linguagem de programação JavaScript |
| RNF08 | O servidor web deve ser implementado utilizando o framework Flask e linguagem Python |
| RNF09 | O sistema deve utilizar a IA Generativa da OpenAI |

## Stakeholders ##
- <u>Clientes</u>: podem se cadastrar no sistema e realizar a compra de camisetas personalizadas.
- <u>Empresas fornecedoras das camisetas</u>: fornecerão a matéria prima para as roupas comercializadas no sistema marketplace.
- <u>API de Pagamento</u>: é responsável pelas transações entre cliente e o marketplace.
- <u>Equipe de estamparia</u>:  receberá a lista de pedidos do sistema e estampará as camisetas com as estampas especificadas.
- <u>Transportadoras</u>: realizará a entrega do produto e deverá fornecer informações de rastreamento do pedido.
- <u>OpenIA (mantenedora da inteligência artificial generativa)</u>: fornecerá a tecnologia de IA generativa por um custo determinado.
- <u>Oracle (empresa de hospedagem em nuvem)</u>: realizará a hospedagem do sistema na nuvem, por um custo determinado.