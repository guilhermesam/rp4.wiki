# Especificação de Requisitos de Software - Sistema de Leilão Via Internet

## 1. Introdução

### 1.1 Propósito
O sistema de leilão via internet tem como objetivo realizar leilões de forma virtual, possibilitando a aquisição e venda de itens através da internet.

### 1.2 Público alvo
O sistema possui como público alvo todas as pessoas que possuem interesse em adquirir itens, independente de sua localização, permitindo a aquisição de itens dos mais diversos lugares do mundo, bem como aquelas que desejam vender algum item que esteja em suas posses e buscam uma maneira segura e eficaz de fazê-lo.

### 1.3 Escopo do produto
O sistema de leilão via internet surge no contexto de automação de leilões, facilitando o contato entre vendedores e potenciais compradores, removendo questões impeditivas como deslocamento físico, aglomerações (considerando o panorama da pandemia de COVID-19) ao fornecer um sistema web destinado especificamente para leilões.

## 2. Visão Geral do Produto

### 2.1 Perspectiva do Produto
O sistema de leilão online surgiu durante o período pandêmico causado pelo COVID-19, onde a principal precaução a ser tomada era o distanciamento social. Uma vez que a maioria dos leilões eram realizados de forma presencial, o que era inviável durante o período, viu-se a necessidade de um sistema de leilões que possibilitasse às pessoas de participar de leilões ou de leiloar itens através da internet e na segurança de suas casas.

### 2.2 Funções do Produto
O sistema de leilão online deve ser capaz de executar as seguintes funções para usuários que buscam adquirir algum item no leilão :
- Gerenciamento de usuário;
- Acesso a todas as seções de um leilão que não estejam encerradas ;
- Sistema de lances em tempo real;
- Conversor de moedas; 
- O sistema deve garantir que a pessoa que deu o maior lance antes do leilão encerrar seja o ganhador do item;
- O sistema deve garantir que o ganhador pague o valor pelo item.
- O sistema deve ser capaz de executar as seguintes funções para o usuário definido como leiloeiro:
- Criar um novo leilão, iniciar e finalizar uma sessão do leilão;
- Gerenciar os itens de um leilão.

Também deve ser desenvolvido um subsistema de gerenciamento de negócios:
- O sistema deve fornecer uma ferramenta de contabilidade;
- O sistema deve possuir um setor de recursos humanos;
- O sistema deve possuir uma ferramenta para folha de pagamento.

### 2.3 Características do Usuário
| Classe      | Descrição                                                                                                      |
|-------------|----------------------------------------------------------------------------------------------------------------|
| Leiloeiro   |  O leiloeiro pode criar e gerenciar novas sessões de leilões virtuais.                                         |
| Funcionário |  O funcionário tem acesso à funcionalidades relacionadas a recursos humanos e contabilidade.                   |
| Cliente     | O cliente pode participar de leilões, seja apenas como espectador ou efetivamente buscando adquirir o produto. |

### 2.4 Ambiente operacional
O presente sistema deverá operar em ambiente web por meio de um site, que deve operar em diferentes navegadores e plataformas, tanto desktop quanto mobile.

### 2.5 Restrições de design e implementação
Por se tratar de um sistema web e de lances em tempo real deve-se garantir que somente pessoas que possuem uma boa conexão com a internet tenham acesso ao leilão.
Também deve-se garantir que o site tenha suporte a diversos idiomas, uma vez que trata-se de um sistema que será disponibilizado em diversos países.

## 3. Requisitos de interface externa

### 3.1 Interfaces de Software
Por se tratar de um sistema distribuído a comunicação entre usuário e a aplicação será feita através de um middleware, que deverá possuir as seguintes camadas :
	
**Camada de execução:** Camada de mais alto nível, fornecendo funcionalidades diretamente ligadas aos requisitos do sistema.

- Gerenciador de conexões: Módulo responsável por garantir que apenas aqueles usuários que possuem conexões de banda larga consigam acessar um leilão;
- Sistema de credibilidade : Apenas usuários com nome limpo podem acessar uma página do leilão.
- Mensageiro: Middleware responsável por garantir uma troca de mensagens rápidas entre cliente e servidor, uma vez que o sistema de leilão online ocorre em tempo real;

**Camada de segurança:** Camada responsável por garantir a segurança dos usuários do leilão, garantindo que o site acessado pelo usuário realmente seja a página oficial do leilão. Também deve garantir que os lances sejam realizados por uma pessoa e que os itens adquiridos sejam destinados ao seu verdadeiro comprador.

- Rastreamento: Mecanismo de segurança que deve garantir a integridade e veracidade da página do leilão;
- Proteção contra invasões: Módulo responsável por garantir que um usuário possa acessar somente a sua conta, e que seus lances sejam devidamente contabilizados;

**Camada de serviços:** Camada responsável pelo processamento de dados.

O sistema também deve conter um subsistema de gerenciamento, que será responsável por gerência de recursos humanos.

### 3.2 Interfaces de Comunicação
Por se tratar de um sistema web, utilizando de frequentes trocas de informações pessoais sensíveis, tais como senhas, cartões de crédito, etc., o protocolo de comunicação utilizado no sistema será o HTTPS (Hypertext Transfer Protocol Secure), visando aumentar a segurança nas trocas de informação entre o usuário e os servidores evitando, assim, que pessoas mal-intencionadas interceptam a troca de dados.

## 4. Funcionalidades do sistema

### 4.1 Requisitos funcionais
|Identificador| RF 1                                                                                                           |
|-------------|----------------------------------------------------------------------------------------------------------------|
| Nome        | Manter usuário                                                                                                 |
| Versão      | 1.0                                                                                                            |
| Descrição   | O sistema deve realizar todas as ações de gerenciamento de usuários.                                           |
| Regra de negócio   | -                                                                                                       |

|Identificador| RF 2                                                                                                           |
|-------------|----------------------------------------------------------------------------------------------------------------|
| Nome        | Efetuar login                                                                                                  |
| Versão      | 1.0                                                                                                            |
| Descrição   | O usuário deve conseguir acessar sua conta no sistema através de seus dados cadastrais.                        |
| Regra de negócio   | RN1                                                                                                     |

|Identificador| RF 3                                                                                                           |
|-------------|----------------------------------------------------------------------------------------------------------------|
| Nome        | Participar de leilão                                                                                           |
| Versão      | 1.0                                                                                                            |
| Descrição   | O usuário deve ser capaz de buscar por todos os leilões em andamento; O usuário devidamente cadastrado e sem irregularidades com seu nome deve ser capaz de entrar em qualquer sessão em andamento;|
| Regra de negócio   | RN1, RN2                                                                                                |

|Identificador| RF 4                                                                                                           |
|-------------|----------------------------------------------------------------------------------------------------------------|
| Nome        | Realizar lance                                                                                                 |
| Versão      | 1.0                                                                                                            |
| Descrição   | O usuário deve ser capaz de realizar lances em quaisquer leilão que esteja em andamento. Devem ser contabilizados todos os lances que possuírem um valor maior do que o maior lance vigente                                                                          |
| Regra de negócio   | RN1, RN2 e RN3                                                                                          |

|Identificador| RF 5                                                                                                           |
|-------------|----------------------------------------------------------------------------------------------------------------|
| Nome        | Gerenciar Leilões                                                                                              |
| Versão      | 1.0                                                                                                            |
| Descrição   | O leiloeiro deve ser capaz de gerenciar todas as funcionalidades de um leilão, ou seja: Deve ser capaz de criar um novo leilão, com seus itens e datas de acontecimento; Deve ser capaz de iniciar um leilão; Deve ser capaz de escolher o próximo item a ser leiloado ; Deve ser capaz de arrematar o item para o comprador; Deve ser capaz de encerrar um leilão;                                                       |
| Regra de negócio   | RN1, RN2                                                                                                |


## 5. Requisitos não-funcionais

### 5.1 Requisitos de performance
|Identificador| RFN 1                                                                                                          |
|-------------|----------------------------------------------------------------------------------------------------------------|
| Nome        | Performance de conexões de internet                                                                            |
| Versão      | 1.0                                                                                                            |
| Descrição   | Considerando o fato de que o sistema deve operar em tempo real, apenas usuários com conexões rápidas e estáveis à internet devem ser aceitos.                                                                                                                       |
| Regra de negócio   | RN2                                                                                                     |

|Identificador| RFN 2                                                                                                          |
|-------------|----------------------------------------------------------------------------------------------------------------|
| Nome        | Escalabilidade                                                                                                 |
| Versão      | 1.0                                                                                                            |
| Descrição   | Visando a escalabilidade do sistema, os recursos de hardware podem ser aumentados de acordo com a demanda.     |
| Regra de negócio   | -                                                                                                       |

### 5.2 Requisitos de confiabilidade

|Identificador| RFN 3                                                                                                          |
|-------------|----------------------------------------------------------------------------------------------------------------|
| Nome        | Disponibilidade do Sistema                                                                                     |
| Versão      | 1.0                                                                                                            |
| Descrição   | O sistema não pode ser interrompido durante a execução de uma sessão de leilão.                                |
| Regra de negócio   | -                                                                                                       |

|Identificador| RFN 4                                                                                                          |
|-------------|----------------------------------------------------------------------------------------------------------------|
| Nome        | Tempo de resposta                                                                                              |
| Versão      | 1.0                                                                                                            |
| Descrição   |O sistema deve garantir que, dada qualquer requisição feita pelo usuário, o tempo de resposta não ultrapasse 8 segundos.|            
| Regra de negócio   | RN 2                                                                                                    |

### 5.3 Requisitos de segurança
|Identificador| RFN 5                                                                                                          |
|-------------|----------------------------------------------------------------------------------------------------------------|
| Nome        | Rastreamento de ataques de clonagem                                                                            |
| Versão      | 1.0                                                                                                            |
| Descrição   | O sistema deve garantir que tentativas de clonagem do site, para quaisquer fins que tenham, sejam bloqueadas.  |            
| Regra de negócio   |                                                                                                         |

### 5.4 Regras de negócio
|Identificador| RN 1                                                                                                           |
|-------------|----------------------------------------------------------------------------------------------------------------|
| Nome        | Credibilidade                                                                                                  |
| Versão      | 1.0                                                                                                            |
| Descrição   | Para participar de uma sessão de leilão o usuário deve estar com o nome limpo no órgão de serviço de proteção ao crédito do seu país.Caso um participante não honre com suas dívidas, deve-se encaminhar o seu nome ao serviço de proteção de crédito.                   |            

|Identificador| RN 2                                                                                                           |
|-------------|----------------------------------------------------------------------------------------------------------------|
| Nome        | Conexão                                                                                                        |
| Versão      | 1.0                                                                                                            |
| Descrição   | Uma vez que o sistema de leilão opera em tempo real, o usuário deve possuir acesso a internet de banda larga de no mínimo 10mb/s para ter acesso ao leilão.                                                                                                              |

|Identificador| RN 2                                                                                                           |
|-------------|----------------------------------------------------------------------------------------------------------------|
| Nome        | Moeda                                                                                                          |
| Versão      | 1.0                                                                                                            |
| Descrição   | Todas as transações monetárias feitas no sistema devem ser realizadas utilizando uma moeda internacional.      |                                                                                                                   
            



## 6. Apêndice A: Modelos de Análise

### 6.1 Diagrama de Pacotes
![Diagrama de Pacotes](https://github.com/guilhermesam/rp4/blob/main/docs/diagrams/PackageDiagram.png)

### 6.2 Diagrama de Implantação
![Diagrama de Implantação](https://github.com/guilhermesam/rp4/blob/main/docs/diagrams/DeploymentDiagram.png)

### 6.3 Diagrama de Classes
![Diagrama de Classes](https://github.com/guilhermesam/rp4/blob/main/docs/diagrams/ClassDiagram.png)

### 6.4 Diagrama Entidade-Relacionamento
![Diagrama de Entidade-Relacionamento](https://github.com/guilhermesam/rp4/blob/main/docs/diagrams/ERDiagram-Version3.jpeg)