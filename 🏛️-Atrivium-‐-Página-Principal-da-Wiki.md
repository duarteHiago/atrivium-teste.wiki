## 📖 Introdução
**Atrivium** é um projeto acadêmico desenvolvido como parte da disciplina **Desenvolvimento de E-Commerce com CMS**.  

O objetivo do trabalho foi aplicar conceitos de **Content Management System (CMS)** em um projeto de e-commerce moderno, focando em **facilidade de gestão de conteúdo sem necessidade de programação**, enquanto se exploram tecnologias web avançadas.  

O tema escolhido para o projeto foi um **e-commerce de NFTs gerados por Inteligência Artificial**, permitindo que usuários criem imagens exclusivas, convertam em tokens NFT e comercializem dentro da própria plataforma.  

---

## 🛠️ Objetivos do Projeto
- Criar uma aplicação web **moderna, limpa e intuitiva**, com design tech/big-tech.  
- Desenvolver um sistema **CMS** para gestão de banners, páginas e conteúdo.  
- Implementar **geração de NFTs via IA** e marketplace integrado.  
- Estruturar uma arquitetura **modular e escalável**, tanto no frontend quanto no backend.  
- Aplicar conceitos de **segurança, autenticação e roles de usuário** (admin e usuário comum).  

---

## 📂 Arquitetura do Projeto

### 🔹 Estrutura Geral
O projeto é dividido em **duas grandes áreas**: **Frontend** e **Backend**, com uma separação clara de responsabilidades.  

* atrivium-teste/
*  │
*  ├─ frontend/ # Aplicação React com Styled-Components
*  ├─ backend/ # API Node.js/Express com arquitetura em 3 camadas
*  ├─ database/ # Scripts de banco PostgreSQL e seeds
*  ├─ README.md
*  └─ package.json
---

### 🔹 Frontend
- **Tecnologia principal:** React + Styled-Components  
- **Organização de pastas sugerida:**  

* frontend/
* │
* ├─ src/
* │ ├─ components/ # Componentes reutilizáveis (buttons, inputs, cards)
* │ ├─ pages/ # Páginas do sistema (login, marketplace, gerador de NFT)
* │ ├─ services/ # Comunicação com API e lógica de requisições
* │ ├─ routes/ # Rotas da aplicação
* │ ├─ styles/ # Estilos globais e tema (cores, tipografia)
* │ └─ utils/ # Funções auxiliares e helpers
* │
* ├─ public/ # Arquivos estáticos
* └─ package.json

- **Destaques:**  
  - Layout **modular** e responsivo  
  - Design limpo, tech e minimalista  
  - Preparado para **integração futura com qualquer API de IA**  
  - Componentização para facilitar manutenção e escalabilidade  

---

### 🔹 Backend (sujeito a alterações)
- **Tecnologia principal:** Node.js + Express  
- **Arquitetura:** **3 camadas clássicas**  

*  backend/
*  │
*  ├─ controllers/ # Recebe as requisições HTTP e coordena a lógica
*  ├─ services/ # Contém a lógica de negócio e integração com APIs externas
*  ├─ repositories/ # Acesso ao banco de dados (PostgreSQL)
*  ├─ routes/ # Define endpoints da aplicação
*  ├─ middlewares/ # Autenticação, validação e tratamento de erros
*  ├─ models/ # Modelos de dados (Prisma, Sequelize ou similar)
*  └─ app.js # Inicialização do servidor


- **Camadas explicadas:**  
  1. **Controller:** Recebe a requisição do frontend, chama o serviço correspondente e retorna a resposta.  
  2. **Service:** Contém toda a **lógica de negócio**, validações e regras da aplicação.  
  3. **Repository:** Comunicação com o banco de dados, consultas e persistência de dados.  

- **Vantagens da arquitetura em 3 camadas:**  
  - Separação clara de responsabilidades  
  - Facilita manutenção, testes e escalabilidade  
  - Permite integração fácil com novos módulos, como geração de NFTs, marketplace ou CMS  

---

## ⚡ Tecnologias e Ferramentas
- **Frontend:** React, Styled-Components, React Router  
- **Backend:** Node.js, Express, JWT, PostgreSQL  
- **Banco de Dados:** PostgreSQL com migrations e seeds  
- **CMS interno:** Sistema de gerenciamento de banners, conteúdos e usuários  
- **Controle de versão:** GitHub  

---

## 🌐 Funcionalidades Principais
- Sistema de autenticação com **roles de usuário (admin e comum)**  
- **Tela de login** moderna e responsiva  
- **Interface de geração de NFTs via IA**  
- **Marketplace interno** para compra e venda de NFTs  
- **CMS** para gestão de banners, páginas e conteúdo sem programação  
- **Arquitetura modular**, preparada para escalar funcionalidades futuras  

---

## 💡 Observações
- Projeto pensado como **MVP acadêmico**, mas estruturado profissionalmente.  
- Arquitetura permite integração com qualquer modelo de IA e futura expansão para features avançadas.  
- Todo o projeto segue boas práticas de **modularidade, componentização e clean code**. ![alt](url)
