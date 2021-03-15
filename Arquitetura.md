# Índice
- [Introdução](introdução)
- [Estrutura de Diretórios](estrutura-de-diretórios)
    - [Entities](entities)
    - [Middlewares](middlewares)
    - [Repositories](repositories)
    - [Use Cases](use-cases)

# 1. Introdução
Esta página aborda de decisões de arquitetura relacionadas ao _backend_ do sistema de leilões _online_. Será fornecido um guia contendo boas práticas, responsabilidades de módulos, estrutura de diretórios e comunicação entre componentes do sistema.

# 2. Estrutura de diretórios
A principal visão que se deve ter em mente é a chamada __Separation of Concerns__, isto é, a separação de responsabilidades entre os componentes do sistema (no nosso caso, as classes); tal conceito é bastante simples, porém poderoso e muitas vezes difícil de se abstrair. Na estrutura utilizada, a aplicação é centrada em casos de uso, isto é, diretórios que irão conter todos os arquivos necessários para se chegar à implementação de determinada funcionalidade específicada no diagrama de casos de uso. Dito isso, a estrutura de diretórios se dá da seguinte maneira:

<pre>
src/
 entities/
  middlewares/
  repositories/
  useCases/
</pre>

## 2.1 Entities
São responsáveis por armazenar as entidades (algo equivalente a uma tabela do banco de dados). A entidade deve seguir o padrão do TypeORM, utilizando decorators e etc. Considerando que a entidade equivale a uma tabela, a classe deve espelhar o comportamento da mesma, isto é, suas colunas e propriedades (campos __nullable__, chaves primárias, tipo de dado, etc.). Eis um exemplo de entidade:

```typescript
@Entity('MyTable')
export default class MyEntity {
    @PrimaryColumn()
    id: string

    @Column({ type: 'varchar' })
    fieldA: string

    @Column({ type: 'datetime' })
    fieldB: string
}
```

## 2.2 Middlewares

De acordo com a documentação do express.js:
<blockquote cite="https://expressjs.com/pt-br/guide/using-middleware.html">
Funções de Middleware são funções que tem acesso ao objeto de solicitação (req), o objeto de resposta (res), e a próxima função de middleware no ciclo solicitação-resposta do aplicativo. A próxima função middleware é comumente denotada por uma variável chamada next.
</blockquote>

Middlewares são essenciais dentro da arquitetura de componentes distribuídos, visto que a requisição irá percorrer um caminho muito maior do que apenas uma conexão entre cliente e servidor, portanto, pode ser interceptada em vários pontos por funções que podem alterar sua informação ou seu comportamento. Bastante apropriadamente, as funções de middleware são definidas no diretório de mesmo nome. Eis um exemplo de função de middleware:

```typescript
import { v4 as uuidv4 } from 'uuid'
import { NextFunction, Request, Response } from 'express'

const generateIDMiddleware = function (req: Request, res: Response, next: NextFunction) {
  if (req.path.includes('create')) {
    req.body.id = uuidv4()
  }
  next()
}

export default generateIDMiddleware
```

## 2.3 Repositories

Repositórios, seguindo a orientação de separação de interesses (ou responsabilidades) constituem uma camada que é responsável pela comunicação com o banco de dados, ou seja, não deve estar acoplada a qualquer lógica de negócio ou mesmo dependente de qual banco de dados está sendo utilizado no projeto. Teoricamente, existem várias maneiras de construir tal camada; para este projeto, o padrão utilizado é o seguinte:

<pre>
repositories/
  implementations/
    MyEntity/
      EntityMapper.ts
      IEntityRepository.ts
      EntityRepository.ts
      IEntityDTO.ts
</pre>

- **EntityMapper**: Responsável por converter os dados dispostos no formato da interface DTO para um componente da camada de domínio (entidade) quando necessário. Por exemplo, em operações de criação ou atualização de algum objeto de entidade, a interface DTO serve para comunicação entre componentes e uma espécie de "contrato" que a fornecedora dos dados deve seguir e que a recebente destes deve esperar, porém, não pertencem à camada de persistência de dados. Ao invés disso, a classe de repositório deverá esperar por um objeto da entidade correspondente, e converter os dados do DTO neste objeto é o trabalho de uma classe Mapper.

- **IEntityRepository**: É o contrato firmado por uma classe que se compromete a ser o repositório correspondente a determinada entidade, ou seja, definidos os métodos que esta deve implementar. **Importante**: a interface deve estender ou a interface IChangeableBaseRepository ou IReadonlyBaseRepository; a primeira, caso seja referente a uma entidade cujos dados são de interesse de serem alterados ou removidos (cadastro de participantes e itens) ou a segunda caso não (registro de vendas e leilões). É importante destacar também que uma classe de caso de uso recebe como parâmetro uma interface de repositório, não a implementação dele; portanto, desde que a classe de repositório implemente os métodos desta interface, tudo deve funcionar perfeitamente :D. Eis um exemplo de interface de repositório:

```typescript
// interface mãe
interface IReadonlyBaseRepository<T> {
    create(t: T): Promise<any>
    searchAll(): Promise<any>
}

// interface filha
interface IAuctionsRepository<T> extends IReadonlyBaseRepository<T> {
    close(id: string): Promise<void>,
    searchById(id: string): Promise<Auction>,
    setAuctionEndDate(id: string, endDate: string): Promise<void>
}
```

Como é possível notar, existe um argumento entre sinais de maior e menor após a definição da implementação da interface. Isto refere-se ao tipo genérico aplicado na interface, que espera que alguma classe "cliente" daquela interface defina seu tipo. Este comportamento é denotado pela letra T na interface-mãe, a qual será "substituída" pelo tipo definido na classe filha, que no nosso caso será, futuramente, uma Entity.

- **EntityRepository**: É a classe que implementa a interface do repositório. Nesta irão conter os métodos que manipulam o banco de dados propriamente dito. Reforçando o que foi dito anteriormente, a camada dos repositórios deve somente manipular a persistência dos dados em um banco de dados, portanto, a implementação dos métodos descritos pela respectiva interface não deve conter quaisquer regras de negócio ou fragmento de requisito. No projeto, é utilizado o ORM para manipulação do banco de dados e, por ser uma ferramenta de mapeamento da forma relacional em objeto, seus métodos normalmente não contém _queries_ SQL, porém, podem ser utilizadas em situações específicas. Uma implementação de repositório pode se parecer com o seguinte:

```typescript
export default class EntityRepository implements IEntityRepository<Entity> {
  async create (data: Entity): Promise<void> {
    await getRepository(Entity).save(data)
  }

  async searchAll (): Promise<Entity[]> {
    return await getRepository(Entity).find()
  }
}
```

- **EntityDTO**: É um padrão de projeto que tem como objetivo fornecer uma interface que servirá para transporte de dados entre componentes de diferentes camadas. Na prática, nada mais é que um interface, que poderá se parecer com algo desse tipo:
```typescript
interface IEntityDTO {
    id: string
    fieldA: string,
    fieldB?: string,
}

```

## 2.4 Use Cases
Como o próprio nome diz, este diretório armazena toda a lógica e arquivos necessários para implementar um caso de uso. Importante destacar que, dentro da pasta useCases, existirá uma subpasta para cada caso de uso. Como base, existem dois arquivos: o primeiro, com nome igual ao nome do caso de uso + UseCase (ex: CreateUserUseCase) detém toda a lógica necessária para a execução do caso de uso ao qual se propõe. É importante destacar que o arquivo UseCase não deve conhecer detalhes da camada de persistência de dados nem comunicação com a camada externa da aplicação, apenas a lógica referente ao requisito específico. Eis um exemplo:

```typescript
class CreateAuctionsUseCase {
  private auctionItemsRepository: IAuctionItemsRepository
  private auctionsRepository: IAuctionsRepository

  constructor (
    auctionItemsRepository: IAuctionItemsRepository,
    auctionsRepository: IAuctionsRepository
  ) {
    this.auctionItemsRepository = auctionItemsRepository
    this.auctionsRepository = auctionsRepository
  }

  execute (data: IAuctionsDTO): void {
    const auctionsData = AuctionsMapper.toPersistence(data)
    this.auctionsRepository.create(auctionsData)

    data.items.forEach(async (itemId) => {
      if ((await this.auctionItemsRepository.searchById(itemId)).finishedOff === 1) {
        throw new Error('Item already alocated to auction')
      }
      await this.auctionItemsRepository.setUnavailableStatus(itemId)
      await this.auctionItemsRepository.assignToAuction(data.id, itemId)
    })
  }
}
```

Como dito no detalhamento da camada de repositórios, a classe UseCase possui atributos que se referem aos repositórios que serão consumidos pelas mesmas. Ao instanciar uma classe desse tipo, deve-se tomar cuidado para que o tipo do repositório seja uma interface, definida anteriormente, e não necessariamente uma implementação do repositório, visando assim diminuir o acoplamento entre as duas camadas. O repositório implementado pode ser definido no momento de exportação, ao invés de uma classe, de um objeto da mesma, da seguinte forma:

```typescript
export default new CreateAuctionsUseCase(
  new AuctionItemsRepository(),
  new AuctionsRepository()
)
```

Já o segundo arquivp, com nome igual ao nome do caso de uso + Controller (ex: CreateUserController), será responsável pela comunicação com camada externa, isto é, processamentos de Requests e retorno de Responses para o client-side. Da mesma forma, o Controller deve ser responsável apenas pela comunicação externa, sem acoplamento de lógica de negócio exclusiva do UseCase e muito menos comunicação com a camada de repositório. Eis um exemplo do mesmo:

```typescript
class CreateAuctionsController {
  handle (request: Request, response: Response): Response {
    try {
      const start: string = request.body.date
      const id: string = request.body.id
      const items: string[] = request.body.items

      createAuctionsUseCase.execute({ start, id, items })

      return response.status(201).send()
    } catch (error) {
      return response.status(400).json({
        message: error.message || 'Unexpected error'
      })
    }
  }
}
```

Uma observação importante a se fazer: tanto a classe Controller quanto UseCase devem possuir métodos únicos, pois se propõe a resolver um problema único: fornecer dados para a execução do caso de uso (ou meramente invocá-lo) e executar o caso de uso baseado nas informações fornecidas pelo Controller, respectivamente.