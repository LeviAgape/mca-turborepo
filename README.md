# MCA Monorepo: Arquitetura com Turborepo

Este repositório centraliza todas as aplicações e pacotes do projeto MCA em uma estrutura de **monorepo**. Utilizamos o **Turborepo** para orquestrar e otimizar os builds, garantindo escalabilidade e alta performance no desenvolvimento.

---

## Tecnologias Adotadas e Estrutura

Adotamos as seguintes tecnologias para compor a nossa arquitetura de microsserviços e frontend:

### Gerenciamento

| Componente | Tecnologia | Versão (Exemplo) | Propósito |
| :--- | :--- | :--- | :--- |
| **Monorepo Tool** | **Turborepo** | v2.6.1 | Orquestração de tarefas, caching de builds e paralelização. |
| **Package Manager** | **pnpm** | v10.22.0 | Gerenciamento de dependências com uso eficiente de espaço em disco (armazenamento de conteúdo único). |
| **Ambiente** | **Node.js** | 24.10.1 | Ambiente de execução JavaScript/TypeScript. |

### Aplicações (apps/)

| Serviço | Tecnologia | Porta de Desenvolvimento |
| :--- | :--- | :--- |
| `backend` | **NestJS** (TypeScript) | `3000` | API principal. |
| `cdc-consumer` | **NestJS** (TypeScript) | `3001` | Serviço consumidor de eventos (CDC/Integração). |
| `frontend` | **ReactJS** + **Vite** (TypeScript) | `5173` | Interface de usuário. |

### Pacotes Compartilhados (packages/)

| Pacote | Tecnologia | Propósito |
| :--- | :--- | :--- |
| `database` | **Prisma** | Abstração e cliente para acesso a PostgreSQL/MySQL. |

---

## Instruções de Instalação e Execução

Siga estes passos para preparar e rodar o projeto em seu ambiente local.

### 1. Pré-requisitos

Certifique-se de ter instalado:
* **Git**
* **Node.js (versão 24.10.1)**
* **pnpm** (Globalmente: `npm install -g pnpm`)

### 2. Inicialização

Clone o repositório e navegue até a pasta raiz:

```bash
git clone 
cd mca-monorepo