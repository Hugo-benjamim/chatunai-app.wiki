Preços de EC2 variam de acordo com o tipo de máquina e modalidade de preço

Modelo on demand: você paga com o uso, preço por hora, sistema mais simples

Spot: sistema de leilão, ociosidade das máquinas gera leilões para conseguir mais computação. Máquina disponibilizada por um período. Escalar em determinados momentos do dia.

Dedicado: serviço dedicado, servidor próprio na AWS.

Oferece imagens padrões com sistemas operacionais, as AMI Amazon Machine Image.

Reserved: máquina reservada por anos, tem desconto no preço ao fazer reservas, pagamento a vista ou mensal. Comprometimento no uso.

## EBS
Elastic block store

Disco da máquina virtual, onde armazenam as informações da máquina, sistema operacional, etc

4 tipos de discos, SSD ou HDD

SSD gp2 - padrão

SSD prov iops - define input output

HDD throughput - grandes armazenamentos e com trocas rápidas, comum para big data

Cold HDD - arquivos, tipo glacier

Permite encriptação

Permite snapshots