# desafio-aws-totvs-DIO
RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 07 de Junho de 2026
Empresa: Abstergo Industries 
Responsável: Fabio L Cardoso

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Seu Nome Aqui. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- **Amazon EC2 Spot Instances**
- **Foco da ferramenta:** Otimização de custos de computação.
- **Descrição de caso de uso:** Migração dos ambientes de testes (homologação) e microsserviços tolerantes a falhas para instâncias Spot, aproveitando a capacidade ociosa da AWS com descontos de até 90% em comparação ao preço sob demanda.

Etapa 2: 
- **Amazon S3 Intelligent-Tiering**
- **Foco da ferramenta:** Gerenciamento automático de custos de armazenamento.
- **Descrição de caso de uso:** Configuração da classe de armazenamento Intelligent-Tiering nos buckets de arquivos e logs da empresa. A ferramenta move automaticamente os dados que não são acessados há mais de 30 dias para camadas de arquivos frios, reduzindo o custo de armazenamento sem impactar a performance quando houver necessidade de acesso.

Etapa 3: 
- **AWS Budget & Cost Explorer**
- **Foco da ferramenta:** Monitoramento, governança e alertas de gastos.
- **Descrição de caso de uso:** Implementação de alertas automatizados de orçamento que disparam e-mails para a equipe técnica caso os gastos projetados ultrapassem 80% do teto mensal estipulado, evitando surpresas na fatura e identificando recursos ociosos.

## Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado uma redução estimada de até 40% nos custos de infraestrutura em nuvem, o que aumentará a eficiência financeira e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos
- [Link para a Documentação do AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/)
- [Link para Guia de Spot Instances](https://aws.amazon.com/ec2/spot/)

Assinatura do Responsável pelo Projeto:
Fabio L Cardoso

