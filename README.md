# OSIRIS

Este repositório funciona como um repositório “guia” do projeto OSIRIS. A ideia é manter a organização recomendada:

- um repositório principal para documentação e visão geral
- quatro repositórios separados para cada componente do sistema

Os repositórios de implementação são:

- [osiris_back](osiris_back) — camada de backend do projeto
- [osiris_front](osiris_front) — camada de frontend/interface
- [osiris_hass_addon](osiris_hass_addon) — add-on para Home Assistant
- [osiris_ws](osiris_ws) — servidor WebSocket em Python

## Visão geral

O projeto OSIRIS foi organizado em módulos independentes para separar responsabilidades e facilitar a integração com o Home Assistant. A ideia central é combinar uma interface de interação com um servidor WebSocket que pode ser consumido por um add-on do Home Assistant.

## Arquitetura proposta

O fluxo básico do sistema é:

1. O frontend consome ou interage com a camada de backend.
2. O servidor WebSocket, localizado em [osiris_ws](osiris_ws), recebe e processa mensagens em tempo real.
3. O add-on de Home Assistant, em [osiris_hass_addon](osiris_hass_addon), atua como ponte entre o ambiente Home Assistant e o servidor OSIRIS.
4. O backend, em [osiris_back](osiris_back), é o ponto de evolução para regras de negócio e integrações futuras.

## Repositórios

### 1. osiris_back

Local: [osiris_back](osiris_back)

Responsabilidade:
- armazenar a lógica de backend do projeto
- servir como base para APIs, serviços e integrações futuras

Observações:
- atualmente o repositório contém apenas a estrutura inicial, documentação e assets visuais
- é o componente mais vazio do ecossistema até o momento

### 2. osiris_front

Local: [osiris_front](osiris_front)

Responsabilidade:
- concentrar a interface gráfica do projeto
- fornecer a experiência visual para usuários e administradores

Observações:
- também está em fase inicial
- contém a estrutura básica do projeto, licença e arquivos de identidade visual

### 3. osiris_hass_addon

Local: [osiris_hass_addon](osiris_hass_addon)

Responsabilidade:
- oferecer a integração do projeto com Home Assistant por meio de um add-on
- permitir que o sistema seja instalado e executado no ecossistema Home Assistant

Recursos principais:
- definição do add-on em [osiris_hass_addon/osiris/config.yaml](osiris_hass_addon/osiris/config.yaml)
- estrutura para build do container em [osiris_hass_addon/osiris](osiris_hass_addon/osiris)
- documentação e arquivos de tradução

### 4. osiris_ws

Local: [osiris_ws](osiris_ws)

Responsabilidade:
- implementar o servidor WebSocket do projeto
- fornecer comunicação em tempo real para o restante da solução

Recursos principais:
- código Python em [osiris_ws/src](osiris_ws/src)
- configuração do projeto em [osiris_ws/pyproject.toml](osiris_ws/pyproject.toml)
- ponto de entrada principal em [osiris_ws/runserver.py](osiris_ws/runserver.py)
- suporte a execução com Procfile e Pipenv

## Estrutura do projeto

```text
osiris/
├── osiris_back/
├── osiris_front/
├── osiris_hass_addon/
└── osiris_ws/
```

## Como usar

1. Clone este conjunto de repositórios em um ambiente de desenvolvimento.
2. Trabalhe no componente correspondente à função que deseja implementar:
   - frontend em [osiris_front](osiris_front)
   - backend em [osiris_back](osiris_back)
   - integração Home Assistant em [osiris_hass_addon](osiris_hass_addon)
   - comunicação WebSocket em [osiris_ws](osiris_ws)
3. Defina as integrações entre os módulos conforme a arquitetura evoluir.

## Próximos passos recomendados

- completar a implementação do backend em [osiris_back](osiris_back)
- desenvolver a interface em [osiris_front](osiris_front)
- expandir a integração com Home Assistant em [osiris_hass_addon](osiris_hass_addon)
- estabilizar e documentar os fluxos do servidor WebSocket em [osiris_ws](osiris_ws)

## Resumo

O projeto OSIRIS é uma solução modular composta por quatro repositórios que trabalham juntos para fornecer uma experiência integrada entre interface, comunicação em tempo real e automação com Home Assistant.
