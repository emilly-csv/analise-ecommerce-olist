# analise-ecommerce-olist
## 1. Sobre o projeto

Este projeto tem como objetivo analisar dados públicos de um e-commerce brasileiro, utilizando o Microsoft Excel e suas ferramentas complementares para desenvolver um projeto completo de Análise de Dados. A proposta é demonstrar como essas ferramentas podem ser utilizadas em diferentes etapas do processo analítico, desde a extração e transformação dos dados até a modelagem, criação de indicadores e desenvolvimento de dashboards.
 
## 2. Fonte de dados 

Os dados utilizados neste projeto foram obtidos no Kaggle, a partir do conjunto de dados Brazilian E-Commerce Public Dataset by Olist.  

Fonte: [Brazilian E-Commerce Public Dataset by Olist - Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). 

O conjunto de dados contém informações sobre pedidos, clientes, produtos, pagamentos e avaliações. Para este projeto, foram selecionadas as bases mais relevantes para o escopo da análise.
As bases utilizadas foram:

-  _olist_customers_dataset.csv_ - informações sobre os clientes. 
-  _olist_order_items_dataset.csv_ - informações sobre os itens dos pedidos, incluindo preços e identificadores dos produtos.
-  _olist_order_payments_dataset.csv_ - formas de pagamento utilizadas e valores pagos.
-  _olist_order_reviews_dataset.csv_ - avaliações realizadas pelos clientes e suas respectivas notas.
-  _olist_orders_dataset.csv_ -  informações sobre os pedidos, incluindo status e datas das etapas de entrega.
-  _olist_products_dataset.csv_ - informações sobre os produtos, incluindo categorias e dimensões.

## 3. Ferramentas utilizadas

- Microsoft Excel - criação de tabelas dinâmicas e desenvolvimento dos dashboards.
- Power Query - extração, limpeza e transformação dos dados.
- Power Pivot - modelagem de dados e criação de relacionamentos entre as tabelas.
- DAX - criação de medidas e indicadores para as análises.

## 4. Etapas do projeto 

### 4.1 - Extração de dados 

Os arquivos disponibilizados em formato CSV foram importados diretamente para o Power Query, iniciando o processo de preparação dos dados para análise.

### 4.2 - Limpeza e transformação dos dados 

No Power Query, foram realizadas verificações e transformações para preparar as bases para a modelagem e as análises, incluindo:

- Verificação e ajuste dos tipos de dados.
- Identificação de valores nulos nas colunas relevantes.
- Validação das colunas utilizadas como chaves primárias.
- Verificação e tratamento de campos de data.
- Ajuste dos tipos de dados numéricos, incluindo valores monetários.
- Padronização de nomes e organização das etapas de transformação.
  
As etapas foram renomeadas para facilitar a identificação e a manutenção do processo de tratamento.

Evidência do tratamento dos dados:

![Tratamento de dados no Power Query](imagens/tratamento-de-dados.png)

### 4.3 - Modelagem de dados 
 
A modelagem foi realizada no Power Pivot, estabelecendo os relacionamentos entre as tabelas de acordo com suas chaves primárias e estrangeiras.
Os relacionamentos foram definidos conforme a estrutura dos dados, permitindo integrar informações de clientes, pedidos, itens, produtos, pagamentos e avaliações. O modelo de dados possibilitou a análise conjunta das diferentes bases, reduzindo a necessidade de mesclar tabelas e facilitando a criação de tabelas dinâmicas e indicadores.

Evidência da modelagem de dados:

![Modelagem de dados com Power Pivot](imagens/modelagem-de-dados.png)

### 4.4 - Criação de medidas e indicadores 

Foram criadas medidas utilizando DAX para responder às perguntas de negócio definidas para o projeto.

#### Vendas 
- Qual foi a receita total?
- Quantos pedidos foram realizados?
- Qual foi o ticket médio dos pedidos?
- Como foi o desempenho das vendas em cada mês do ano?
- Como as vendas se comportaram ao longo do tempo?
- Quais estados apresentaram maior faturamento?
- Quais estados registraram maior quantidade de pedidos?
- Quais estados apresentaram maior ticket médio?

#### Clientes e produtos 

- Quais foram as categorias de produtos mais vendidas?
- Qual foi o número de clientes?
- Quantos clientes realizaram mais de uma compra?

#### Pagamentos, logística e avaliações

- Quais foram as formas de pagamento mais utilizadas?
- Qual foi a proporção de pedidos entregues no prazo e com atraso?
- Qual o tempo médio de entrega, em dias?
- Qual foi a taxa de pedidos entregues com atraso?
- Qual foi a nota média das avaliações?
- Qual foi quantidade de avaliações recebidas para cada nota?

### 4.5 - Desenvolvimento dos dashboards

Inicialmente, foram elaborados protótipos para organizar a disposição dos gráficos e indicadores-chave de desempenho (KPIs). Os dashboards foram desenvolvidos no Excel com foco na organização visual, na facilidade de interpretação e na apresentação dos principais resultados. As planilhas foram configuradas para que cada dashboard pudesse ser visualizado em uma única página, sem necessidade de rolagem.

## 5 - Dashboards

O projeto foi organizado em três dashboards, agrupando os indicadores por área de análise.

### 5.1 - Vendas

Dashboard voltado à análise do desempenho comercial, contemplando receita total, quantidade de pedidos, ticket médio, evolução das vendas e comparações entre os estados e os meses.

![Dashboard vendas](imagens/dash-vendas.png)

### 5.2 - Clientes e produtos

Dashboard dedicado à análise da quantidade de clientes, recorrência de compras e categorias de produtos com maior quantidade de itens vendidos.

![Dashboard Clientes e produtos](imagens/dash-clientes.png)

### 5.3 - Pagamento, logística e avaliações

Dashboard que reúne informações sobre as formas de pagamento, o tempo médio de entrega, os atrasos logísticos e as avaliações dos clientes.

![Dashboard Pagamento, logística e avaliações](imagens/dash-pagamentos.png)

## 6 - Principais indicadores analisados

Os indicadores foram utilizados para avaliar diferentes aspectos do e-commerce:

- Desempenho comercial: receita total, quantidade de pedidos e ticket médio.
- Comportamento dos clientes: quantidade de clientes e recorrência de compras.
- Desempenho dos produtos: categorias com maior quantidade de itens vendidos.
- Pagamentos: participação das diferentes formas de pagamento.
- Logística: tempo médio de entrega e percentual de pedidos atrasados.
- Satisfação dos clientes: nota média e distribuição das avaliações.

## 7 - Principais insights

A análise dos dados permitiu identificar padrões relevantes sobre o desempenho do e-commerce:

- Formas de pagamento: o cartão de crédito foi a forma de pagamento mais utilizada pelos clientes.
- Logística: o tempo médio entre a compra e a entrega foi de aproximadamente 12 dias.
- Avaliações: as notas apresentaram predominância de avaliações positivas.
- Produtos: foi possível identificar as categorias com maior quantidade de itens vendidos.
- Distribuição geográfica: a análise por estado permitiu identificar as regiões com maior volume de pedidos e faturamento.

Esses resultados podem auxiliar na identificação de oportunidades de melhoria, no planejamento de ações comerciais e no acompanhamento do desempenho logístico e da satisfação dos clientes.

## 8 - Como acessar o projeto 

Para visualizar o projeto, acesse o repositório no GitHub e baixe o arquivo Excel disponibilizado na seção de arquivos do repositório.

1 - Acesse o repositório.  
2 - Baixe o arquivo .xlsx do projeto.  
3 - Abra o arquivo no Microsoft Excel.  
4 - Utilize o menu de navegação para acessar os dashboards disponíveis.

Requisitos: Microsoft Excel com suporte ao Power Query, Power Pivot e aos recursos utilizados no arquivo.

## 9 - Aprendizados

O desenvolvimento deste projeto permitiu aprofundar meus conhecimentos em ferramentas de análise de dados do Microsoft Excel, especialmente:

- Extração, limpeza e transformação de dados com Power Query.
- Modelagem de dados e criação de relacionamentos com Power Pivot.
- Criação de medidas e indicadores utilizando DAX.
- Desenvolvimento de tabelas dinâmicas e dashboards para visualização de dados.
- Organização e análise de dados para responder a perguntas de negócio.
- Comunicação dos resultados por meio de gráficos e indicadores.

Este projeto contribuiu para consolidar conhecimentos técnicos e aplicar, na prática, diferentes etapas de um processo de Análise de Dados.

## 10 - Autoria e direitos autorais 

Projeto desenvolvido para fins educacionais e de portfólio profissional.

A reprodução deste trabalho como se fosse de autoria própria não é autorizada.

**Fonte dos dados:** Olist — Kaggle.
