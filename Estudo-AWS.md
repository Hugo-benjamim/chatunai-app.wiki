# Estudos para certificação AWS Practitioner

## Estrutura da prova
![image](https://github.com/Hugo-benjamim/chatunai-app/assets/20115470/05b3eda9-667a-442e-8b4d-0d10736839e1)

- Proposta da prova é avaliar se você é capaz de entender e expressar qual a importância e como a AWS funciona, não é técnico. Avaliar se você consegue tirar dúvidas sobre a Cloud, entendendo arquitetura, segurança e faturamentos

**70% de acerto para aprovação**

| domínio | % da prova |
| --- | --- |
| Conceitos de cloud | 28% |
| Segurança | 24% |
| Serviços da AWS | 36% |
| Faturamento e Preços | 12% |

## O que é Cloud?
- Entrega **Sob demanda** de recursos de computação através de uma **plataforma** e com **pagamento de acordo com o consumo**
- Mudança para modelo de despesa variável saindo do modelo de despesa de capital.
- Economia de escala e capacidade variável
- Distribuição global
- AWS possui IaaS, PaaS e SaaS

 **PaaS**: Aluguel de serviços de servidores apenas. Liberdade para uso do servidor a vontade <br>
 **PaaS**: Você fica responsável apenas pelo seu software <br>
 **SaaS**: Mais comum, o provedor fica responsável por tudo, e-mail, Netflix, etc

 **Public**: Convencional, cloud pública geral como AWS, GCP e Azure
 **Hybrid**: Mista da pública com estrutura de data center interna da empresa, caso do banco
 **Private**: Instalação em Data Center próprio que o cliente gere todo o processo

***

## Alcance AWS
- Regions: Locais com Data Center, São Paulo é um exemplo, a AWS não move dados entre regions sem pedido do cliente
- Avaliability Zones ou AZ: Zonas de disponibilidades, dentro das regions é o número de datacenters disponíveis. Por exemplo 3 em SP

![image](https://github.com/Hugo-benjamim/chatunai-app/assets/20115470/78546e68-01d0-45f1-96be-ffbeddb03be0)


### Avaliavility Zones
- Visa garantia alta disponibilidade com redundâncias
- Todas as regions tem no mínimo duas AZ, hospedam dados replicados para evitar quedas
- Disaster Recover
- Informações podem ficar retidas dentro apenas de um país, o que acontece no BR visando a LGPD

### Edge locations
- Espalhados ao redor do mundo, são pontos para replicação do CloudFront
- Garante menor latência possível, tendo nós onde não possuem AZs
- CloudFront é o serviço de CDN da AWS. CDN é Content Delivery Network


## Principais serviços
- Computação, Armazenamento, Redes e distribuição e banco de dados

## Como Acessar?
- Management console, acesso pela web padrão
- CLI, é possível acessar os produtos via linha de comando, facilitando a criação de scripts
- SDK, permite a integração com suas aplicações, tem suporte a diversas linguagens e ajuda demais na vida do desenvolvedor. Permite incorporar chamadas a AWS dentro da sua aplicação

## Resource Groups
- Pode ser criado grupos de recursos para facilitar disponibilidade de serviços para determinados grupos, por exemplo ter apenas CDN para equipe de design
- Pode-se criar tags para instâncias específicas do S3, EC2, etc. Visando isolar os usos e custos de determinados grupos
