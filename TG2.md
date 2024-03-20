# Modelo de Domínio

[link de diagrama de dominio](https://drive.google.com/file/d/1BILvWTvOWJfJZ0dQJ51AC66g33rohryR/view?usp=sharing)
* De acordo com o sumário do modelo de caso de uso:
"Quando o usuário terminou de visualizar o cardábio  do restaurante e selecionou um ou mais de um  produtos e realizou um pedido"
podemos afirmar que há classes conceituais commo:usuário,cardábio,restaurante,produto e pedido.

* Com a observação,podemos afirmar que o contexto e problema encontrado nesse padrão é semelhante com a padrão "E-commerce: Carrinho de Compras"

![image](https://github.com/yangcunwozuisao/Desenvolvimento-de-Sistema-II/assets/144182720/93bf0bce-cea3-4225-925f-170aab9f6242)

por isso,as classes como "produto","pedido" e "carrinho" podem ser adaptado com a padrão.


* Durante o precesso de entrega ,é necessário ter uma classe que realiza a entrega dos alimentos,de acordo com a lista de categoria,a categoria "Papéis de pessoas ou organizações relacionadas à transação; atores no caso de uso" ,as classes "entregador" e "funcionárioRestaurante" é essencial durante o processo.


# Prototipação:

![image](https://github.com/yangcunwozuisao/Desenvolvimento-de-Sistema-II/assets/144182720/5cb172eb-3d15-402c-b4bc-992779b532df)

link da figma:https://www.figma.com/file/uLv8hod23rJTpv102f5EFi/DESENVOLVIMENTO-DE-SISTEMA-II?type=design&node-id=0%3A1&mode=design&t=ivvw9YOg4onPfacP-1

## HomePage(página 1):
![image](https://github.com/yangcunwozuisao/Desenvolvimento-de-Sistema-II/assets/144182720/741e7b57-e0b3-4928-985a-b528ed576fde)

* O espaço 2.1 estabelece um icone de "usuário" que exerce a função de esclarecer e alterar os dados do usuário.
* O espaço 2.2 apresenta uma janela da navegação cujo função de fornecer as comidas,restaurantes e outros produtos que usuários desejam buscar.
* O espaço 2.3 é um conjunto de classifição de serviço que o aplicativo fornece(exemplo:restaurante e mercado com icone diferente que direcionar usuário ao páginas diferentes).
* O espaço 2.4 é constituido com vária restaurantes recomendados para usuário de acordo com feedback.

## Página de navegação(página 1.1):
![image](https://github.com/yangcunwozuisao/Desenvolvimento-de-Sistema-II/assets/144182720/453f2727-47fd-4cae-a64b-10367792665e)

Após de clicar a seta vermelha,o usuário é direcionado para uma pagina que é feito para apresentação de localização atual de entregador e usuário,a fim de deixar o usuário acompanhar o seu pedido e evitar os riscos possíveis.

## Página de configuração (página 1.2):
![image](https://github.com/yangcunwozuisao/Desenvolvimento-de-Sistema-II/assets/144182720/2a586bf1-d6c5-44b3-a8af-e841a2c23ab3)

Essa é uma página de configuração que tem a função de permitir que os usuários personalizem suas preferências, ajustem configurações de privacidade e segurança, integrem serviços externos, gerenciem suas contas e acessem configurações avançadas. Essa funcionalidade proporciona aos usuários controle sobre como o sistema se comporta e interage com eles, garantindo uma experiência mais personalizada e adaptada às suas necessidades individuais.

## Página de Chat(página 1.3):
![image](https://github.com/yangcunwozuisao/Desenvolvimento-de-Sistema-II/assets/144182720/54731431-6d41-4869-9aa1-c3daf2c4a3a5)

Essa página é feito para facilitar a comunicação entre os usuários, restaurantes e entregadores,incluem acompanhamento de pedidos em tempo real, suporte ao cliente para resolver problemas e responder a consultas, personalização de pedidos, solicitação de feedback e avaliações, compartilhamento de informações sobre o status da entrega, promoções e ofertas especiais, integração com sistemas de pagamento, e possivelmente assistência automatizada por meio de chatbots para perguntas frequentes. 