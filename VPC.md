Virtual private cloud: Rede privada dentro da cloud. A aws cria uma rede particular para as suas máquinas na nuvem
Tipos de rede:  
**Padrão**: Criada na criação de uma conta, é criada uma em cada região, com configurações básicas mas com possibilidade de adicionar novas funcionalidades  
**Não Padrão**: Redes adicionais diferentes da padrão, customizável por região

**Sub nets**: para cada uma das zonas de disponibilidade, South America tem 3 por exemplo AZ-1,2, etc. Pode ser customizada de modo individual:  
![image](https://github.com/user-attachments/assets/fc29d64f-7b42-49c2-87bc-a27809d648c2)

### Elementos
**Route tables**: para as rotas, controla o tráfego nas subnets  
**IGW**: Internet Gateway, configura como a vpc vai conectar a internet ou não  
**NAT gateway**: Mesma coisa porém para as sub nets  
**NACL**: Network access control list, controla que acessa as subnets, é o caminho oposto do nat e IGW, enquanto eles configuram a saída o NACL configura a entrada  
**Security Groups**: Configura o acesso a instâncias do EC2 ou RDS (banco de dados), funciona como firewall

### VPN Gateway
Cria um private link entre a cloud e a sua rede interna para casos de data centers locais, cloud hibrida do itau por exemplo