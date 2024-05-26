# Diagrama de pacote 👍 
![image](https://github.com/yangcunwozuisao/Desenvolvimento-de-Sistema-II/assets/144182720/e1b59156-9083-43f6-a250-0ad2c9e25c66)
Link:https://drive.google.com/file/d/1P11kkpg1ad5re6FKqwYPVpZrOyjTQlgY/view?usp=sharing

# Descrição da Arquitetura do Sistema
A arquitetura do sistema é baseada na Arquitetura Limpa (Clean Architecture), que organiza o código em torno de anéis concêntricos, cada um representando uma camada diferente do sistema. Esta arquitetura facilita a separação de preocupações, a testabilidade e a manutenção do código. A seguir, a descrição de cada camada e os pacotes contidos nela:

## 1. Camada de Interfaces (Interface Layer)
Responsável pela interação com o usuário e pela comunicação externa do sistema. Esta camada inclui os módulos que lidam diretamente com a interface do usuário e notificações.

### Interface de Usuário (UI): Módulo que gerencia a interação do usuário com o sistema, incluindo interfaces gráficas e outros meios de entrada e saída de dados.
### Notificador: Módulo responsável por enviar notificações aos usuários, seja via e-mail, SMS, ou outras formas de comunicação.
## 2. Camada de Casos de Uso (Use Cases Layer)
Contém a lógica específica dos casos de uso do sistema. Esta camada orquestra as operações solicitadas pela camada de interface e delega as tarefas necessárias às camadas inferiores.

### Sistema de Relatórios: Gerencia a criação e distribuição de relatórios baseados nos dados do sistema.
### Gerenciador de Produtos: Responsável pela administração dos produtos no sistema, incluindo a adição, atualização e remoção de produtos.
### Gerenciador de Estoque: Controla o estoque dos produtos, monitorando entradas e saídas e mantendo os níveis de estoque adequados.
### Sistema de Pagamentos: Lida com as transações financeiras dentro do sistema, incluindo o processamento de pagamentos e a gestão de faturas.
### Sistema de Autenticação: Gerencia a autenticação de usuários, garantindo que apenas usuários autorizados tenham acesso ao sistema.
## 3. Camada de Domínio (Domain Layer)
Gerencia a lógica de negócios principal do sistema. Esta camada contém as regras de negócios e as entidades fundamentais que representam os dados do sistema.

### Negócio: Módulo que encapsula as regras de negócios e as operações que são centrais para o funcionamento do sistema.
## 4. Camada de Infraestrutura (Infrastructure Layer)
Fornece suporte técnico e de infraestrutura necessário para o funcionamento do sistema. Esta camada inclui os módulos responsáveis pelo acesso a dados e integração com outros sistemas.

### SGBD (Sistema de Gerenciamento de Banco de Dados): Módulo responsável pelo gerenciamento do banco de dados, incluindo a execução de consultas e a manutenção dos dados armazenados.
DataBase: Representa a estrutura de dados e as tabelas no banco de dados.