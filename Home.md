# Créditos
- O BOT possui os créditos de todos que participaram realmente do projeto, auxiiaram como um aglomerado de informações que melhoraram sua própria estrutura, resolveram seus erros e coisas inóspitas. Aos esclarecimentos, os direitos autorais do BOT são acordados a Julio Cesar, também conhecido na comunidade como KAKA ou LisG. Também possui seus direitos reservados a licenciatura padrão do próprio github que mantém os dados cobertos por mim, o gestor.

> - COPYRIGHT © LisGood LTDA. The progress and development.

# Barra de progresso 
- Atualmente o BOT está em constante desenvolvimento, com seus principais conteúdos adicionais e condicionais a sua infraestrutura. Seu início, como dito na introdução, foi em 2023 no servidor Los Santos Roleplay, seu foco é se manter totalmente modular, sem haver necessidade de tais sistemas para iniciar e funcionar perfeitamente. Abaixo terá uma lista de sistemas e seu atual progresso de desenvolvimento.

| Dynamic BOT System         |              Progress bar                    |                 fixed                   | 
|         :---:              |                 :---:                        |                 :---:                   |
| Start Dependences          | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://github.com/userLisG/wiki-roleplaying-bot/wiki#start-dependences)
| Start Functions            | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://github.com/userLisG/wiki-roleplaying-bot/wiki#start-functions)
| Verify Connections         | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://github.com/userLisG/wiki-roleplaying-bot/wiki#verify-connections)
| Configurations BOT.json    | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://pages.github.com/)
| Verify channels            | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://pages.github.com/)
| Send embeds to channels    | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://pages.github.com/)
| Logger Dynamic System      | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://pages.github.com/)
| Insult-urls-invites System | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://pages.github.com/)

## Start Dependences
- Atualmente o projeto possui nove dependências que estão sendo usadas em sua infraestrutura, cada dependência possui uma ação diferente e são open-source, ou seja, estão no site público e qualquer um pode realizar o download, porém, nós temos algumas que foram alteradas para interagir melhor com as necessidades do BOT. Atualmente: `samp-query, MySQL, axios, discord-logs, discord.js, djs-commander, ms, lowdb e iconv-lite`, cada uma delas está atrelada a algum sistema interativo do nosso BOT, porém, não depende de nenhuma delas para funcionar, apenas o `djs-commander` e o `discord.js` que são as necessárias para ativar o processo de desenvolvimento do BOT. A interação com o samp-query está modificada com o código open do @Cartter, um dos desenvolvedores de BOT que tem disponível tal livraria.

- Também há interações com API externas, como uma feita pela [@melissa-silva](https://github.com/melissa-silva) que faz conexão com todos os serviços do SAMP, automaticamente pelo IP e porta do servidor, já que a livraria do samp-query não consegue fazer essas conexões. O atual sistema faz conexão de um em um minuto para a API, para evitar que force ela a ponto de receber um bloqueio por attack.

## Start Functions
- O BOT atualmente possui o total de cinco funções nativas dele próprio e são necessárias para o funcionamento de diversos sistemas, principalmente o sistema de logs e de facções, já que ele atua com interatividade nessas principais conexões. A ideia é deixar o máximo de funções para melhorar e amplificar grande parte dos nossos sistemas, também é uma das principais práticas que almejo deixar em ação é otimizar o código ao uso de funções e adaptações do próprio JavaScript. Nós temos funções de interação com o log de facções, logs gerais, logs de grupos, também possuímos interações com o próprio banco de dados, com um log único para ele, puxado por uma função chamada `getMysqlResponsive`.

- Cada função se inicia no arquivo `./modules/events/ready/start-bot/start-functions.js`.

## Verify Connections
- 

# Estrutura
- Veja abaixo uma lista de sistemas que há atualmente no BOT.
```
modules/
  |◟ Dynamic BOT System/
  |  ◟ Start dependences (COMPLETE);
  |  ◟ Start functions (COMPLETE);
  |  ◟ Verify connections (mysql, samp-query) (COMPLETE);
  |  ◟ Configurations_BOT.json set (COMPLETE);
  |  ◟ Verify channels to configurations (COMPLETE);
  |  ◟ Verify embeds to messages in channels selected (COMPLETE);
  |  ◟ Verify and monitor System (COMPLETE);
  |  ◟ Logger Dynamic System; (INCOMPLETE);
  |  ◟ Insults and urls spam System (COMPLETE);
  |
  |◟User Panel System/
  |  ◟ Ticket-System (COMPLETE);
  |  ◟ Suggestions-System (COMPLETE);
  |  ◟ Create-Account-System (NO-STARTED);
  |  ◟ Commands-System (COMPLETE);
  |
  |◟ Administrator Panel System/
  |  ◟ Manager-BOT (Management+) (COMPLETE); 
  |  ◟ Manager-Factions (Lead+ and Faction Team) (COMPLETE);
  |  ◟ Manager-Groups (Lead+) (COMPLETE);
  |  ◟ Manager-Users (Game Admin+); (INCOMPLETE);
  |
  |◟ Faction Panel System/
  |  ◟ Manager-Charge; (NO-STARTED);
  |  ◟ Manager-Drugs; (NO-STARTED);
  |
  |◟ Intranet Panel System/
  |  ◟ Intranet-patrol/
  |    ◟ Control Unity; (NO-STARTED);
  |    ◟ Control Police; (NO-STARTED);
  |    ◟ Control Relatory; (NO-STARTED);
  |
  |  ◟ Intranet-Investigations;
  |    ◟ Control Reports; (NO-STARTED);
  |    ◟ Control investigations; (NO-STARTED);
  |    ◟ Control officer; (NO-STARTED);
```