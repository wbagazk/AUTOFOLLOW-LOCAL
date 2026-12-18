# AutoFollow Studio Local

Seu próprio worker de seguir do Instagram para o PR.Social, rodando
inteiramente no seu próprio computador, celular ou servidor. Sem servidor
do vendedor, sem telemetria, sem banco de dados, sem chave de API, sem
verificação de licença, sem `npm install` — só o Node.js 18 ou mais novo
e os seus próprios cookies.

**Guides / Panduan / Руководства:**
[English](en.md) · [Bahasa Indonesia](id.md) ·
[Русский](ru.md) · [Español](es.md) ·
[Português](pt.md) · [Türkçe](tr.md) ·
[العربية](ar.md) · [हिन्दी](hi.md) ·
[اردو](ur.md) · [বাংলা](bn.md) ·
[Tiếng Việt](vi.md) · [ไทย](th.md)

## Conteúdo

1. [O que este programa faz](#1-o-que-este-programa-faz)
2. [Recursos](#2-recursos)
3. [Requisitos](#3-requisitos)
4. [Árvore de arquivos](#4-árvore-de-arquivos)
5. [Instalação](#5-instalação)
6. [Primeira execução, passo a passo](#6-primeira-execução-passo-a-passo)
7. [Como pegar seus cookies](#7-como-pegar-seus-cookies)
8. [Páginas explicadas](#8-páginas-explicadas)
9. [Configurações do worker explicadas](#9-configurações-do-worker-explicadas)
10. [Status e mensagens do registro](#10-status-e-mensagens-do-registro)
11. [Carteira e saques](#11-carteira-e-saques)
12. [Trocar de conta, remover cookies e sair](#12-trocar-de-conta-remover-cookies-e-sair)
13. [Idioma](#13-idioma)
14. [Backup e mudança para outro dispositivo](#14-backup-e-mudança-para-outro-dispositivo)
15. [Atualizar para uma nova versão](#15-atualizar-para-uma-nova-versão)
16. [Parar e desinstalar](#16-parar-e-desinstalar)
17. [Segurança e privacidade](#17-segurança-e-privacidade)
18. [Solução de problemas](#18-solução-de-problemas)
19. [Perguntas frequentes](#19-perguntas-frequentes)
20. [Licença](#20-licença)

## 1. O que este programa faz

O AutoFollow Studio Local pega tarefas de seguir no Instagram do
PR.Social, segue a conta alvo usando os seus cookies do Instagram,
espera um atraso aleatório natural, confirma a tarefa com o PR.Social
e coleta a recompensa no seu saldo do PR.Social. Ele repete isso
automaticamente (Auto-Pilot) até você parar, as tarefas acabarem ou
um limite de segurança fazer ele descansar.

Tudo roda na sua própria máquina. O programa só fala com dois lugares:
**pr.social** (tarefas, saldo, saques) e **instagram.com** (a ação de
seguir). Não há servidor do vendedor, nem telemetria, nem verificação
de versão, nem chave de API. O Instagram é a única rede suportada.

## 2. Recursos

- Auto-Pilot para tarefas de seguir no Instagram, uma tarefa por vez
- Entrar colando os seus cookies do PR.Social — sem conta extra
- Configurações do worker: velocidade do atraso (5 predefinições),
  limite de ações por ciclo, descanso automático, atualização
  automática, tratamento de falhas, reiniciar depois do descanso
- Saldo ao vivo, ganhos de hoje, totais em análise e já pagos,
  quantidade de tarefas disponíveis, registro de atividade em
  linguagem simples com busca
- Carteira: saldo, métodos de saque com mínimos, endereços salvos,
  formulário de saque e histórico
- Página da conta: perfil do PR.Social e conta do Instagram vinculada
- Página de cookies: trocar a conta do PR.Social, adicionar/remover
  os cookies do Instagram
- Página de guia pública que funciona sem entrar
- Interface e registro em 12 idiomas, seguindo o idioma do seu navegador
- Muito leve: zero dependências, sem etapa de compilação, funciona em
  computadores antigos e celulares Android (Termux)
- Design responsivo; navegação inferior no celular

## 3. Requisitos

- **Node.js 18 ou mais novo** (grátis em https://nodejs.org) — ou
  Docker, que não precisa de Node.js no computador principal
- Uma conta do PR.Social com uma conta do Instagram vinculada no pr.social
- Cookies do Instagram da mesma conta do Instagram que está vinculada
- Cerca de 1 MB de espaço em disco; bem pouca RAM e CPU

Sem `npm install`, sem banco de dados, sem arquivos de configuração
para editar.

## 4. Árvore de arquivos

Depois de descompactar, a pasta do programa fica assim:

```text
autofollow-studio-local/
├── README.md               Este guia (em inglês)
├── package.json            Nome do programa, versão, requisito do Node.js
├── server.js               Todo o servidor web local — inicie este arquivo
├── start-windows.bat       Windows: clique duas vezes para iniciar
├── start.sh                macOS / Linux: execute ./start.sh para iniciar
├── Dockerfile              Receita para construir a imagem Docker
├── docker-compose.yml      Início do Docker com um comando (dados em ./data)
├── .gitignore              Mantém sua pasta data/ fora do git
├── lib/                    Lógica do programa (não edite)
│   ├── core.js             Pedidos ao PR.Social + Instagram, leitura de cookies
│   ├── worker.js           Ciclo do Auto-Pilot, atrasos, descansos, limites
│   ├── store.js            Lê/escreve data/config.json
│   ├── i18n.js             Detecção de idioma e carregamento das traduções
│   └── locales/            Textos da interface + registro, um arquivo por idioma
│       ├── en.json  id.json  ru.json  es.json  pt.json  tr.json
│       └── ar.json  hi.json  ur.json  bn.json  vi.json  th.json
├── public/                 A interface web mostrada no seu navegador
│   ├── index.html          Estrutura da página
│   ├── app.js              Lógica da interface (worker, carteira, conta, …)
│   └── style.css           Estilo (tema escuro, responsivo, navegação inferior)
├── readme/                 Este guia traduzido, um arquivo por idioma
│   ├── en.md  id.md  ru.md  es.md  pt.md  tr.md
│   └── ar.md  hi.md  ur.md  bn.md  vi.md  th.md
├── tests/
│   └── app.test.js         Testes automáticos (node --test tests/app.test.js)
└── data/                   Criada automaticamente na primeira execução
    └── config.json         SEUS cookies, configurações, idioma (modo 600)
```

O único arquivo que contém os seus segredos é `data/config.json`. Faça
backup dele para mudar para outro dispositivo; apague-o para remover
tudo (veja as seções 14 e 16). Nunca compartilhe com ninguém.

## 5. Instalação

### 5.1 Windows

1. Instale o Node.js 18+ (LTS) de https://nodejs.org, aceitando os padrões.
2. Descompacte o programa em qualquer lugar, por exemplo
   `C:\autofollow-studio-local`.
3. Clique duas vezes em **`start-windows.bat`**. Uma janela preta abre
   e fica aberta — é o programa rodando. Não feche enquanto trabalha.
4. Abra **http://127.0.0.1:3000** no seu navegador.

Se o Windows SmartScreen ou o seu antivírus perguntar, permita: o
programa é só o Node.js rodando o `server.js` da pasta que você
descompactou.

### 5.2 macOS

1. Instale o Node.js 18+ (LTS) de https://nodejs.org.
2. Descompacte o programa, abra o **Terminal** e vá até a pasta:
   `cd ~/Downloads/autofollow-studio-local` (ajuste o caminho).
3. Execute `./start.sh` (ou `node server.js`).
4. Abra **http://127.0.0.1:3000** no seu navegador.

Se o macOS bloquear o `start.sh` ("permission denied"), execute
`chmod +x start.sh` uma vez, ou simplesmente use `node server.js`.

### 5.3 Linux

1. Instale o Node.js 18+ com o seu gerenciador de pacotes ou de
   nodejs.org. Confira com `node --version` — precisa mostrar v18 ou
   mais alto.
2. Descompacte, abra um terminal na pasta, execute `./start.sh` ou
   `node server.js`.
3. Abra **http://127.0.0.1:3000**.

Para manter rodando depois de fechar o terminal, use `screen`, `tmux`
ou um serviço systemd que execute `node server.js` na pasta do programa.

### 5.4 Android (Termux)

1. Instale o **Termux** (a versão do F-Droid é recomendada).
2. No Termux, execute:

   ```sh
   pkg update && pkg install nodejs unzip
   unzip autofollow-studio-local.zip
   cd autofollow-studio-local
   termux-wake-lock
   node server.js
   ```

3. Abra **http://127.0.0.1:3000** no navegador do seu celular.
4. Mantenha o Termux aberto enquanto o worker roda. O
   `termux-wake-lock` impede o Android de congelá-lo; desligue também
   a otimização de bateria do Termux nas configurações do Android.
   Pare com **Ctrl+C** no Termux.

### 5.5 Docker

Com o Docker você não precisa de Node.js no computador principal:

```sh
docker compose up -d
# abra http://127.0.0.1:3000
```

Seus cookies e configurações ficam em `./data` no computador principal
(montado dentro do contêiner), então sobrevivem à reconstrução do
contêiner. Pare com `docker compose down`. O arquivo compose se liga
só ao `127.0.0.1` por padrão; remover esse prefixo expõe a página à
sua rede — só faça isso atrás de um firewall ou proxy reverso (veja a
seção 17).

### 5.6 Seu próprio servidor (VPS / nuvem)

Instale o Node.js 18+, descompacte e execute:

```sh
HOST=0.0.0.0 PORT=3000 node server.js
```

`PORT` muda a porta (padrão 3000). `HOST=0.0.0.0` torna a página
acessível de outros dispositivos. **Aviso:** qualquer pessoa que
conseguir abrir a página pode usar os seus cookies e sacar o seu
saldo. Proteja com um firewall, um proxy reverso com HTTPS e
autenticação, ou um túnel SSH
(`ssh -L 3000:127.0.0.1:3000 user@server`, e mantenha o `HOST`
padrão). O túnel SSH é a opção mais segura.

## 6. Primeira execução, passo a passo

1. Inicie o programa (seção 5) e abra http://127.0.0.1:3000.
2. Você chega em **Entrar** (`/login`). Se quiser ler antes, aperte o
   botão do guia — `/guide` é público e não precisa entrar.
3. Cole os seus **cookies do PR.Social** (seção 7) e aperte **Entrar**.
   O programa os verifica só com o PR.Social e os guarda localmente em
   `data/config.json`.
4. Um popup diz **Conecte o Instagram primeiro** se os cookies do
   Instagram estiverem faltando. Aperte **Adicionar cookies do
   Instagram** para ir a `/cookies`, ou feche o popup com **×** /
   **Depois** — um banner então fica na página Worker até o Instagram
   ser conectado.
5. Em `/cookies`, cole os seus **cookies do Instagram** e salve.
   Nenhuma verificação de nome de usuário é feita; só as chaves de
   cookie necessárias precisam estar presentes.
6. Vá para **Worker** (`/worker`), confira se o **Auto** está ligado
   para o Instagram e aperte **Iniciar Auto-Pilot**. Acompanhe o
   registro de atividade: tarefa pega → seguiu → esperando →
   confirmando → concluída, com as recompensas somando.
7. Aperte **Parar worker** a qualquer momento. Ele termina a etapa
   atual com segurança, em vez de cortar uma tarefa no meio.

## 7. Como pegar seus cookies

Cookies são a sessão de entrada que o seu navegador já tem. Este
programa os usa em vez da sua senha, então você nunca digita uma senha
aqui.

### Em um computador

1. Instale uma extensão para exportar cookies no seu navegador, por
   exemplo **Cookie-Editor** ou **EditThisCookie**.
2. Abra o **pr.social**, entre e confira se é a conta certa.
3. Clique no ícone da extensão e em **Export** (formato JSON). Os
   cookies são copiados para a sua área de transferência.
4. Cole-os neste programa (página Entrar para o PR.Social).
5. Repita no **instagram.com** com a conta do Instagram que está
   vinculada no PR.Social, e cole na caixa do Instagram em `/cookies`.

### Em um celular

Use um navegador que suporte extensões (por exemplo Quetta, Kiwi ou
Mises), entre no pr.social e no instagram.com nele, exporte com a
extensão de cookies e cole do mesmo jeito. Estar conectado no
**aplicativo** do Instagram não basta — os cookies precisam vir de uma
sessão do navegador.

### Formatos aceitos e chaves necessárias

- Exportação JSON de uma extensão de cookies, **ou** o texto bruto do
  cabeçalho Cookie (`name=value; name2=value2; …`). Os dois funcionam
  para os dois sites.
- Os cookies do PR.Social precisam conter **`token`** (geralmente
  também `kd`, `door`).
- Os cookies do Instagram precisam conter **`sessionid`**,
  **`csrftoken`** e **`ds_user_id`**.
- Cole os cookies de cada site na sua própria caixa — cookies do
  Instagram não funcionam para o PR.Social e vice-versa.

Os cookies expiram quando você sai do site, muda a sua senha ou depois
de algumas semanas. Quando isso acontecer, exporte cookies novos e
cole de novo (seção 12). Nunca compartilhe cookies com ninguém: eles
são tão poderosos quanto a sua senha.

## 8. Páginas explicadas

- **`/login` — Entrar.** Cole os cookies do PR.Social para entrar.
  Contém um botão para o guia público. Se os cookies do PR.Social já
  estiverem salvos, você é levado direto para a página Worker.
- **`/worker` — Worker.** A página principal. Saldo, ganhos de hoje,
  totais em análise e já pagos; quantas tarefas de seguir no Instagram
  estão disponíveis agora; o cartão de controle do Auto-Pilot (Auto
  ligado/desligado, Redefinir, reiniciar depois do descanso,
  Iniciar/Parar); todas as configurações do worker; tarefas recentes;
  e o registro de atividade ao vivo com busca e limpar. Se o Instagram
  não estiver conectado, um popup (que fecha com ×) e um banner
  permanente lembram você.
- **`/wallet` — Carteira.** Saldo do PR.Social, métodos de saque com
  seus mínimos e taxas, seus endereços salvos, o formulário de saque
  e o histórico de transações. Veja a seção 11.
- **`/account` — Conta.** Seu perfil do PR.Social (nome de usuário,
  saldo, estatísticas) e a conta do Instagram vinculada no PR.Social.
  Use para confirmar que você entrou com a conta certa.
- **`/cookies` — Cookies.** Substituir os cookies do PR.Social (isso
  troca a conta para a qual o programa trabalha; o worker para
  primeiro) e adicionar/substituir/remover os cookies do Instagram.
  Os valores dos cookies salvos nunca são mostrados de volta — só se
  eles estão instalados.
- **`/guide` — Guia.** Ajuda passo a passo dentro do programa, no seu
  idioma. Público: abre sem entrar.

No celular, a navegação é uma barra inferior; no computador, uma barra
lateral. O seletor de idioma e o Sair ficam no topo.

## 9. Configurações do worker explicadas

As configurações salvam automaticamente quando mudadas. A velocidade
do atraso só pode ser mudada com o worker parado.

- **Auto (cartão do Instagram)** — interruptor ligado/desligado da
  automação do Instagram. O Auto-Pilot só pode começar com o Auto
  ligado. Desligar para o trabalho do Instagram.
- **Redefinir** — redefine o contador de ações do ciclo atual para 0,
  então o próximo descanso automático vem depois. Use com moderação;
  os descansos protegem a sua conta.
- **Começar de novo automaticamente quando o descanso terminar** —
  quando um descanso ou espera obrigatória termina, iniciar o worker
  de novo sozinho. Desligado por padrão: depois de um descanso longo,
  o worker fica desligado até você apertar Iniciar.
- **Velocidade do atraso** — a pausa aleatória usada duas vezes por
  tarefa (depois de seguir, antes de confirmar; e antes da próxima
  tarefa):
  - Muito lento: 22–30 segundos
  - Lento: 15–22 segundos
  - **Normal: 10–15 segundos (recomendado)**
  - Rápido: 8–10 segundos
  - Muito rápido: 6–8 segundos
  Mais lento é mais suave para a sua conta do Instagram. Contas novas
  ou fracas devem usar Lento ou Muito lento.
- **Limite de ações / ciclo** (padrão **50**, faixa 1–100) — quantos
  seguir com sucesso antes de o worker tirar um descanso automático.
- **Descanso automático, minutos** (padrão **60**, faixa 1–240) —
  quanto tempo esse descanso dura. Depois, o worker continua sozinho
  (ou espera por você, se reiniciar depois do descanso estiver
  desligado e o descanso tiver sido uma espera obrigatória).
- **Atualizar lista de tarefas automaticamente** — quando ligado, a
  quantidade de tarefas disponíveis na página Worker atualiza a cada
  30 segundos. Isso não afeta o worker em si, que sempre carrega
  tarefas novas.
- **Se falhar?** — o que acontece quando o worker falha repetidamente:
  **Parar** deixa ele desligado; **Começar de novo** tenta de novo
  automaticamente.
- **Máximo de tentativas** (1–10, padrão 3) — quantos reinícios
  automáticos são permitidos quando "Começar de novo" é escolhido.

Ponto de partida recomendado: velocidade Normal, limite 50, descanso
de 60 minutos, atualização automática ligada, Se falhar = Parar.
Diminua o limite e desacelere se o Instagram um dia avisar a sua conta.

## 10. Status e mensagens do registro

O registro usa palavras simples. As mensagens mais comuns:

- **Tarefa pega / Seguiu / Confirmando / Tarefa concluída** — o ciclo
  normal. "Recompensa da sessão" é o que você ganhou desde apertar
  Iniciar.
- **Já seguia** — você já seguia aquela conta; a tarefa ainda é
  confirmada e paga.
- **Sem tarefas de seguir agora** — o PR.Social não tem tarefas para
  você no momento. O worker espera e confere de novo sozinho.
- **O PR.Social está pausando as tarefas (paused)** — o PR.Social
  pausou temporariamente as tarefas do Instagram. Não é um erro da
  conta; o worker espera e tenta de novo.
- **Os seguir estão sendo verificados** — o PR.Social está verificando
  a sua lista de seguidos. O worker espera 5 minutos e continua
  automaticamente. Não deixe de seguir contas durante esse tempo.
- **Limite por hora/diário atingido** — o limite do próprio PR.Social
  para a sua conta. O worker descansa cerca dos minutos indicados e
  depois continua.
- **Pediu para desacelerarmos (limite de velocidade)** — o Instagram
  ou o PR.Social quer um ritmo mais lento. O worker descansa e
  continua; considere uma velocidade de atraso mais lenta.
- **Limite de ações atingido / Descansando / Descanso terminado** — o
  seu próprio limite de ciclo e o descanso automático (seção 9)
  funcionando como configurado.
- **Não foi possível seguir / pulando esta tarefa** — aquela tarefa
  falhou (conta privada, apagada ou bloqueada). Ela é cancelada e o
  worker segue em frente; seu saldo não é prejudicado.
- **A tarefa precisa de uma captura de tela** — tarefas de captura de
  tela não são feitas pelo Auto-Pilot; a tarefa é cancelada e pulada.
- **Sessão rejeitada / cookies expirados** — os cookies pararam de
  funcionar. Exporte cookies novos e cole em `/cookies`, depois comece
  de novo.
- **Ações de seguir limitadas temporariamente (bloqueio leve)** — o
  Instagram limitou a sua conta. Descanse-a por algumas horas, depois
  use uma velocidade mais lenta e um limite de ações menor.
- **Em análise** (Worker/Carteira) — recompensas que o PR.Social ainda
  está verificando antes de virarem saldo sacável. Isso é normal.

## 11. Carteira e saques

1. Abra a **Carteira** e deixe sincronizar com o PR.Social.
2. Confira o **saldo** e a tabela de **métodos**: cada método (por
   exemplo USDT BEP-20, USDT TRC-20, TRX, TON, BTC, ETH, SOL — o que o
   PR.Social oferecer à sua conta) tem o seu próprio mínimo e taxa.
3. No formulário de saque, informe o **valor** (ou "sacar tudo"),
   escolha o **método/rede** e confira o **endereço de destino**. Ele
   vem preenchido do seu endereço salvo no PR.Social quando disponível.
4. **Confira duas vezes o endereço e a rede.** Cripto enviada para um
   endereço errado ou rede errada não pode ser recuperada por ninguém.
5. Confirme. O pedido vai direto para o PR.Social; este programa nunca
   toca no seu dinheiro.
6. O PR.Social pode **segurar** saques novos por um tempo (retenção de
   segurança, confirmação por e-mail) antes de pagar. O status e o
   histórico na página Carteira mostram o que o PR.Social informa.

Saque só para um endereço que você controla, na rede exata indicada
pelo método. Se o saldo estiver abaixo do mínimo de um método,
continue trabalhando nas tarefas ou escolha um método com mínimo menor.

## 12. Trocar de conta, remover cookies e sair

- **Trocar a conta do PR.Social:** abra `/cookies`, cole os cookies do
  PR.Social da outra conta e salve. O worker para primeiro; depois a
  entrada, o saldo, a carteira e as tarefas pertencem todos à nova
  conta. Os cookies do Instagram ficam como estão — substitua-os
  também se a nova conta do PR.Social tiver outro Instagram vinculado.
- **Substituir os cookies do Instagram:** cole novos em `/cookies` e
  salve. Faça isso sempre que o registro disser que a sessão do
  Instagram foi rejeitada.
- **Remover os cookies do Instagram:** use o botão de remover em
  `/cookies`. O popup/banner voltam e o worker não pode começar até
  novos cookies serem adicionados.
- **Sair:** use **Sair** no topo. Isso remove os cookies do PR.Social
  salvos deste computador e para o worker. A sua conta do PR.Social em
  si não é tocada; entre de novo a qualquer momento colando os cookies.

## 13. Idioma

A interface, o guia e o registro seguem o **idioma do seu navegador**
automaticamente na primeira visita. Escolha outro idioma manualmente
no topo de qualquer página; a escolha é lembrada neste computador.
Disponíveis: English, Bahasa Indonesia, Русский, Español, Português,
Türkçe, العربية (da direita para a esquerda), हिन्दी, اردو (da direita
para a esquerda), বাংলা, Tiếng Việt, ไทย. Este guia está traduzido na
pasta `readme/`.

## 14. Backup e mudança para outro dispositivo

Tudo o que é pessoal fica em **`data/config.json`** (cookies,
configurações, idioma, último método/endereço de saque).

- **Backup:** copie a pasta `data/` para um lugar seguro e privado.
  Ela contém cookies ativos — trate a cópia como uma senha.
- **Mudar:** instale o programa no novo dispositivo, inicie uma vez,
  pare, substitua o `data/config.json` dele pela sua cópia, inicie de
  novo. Você entra com as mesmas contas e configurações.
- Não rode os mesmos cookies em duas máquinas ao mesmo tempo; as
  tarefas podem colidir e o PR.Social/Instagram pode limitar a conta.

## 15. Atualizar para uma nova versão

1. Pare o worker e feche o programa (Ctrl+C / feche a janela /
   `docker compose down`).
2. Descompacte a nova versão **sobre** a pasta antiga, substituindo os
   arquivos, mas **mantenha a sua pasta `data/`** intacta.
3. Inicie de novo. Cookies, configurações e idioma continuam lá.

Se algo parecer errado depois de atualizar, atualize a página do
navegador forçando (Ctrl+F5) para carregar os novos arquivos da
interface.

## 16. Parar e desinstalar

- **Parar o worker:** botão Parar em `/worker`.
- **Parar o programa:** Ctrl+C no terminal dele, feche a janela preta
  no Windows, ou `docker compose down` para o Docker.
- **Desinstalar:** apague a pasta do programa. Apagar a `data/` dentro
  dela também apaga os seus cookies salvos deste computador. Nada mais
  foi instalado em lugar nenhum (sem entradas no registro, sem
  serviços em segundo plano), além do próprio Node.js/Docker, que você
  pode manter.

## 17. Segurança e privacidade

- Os cookies são guardados só em `data/config.json` na sua máquina
  (modo de arquivo 600 onde suportado) e enviados só para
  **pr.social** e **instagram.com**. Sem servidor do vendedor, sem
  telemetria, sem estatísticas.
- O programa se liga ao **127.0.0.1** por padrão: só o seu próprio
  computador pode abri-lo. `HOST=0.0.0.0` o expõe a outros
  dispositivos — qualquer pessoa que conseguir abrir a página pode
  usar os seus cookies e sacar o seu saldo. Proteja-o (firewall,
  proxy reverso HTTPS com entrada, túnel SSH).
- Nunca compartilhe cookies, capturas de tela mostrando cookies ou o
  `data/config.json` com ninguém, incluindo pessoas dizendo ser do
  suporte. O suporte de verdade nunca precisa dos seus cookies.
- Automação sempre traz algum risco para a conta. Use atrasos e
  descansos moderados, não rode 24/7 em velocidade muito rápida,
  mantenha o seu perfil do Instagram completo (foto, publicações) e
  pare por algumas horas se o Instagram avisar ou limitar a conta.
- Os ganhos dependem da oferta de tarefas e das regras do PR.Social;
  nenhum valor é garantido por este programa.

## 18. Solução de problemas

- **"O Node.js não está instalado" / `node: command not found`** —
  instale o Node.js 18+ de https://nodejs.org, depois abra um **novo**
  terminal e tente de novo. Confira com `node --version`.
- **Versão do Node antiga demais (abaixo de 18)** — atualize o Node.js;
  versões antigas não têm o `fetch` embutido que este programa usa.
- **Porta 3000 já em uso (EADDRINUSE)** — outra cópia provavelmente
  ainda está rodando; feche-a, ou inicie em outra porta:
  `PORT=3001 node server.js`, depois abra http://127.0.0.1:3001.
- **A página não abre** — a janela/terminal do programa ainda está
  aberta? Você usou `http://127.0.0.1:3000` (não https)? Em um
  servidor, confira `HOST`/`PORT` e o firewall.
- **A entrada rejeita os cookies do PR.Social** — exporte de novo
  enquanto estiver conectado no pr.social; confira se a colagem contém
  `token`; não cole cookies do Instagram na caixa do PR.Social. Saia e
  entre de novo no pr.social e exporte cookies novos se ainda falhar.
- **Cookies do Instagram rejeitados ao salvar** — a colagem precisa
  conter `sessionid`, `csrftoken` e `ds_user_id`. Exporte do
  instagram.com em um navegador onde aquela conta esteja conectada.
- **O popup/banner "Conecte o Instagram primeiro" continua aparecendo**
  — os cookies do Instagram ainda não foram salvos. Adicione-os em
  `/cookies`; o banner desaparece assim que forem instalados.
- **O worker não começa** — o Auto precisa estar ligado, os cookies do
  Instagram precisam estar instalados e uma conta do Instagram precisa
  estar vinculada no PR.Social (confira `/account`). Leia as primeiras
  linhas do registro; elas dizem o que está faltando.
- **Sem tarefas por muito tempo** — a oferta de tarefas é decisão do
  PR.Social; estados pausados/limitados são tratados automaticamente.
  Confira o pr.social diretamente para ver se existem tarefas para a
  sua conta.
- **As tarefas falham ou o Instagram limita a conta** — descanse
  algumas horas, mude para Lento/Muito lento, diminua o limite de
  ações e confira se os cookies do Instagram pertencem à conta
  vinculada no PR.Social.
- **O saldo parece antigo** — abra `/wallet` para sincronizar, ou
  espere a próxima confirmação de tarefa; recompensas em análise ainda
  não são saldo.
- **O worker do Termux para quando a tela apaga** — execute
  `termux-wake-lock`, desative a otimização de bateria do Termux e
  mantenha o Termux aberto. Alguns celulares também precisam de
  "permitir atividade em segundo plano".
- **A página do Docker não abre** — `docker compose ps` para ver se
  está rodando, `docker compose logs` para erros; o endereço é
  http://127.0.0.1:3000 no computador principal do Docker.
- **Esqueceu qual conta está conectada** — abra `/account`; ele mostra
  o nome de usuário do PR.Social e o Instagram vinculado.

## 19. Perguntas frequentes

- **Funciona sem o meu computador estar ligado?** Não. Ele roda onde
  você o iniciar: seu computador, celular (Termux), Docker ou seu
  servidor.
- **Posso fechar a aba do navegador?** Sim. O worker roda no programa,
  não na aba. Mantenha o programa em si rodando.
- **Posso usar várias contas do PR.Social?** Uma por vez por cópia.
  Troque de conta em `/cookies`, ou rode cópias separadas em pastas
  separadas com valores de `PORT` diferentes (e contas do Instagram
  diferentes). Nunca rode os mesmos cookies duas vezes ao mesmo tempo.
- **Ele faz curtidas, comentários ou outras redes?** Não — só tarefas
  de seguir no Instagram. Tarefas de captura de tela são puladas
  automaticamente.
- **Minha senha é necessária?** Nunca. Só cookies, guardados localmente.
- **Por que as recompensas foram para "em análise"?** O PR.Social
  verifica algumas tarefas antes de pagar. Elas passam para o saldo
  quando o PR.Social as aprova.
- **Posso mudar a porta ou abrir do meu celular no mesmo Wi-Fi?**
  `PORT=8080 node server.js` muda a porta. `HOST=0.0.0.0` abre para a
  sua rede — leia o aviso na seção 17 primeiro.
- **O que o Redefinir faz?** Ele só zera o contador do ciclo atual;
  não apaga cookies, configurações ou ganhos.

## 20. Licença

Fornecido para uso próprio do comprador. Não redistribua.
