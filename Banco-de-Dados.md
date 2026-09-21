# Banco de Dados

O banco de dados do sistema foi criado em PostgreSQL e está hospedado no Neon.

Ele concentra as principais informações usadas no dia a dia do estúdio, como clientes, agendamentos, serviços, histórico de procedimentos, retornos, movimentações financeiras e usuários do painel administrativo.

A conexão com o banco é feita pela própria aplicação, por meio das APIs do sistema.

## Estrutura atual

Hoje o banco possui as seguintes tabelas principais:

- `clientes`
- `servicos`
- `agendamentos`
- `agendamento_servicos`
- `historico_procedimentos`
- `retornos`
- `movimentacoes_financeiras`
- `usuarios`

Cada tabela possui uma responsabilidade específica dentro do sistema.

## Clientes

A tabela `clientes` guarda as informações básicas das clientes atendidas pelo estúdio.

Entre os dados armazenados estão:

- nome;
- telefone;
- aniversário;
- observações;
- data de criação;
- data da última atualização.

Cada cliente possui um identificador único no formato UUID.

Esses registros podem ser relacionados aos agendamentos, histórico de procedimentos e retornos.

## Serviços

A tabela `servicos` guarda os serviços oferecidos pelo estúdio.

Ela possui informações como:

- nome do serviço;
- descrição;
- duração;
- preço padrão;
- necessidade de avaliação prévia;
- quantidade de dias para retorno;
- situação do serviço, indicando se está ativo ou não.

O campo `necessita_avaliacao` é usado no fluxo de agendamento para identificar serviços que precisam de contato com o estúdio antes da marcação.

Já o campo `retorno_dias` permite definir depois de quantos dias um retorno pode ser recomendado.

## Agendamentos

A tabela `agendamentos` registra os horários marcados no sistema.

Ela guarda:

- cliente;
- horário de início;
- horário de término;
- status;
- observações;
- identificação de evento externo, quando disponível;
- data de criação.

Os status permitidos atualmente são:

```text
agendado
realizado
cancelado
faltou
```

O banco também verifica se o horário final é posterior ao horário inicial.

## Controle de conflito de horários

Uma das regras mais importantes está diretamente no banco.

O PostgreSQL impede que dois agendamentos com status `agendado` ocupem o mesmo intervalo de horário.

De forma simples:

```text
Agendamento existente
10:00 ───────── 11:00

Novo agendamento
10:30 ───────── 11:30

→ conflito de horário
→ banco impede o cadastro
```

Essa proteção foi colocada no próprio banco para evitar que um conflito seja criado mesmo que alguma validação da interface falhe.

Para essa regra, o projeto utiliza a extensão:

```text
btree_gist
```

## Serviços de cada agendamento

Um agendamento pode estar relacionado a um ou mais serviços.

Essa relação é feita pela tabela:

```text
agendamento_servicos
```

Ela registra:

- qual agendamento;
- qual serviço;
- valor utilizado naquele atendimento.

Isso evita depender apenas do preço atual do serviço.

Por exemplo, se o preço de um serviço mudar futuramente, o valor registrado no atendimento antigo pode continuar preservado.

## Histórico de procedimentos

A tabela `historico_procedimentos` foi criada para manter informações mais detalhadas sobre os atendimentos realizados.

Ela pode guardar:

- cliente;
- agendamento relacionado;
- serviço;
- produto utilizado;
- cor;
- técnica utilizada;
- observações;
- data do procedimento.

Esse histórico ajuda a manter informações que podem ser importantes em atendimentos futuros.

## Retornos

A tabela `retornos` registra recomendações de retorno das clientes.

Ela pode relacionar o retorno com:

- cliente;
- serviço;
- agendamento que deu origem ao retorno;
- data recomendada;
- status;
- observações.

Os retornos permitem acompanhar quando uma cliente pode precisar realizar novamente determinado procedimento.

## Geração automática de retorno

O banco possui uma automação para ajudar nesse processo.

Quando um agendamento passa para o status `realizado`, o banco verifica se algum dos serviços daquele atendimento possui um período de retorno configurado.

Se possuir, o retorno é criado automaticamente.

O fluxo funciona assim:

```text
Atendimento realizado
        ↓
Sistema verifica os serviços
        ↓
Serviço possui retorno_dias?
        ↓
Sim
        ↓
Banco calcula a data recomendada
        ↓
Retorno é criado
```

Por exemplo:

```text
Atendimento: 10/09
Retorno do serviço: 30 dias

Data recomendada:
10/10
```

Essa regra é executada diretamente pelo PostgreSQL por meio de uma função e um trigger.

## Movimentações financeiras

A tabela `movimentacoes_financeiras` é usada para registrar as movimentações do caixa.

Ela permite registrar:

- receitas;
- despesas;
- descrição;
- categoria;
- valor;
- forma de pagamento;
- data da movimentação;
- agendamento relacionado, quando houver.

As formas de pagamento previstas atualmente são:

```text
dinheiro
pix
debito
credito
```

O banco também impede valores iguais ou menores que zero.

## Usuários

A tabela `usuarios` guarda os usuários que podem acessar a área administrativa.

Ela possui informações como:

- nome;
- e-mail;
- senha protegida por hash;
- perfil;
- situação ativa ou inativa;
- data de criação;
- data de atualização.

O e-mail deve ser único.

Atualmente o perfil utilizado pelo sistema é:

```text
admin
```

A senha em si não é armazenada no banco. O sistema guarda apenas o hash utilizado para fazer a validação no momento do login.

## Relacionamento entre as tabelas

De forma simplificada, os principais relacionamentos funcionam assim:

```text
CLIENTES
   │
   ├──── AGENDAMENTOS
   │         │
   │         ├──── AGENDAMENTO_SERVICOS ──── SERVICOS
   │         │
   │         ├──── HISTORICO_PROCEDIMENTOS
   │         │
   │         ├──── RETORNOS
   │         │
   │         └──── MOVIMENTACOES_FINANCEIRAS
   │
   ├──── HISTORICO_PROCEDIMENTOS
   │
   └──── RETORNOS
```

Um cliente pode ter vários agendamentos.

Cada agendamento pode estar relacionado a serviços, histórico, retornos e movimentações financeiras.

## Integridade dos dados

Além das validações feitas pela aplicação, o próprio banco possui regras para proteger os dados.

Entre elas estão:

- chaves primárias;
- chaves estrangeiras;
- e-mail único para usuários;
- validação dos status permitidos;
- validação das formas de pagamento;
- valores financeiros maiores que zero;
- horário final posterior ao inicial;
- bloqueio de conflito entre agendamentos.

Isso ajuda a evitar que dados inconsistentes sejam gravados mesmo que uma requisição incorreta chegue até o banco.

## Conexão com a aplicação

A comunicação com o PostgreSQL é centralizada em:

```text
lib/db.js
```

A aplicação utiliza o pacote:

```text
pg
```

A conexão é feita por meio de um pool, que pode ser reutilizado pelas diferentes operações do sistema.

O fluxo normalmente acontece assim:

```text
Interface
   ↓
API do sistema
   ↓
lib/db.js
   ↓
PostgreSQL / Neon
```

Também existe suporte a transações para situações em que várias operações precisam ser concluídas juntas.

Se alguma delas falhar, as demais podem ser desfeitas, evitando que apenas uma parte da operação fique salva.

## Segurança das informações

Os dados de conexão com o banco não ficam escritos diretamente no código.

A aplicação utiliza a variável de ambiente:

```text
DATABASE_URL
```

Ela contém os dados necessários para acessar o banco no Neon.

## Situação atual

O banco já possui a estrutura necessária para atender às principais funcionalidades da primeira versão Beta.

Como o projeto ainda está em desenvolvimento, algumas tabelas, campos e relacionamentos poderão receber ajustes conforme os testes e as necessidades identificadas durante a validação do sistema.