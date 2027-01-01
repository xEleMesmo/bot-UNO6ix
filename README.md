# BOT6ix

Bot de jogos para Discord com oito jogos no navegador, além dos jogos de chat. Desde a V3.31 todo o sistema por trás do bot roda em Rust (mais rápido e leve; perfis, moedas, ranks e itens continuam os mesmos). Desde a V3.29 o bot acompanha o próprio uso de memória (registro sem dados pessoais, guardado por 14 dias). Desde a V3.28 o UNO6ix e o Magnata Brasil têm o botão ⚙️ de qualidade do visual (Automático, Baixa, Média, Alta), salvo no aparelho.

Versão atual: **V3.80**.

- **UNO6ix** (`/uno`): UNO jogado no navegador, em uma mesa aberta pelo botão "Abrir mesa" do painel no Discord (entrada com Discord ou com apelido), com modos Tradicional e Com Poderes (desde a V3.26 o 🎯 Combo leva junto o Raio e a Bomba da mesma cor), modo dupla (2 contra 2) com 4 jogadores e rank duplas separado, espectadores e ranking por servidor.
- **Magnata Brasil** (`/banco`): jogo de tabuleiro de compra e venda de cidades brasileiras, jogado numa mesa no navegador, com entrada pelo Discord ou por apelido (desde a V3.26 as cartas de Sorte ou Revés que mandam avançar até uma casa levam o peão de avião; desde a V3.27 quem faliu vira torcida, com confete, balões, aplausos e a escolha de por quem torcer, e deixa de ver "Minhas cidades" e o histórico).
- **MinhoKaos** (`/minhokaos`, desde a V3.07): guerra de minhocas por vez no navegador, de 2 a 10 jogadores, com bazuca, granada, escopeta, pistola e armas especiais, terreno que se destrói, vento, água que sobe e 9 mapas (o mapa cresce com o número de jogadores; desde a V3.23 os mapas são mais largos, as explosões empurram menos e dá para pular de rampas, beiradas e encostado em paredes; desde a V3.24 há o 🚁 helicóptero, comprado no Arsenal, e as minhocas não se atravessam; desde a V3.25 os tiros batem no corpo inteiro da minhoca e granadas quicam nela). Entrada **só com o Discord** e só para membros do servidor; armas especiais (compradas uma vez, ficam para sempre; desde a V3.38 há arco e flecha para todos e, no Arsenal, banana-bomba, galinha kamikaze, chuva de meteoros, buraco negro, raio laser, terremoto e kit médico), cores, chapéus e personagens das minhocas saem das moedas do perfil, no 🛒 Arsenal da página do jogo. Bots só podem ser adicionados pelo criador do bot.
  - Controles (V3.08): no computador, o mouse mira, segurar o clique e soltar atira, o botão direito abre as armas, `Espaço` pula e `1`–`0` escolhem a arma; no celular e no tablet, botões na tela.
- **MiniRoça** (desde a V3.32): mini fazenda em 3D no navegador, com entrada pelo Discord ou, desde a V3.80, só com um nick (roça avulsa, guardada no navegador). Um administrador usa `/miniroca` no canal escolhido e o bot deixa ali a mensagem com o botão "Abrir MiniRoça" (o canal fica limpo; `/miniroca remover` desfaz). Cada pessoa tem sua roça: planta, colhe, cria bichos, vende no mercado, cumpre pedidos e tarefas, e visita os vizinhos dos servidores em comum (desde a V3.63 não é mais possível regar as plantas deles). Desde a V3.33: padaria e fábricas (ração, sucos, molhos, doces, tecelagem, óleo, sorveteria, pizzaria), compradas com moedas e com tempo de obra, que fazem produtos pedidos pelos fregueses e nas tarefas; trigo; ração para os bichos; subir de nível ficou mais lento. Desde a V3.36 também joga em 2D, vista de cima, quando o navegador está com o 3D desligado (a página mostra como ligar o 3D, e dá para trocar entre 2D e 3D nos Ajustes). Desde a V3.33 o UNO6ix, o Magnata Brasil e a MiniRoça abrem na qualidade Baixa no primeiro acesso (Média e Alta a pessoa escolhe; fica salvo no aparelho).
- **Stop** (`/stop`, desde a V3.55): uma letra sorteada, de 4 a 10 temas e o grito de STOP, de 2 a 12 pessoas no navegador. O grupo confere as respostas por votação: cada um marca quantas quiser e toca em Avançar. Na sala de espera, o dono da mesa pode completar os lugares com bots; partida com bot é só diversão e não vale XP, moedas, rank nem temporada. Quem é membro do servidor também pode só assistir, sem jogar, votar nem usar o chat. (V3.56)
- **Agentes** (`/agentes`, desde a V3.55): dois times, 25 palavras e um chefe em cada lado dando dicas, de 4 a 16 pessoas no navegador, com 16 personagens próprios, mulheres e homens, para cada um escolher quem vai ser (V3.66). Também aceita bots e espectadores, como o Stop.
- **Sinuca** (`/sinuca`, desde a V3.63): de 2 a 4 pessoas no navegador, em cinco modos: 1x1 e 2x2 (pares contra ímpares), Bola 9, Brasileira (7 bolas, valendo pontos) e Mata-mata (cada um com suas vidas). Também dá para treinar sozinho, sem prêmio, numa mesa particular que não ocupa a do canal (V3.64). Desde a V3.67 as seis bocas têm 85 mm, com as pontas das tabelas arredondadas, e um tubo fora da mesa mostra as bolas da última tacada. Os sons são gravações reais do Freesound, todas CC0: [245397](https://freesound.org/s/245397/) (Cymeon), [763602](https://freesound.org/s/763602/) e [763601](https://freesound.org/s/763601/) (ChloePieterse), [675330](https://freesound.org/s/675330/) (craigsmith), [441857](https://freesound.org/s/441857/) (Yarmonics) e [708103](https://freesound.org/s/708103/) (Rinaldobowles56). Há nove mesas de graça e dez tacos à venda por moedas (só visual). Desde a V3.66 cada pessoa escolhe a sua mesa, que muda só na tela dela, e troca a mesa ou o taco no menu ☰, até no meio da partida. Cada pessoa vê a mesa de cima ou em 3D, atrás da bola branca. Aceita bots e espectadores.
- **Dominó** (`/domino`, desde a V3.59): de 2 a 4 pessoas no navegador, cada um por si ou em dupla, com monte para comprar (até achar ou, desde a V3.60, só 1 peça com opção de pular). Dois jeitos de contar: por batida (comum 1 ponto, carroça 2, lá e lô 3, cruzada 4) ou, desde a V3.60, pela soma das pontas da mesa a cada jogada, até 100, 200 ou 300 pontos ou em uma rodada só. Aceita bots e espectadores.
  - Nos quatro, a entrada é só com o Discord e só para membros do servidor. Vencer dá XP, moedas e rank. O limite é de 10 partidas com XP por dia, somando esses jogos e a Cidade Dorme.

Desde a V2.70 há também um **painel no navegador** (`/painel`) para Administradores ou quem tem "Gerenciar Servidor": boas-vindas com cartão de imagem, despedida, cargo automático ao entrar e painel de cargos com botões (idade, estado e outros). Desde a V3.68 o painel também tem atalhos para os jogos do navegador de cada servidor. Desde a V2.71 dá para criar os cargos pelo próprio painel, e desde a V2.72 o painel de cargos pode ter uma mensagem por grupo (desde a V2.77, até 10 painéis por servidor, cada um no seu canal), com imagem e rodapé, e a aba Cargos permite criar, editar e excluir cargos; desde a V2.74 também tira um cargo de vários membros de uma vez; desde a V2.78 exclui vários cargos de uma vez, cria de uma vez os cargos que faltam num grupo (como os 27 estados) e guarda grupos como modelos para usar em outros servidores. O comando `/limpartudo` (Gerenciar Canais) limpa um canal por completo recriando-o. Desde a V2.79, os canais de boas-vindas, despedida e painel de cargos apagam mensagens soltas como os canais das mesas (dá para desligar em cada um), e a página de comandos só mostra os comandos de dono para o dono do bot logado com o Discord. Desde a V2.80 o painel tem as abas Limpeza (escolher quais canais apagam o que não é comando), Minigames (Contagem e Palavras, com dicionário de português, inglês e espanhol; desde a V3.16 o português inclui as palavras do Brasil, como "aluguel"). Desde a V3.17 há os **minijogos de chat** `/anagrama`, `/cincocoisas` (92 temas desde a V3.22; desde a V3.21 com o número de letras de cada resposta) e `/musical` (encerrar com `/pararjogo`), que dão moedas no perfil a cada acerto e Permissões do bot (onde o bot pode ver, falar e entrar na voz). Desde a V2.81 há a troca automática de cargos (duas colunas: ganhou de uma, perde os da outra), e cada painel de cargos pode ser reenviado sozinho de tempos em tempos (marcando um cargo escolhido, se quiser). Desde a V2.84 a página de comandos tem a seção Minigames. Desde a V2.85 há a **📻 rádio**: um administrador define o canal da rádio com `/canalradio`; lá, quem está num canal de voz pede com `/play` ou `/play`, o bot entra no canal de voz e toca a fila (busca e download pela API da Bronxys), com `/pular`, `/pausar`, `/continuar`, `/fila`, `/remover` e `/parar`. No canal da rádio, o que não é comando da rádio é apagado. Desde a V2.87 a música tocando tem os botões ⏭️ Pular, 📋 Lista, ⏹️ Parar e (desde a V2.88) ➕ Adicionar, que abre uma janela para pedir outra música, e parar guarda as músicas que ainda não tocaram para a próxima vez. Desde a V2.87 **todos os comandos de membro e de administrador são com `/`** (os comandos antigos com `!` só mostram qual `/` usar; os de dono do bot continuam com `!`). Desde a V2.87 o painel tem a aba **📢 Mensagens automáticas**: até 10 quadros que o bot manda sozinho num canal, a cada X tempo e/ou em horários fixos, apagando o envio anterior e marcando um cargo se quiser; desde a V2.89, botões "Inserir" colocam canais (de texto ou de voz), cargos e o próprio bot como link no texto.

As mesas têm um **chat** no navegador (botão 💬, desde a V2.60) para quem não está em call.

Desde a V3.38 a MiniRoça tem música, efeitos sonoros, vozes dos bichos e sons da natureza (volumes em ⚙️ Ajustes; botão ou tecla `M` para calar), e a `/loja` ganhou bordas, pinos, efeitos de vitória, títulos e banners com cenário para o `/perfil`, quatro deles animados.

Desde a V3.39 dá para curtir a roça dos vizinhos na MiniRoça (uma vez por dia em cada uma, com moedas e XP para o dono), as vozes dos bichos são gravações reais (créditos em ⚙️ Ajustes) e o `/play` da rádio aceita links de playlist, álbum ou música do Spotify.

Desde a V3.40 a MiniRoça tem pescaria (com iscas que voltam com o tempo), o caminhão da feira (5 caixas por dia para encher), a Cozinha regional, feijão e açaí, 5 missões por dia e tempos de produção bem menores.

Desde a V3.41 a casa, o celeiro, a horta, o quadro de pedidos e a placa dos vizinhos também mudam de lugar no modo Editar, que mostra a grade de blocos do chão e o tamanho de cada item.

Desde a V3.44 o botão Regar permite regar um por um ou tudo de uma vez, e o botão Coletar colhe todas as plantas, coleta de todos os animais e abre a pescaria. O menu ☰ reúne Mercado, Troféus, Vizinhos, Editar, Ajustes e som.

Desde a V3.45 as construções da MiniRoça evoluem com o nível, há árvores frutíferas, cercas e pisos por pedaço, cores para a grama e as construções, enfeites novos e um cabeçalho em faixa. No UNO6ix, o tema de Natal tem um botão no topo (só em dezembro, desde a V3.80) e uma versão leve na qualidade Baixa.

Desde a V3.43 o 3D da MiniRoça tem luz por horário, céu com nuvens, tepuis no horizonte, plantas com folhas reais e um nível de qualidade Ultra opcional.

Desde a V3.47:

- **Temporada mensal** (`/temporada`): um rank por servidor que recomeça todo mês e soma as vitórias no UNO6ix (5 pontos; em dupla, 4 para cada um), no MinhoKaos (12), no Magnata Brasil (25), no Stop (10), no Agentes (8 para cada um do time), na Cidade Dorme (8 para cada um do time) no Dominó (5) e na Sinuca (8 para cada um da dupla). O top 3 ganha uma borda e um título exclusivos. O rank geral continua igual.
- **`/perfil`** mostra também o MinhoKaos (vitórias, partidas e abates) e a MiniRoça (nível e curtidas).
- **MinhoKaos:** modo times, de 2 contra 2 a 5 contra 5, e bots que usam armas especiais.
- **MiniRoça:** presentes entre vizinhos e um guia de primeiros passos para quem está começando.

Desde a V3.48 o canal da rádio tem uma mensagem fixa com botões para continuar a lista anterior, limpar a lista ou pedir uma música, e desde a V3.54 o painel da música tocando tem o botão Pausar, e a Lista tem um menu para tirar uma música e o botão Limpar lista.

Desde a V3.50:

- **Álbum de figurinhas** (`/album` e `/trocar`): 36 figurinhas dos quatro jogos, ganhas em pacotes ao jogar. As repetidas podem ser trocadas com outra pessoa ou vendidas por moedas do Bot. Completar uma página ou o álbum dá prêmios.
- **Magnata Brasil:** a Parada Livre virou a Roda da Sorte, uma roleta com 8 resultados que todos da mesa veem girar. Desde a V3.51, nenhuma fatia cobra dinheiro.
- **MiniRoça:** banquinha para vender aos vizinhos, mutirão da semana (quando a equipe inteira termina a tarefa, todos ganham), pacotes de iscas à venda e canteiros novos com preço fixo.

Desde a V3.51:

- **UNO6ix:** quem assiste vê só o verso das cartas.
- **UNO6ix e Magnata Brasil:** para valer XP, moedas e rank, a partida precisa de pelo menos 2 pessoas que entraram com o Discord. Apelidos continuam podendo jogar.
- **MiniRoça:** atalhos de inspeção da página bloqueados, como nos outros jogos.

Desde a V3.52, três jogos de chat novos:

- **Palavra do Dia** (`/palavradodia`): uma palavra por dia, com 5 letras ou mais, igual para todos. Só a pessoa vê as próprias tentativas; desde a V3.53, um rank do dia mostra quem acertou e em quantos chutes. `/canalpalavra` deixa uma mensagem fixa que se renova todo dia.
- **Quiz** (`/quiz`): o administrador define o canal e qualquer pessoa começa escolhendo um tema. Perguntas com 4 botões e 7 temas. Cada pessoa responde uma vez e quem acerta mais rápido ganha mais pontos.
- **Cidade Dorme** (`/cidadedorme`, desde a V3.59): de 5 a 15 pessoas, com assassinos, detetive, anjo e cidadãos. O papel e as escolhas da noite aparecem só para a própria pessoa; de dia o canal abre para a conversa e a votação. Dá XP, moedas e rank para o time que vencer.
- **Bomba** (`/bomba`): na sua vez, escreva uma palavra que tenha o pedaço sorteado. O bot cuida do cargo de quem está na partida, limpa o canal no fim e abre uma mesa nova.

Nos três, o comando do administrador já configura o canal: fecha o chat, coloca a descrição com a explicação do jogo e publica a mensagem. A opção `remover` deixa o canal como era.

Desde a V3.53, os canais com o nome dos minijogos (anagrama, cincocoisas e musical) são limpos quando a partida acaba e a cada 24 horas, e têm uma mensagem com o botão Iniciar partida. O `/limpartudo` reinstala o jogo que estiver no canal.

## Documentos

- [Termos de Serviço](https://xelemesmo.github.io/bot-UNO6ix/termos-de-servico.html)
- [Política de Privacidade](https://xelemesmo.github.io/bot-UNO6ix/politica-de-privacidade.html)

Desde a V3.65, na MiniRoça: canteiros extras sem limite, a partir do nível 1 e sempre pelo mesmo preço, iscas vendidas por unidade (desde a V3.66, só o que falta para encher as 10), botão Pescar na barra, pescaria com animação e peixes novos e celeiro mais alto. O regador automático saiu do Mercado, porque regar é de graça.

Desde a V3.67, o Dominó tem o menu ☰ no topo (chat, som, guia e sair) e tempos de 5, 10, 15 ou 25 segundos por jogada.

Desde a V3.70, na MiniRoça: balões com o desenho do que está pronto, plantar a mesma semente em todos os canteiros vazios, prêmio por dias seguidos (voltas de 14 dias), baú do dia, maestria por planta (medalhas e título de mestre) e preços do dia comparados com os de ontem. A página `/comandos` tem o login do Discord no topo e a lista completa, e a versão do bot aparece no canto de todas as páginas.

Desde a V3.71, o `/play` da rádio aceita playlists do YouTube (até 100 vídeos por vez), e a rádio para sozinha e guarda a lista se três músicas seguidas não baixarem. Na MiniRoça: Trilha do mês com 30 prêmios grátis, celeiro com níveis (8 tamanhos) e cercados com 3 níveis, que rendem mais a cada coleta.

Desde a V3.72, na MiniRoça: clima que muda a cada 3 horas (a chuva rega tudo de graça), épocas de Natal e de São João e 4 cenários para a volta da roça (mata, lavrado de Roraima, beira de rio e praia).

Desde a V3.73, cada mesa tem o botão 🔔 Me avise: quem ativa é marcado no canal quando alguém abre uma mesa daquele jogo (no máximo 1 aviso a cada 30 minutos). Stop, Agentes, Dominó, Sinuca e Cidade Dorme também têm missões do dia e conquistas.

Desde a V3.74, o fim das partidas conta a história do jogo: resumo no UNO, gráfico do patrimônio no Magnata, replay em câmera lenta no MinhoKaos e placar da noite no Dominó, com revanche na hora e as mesmas duplas.

Desde a V3.75, a Sinuca tem três desafios por dia (1, 2 e 3 tacadas), o dono da mesa do Stop pode inventar temas, e o Agentes tem melhor de 3 e pacotes de palavras por tema.

Desde a V3.76, a MiniRoça tem cachorro ou gato de estimação, que passeia pela roça e acha um presentinho por dia. No Ano-Novo há contagem e fogos na MiniRoça e no UNO, e um presente no dia 1º na MiniRoça e no `/diario`.

Desde a V3.77, o botão Coletar da MiniRoça também pega os produtos de todas as fábricas de uma vez, os 12 canteiros do centro se movem um por um e a roça tem Carnaval (enfeites, confete e produtos da época). O `/play` da rádio aceita também o link de um Mix do YouTube.

Desde a V3.78, a MiniRoça tem caseiros (até 3, com nome, roupa e função), pets de guarda e duas temporadas de caça por mês, em que lobos (dias 5 a 9) ou javalis (dias 20 a 24) podem levar animais e plantas. Vale a partir do nível 5. A pessoa se protege com vigias, cerca de arame farpado, torre, refletor, espantalho e sino, ou espanta os bichos tocando neles. Há troféus e um rank dos defensores.

Desde a V3.79, a MiniRoça tem inventário: qualquer item comprado pode ser recolhido de graça e colocado em outro lugar. Cercas, pisos, enfeites e canteiros são colocados segurando e arrastando no chão.

Desde a V3.80, todos os jogos no navegador aceitam entrada só com um nick (partida avulsa, sem XP, moedas nem rank). A MiniRoça ganhou lista de amigos, com código para quem é de outro servidor, e mostra quem está online; os pedidos só são trocados depois de entregues. As festas ficam cada uma no seu mês (Carnaval em fevereiro, São João em junho e Natal em dezembro), e o UNO6ix ganhou os temas de Carnaval e de Arraial.

Contato: jrcopa13@gmail.com

## Perfil e loja (V2.55)

Quem joga entrando com o Discord ganha XP e moedas ao terminar partidas, sobe de nível, completa missões diárias e conquistas e pode comprar itens visuais na loja. Comandos de barra: `/perfil`, `/xp`, `/level`, `/loja`, `/diario`, `/missoes`, `/conquistas`, `/frase`, `/rank`, `/temporada`, `/album`, `/trocar` e `/lembrardiario` (lembrete do /diario por mensagem privada à meia-noite), além de `/painel` para administradores. Um administrador escolhe o canal desses comandos com `/canalbot` (só 1 por servidor); nesse canal fica a mensagem "📖 Comandos do BOT6ix", que é editada no painel em 📢 Mensagens automáticas. Desde a V3.24, `/canalnovidades` (adm) define o canal onde o bot publica o que mudou em cada versão nova. Lista de comandos: http://br2.bronxyshost.com:4107/comandos (desde a V3.20, clicar num comando copia ele).

Rank (V3.10): nos jogos de mesa a vitória só conta com pelo menos 2 pessoas na partida (bots podem completar a mesa; no Stop, no Agentes, no Dominó e na Sinuca, partida com bot não conta), tempo mínimo de partida (UNO 1 min, Magnata 5 min, MinhoKaos, Stop, Agentes, Dominó, Sinuca e Cidade Dorme 2 min) e se quem venceu entrou com a conta do Discord e é membro do servidor da mesa — a mesma regra do XP e das moedas. Desde a V3.11 o anúncio de fim de partida só aparece quando a vitória conta; senão a mesa volta direto para a sala de espera.

MinhoKaos no celular (V3.12): HUD mais compacto com o celular deitado e botão 🎛️ para cada pessoa ajustar o tamanho e a opacidade de cada botão do jogo; o ajuste fica salvo na conta do Discord.

MinhoKaos (V3.13): uma tela só antes da partida, com a guerra animada no fundo, a mesa, os mapas e os botões 💬 Chat e 📖 Como jogar no topo; a antiga sala de espera saiu.
