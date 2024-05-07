# Diagrama de Sequencia:

![diagrama sequancia de pagamento drawio](https://github.com/yangcunwozuisao/Desenvolvimento-de-Sistema-II/assets/144182720/f52c22cf-156f-4b46-8418-a8fde480708d)
link:https://drive.google.com/file/d/1q1LU89zUKbRojxmUc_-nUy744BdJz7pY/view?usp=sharing

## Padrão Criador:
* Aplicado em:Sistema de E-commerce cria o objeto Futura.
![image](https://github.com/yangcunwozuisao/Desenvolvimento-de-Sistema-II/assets/144182720/ec0c6ced-3ba8-422b-b2ed-f82e0776c832)

Motivo: Apresentar a responsabilidade de criação da instância de classe Controlador,Neste caso, o Controlador tem todas as informações necessárias (detalhes do carrinho, informações de pagamento, status do estoque) para criar o Futura.

## Especialista na Informação:
* Aplicado em Carrinho e Estoque.

Motivo: Este padrão recomenda atribuir a responsabilidade a classes que têm a informação necessária para cumpri-la. 
* O Carrinho conhece os detalhes dos produtos selecionados, enquanto o Estoque conhece a disponibilidade dos itens,ao colocar a responsabilidade pela gestão e fornecimento de informações sobre produtos e estoque nessas classes, o sistema mantém a coesão, facilitando a manutenção e minimizando o acoplamento entre outras partes do sistema.

## Padrão Controlador 
* Aplicado em objeto Controlador

Motivo:É responsável para designar a responsabilidade de lidar com eventos do sistema a uma classe que representa um cenário de caso de uso a partir do ponto de vista do usuário,neste caso,o Controlador ao lidar com o processo de Fatura, desde o início com o cliente até a interação com outros sistemas como Estoque e Carrinho.
