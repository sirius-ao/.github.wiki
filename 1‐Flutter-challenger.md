# Desafio Técnico Unificado – Desenvolvedor Flutter

Objetivo: Desenvolver uma aplicação Flutter multiplataforma (Android e iOS) de alto desempenho, combinando a funcionalidade de um aplicativo de gerenciamento de projetos com a capacidade de consumir e armazenar dados de uma API externa. A aplicação deverá ter sincronização em tempo real, persistência local e cache, além de uma interface interativa e moderna.

## Instruções:
**Funcionalidade Principal:**
Crie um aplicativo de gerenciamento de projetos com recursos de:

* Login de usuários.
* Criação, edição e acompanhamento de tarefas.
* Compartilhamento de tarefas e sincronização em tempo real entre diferentes usuários (Firebase ou WebSockets).
* Armazenamento local de dados para visualização e edição offline (SQLite ou Hive).
* Consumo de uma API pública (pode ser uma API de gerenciamento de projetos fictícia ou existente) para carregar dados complementares ou interagir com outros serviços (por exemplo, a integração de notícias relacionadas a gestão de projetos, ou atualizações externas).

## Armazenamento Local e Cache:
* Implemente um sistema de cache para garantir que as informações mais recentes sejam mantidas localmente e sincronizadas com a API.
* Permita que o usuário organize e salve tarefas para visualização e gerenciamento offline, garantindo a persistência local dos dados.

## Interface do Usuário (UI/UX):
* A interface deve ser moderna e altamente responsiva, utilizando animações e transições personalizadas para navegação e feedback.
* Use widgets otimizados como o ListView.builder para renderizar grandes listas de tarefas sem perder desempenho.
* Crie uma experiência de usuário agradável e intuitiva, com animações fluidas ao adicionar ou modificar tarefas.

## Gerenciamento de Estado:
* Utilize BLoC/Cubit ou Provider para gerenciamento de estado eficiente e modular, garantindo que a aplicação mantenha a separação de responsabilidades e possa escalar facilmente.

## Desempenho e Sincronização:
* A aplicação deve garantir desempenho otimizado, tanto no carregamento quanto na navegação entre telas e durante a sincronização dos dados (offline e online).
* Implementar Firebase ou WebSockets para sincronização em tempo real entre usuários.

## Navegação Offline:
* A aplicação deve permitir que os usuários visualizem e manipulem as tarefas salvas localmente, mesmo quando não houver conexão com a internet.
* Quando a conexão for restabelecida, as alterações devem ser sincronizadas automaticamente com o servidor/API.
