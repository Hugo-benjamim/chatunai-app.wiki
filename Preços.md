Paga-se pela utilização (pay as you go)
Desconto por escala, quanto mais usa maior o desconto, a forma de cobrança varia por serviço e regiões.
> Tipos de cobrança: On demand, Reserved, Spot que é o leilão de commputação não usada e saving plans que são os contratos a longo prazo
 
Alguns serviços tem free tier, gratuidade por alguma capacidade.
Dados de entrada não são cobrados, não cobra upload, cobra na saída

> Cobrança com três grandes pilares: Armazenamento, computação e rede

Acesso sempre ao /pricing
**Calculadora de preços** agora abrange tudo, e tem três tipos de cobrança ao EC2, on demand, reserved e spot que é o método de leilão bom para processamentos batchs e coisas não urgentes

## Modelo free tier
Costuma cair na prova, nível gratuito tem uma quantidade específica de uso nos produtos.
Pode ser gratuito pra sempre, gratuito por 12 meses ou por um período de testes específico, varia de acordo com produto

## Calculadora
AWS pricing calculator, permite testar configurações para estimar preços. Passando quantidades estimadas de acesso e consumo. Pode testar com instâncias reservadas e etc.

Monitoramento de custos na aba de billing. É possível criar um orçamento para alertar quando chegar a determinado valor, para não exceder os valores.
Pode ser usado para reservar custos, utilização dos serviços ou para instâncias reservadas.  
Ele avisa se o budget estiver próximo de ultrapassar, pode ser mensal, anual ou a cada tri. Você pode colocar limitação fixa a cada mês ou budgets diferentes a cada mês.
A parte de monitoramento pode fazer previsões (forecasting) do custo mensal baseado no quanto já foi gasto até determinado momento, os alertas podem ser baseados em forecasting ou no valor atual se ultrapassar um limite (threshold).

### Baseado em uso
Pode ser analisando um grupo de serviços ou num serviço em particular, como por exemplo uso dos buckets. Pode-se criar alertas baseados em custo atual e forecasts também

# Cost explorer
Ferramenta para facilitar a projeção e estimativa do custo de uma infraestrutura a qualquer momento