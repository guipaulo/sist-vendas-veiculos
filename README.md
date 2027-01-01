<div align="center">

# AutoSeller

### Sistema de Vendas de Veículos

Aplicação web para a gestão de estoque, clientes, vendas e relatórios de uma concessionária.

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js_3-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## Origem e créditos

Este projeto teve origem no [Sistema-de-vendas-veiculos](https://github.com/TiNerl/Sistema-de-vendas-veiculos), criado para o Projeto Integrador do curso de Tecnologia em Sistemas para Internet do Instituto Federal de Educação, Ciência e Tecnologia do Rio Grande do Norte (IFRN), *Campus* Currais Novos.

**Equipe original:**

- Ingridy Luzia Silva Cândido
- José Henrique Aviz de Farias
- Maycon Douglas de Lima Silva
- Nicole Gabriel Lucena de Carvalho
- Paulo Guilherme Silva de Araújo

---

## Índice

1. [Visão geral](#visão-geral)
2. [Funcionalidades](#funcionalidades)
3. [Tecnologias](#tecnologias)
4. [Como executar](#como-executar)
5. [Estrutura do projeto](#estrutura-do-projeto)
6. [Roadmap](#roadmap)
7. [Documentação](#documentação)
8. [Referências](#referências)

---

## Visão geral

O **AutoSeller** centraliza as operações de uma concessionária em uma única aplicação web. Com ele, é possível administrar usuários e perfis de acesso, manter o cadastro de clientes e veículos, registrar vendas e acompanhar resultados por meio de históricos e relatórios.

O sistema possui dois perfis principais:

| Perfil | Responsabilidades |
| --- | --- |
| **Administrador** | Gerencia usuários, clientes, veículos, vendas, descontos, relatórios e registros de auditoria. |
| **Vendedor** | Consulta o estoque, atende clientes e registra vendas dentro das permissões da própria conta. |

Os módulos foram desenvolvidos com NestJS no back-end e Vue.js no front-end, mantendo centralizadas as regras de autenticação, autorização e persistência.

---

## Funcionalidades

### Autenticação e usuários

- Login com CPF e senha.
- Armazenamento de senhas com hash.
- Autenticação por JWT.
- Perfis de Administrador e Vendedor com rotas protegidas.
- Cadastro, consulta, edição e inativação de usuários.
- Tela de auditoria com o registro das alterações relevantes.

### Clientes

- Cadastro de clientes.
- Consulta e pesquisa de clientes.
- Edição dos dados cadastrais.
- Controle de clientes ativos e inativos.

### Estoque de veículos

- Cadastro de veículos com marca, modelo, versão, ano, cor, quilometragem, combustível, câmbio, placa, chassi, RENAVAM e preço.
- Validação que impede a repetição de placa, chassi ou RENAVAM.
- Listagem e consulta detalhada.
- Filtros por marca, modelo, preço, ano, combustível e status.
- Status: disponível, reservado, vendido e em manutenção.
- Atualização de status pelo Administrador.
- Proteção contra a alteração ou exclusão de veículos vinculados a vendas.

### Vendas

- Registro de vendas com cliente, veículo e vendedor.
- Diferentes formas e condições de pagamento.
- Cálculo de valor, desconto e comissão.
- Consulta do histórico de vendas de acordo com o perfil:
  - o Vendedor vê apenas as vendas associadas a ele;
  - o Administrador pode registrar vendas para vendedores e consultar o histórico completo.
- Solicitação de desconto pelo Vendedor.
- Aprovação ou rejeição, pelo Administrador, de vendas com desconto especial.
- Atualização do status do veículo conforme o andamento da venda.

### Relatórios

- Faturamento por período.
- Vendas por vendedor.
- Consulta consolidada de desempenho.
- Exportação do desempenho dos vendedores em CSV.
- Filtros por vendedor e período.

### Documentação da API

- Swagger disponível no back-end em ambiente local.
- Endpoints protegidos por JWT e autorização por perfil.
- Validações de entrada e respostas padronizadas para conflito, falta de autorização e recurso não encontrado.

---

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| **Back-end** | NestJS, Node.js e TypeScript |
| **Front-end** | Vue.js 3 e TypeScript |
| **Banco de dados** | PostgreSQL, com conexão via TypeORM |
| **Ambiente local** | Docker Compose |

---

## Como executar

### Pré-requisitos

- Node.js e npm
- Docker e Docker Compose
- PostgreSQL (apenas para execução fora do Docker)

### Com Docker Compose

1. Configure o arquivo `.env` com base no `.env.example`.
2. Execute:

```bash
docker compose up --build
```

3. Acesse:

| Serviço | Endereço |
| --- | --- |
| Front-end | http://localhost:5173 |
| API | http://localhost:3000 |
| Documentação Swagger | http://localhost:3000/docs |

### Execução separada

**Back-end**

```bash
cd backend
npm install
npm run start:dev
```

**Front-end**

```bash
cd frontend
npm install
npm run dev
```

---

## Estrutura do projeto

```text
.
├── backend/            # API NestJS
├── frontend/           # Interface Vue.js
├── docs/               # DER, planejamento e cronograma
├── docker-compose.yml
└── README.md
```

---

## Roadmap

Funcionalidades previstas no planejamento do Projeto Integrador ou identificadas como evoluções durante o desenvolvimento:

- [ ] Cadastro e gerenciamento de fotos dos veículos.
- [ ] Histórico completo de entradas e saídas do estoque.
- [ ] Cancelamento de vendas com justificativa e auditoria.
- [ ] Dashboard gráfico com indicadores operacionais.
- [ ] Pós-venda, garantia e acompanhamento do cliente.
- [ ] Alertas de veículos em manutenção ou com estoque baixo.

---

## Documentação

O modelo de dados relaciona usuários, clientes, veículos, vendas, descontos, test drives e auditoria. Os casos de uso contemplam os atores Administrador e Vendedor e os módulos de usuários, clientes, estoque, vendas e relatórios.

- [Diagrama de Entidade-Relacionamento (DER) – PDF](docs/Diagrama%20DER%20-%20AutoSeller.pdf)
- [Diagrama de Caso de Uso – PDF](docs/Diagrama%20de%20Caso%20de%20Uso%20-%20AutoSeller.pdf)

---

## Referências

- [NestJS](https://docs.nestjs.com/)
- [Node.js](https://nodejs.org/docs/latest/api/)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [TypeORM](https://typeorm.io/)
- [Vue.js](https://vuejs.org/guide/introduction.html)
- [TypeScript](https://www.typescriptlang.org/docs/)
- [Vite](https://vite.dev/guide/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Swagger](https://swagger.io/docs/)
- [DBeaver](https://dbeaver.com/docs/dbeaver/)