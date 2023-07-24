# Créditos
- O BOT possui os créditos de todos que participaram realmente do projeto, auxiiaram como um aglomerado de informações que melhoraram sua própria estrutura, resolveram seus erros e coisas inóspitas. Aos esclarecimentos, os direitos autorais do BOT são acordados a Julio Cesar, também conhecido na comunidade como KAKA ou LisG. Também possui seus direitos reservados a licenciatura padrão do próprio github que mantém os dados cobertos por mim, o gestor.

> - COPYRIGHT © LisGood LTDA. The progress and development.

# Barra de progresso 
- Atualmente o BOT está em constante desenvolvimento, com seus principais conteúdos adicionais e condicionais a sua infraestrutura. Seu início, como dito na introdução, foi em 2023 no servidor Los Santos Roleplay, seu foco é se manter totalmente modular, sem haver necessidade de tais sistemas para iniciar e funcionar perfeitamente. Abaixo terá uma lista de sistemas e seu atual progresso de desenvolvimento.

| Dynamic BOT System         |              Progress bar                    |                 fixed                   | 
|         :---:              |                 :---:                        |                 :---:                   |
| Start Dependences          | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://pages.github.com/)
| Start Functions            | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://pages.github.com/)
| Verify Connections         | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://pages.github.com/)
| Configurations BOT.json    | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://pages.github.com/)
| Verify channels            | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://pages.github.com/)
| Send embeds to channels    | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://pages.github.com/)
| Logger Dynamic System      | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://pages.github.com/)
| Insult-urls-invites System | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://pages.github.com/)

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

# Start Dependences
- O projeto inicia com suas dependências principais, cada uma possui uma configuração diferente, são todas open-source que estão no site npmjs, porém, a dependência MySQL e samp-query foram alteradas por necessidade do desenvolvimento. Samp-query foi modificado e realizado algumas configurações para usarmos até mesmo em servidores que possuem segurança de nível `ddos`, anteriormente, essa livraria fazia conexão com o servidor usando o client e por isso acontecia do servidor bloquear o requerimento, já que era interpretado pela máquina como um ataque e não como um client-open. Agradeço ao @cartter, outro desenvolvedor de BOTS, por 