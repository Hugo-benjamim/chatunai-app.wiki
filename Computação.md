Preços de EC2 variam de acordo com o tipo de máquina e modalidade de preço

Modelo on demand: você paga com o uso, preço por hora, sistema mais simples

Spot: sistema de leilão, ociosidade das máquinas gera leilões para conseguir mais computação. Máquina disponibilizada por um período. Escalar em determinados momentos do dia.

Dedicado: serviço dedicado, servidor próprio na AWS.

Oferece imagens padrões com sistemas operacionais, as AMI Amazon Machine Image.

Reserved: máquina reservada por anos, tem desconto no preço ao fazer reservas, pagamento a vista ou mensal. Comprometimento no uso.

## EBS
Elastic block store

Disco da máquina virtual, onde armazenam as informações da máquina, sistema operacional, etc

4 tipos de discos, SSD ou HDD:
| Tipo | Explicação |
| :---: | :---: |
| SSD gp2 | padrão |
| SSD prov iops | define input output |
|HDD throughput | grandes armazenamentos e com trocas rápidas, comum para big data |
| Cold HDD | arquivos, tipo glacier |

Os discos permitem encriptação e permitem snapshots para facilitar o compartilhamento

### AMI
**Amazon Machine Image**: Imagem para a máquina virtual do EC2, é uma distro do linux da versão da Amazon
Os sistemas operacionais podem ser vários, possuem versões do linux, windows, etc.

### Instância
Possuem diversos tipos de máquinas, com quantidades especificas de RAM, CPU e rede. Versão gratuita é mais fraca. Diversas configurações como IP público, grupo de rede, etc  
Key pair define a forma de acesso à maquina, é uma chave de segurança para que consigamos conectar na máquina, estilo chave ssh do git.  
Podemos criar security groups para ter redes de computadores conectados, é o firewall que faz o controle do acesso

# AWS Compute Optimizer
É uma espécie de advisor que usa machine learning para detectar e sugerir otimizações no uso da computação, como melhor distribuição do EC2, ou instâncias EBS ou tráfego de rede. Analisa métricas de utilização dos usuários

# Kinesis
É um serviço de computação, mas é serverless que processa em tempo real quantidades enormes de dados, faz ingestão, processamento e retorna análises. Bom para IoT, Big Data e coisas do tipo.