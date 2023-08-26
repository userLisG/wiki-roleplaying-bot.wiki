# Introdução
- O BOT possui um sistema de painel do usuário, onde será adaptado todas as informações relacionadas ao próprio usuário. Não será apenas realizado por comandos, jogadores terão um painel bem mais agradável no momento de manipulação de informações. A ideia do painel do usuário é desenvolver algo mais versátil ao jogador, evitando comando em barra(`/`). Atualmente o sistema possui quatro sistemas, sendo: Criar conta, criar sugestão, criar Ticket e comandos disponíveis. Cada opção possui uma configuração de resposta diferente, focada em auxiliar os jogadores que estão inclusos no painel do usuário. O propósito do painel é estar em constante sincronia com o atual sistema dinâmico, onde seja, todas as mudanças realizadas pelo [painel administrativo](https://github.com/userLisG/wiki-roleplaying-bot/wiki/Administrator-Panel-System) serão acobertadas automaticamente no painel do usuário, dando informações aos usuários em tempo real de alteração feita pelos administradores.

- Todos os usuários terão acesso aos três botões, cada um possui uma especificação diferente e nela é acobertada ao próprio gerenciamento do BOT e sistemas interativos.

# Progresso
|     User Panel System      |              Progress bar                    |                 fixed                   |
|         :---:              |                 :---:                        |                 :---:                   |
| Create Account System      | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://github.com/userLisG/wiki-roleplaying-bot/wiki/User-Panel-System#create-account-system)
| Suggestions System         | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://github.com/userLisG/wiki-roleplaying-bot/wiki/User-Panel-System#create-suggestion-system)
| Create Ticket System       | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://github.com/userLisG/wiki-roleplaying-bot/wiki/User-Panel-System#ticket-system)
| Spec Commands System       | ![tesdfd](https://geps.dev/progress/78)      | [Github Topic](https://pages.github.com/)
| Interative Faction System  | ![tesdfd](https://geps.dev/progress/100)     | [Github Topic](https://github.com/userLisG/wiki-roleplaying-bot/wiki/User-Panel-System#interative-faction-system)
| Interative Groups System   | ![tesdfd](https://geps.dev/progress/89)     | [Github Topic](https://github.com/userLisG/wiki-roleplaying-bot/wiki/User-Panel-System#interative-groups-system)

# Commands interative Sytem
O sistema de comandos também é totalmente imersivo a modificações pelos desenvolvedores. O propósito do sistema de comandos é deixar o mais prático e adaptado possível para o usuário, isto é, ele pode ser configurado, criado ou modificado simplesmente acessando o arquivo `./spec_commands.js`, lá o desenvolvedor conseguirá realizar todas as ações disponíveis no botão de comandos disponíveis. 

Atualmente o BOT possui um total de 10 comandos e está implementado com 2 sistemas diferentes de interação, sendo o sistema de facções e o sistema de monitoramento de grupos. Os administradores realizam o gerenciamento desses dois sistemas, sem sequer contar com o acesso a algum banco de dados, com exceção do seu próprio arquivo de armazenamento.

## Create Account System
- O sistema de criação de conta é bem versátil e pode ser manipulado pelos administradores a qualquer momento. Sua ideia é ser o mais dinâmico, com um visual agradável e que seja de fácil entendimento aos usuários leigos do Discord. A maior diferença desse sistema para os demais é que atualmente ele conta com o total de trinta questões armazenadas no seu sistema. O administrador, usando o [painel administrativo](https://github.com/userLisG/wiki-roleplaying-bot/wiki/Administrator-Panel-System) consegue configurar a quantidade de questões que os usuários deverão responder no painel. Atualmente o sistema não conta com a habilidade de gerenciamento das questões, porém em um futuro próximo desejo realizar essa alteração e após ela, os administradores de nível superior poderão alterar, adicionar e configurar novas questões automaticamente, sem necessidade de desligar o BOT ou mexer no código fonte.

- O sistema de criação de contas será totalmente feito pelo Discord. Se você entrar dentro do servidor sem ter uma conta dará de cara com uma caixa de diálogo avisando que você não possui uma conta no servidor e te dará o link do servidor do Discord. Quando o jogador for ao Discord para criar sua conta, ele terá acesso ao painel do usuário com um autoexplicativo simples de como funciona o sistema. No primeiro clique o BOT já verificará se o usuário está cadastrado ou não no banco de dados, caso esteja, ele poderá ver dados dos seus personagens, caso contrário, iniciará a criação de conta do usuário.

- O sistema de criação de contas é totalmente imersivo a estrutura do universo roleplaying, o propósito dele é ser o mais didático e imersivo, mas sem seguir a mesma lógica que os outros BOTS de Whitelist. Esse BOT seguirá seu próprio parâmetro de whitelist que nenhum outro BOT possui. Nossa lógica será gerar uma série de questões que serão embaralhadas a cada usuário que tentar criar sua conta, para isso vamos usar o lowdb e manter o salvamento os dados em arquivos .json para que, caso o BOT tenha uma queda ou algo relacionado, não percamos todo uma resposta realizada pelo usuário e cause problemas que façam ele ter que fazer novamente.

- Usaremos MySQL para conectar com o banco de dados do servidor, isto é, o banco de dados que foi cadastrado pelo [painel administrativo de nível superior](https://github.com/userLisG/wiki-roleplaying-bot/wiki/Administrator-Panel-System#painel-de-n%C3%ADvel-superior), nós fazemos várias interações para verificar se de fato o usuário daquela pessoa está sendo verificada ou se realmente existe. 

 - 1. Conectamos a primeira vez em uma resposta de modal para verificar se o usuário existe ou não no banco de dados. Lá, verificamos usando um contador (nativo do MySQL) para ver se for 0, é que não existe, se tiver resposta é que existe aquela conta.
- 2. Conectamos para verificar novamente se existe uma password com a mesma criptografia no banco de dados, se existir, ele gera outra criptografia com outra senha aleatória.
- 3. Conectamos a última vez para realizar a inserção desse usuário no banco de dados.

- Nós também possuímos algumas definições para checar se esse usuário foi duplicado, principalmente para espertinhos que querem burlar ou bugar nossas dependências. Se dois usuários iniciarem a criação de conta, ele verificará e responderá se está havendo algo relacionado a burlagem do sistema e reportará um aviso aos administradores e dará um mute automático de uma hora para aquele que fez essa ação, proposital ou não. Nós realizamos essa punição como forma de demonstrar que ele fez o erro.

- Os jogadores que criarem suas respectivas contas, receberão uma mensagem no privado com dados do servidor, lá terá uma senha aleatória gerada pelo próprio BOT, porém, o usuário poderá realizar a alteração no momento que logar no jogo, usando o comando `/alterarsenha`, mas no momento que o usuário alterar a senha, não nos responsabilizamos por qualquer problema relacionado a perca de senha, apenas se for enviado uma solicitação por esquecer ou perder a senha.

### Questions to Account System
- O sistema de questões do servidor segue um parâmetro diferente de outros BOTS que usam de whitelist. Nosso sistema possui uma série de questões estabelecidas, atualmente nosso sistema conta com o total de 30 questões e poderá ser adicionado a qualquer momento, sem haver necessidade de nenhum uso dos comandos ou etcétera. Essas questões são aleatórias no momento que são puxadas no sistema de criação de contas, ou seja, quando o jogador puxar para criar uma conta, ele embaralha um total de 8 questões por `Select Menu`, ou seja, cada um terá uma série de questões diferentes, para evitar que se aproveitem disso. Depois de responder o total dessas 8 questões, você também terá que responder três em forma de modals (Painéis que aparecem na sua tela).

### Manager characters to Account System
- O sistema de gerenciamento de personagens é totalmente adaptável, lá você poderá realizar as configurações avançadas em relação a estruturar informações sobre sua personalidade, roupas, trajes que usa, acessórios personalizados, cor dos olhos, cor de cabelo e dentre várias outras coisas que estarão listadas abaixo. Inicialmente, você terá que clicar no botão de gerir conta, caso não possua nenhuma conta vinculada ao seu Discord e nenhum personagem, apenas abrirá o painel de criação de contas, mas se existir uma conta e nenhum personagem, será adicionado ao painel de criação de personagens, onde você escolherá todas as informações dele.

#### Security Code to Character System
- Para segurança no momento que você criar seu personagem, você precisará definir um código de segurança, nele, caso alguém consiga acessar seu usuário do Discord, não conseguirá realizar nenhuma ação contra seu personagem.

> **NOTA DO DEV:**
> 1. Essas trinta questões foram criadas por mim, Telhada, Ek*(carol SAMP)* e Melissa*(Abby)*.
> 2. Não há como alterar a quantidade das questões, apenas no código-fonte. (Em um futuro próximo, dará.)
> 3. Tudo será armazenado no arquivo `./modules/logs/temporary.json`, na categoria: `LOGS_ACCOUNTS`. 
> 4. As contas também são armazenadas no arquivo temporário.

## Create Suggestion System
O sistema de criações de sugestões funciona da maneira mais simples possível, basta clicar no botão e responder um modal com sua própria sugestão. Também usamos um recurso de armazenamento, isto é, usamos o lowdb para saber quantas sugestões foram enviadas e sempre atualiza, conforme uma sugestão é enviada, ele salva a sua quantidade.

Essa sugestão será processada no chat estabelecido pelos gestores do servidor no início do BOT, então após o usuário responder ao modal, será criado uma mensagem em embed no canal com o título da sugestão de número armazenado, dois emojis de positivo e negativo e uma thread pública para que os usuários consigam comentar ou falar algo relacionado a aquela sugestão.

O atual sistema de salvamento conta com interações ao lowdb, armazena a sugestão enviada no log `./logs/temporary.json` e salvará a configuração na variável `enviado`, ou seja, sempre que essa variável for puxada pelo sistema de sugestões ela atualizará com +1 no meu sistema, isso é bem simples e usamos .assign para corresponder a adição pelo lowdb.

## Ticket System
O sistema de ticket é totalmente personalizável, suas questões podem ser corrigidas, adicionadas ou deletadas simplesmente indo no `./menu_Ticket.js`, ele armazena todos os menus de configurações adaptáveis ao sistema de ticket e pode ser alterado conforme a preferência dos gestores.

Deixo incluso também que não há necessidade de alterar dados fúteis manualmente, como o IP, porta, cache, fóruns, site e dentre várias outras informações, isto é, elas são atualizadas automaticamente, conforme os gestores ou responsáveis pelo BOT atualizarem esse tipo de dado pelo painel administrativo. A preferência do sistema de ticket é ser totalmente interativo com o usuário, mas que não atrapalhe o administrador ou deixe algo visualmente desagradável, ou seja, até ser de fato solicitado a presença de um administrador, os canais atribuídos a categoria de ticket ficarão escondidos e não poderão ser acessados por terceiros, apenas pelo criador do ticket e usuários com o cargo de administrador global, com acesso geral, de resto, ninguém mais terá acesso.

O usuário ao abrir um ticket conseguirá ver uma embed com um `selectMenu` disponível para seu acesso, lá ele conseguirá consultar informações sobre o SAMP, informações sobre o fórum, dúvidas do Discord ou até mesmo para saber os status das interações do BOT. O usuário também conseguirá ter acesso a categoria 'outros' onde conseguirá descrever sua dúvida mais avançada em um `modal` e, após responder, um canal será aberto para, enfim, os administradores terem acesso e ajudarem aos jogadores. 

O sistema de ticket só possui três botões e o resto é menus, tudo para deixar o mais agradável possível. O jogador poderá excluir o canal a qualquer momento finalizando o ticket pelo botão 'finalizar ticket', ou caso haja necessidade, o administrador também terá acesso ao botão 'Forçar finalização' para encerrar bruscamente o encerramento do ticket.

O BOT também possui um sistema de transcript, mas não usamos dependências externas, como hastebin ou pastebin, ele armazena todas as informações usando messageColletor e salva tudo em um arquivo em .txt que, ao ser finalizado o ticket ou forçado seu encerramento será publicado automaticamente como arquivo em um canal privado, selecionado inicialmente pelo arquivo de configurações.

## Interative Faction System 
O sistema de facções conta atualmente como um dos mais práticos e fáceis sistemas, principalmente ao desenvolvimento do usuário. Com esse sistema totalmente adaptado o universo de gerenciamento de facções se tornou algo fácil e prático, totalmente versátil aos membros da equipe de facções e seus principais usuários, os líderes de facções. Pelo [painel do usuário](urllsaqui) sistema de verificação de facções será totalmente imersivo. 

> O usuário poderá acessar o comando de facções usando o /facções ou indo ao painel do usuário, no momento que ele acessar a facção em que ele próprio é o líder, será disponibilizado botões de solicitação, como pedir turf-map, ajuda inicial e etcétera. Tudo isso será possível por causa do painel administrativo de nível superior ou intermediário, que disponibilizará ao administrador, a permissão de poder criar, editar ou até mesmo deletar uma facção, onde ele poderá configurar várias opções, abaixo podem ver uma imagem do painel de gerenciamento de facções.

O administrador poderá:
1. Alterar o nome da facção;
2. Alterar o tipo da facção (Possui três tipos: Criminosa | Pública | Governamental);
3. Alterar descrição da facção.
4. Alterar nível de oficial da facção.
5. Alterar recrutamento da facção.
6. Excluir facção.

> NOTA DO DESENVOLVEDOR:
Alterações do nome da facção está configurada para no máximo, 30 caracteres, disponíveis para emojis e caracteres especiais.
Alterações de tipos se estabilizam em três grupos, Criminosas, Públicas e Governamentais. Cada grupo possui uma especificação diferente, facções do tipo Governamental possuem liberação do botão de ativação e desativação do recrutamento enquanto facções criminosas e públicas não possuem acesso a esse respectivo botão. Também incluso que facções governamentais, quando estão com o recrutamento desativado, o convite do grupo ficará desativado no [painel do usuário](urlaquiii), apenas quando ativado que disponibilizará o grupo de convite. As configurações dão dadas ao arquivo `./logs/factions.jsom` é lá estará todos os dados adaptados das facções.

## Interative Groups System
O sistema de grupos também é totalmente interativo e manipulável pelo nosso gerenciamento de BOT. Como o servidor abrange uma margem grande de grupos de monitoramento, o BOT poderá realizar essa verificação automática, principalmente em ações que o administrador precisaria estar no grupo para realizá-las, ele simplesmente pode modificar o grupo usando o BOT. 

O sistema de gerenciamento de grupos é permitido apenas para administradores, ou seja, usuários comuns não terão acesso a adição do BOT em seus respectivos grupos sem o gerenciamento do BOT.

Deixamos salvos também que ele possui um sistema de monitoramento de mensagens, ou seja, ele possui sistemas de verificação dos usuários, divulgação de invite, spam de urls e insultos configurados na memória do BOT. Os administradores podem ativar e desativar esses sistemas a qualquer momento pelo [painel administrativo de nível superior ou intermediário](acessandoaquiurl).