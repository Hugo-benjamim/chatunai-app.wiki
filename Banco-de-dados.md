Diversos serviços para bancos de dados, desde noSQL até de big data, etc

Os três principais são:

| Nome | Resumo |
| --- | --- |
| Dynamo DB | Serverless, noSQL |
| RDS | Relacional, alta performance e baixo custo, pode ser usado Postgre, Mysql, oracle, Amazon Aurora, MariaDB e SQL Server |
| RedShift | Dataware house, não é relacional, colunar, usado para big data, criação de data lakes |

## Dynamo DB
Banco de dados mais utilizado na AWS, é não relacional, baseada em chave valor. Parece um arquivo JSON.  
Toda a infraestrutura, disponibilização e rede é gerenciada pela aws, facilita o uso. Pode ser disponibilizada em diversas regiões e zonas de disponibilidade.  
Possui controle de acesso e os dados são criptografados
Coleta métricas e disponibiliza no cloudWatch  
Custos on demand, baixo custo
Backups em determinados tempos, é possível determinar vida útil dos dados  

**DAX: Dynamo DB accelerator**: possui forma própria de gerir cache e memória, agilizando as querys e economizando processamento além de aumentar a disponibilidade. Bom para requests em excesso  
Pode-se criar índices para facilitar as buscas, igual ao sql.
Pode ser rodado local, possui triggers para quando acontecer alterações no banco de dados