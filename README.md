# BOT6ix

Bot de jogos para Discord com três jogos. Versão atual: **V3.16**.

- **UNO6ix** (`/uno`): UNO jogado no navegador, em uma mesa aberta pelo botão "Abrir mesa" do painel no Discord (entrada com Discord ou com apelido), com modos Tradicional e Com Poderes, modo dupla (2 contra 2) com 4 jogadores e rank duplas separado, espectadores e ranking por servidor.
- **Magnata Brasil** (`/banco`): jogo de tabuleiro de compra e venda de cidades brasileiras, jogado numa mesa no navegador, com entrada pelo Discord ou por apelido.
- **MinhoKaos** (`/minhokaos`, desde a V3.07): guerra de minhocas por vez no navegador, de 2 a 10 jogadores, com bazuca, granada, escopeta, pistola e armas especiais, terreno que se destrói, vento, água que sobe e 5 mapas (o mapa cresce com o número de jogadores). Entrada **só com o Discord** e só para membros do servidor; armas especiais (compradas uma vez, ficam para sempre), cores, chapéus e personagens das minhocas saem das moedas do perfil, no 🛒 Arsenal da página do jogo. Bots só podem ser adicionados pelo criador do bot.
  - Controles (V3.08): no computador, o mouse mira, segurar o clique e soltar atira, o botão direito abre as armas, `Espaço` pula e `1`–`0` escolhem a arma; no celular e no tablet, botões na tela.

Desde a V2.70 há também um **painel no navegador** (`/painel`) para Administradores ou quem tem "Gerenciar Servidor": boas-vindas com cartão de imagem, despedida, cargo automático ao entrar e painel de cargos com botões (idade, estado e outros). Desde a V2.71 dá para criar os cargos pelo próprio painel, e desde a V2.72 o painel de cargos pode ter uma mensagem por grupo (desde a V2.77, até 10 painéis por servidor, cada um no seu canal), com imagem e rodapé, e a aba Cargos permite criar, editar e excluir cargos; desde a V2.74 também tira um cargo de vários membros de uma vez; desde a V2.78 exclui vários cargos de uma vez, cria de uma vez os cargos que faltam num grupo (como os 27 estados) e guarda grupos como modelos para usar em outros servidores. O comando `/limpartudo` (Gerenciar Canais) limpa um canal por completo recriando-o. Desde a V2.79, os canais de boas-vindas, despedida e painel de cargos apagam mensagens soltas como os canais das mesas (dá para desligar em cada um), e a página de comandos só mostra os comandos de dono para o dono do bot logado com o Discord. Desde a V2.80 o painel tem as abas Limpeza (escolher quais canais apagam o que não é comando), Minigames (Contagem e Palavras, com dicionário de português, inglês e espanhol; desde a V3.16 o português inclui as palavras do Brasil, como "aluguel") e Permissões do bot (onde o bot pode ver, falar e entrar na voz). Desde a V2.81 há a troca automática de cargos (duas colunas: ganhou de uma, perde os da outra), e cada painel de cargos pode ser reenviado sozinho de tempos em tempos (marcando um cargo escolhido, se quiser). Desde a V2.84 a página de comandos tem a seção Minigames. Desde a V2.85 há a **📻 rádio**: um administrador define o canal da rádio com `/canalradio`; lá, quem está num canal de voz pede com `/play` ou `/play`, o bot entra no canal de voz e toca a fila (busca e download pela API da Bronxys), com `/pular`, `/pausar`, `/continuar`, `/fila`, `/remover` e `/parar`. No canal da rádio, o que não é comando da rádio é apagado. Desde a V2.87 a música tocando tem os botões ⏭️ Pular, 📋 Lista, ⏹️ Parar e (desde a V2.88) ➕ Adicionar, que abre uma janela para pedir outra música, e parar guarda as músicas que ainda não tocaram para a próxima vez. Desde a V2.87 **todos os comandos de membro e de administrador são com `/`** (os comandos antigos com `!` só mostram qual `/` usar; os de dono do bot continuam com `!`). Desde a V2.87 o painel tem a aba **📢 Mensagens automáticas**: até 10 quadros que o bot manda sozinho num canal, a cada X tempo e/ou em horários fixos, apagando o envio anterior e marcando um cargo se quiser; desde a V2.89, botões "Inserir" colocam canais (de texto ou de voz), cargos e o próprio bot como link no texto.

As mesas têm um **chat** no navegador (botão 💬, desde a V2.60) para quem não está em call.

## Documentos

- [Termos de Serviço](https://xelemesmo.github.io/bot-UNO6ix/termos-de-servico.html)
- [Política de Privacidade](https://xelemesmo.github.io/bot-UNO6ix/politica-de-privacidade.html)

Contato: jrcopa13@gmail.com

## Perfil e loja (V2.55)

Quem joga entrando com o Discord ganha XP e moedas ao terminar partidas, sobe de nível, completa missões diárias e conquistas e pode comprar itens visuais na loja. Comandos de barra: `/perfil`, `/xp`, `/level`, `/loja`, `/diario`, `/missoes`, `/conquistas`, `/frase`, `/rank` e `/lembrardiario` (lembrete do /diario por mensagem privada à meia-noite), além de `/painel` para administradores. Um administrador escolhe o canal desses comandos com `/canalbot` (só 1 por servidor); nesse canal fica a mensagem "📖 Comandos do BOT6ix", que é editada no painel em 📢 Mensagens automáticas. Lista de comandos: http://br2.bronxyshost.com:4107/comandos

Rank (V3.10): nos três jogos a vitória só conta com pelo menos 2 pessoas na partida (bots podem completar a mesa), tempo mínimo de partida (UNO 1 min, Magnata 5 min, MinhoKaos 2 min) e se quem venceu entrou com a conta do Discord e é membro do servidor da mesa — a mesma regra do XP e das moedas. Desde a V3.11 o anúncio de fim de partida só aparece quando a vitória conta; senão a mesa volta direto para a sala de espera.

MinhoKaos no celular (V3.12): HUD mais compacto com o celular deitado e botão 🎛️ para cada pessoa ajustar o tamanho e a opacidade de cada botão do jogo; o ajuste fica salvo na conta do Discord.

MinhoKaos (V3.13): uma tela só antes da partida, com a guerra animada no fundo, a mesa, os mapas e os botões 💬 Chat e 📖 Como jogar no topo; a antiga sala de espera saiu.
