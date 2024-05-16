| Identificação | UC-07 Visualizar carrinho de produtos |
|--|--|
| Função | Permitir que o cliente visualize todos os produtos que adicionou em seu carrinho. |
| Atores | Cliente |
| Pré-condição | Não há |
| Pós-condição | Não há |
| Fluxo Principal | 1- O cliente, a partir de qualquer página, seleciona o ícone de carrinho.<br>2- O sistema carrega a página de carrinho do cliente, exibindo todos os produtos que ele adicionou em seu carrinho e seu valor total (em reais).<br> |
| Fluxo Alternativo | Não há |
| Fluxo de Exceção | 1- O cliente, a partir de qualquer página, seleciona o ícone de carrinho.<br>2- Caso nenhum produto tenha sido adicionado ao carrinho previamente, ou seja, caso o carrinho esteja vazio, o sistema notifica o cliente com a mensagem: “O carrinho está vazio”, e não muda de página.<br><br>1- O cliente, a partir de qualquer página, seleciona o ícone de carrinho.<br>2- Caso o cliente tenha perdido a conexão com o site, será exibida a mensagem de erro: “Não foi possível carregar o carrinho! Tente novamente mais tarde.”|