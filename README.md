<div align="center">

# AutoSeller - Sistema de Vendas de Veiculos

Aplicacao web para gestao de estoque, clientes, vendas e relatorios de uma concessionaria.

</div>

## Sobre o repositorio

Este repositorio e um fork do projeto [Sistema-de-vendas-veiculos](https://github.com/TiNerl/Sistema-de-vendas-veiculos), criado originalmente para o Projeto Integrador do curso de Tecnologia em Sistemas para Internet do Instituto Federal de Educacao, Ciencia e Tecnologia do Rio Grande do Norte (IFRN), Campus Currais Novos.

**Equipe:** Ingridy Luzia Silva Candido, Jose Henrique Aviz de Farias, Maycon Douglas de Lima Silva, Nicole Gabriel Lucena de Carvalho e Paulo Guilherme Silva de Araujo.

**Stack atual:** NestJS, Node.js e TypeScript no back-end; Vue.js 3 e TypeScript no front-end; PostgreSQL no banco de dados; Docker Compose para o ambiente local.

---

## Indice

1. [O que é o sistema](#o-que-e-o-sistema)
2. [Funcionalidades](#funcionalidades-o-que-ele-possui-ate-agora)
3. [Novas features](#novas-features-o-que-vai-ser-adicionado)
4. [Documentacao do projeto](#documentacao-do-projeto)
5. [Referencias da stack](#referencias-da-stack)
6. [Como executar](#como-executar)

---

## O que e o sistema

O Sistema Autoseller centraliza as operacoes de uma concessionaria em uma aplicacao web. Ele permite administrar usuarios e perfis de acesso, manter o cadastro de clientes e veiculos, registrar vendas e acompanhar resultados por meio de historicos e relatorios.

O sistema possui dois perfis principais:

- **Administrador:** gerencia usuarios, clientes, veiculos, vendas, descontos, relatorios e registros de auditoria.
- **Vendedor:** consulta o estoque, atende clientes e registra vendas dentro das permissoes da propria conta.

Os modulos foram desenvolvidos com NestJS no back-end e Vue.js no front-end, mantendo regras de autenticacao, autorizacao e persistencia centralizadas.

---

## Funcionalidades (o que ele possui ate agora)

### Autenticacao e usuarios

- Login com CPF e senha.
- Senhas armazenadas com hash.
- Autenticacao por JWT.
- Perfis Administrador e Vendedor com rotas protegidas.
- Cadastro, consulta, edicao e inativacao de usuarios.
- Tela de auditoria com registro das alteracoes relevantes.

### Clientes

- Cadastro de clientes.
- Consulta e pesquisa de clientes.
- Edicao dos dados cadastrais.
- Controle de clientes ativos e inativos.

### Estoque de veiculos

- Cadastro de veiculos com marca, modelo, versao, ano, cor, quilometragem, combustivel, cambio, placa, chassi, RENAVAM e preco.
- Validacao para impedir placa, chassi ou RENAVAM repetidos.
- Listagem e consulta detalhada.
- Filtros por marca, modelo, preco, ano, combustivel e status.
- Status de disponivel, reservado, vendido e em manutencao.
- Atualizacao de status pelo Administrador.
- Protecao contra alteracao ou exclusao de veiculos vinculados a vendas.

### Vendas

- Registro de vendas com cliente, veiculo e vendedor.
- Diferentes formas e condicoes de pagamento.
- Calculo de valor, desconto e comissao.
- Consulta do historico de vendas por perfil.
- Vendedores veem apenas as vendas associadas a eles.
- Administradores podem registrar vendas para vendedores e consultar o historico completo.
- Solicitacao de desconto pelo vendedor.
- Fluxo de aprovacao ou rejeicao de vendas com desconto especial pelo Administrador.
- Atualizacao do status do veiculo conforme o andamento da venda.

### Relatorios

- Relatorio de faturamento por periodo.
- Relatorio de vendas por vendedor.
- Consulta consolidada de desempenho.
- Exportacao de desempenho dos vendedores em CSV.
- Filtros por vendedor e periodo.

### Documentacao da API

- Swagger disponivel no back-end em ambiente local.
- Endpoints protegidos por JWT e autorizacao por perfil.
- Validacoes de entrada e respostas de conflito, autorizacao e recurso nao encontrado.

---

## Novas features (o que vai ser adicionado)

As funcionalidades abaixo fazem parte do planejamento do Projeto Integrador ou representam evolucoes identificadas durante o desenvolvimento.

### Proximas funcionalidades

- [ ] Cadastro e gerenciamento de fotos dos veiculos.
- [ ] Historico completo de entradas e saidas do estoque.
- [ ] Cancelamento de vendas com justificativa e auditoria.
- [ ] Dashboard grafico com indicadores operacionais.
- [ ] Pos-venda, garantia e acompanhamento do cliente.
- [ ] Alertas de veiculos em manutencao ou com estoque baixo.

---

## Documentacao do projeto

### DER - Diagrama de Entidade-Relacionamento

O modelo atual contem entidades relacionadas entre usuarios, clientes, veiculos, vendas, descontos, test drives e auditoria.

- [Diagrama DER - PDF](docs/Diagrama%20DER%20-%20AutoSeller.pdf)

### Diagrama de Caso de Uso

Os casos de uso do projeto contemplam os atores Administrador e Vendedor e os modulos de usuarios, clientes, estoque, vendas e relatorios.

- [Diagrama de Caso de Uso - PDF](docs/Diagrama%20de%20Caso%20de%20Uso%20-%20AutoSeller.pdf)

---

## Referencias da stack

- [Documentacao NestJS](https://docs.nestjs.com/)
- [Documentacao Node.js](https://nodejs.org/docs/latest/api/)
- [Documentacao PostgreSQL](https://www.postgresql.org/docs/)
- [Documentacao Vue.js](https://vuejs.org/guide/introduction.html)
- [Documentacao TypeScript](https://www.typescriptlang.org/docs/)
- [Documentacao Vite](https://vite.dev/guide/)
- [Documentacao Docker Compose](https://docs.docker.com/compose/)
- [Documentacao Swagger](https://swagger.io/docs/)
- [Documentacao DBeaver](https://dbeaver.com/docs/dbeaver/)

---

## Como executar

### Requisitos

- Node.js
- npm
- Docker e Docker Compose
- PostgreSQL, quando executado fora do Docker

### Usando Docker Compose

1. Configure o arquivo `.env` com base em `.env.example`.
2. Execute:

```bash
docker compose up --build
```

3. Acesse:

- Front-end: `http://localhost:5173`
- API: `http://localhost:3000`
- Documentacao Swagger: `http://localhost:3000/docs`

### Executando separadamente

Back-end:

```bash
cd backend
npm install
npm run start:dev
```

Front-end:

```bash
cd frontend
npm install
npm run dev
```

---

## Estrutura resumida

```text
.
├── backend/       # API NestJS
├── frontend/      # Interface Vue.js
├── docs/          # DER, planejamento e cronograma
├── docker-compose.yml
└── README.md
```
