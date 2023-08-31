# Documentação da Aplicação - Google Video Intelligence Dashboard

Bem-vindo à documentação da aplicação Google Video Intelligence Dashboard! Esta documentação fornece uma visão abrangente das funcionalidades, componentes e processos desta aplicação desenvolvida em Angular, utilizando o Tailwind CSS para estilização, e integrando as tecnologias Firebase e Google Video Intelligence API.

## Índice

1. [Introdução](#introdução)
2. [Funcionalidades](#funcionalidades)
3. [Configuração](#configuração)
4. [Instalação](#instalação)
5. [Uso](#uso)
6. [Componentes](#componentes)
7. [Serviços](#serviços)
8. [Contribuição](#contribuição)
9. [Licença](#licença)

## Introdução

A **Google Video Intelligence Dashboard** é uma aplicação web que tem como objetivo principal utilizar a Google Video Intelligence API para analisar vídeos e extrair informações relevantes, como detecção de objetos, detecção de rostos, reconhecimento de fala, entre outros. A aplicação foi desenvolvida em Angular, oferecendo uma interface amigável e interativa aos usuários. A estilização é feita utilizando o Tailwind CSS para garantir um design moderno e responsivo.

## Funcionalidades

- Autenticação de usuários por meio do Firebase.
- Upload de vídeos para análise.
- Utilização da Google Video Intelligence API para extrair informações dos vídeos.
- Exibição das informações extraídas de maneira organizada na interface.

## Configuração

Antes de executar a aplicação, você precisará configurar as integrações necessárias:

1. **Firebase:**
   - Crie um projeto no [Firebase Console](https://console.firebase.google.com/).
   - Obtenha as credenciais de configuração (apiKey, authDomain, projectId, etc.).
   - Cole as credenciais no arquivo `src/environments/environment.ts`.

2. **Google Video Intelligence API:**
   - Crie um projeto na [Google Cloud Console](https://console.cloud.google.com/).
   - Habilite a Google Video Intelligence API para o projeto.
   - Gere uma chave de API e adicione-a ao código onde for necessário para fazer chamadas à API.

## Instalação

1. Clone este repositório para o seu ambiente local.
2. Navegue até o diretório do projeto: `cd nome-do-diretorio`.
3. Instale as dependências: `npm install`.
4. Inicie a aplicação: `ng serve`.
5. Abra o navegador e acesse: `http://localhost:4200`.

## Uso

1. Faça login na aplicação utilizando as opções de autenticação fornecidas pelo Firebase.
2. Após o login, você terá acesso à funcionalidade de upload de vídeos.
3. Faça o upload de um vídeo.
4. A aplicação utilizará a Google Video Intelligence API para analisar o vídeo e extrair informações relevantes.
5. As informações extraídas serão exibidas de maneira organizada na interface.

## Componentes

A aplicação é dividida em vários componentes para melhor organização:

- **Login Component:** Responsável pelo processo de autenticação dos usuários.
- **Upload Component:** Permite o upload de vídeos para análise.
- **Video Analysis Component:** Exibe as informações extraídas da análise do vídeo.

## Serviços

- **AuthService:** Lida com a autenticação dos usuários utilizando o Firebase.
- **VideoService:** Gerencia o processo de upload de vídeos e interação com a Google Video Intelligence API.

## Contribuição

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues para problemas encontrados ou novas funcionalidades. Se desejar contribuir diretamente, siga o fluxo de fork, branch e pull request.

 