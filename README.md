#  Sistema de Votação Virtual — Liga de Rap

Sistema completo para gestão de votações em competições de rap, desenvolvido com arquitetura em camadas e foco na integridade dos dados e segurança.

##  Acesse o Sistema em Produção
👉 **[Clique aqui para acessar a Visão do Eleitor (Vercel)](https://eleitor-votacao-roan.vercel.app/)**

##  Sobre a Arquitetura
O projeto foi construído de forma modular, separando as responsabilidades em diferentes aplicações:

*   **API (Back-end):** Desenvolvida em C# / .NET e SQL Server. Responsável pelas regras de negócio, autenticação e persistência. Hospedada no Railway.
*   **Front-end (Eleitor):** Interface para os fãs votarem. Hospedada na Vercel.
*   **Front-end (Admin/Caixa):** Interfaces de gestão (em repositórios separados).

## 🔗 Links dos Repositórios
*   [Repositório da API (C#/.NET)](https://github.com/bernardo-dev-maker/votacao-api)
*   [Repositório do Front-end Eleitor](https://github.com/bernardo-dev-maker/eleitor-votacao)
*   [Repositório do Front-end Admin](https://github.com/bernardo-dev-maker/admin-votacao)
*   [Repositório do Front-end Caixa](https://github.com/bernardo-dev-maker/caixa-votacao)

## 🛠️ Tecnologias Utilizadas
*   **Back-end:** C# / .NET, ASP.NET Core Web API, SQL Server.
*   **Front-end:** HTML, CSS, JavaScript (Vanilla).
*   **Deploy:** Railway (API/DB) e Vercel (Front).
