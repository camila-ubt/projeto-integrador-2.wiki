# Funcionalidades

O sistema do Paola Galvão Studio já conta com uma primeira versão funcional, pensada para facilitar tanto o contato das clientes com o estúdio quanto a organização da rotina administrativa.

As funcionalidades estão divididas entre a área pública, usada pelas clientes, e a área administrativa, usada na gestão do estúdio.

## Página pública

A página inicial apresenta o estúdio de forma simples e direta.

Nela, a cliente consegue:

- conhecer um pouco sobre o espaço;
- acessar a lista de serviços;
- iniciar um agendamento;
- entrar em contato pelo WhatsApp;
- acessar o Instagram do estúdio.

A proposta dessa área é deixar as informações principais fáceis de encontrar, principalmente pelo celular.

## Serviços

A página de serviços mostra os procedimentos cadastrados no sistema.

A cliente consegue visualizar informações como:

- nome do serviço;
- descrição;
- duração;
- preço;
- necessidade de avaliação prévia.

Os serviços podem ser abertos para mostrar mais detalhes sem deixar a página carregada de informações.

Quando a cliente decide seguir com aquele procedimento, ela pode ir direto para a página de agendamento.

## Agendamento online

O sistema permite que a própria cliente faça um agendamento pela área pública.

O processo foi dividido em etapas para deixar o preenchimento mais simples.

De forma geral, o fluxo funciona assim:

```text
Escolha do serviço
        ↓
Escolha da data e horário
        ↓
Dados da cliente
        ↓
Revisão das informações
        ↓
Confirmação do agendamento
```

Durante o agendamento, o sistema verifica os horários já ocupados antes de apresentar as opções disponíveis.

A duração do serviço também é considerada, evitando que um novo atendimento ocupe parte do horário de outro agendamento.

## Serviços com avaliação prévia

Alguns procedimentos não podem ser agendados diretamente porque precisam de uma avaliação antes.

Quando a cliente seleciona um desses serviços, o sistema informa essa necessidade e oferece a opção de continuar pelo WhatsApp.

A mensagem já é preparada com o nome do serviço escolhido.

O fluxo fica assim:

```text
Cliente escolhe o serviço
        ↓
Serviço exige avaliação
        ↓
Sistema informa a necessidade
        ↓
Mensagem é preparada
        ↓
Cliente é direcionada ao WhatsApp
```

Isso facilita o contato e evita que a cliente precise explicar novamente qual procedimento deseja realizar.

## Área administrativa

A parte administrativa reúne as ferramentas usadas para acompanhar e organizar a rotina do estúdio.

O acesso é protegido por login.

Atualmente o painel possui:

- Dashboard;
- Agendamentos;
- Clientes;
- Histórico;
- Retornos;
- Serviços;
- Caixa.

## Dashboard

O Dashboard funciona como uma visão rápida do dia.

Ele apresenta informações como:

- quantidade de agendamentos do dia;
- retornos pendentes;
- faturamento do dia;
- lista dos atendimentos previstos;
- lista de retornos que precisam de atenção.

A ideia é permitir que, ao entrar no sistema, a responsável já consiga visualizar o que é mais importante naquele momento.

## Gestão de agendamentos

Na área de Agendamentos é possível acompanhar os horários cadastrados no sistema.

A tela permite:

- criar um novo agendamento;
- consultar os agendamentos existentes;
- buscar pelo nome da cliente;
- filtrar por status;
- filtrar por período;
- editar um agendamento;
- alterar data e horário;
- alterar o status;
- cancelar um agendamento.

Os principais status utilizados são:

```text
Agendado
Realizado
Cancelado
Faltou
```

Esses status ajudam a acompanhar o que realmente aconteceu com cada horário marcado.

## Gestão de clientes

A tela de Clientes permite organizar os cadastros usados pelo sistema.

Atualmente é possível:

- cadastrar uma nova cliente;
- pesquisar por nome ou telefone;
- editar os dados;
- excluir um cadastro quando permitido;
- visualizar nome e telefone de forma organizada.

Esses registros são usados como base para os agendamentos e demais informações relacionadas ao atendimento.

## Histórico de atendimentos

A área de Histórico permite consultar os atendimentos que já passaram pelo sistema.

É possível pesquisar e filtrar as informações por:

- cliente;
- status;
- período.

A tela mostra informações como:

- data e horário;
- cliente;
- serviços realizados;
- valor do atendimento.

Também existe paginação para evitar que uma quantidade grande de registros deixe a tela difícil de usar.

Essa parte do sistema ajuda a recuperar informações de atendimentos anteriores sem depender de registros separados.

## Retornos

A área de Retornos foi criada para facilitar o acompanhamento das clientes que precisam voltar ao estúdio depois de determinado procedimento.

O sistema pode gerar uma recomendação de retorno automaticamente quando um atendimento é marcado como realizado e o serviço possui um prazo de retorno configurado.

Na tela é possível:

- visualizar os retornos;
- filtrar por data;
- filtrar por status;
- identificar a cliente;
- identificar o serviço;
- visualizar a data recomendada;
- atualizar o andamento do retorno.

Isso ajuda a não perder informações importantes sobre a continuidade dos atendimentos.

## Gestão de serviços

A área de Serviços permite manter os procedimentos oferecidos pelo estúdio atualizados.

É possível cadastrar e editar informações como:

- nome;
- descrição;
- duração;
- preço;
- necessidade de avaliação prévia;
- prazo recomendado para retorno;
- situação ativa ou inativa.

Também é possível visualizar serviços inativos.

Quando um serviço já possui agendamentos relacionados, ele pode ser desativado em vez de simplesmente excluído. Dessa forma, os registros antigos continuam fazendo sentido no histórico do sistema.

## Caixa

A tela de Caixa concentra as movimentações financeiras registradas no sistema.

Ela permite acompanhar:

- receitas;
- despesas;
- saldo;
- movimentações do período.

Também é possível:

- cadastrar uma nova movimentação;
- informar descrição;
- informar valor;
- escolher entre receita e despesa;
- informar a data;
- filtrar por mês e ano;
- excluir um registro.

O próprio sistema calcula os totais de receitas, despesas e saldo com base no período selecionado.

## Autenticação

A área administrativa possui acesso protegido.

O login utiliza e-mail e senha e somente usuários ativos podem entrar no painel.

As senhas são armazenadas de forma protegida e validadas no momento do login.

Também existe uma proteção básica contra várias tentativas consecutivas de senha incorreta.

## Responsividade

As telas foram desenvolvidas pensando tanto no computador quanto no celular.

Algumas áreas mudam a forma de apresentação conforme o tamanho da tela.

Por exemplo, informações que aparecem em formato de tabela no computador podem ser mostradas em cards no celular para facilitar a leitura e o uso.

## Versionamento visível

A versão atual do sistema aparece no rodapé.

Durante a fase de desenvolvimento, são utilizadas versões Beta, como:

```text
v0.1.0-beta.bd834f3
```

Isso permite identificar exatamente qual versão está publicada e relacioná-la com o código correspondente no GitHub.

## Situação atual

As principais funcionalidades já estão disponíveis para testes na versão Beta.

O sistema ainda está em desenvolvimento, então algumas telas e fluxos poderão receber ajustes conforme os testes forem realizados e novas necessidades forem identificadas junto à cliente.

A ideia desta fase é justamente usar o sistema em uma situação mais próxima da rotina real, identificar o que pode ser melhorado e evoluir a aplicação antes da versão final.