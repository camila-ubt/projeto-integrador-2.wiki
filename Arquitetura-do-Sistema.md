# Arquitetura do Sistema

O sistema do Paola Galvão Studio foi desenvolvido com Next.js e reúne, no mesmo projeto, a interface usada pelas clientes, o painel administrativo, as APIs do sistema e a comunicação com o banco de dados.

A estrutura foi pensada para manter o projeto organizado e facilitar tanto o desenvolvimento quanto futuras alterações.

## Estrutura geral

De forma simples, o sistema é dividido em três partes principais:

- interface;
- APIs e regras do sistema;
- banco de dados.

O projeto utiliza o App Router do Next.js para organizar páginas, layouts e rotas.

## Interface

A interface foi desenvolvida com:

- Next.js;
- React;
- JavaScript;
- Bootstrap;
- CSS Modules.

O sistema possui duas áreas principais: a área pública e a área administrativa.

## Área pública

A área pública é voltada para as clientes do estúdio e está concentrada principalmente em:

```text
app/(public)/
```

Nela estão páginas como:

```text
/
/servicos
/agendar
/login
```

Essa parte permite:

- conhecer o estúdio;
- consultar os serviços disponíveis;
- realizar um agendamento;
- acessar as formas de contato;
- ser direcionada ao WhatsApp quando um serviço exige avaliação prévia.

A navegação e o agendamento público não exigem login.

## Área administrativa

A área administrativa está localizada em:

```text
app/admin/
```

É nela que ficam as ferramentas usadas na rotina de gestão do estúdio.

Atualmente o painel possui:

- Dashboard;
- Agendamentos;
- Clientes;
- Histórico;
- Retornos;
- Serviços;
- Caixa.

As páginas administrativas utilizam uma estrutura compartilhada por meio do componente:

```text
app/admin/components/AdminShell.jsx
```

Esse componente ajuda a organizar elementos comuns do painel, como:

- menu lateral;
- cabeçalho;
- nome da página;
- controle de sessão;
- redirecionamento para o login;
- comportamento responsivo.

## APIs do sistema

O próprio projeto possui uma API desenvolvida com Route Handlers do Next.js.

As rotas ficam organizadas em:

```text
app/api/
```

Atualmente existem APIs relacionadas a:

```text
admin
agendamentos
auth
clientes
financeiro
historico
retorno
servicos
```

Essas rotas fazem a comunicação entre a interface e o banco de dados.

Por meio delas, o sistema consegue:

- consultar informações;
- cadastrar registros;
- editar dados;
- excluir registros;
- aplicar validações;
- verificar autenticação;
- executar regras de negócio.

De forma simplificada:

```text
Interface
   ↓
API do sistema
   ↓
Banco de dados
```

Isso permite que a interface não precise acessar o banco diretamente.

## Integração com WhatsApp

O sistema também conta com integração com o WhatsApp para facilitar o contato entre a cliente e o estúdio.

Essa integração é usada principalmente quando o serviço escolhido precisa de uma avaliação antes do agendamento.

Nesses casos, ao selecionar o serviço, a cliente é direcionada para o WhatsApp do estúdio com uma mensagem já preenchida com o contexto do atendimento. Assim, ela não precisa começar a conversa do zero e o estúdio já recebe a solicitação com as informações principais.

De forma simples:

```text
Cliente escolhe um serviço
        ↓
Serviço exige avaliação prévia
        ↓
Sistema prepara a mensagem
        ↓
Cliente é direcionada para o WhatsApp
        ↓
Contato com o estúdio
````

## Banco de dados

O sistema utiliza PostgreSQL hospedado no Neon.

A conexão com o banco fica centralizada no arquivo:

```text
lib/db.js
```

O projeto utiliza o pacote:

```text
pg
```

A conexão é feita por meio de um pool, evitando abrir uma nova conexão toda vez que alguma operação é executada.

Isso é importante principalmente porque o sistema é publicado na Vercel, que trabalha com ambiente serverless.

Também existe suporte a transações para situações em que mais de uma operação precisa ser concluída em conjunto.

O fluxo básico funciona assim:

```text
Usuário
   ↓
Interface
   ↓
API
   ↓
lib/db.js
   ↓
PostgreSQL / Neon
```

## Autenticação

A área administrativa utiliza NextAuth para controlar o acesso.

A configuração principal está em:

```text
auth.js
```

O login é realizado com e-mail e senha.

A senha não é armazenada em texto puro. Ela é salva de forma protegida e validada com bcrypt.

A sessão utiliza JWT.

Também existem algumas regras básicas de segurança, como:

- impedir o acesso de usuários inativos;
- limitar várias tentativas consecutivas de senha incorreta;
- proteger as rotas administrativas.

O fluxo de autenticação funciona assim:

```text
Administrador
      ↓
Tela de login
      ↓
NextAuth
      ↓
Consulta no banco
      ↓
Validação da senha
      ↓
Sessão autenticada
      ↓
Painel administrativo
```

## Comunicação entre as partes

De forma geral, o sistema funciona assim:

```text
Cliente ou administrador
          ↓
Interface Next.js / React
          ↓
API do sistema
          ↓
PostgreSQL / Neon
```

Quando necessário, o sistema também pode direcionar a cliente para serviços externos, como o WhatsApp.

```text
Cliente
   ↓
Página de agendamento
   ↓
Serviço exige avaliação
   ↓
Direcionamento para WhatsApp
```

## Estrutura simplificada

```text
app/
├── (public)/
│   ├── agendar/
│   ├── login/
│   ├── servicos/
│   └── page.js
│
├── admin/
│   ├── agendamentos/
│   ├── caixa/
│   ├── clientes/
│   ├── dashboard/
│   ├── historico/
│   ├── retornos/
│   ├── servicos/
│   └── components/
│
├── api/
│   ├── admin/
│   ├── agendamentos/
│   ├── auth/
│   ├── clientes/
│   ├── financeiro/
│   ├── historico/
│   ├── retorno/
│   └── servicos/
│
└── components/

lib/
├── db.js
├── api-helpers.js
├── auth-helpers.js
├── formatters.js
└── constantes.js
```

## Publicação

O sistema é publicado na Vercel.

A branch principal do projeto é:

```text
main
```

O fluxo de desenvolvimento funciona assim:

```text
Branch de desenvolvimento
        ↓
Pull Request
        ↓
Revisão
        ↓
Merge na main
        ↓
Deploy na Vercel
```

Sempre que uma alteração aprovada entra na `main`, uma nova versão do sistema é publicada.

## GitHub Actions

O projeto utiliza GitHub Actions para automatizar algumas verificações e processos.

Atualmente existem automações para:

- análise de segurança;
- auditoria de dependências;
- validação do build;
- verificação de qualidade;
- criação automática das releases Beta.

Entre os comandos executados estão:

```text
npm audit
npm run lint
npm run build
```

Essas verificações ajudam a identificar problemas antes que uma alteração chegue à versão publicada.

## Versionamento

O projeto ainda está em desenvolvimento e, por isso, utiliza versões Beta.

O padrão atual é:

```text
v0.1.0-beta.<commit>
```

Exemplo:

```text
v0.1.0-beta.bd834f3
```

A parte final identifica o commit usado naquela versão.

Esse mesmo número aparece no rodapé do sistema, facilitando identificar qual versão está em execução.

## Situação atual

A arquitetura atual já atende à primeira versão funcional do sistema.

Como o projeto ainda está em desenvolvimento, essa estrutura poderá mudar conforme surgirem:

- novos testes;
- correções;
- melhorias;
- novas necessidades da cliente;
- evolução das funcionalidades.

Por isso, esta página representa a arquitetura da versão Beta atual e será atualizada sempre que houver alguma mudança importante no projeto.