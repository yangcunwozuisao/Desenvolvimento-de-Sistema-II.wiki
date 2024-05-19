# Diagrama de Componenentes:
![diagrama de componenente drawio](https://github.com/yangcunwozuisao/Desenvolvimento-de-Sistema-II/assets/144182720/a9dc29ca-513d-4e50-8128-e2b9226a245c)
link:https://drive.google.com/file/d/1nk8fNUDMGYmxGEl0ZVD3JfYHBspughD-/view?usp=sharing

# Motivo das Conexões:
* Interface de Usuário e Gerenciador de Produtos:A interface de usuário precisa acessar as funcionalidades de gerenciamento de produtos para permitir que o usuário realize operações como adicionar, remover, atualizar ou visualizar produtos,o Gerenciador de Produtos encapsula toda a lógica de negócios relacionada aos produtos.
* Gerenciador de Produtos e SGBD:O Gerenciador de Produtos precisa acessar o banco de dados para realizar operações CRUD (Create, Read, Update, Delete) nos produtos,todas as informações sobre os produtos, como nome, preço, descrição, quantidade em estoque, são armazenadas no banco de dados.
* SGBD e Sistema de Autenticação: Necessário para validar se o usuário possui permissão para realizar certas operações.
* Sistema de Relatórios e SGBD: O Sistema de Relatórios precisa acessar os dados armazenados no banco de dados para gerar relatórios precisos,os relatórios podem incluir informações sobre vendas, estoque, desempenho de produtos, etc.
* Gerenciador de Produtos e Gerenciador de Estoque:Para manter o controle do estoque dos produtos,o Gerenciador de Estoque atualiza as quantidades disponíveis de cada produto conforme as vendas são feitas ou novos estoques são adicionados.
* Gerenciador de Produtos e Sistema de Pagamentos:Para processar transações de pagamento,o Sistema de Pagamentos gerencia todas as operações financeiras, incluindo a validação de métodos de pagamento, processamento de transações e emissão de recibos.
* Notificador e Gerenciador de Produtos: Para enviar notificações aos usuários sobre ações relevantes (ex.: confirmação de pedido, atualização de status).