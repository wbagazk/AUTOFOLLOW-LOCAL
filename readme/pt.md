# AutoFollow Studio Local

Seu próprio worker de seguir do PR.Social, no seu próprio computador.

[English](en.md) · [Bahasa Indonesia](id.md) · [Русский](ru.md) · [Español](es.md) · [Português](pt.md) · [Türkçe](tr.md) · [العربية](ar.md) · [हिन्दी](hi.md) · [اردو](ur.md) · [বাংলা](bn.md) · [Tiếng Việt](vi.md) · [ไทย](th.md)

## O que é este programa?

O AutoFollow Studio Local roda no seu próprio computador ou servidor. Ele pega tarefas de seguir no Instagram do PR.Social, segue a conta com os seus cookies, confirma a tarefa e recebe a recompensa. Nada é enviado ao vendedor: seus cookies ficam na sua máquina e só falam com pr.social e instagram.com.

## Instalar e começar

Você precisa do Node.js 18 ou mais novo. Descompacte o programa, abra um terminal na pasta dele e execute: node server.js — depois abra http://127.0.0.1:3000 no seu navegador. Usuários do Windows podem dar dois cliques em start-windows.bat. As instruções para Docker e Android (Termux) estão na pasta readme.

### Requisitos

Node.js 18 ou mais novo. Sem npm install, sem banco de dados.

Windows: `start-windows.bat`

macOS / Linux:

```sh
./start.sh
```

```sh
node server.js
# http://127.0.0.1:3000
```

### Docker

Com Docker você não precisa de Node.js no computador:

```sh
docker compose up -d
# http://127.0.0.1:3000
```

### Android (Termux)

Instale o Termux e depois:

```sh
pkg update && pkg install nodejs unzip
unzip autofollow-studio-local.zip
cd autofollow-studio-local
termux-wake-lock
node server.js
# http://127.0.0.1:3000
```

Mantenha o Termux aberto enquanto o worker roda. Execute termux-wake-lock antes para o Android não congelá-lo.

## Pegue seus cookies

Entre no pr.social e no instagram.com no seu navegador. Instale uma extensão para exportar cookies (por exemplo Cookie-Editor), abra o site, exporte os cookies como JSON e cole aqui. Você também pode colar o texto bruto do cabeçalho Cookie. Os cookies do PR.Social precisam de “token”; o Instagram precisa de sessionid, ds_user_id e csrftoken.

## Entrar

Cole seus cookies do PR.Social na página de entrada. O programa os verifica só com o PR.Social e os guarda localmente em data/config.json. Para trocar de conta do PR.Social depois, substitua os cookies na página Cookies.

## Rodar o worker

Adicione os cookies do Instagram, ligue o Auto e depois aperte Iniciar Auto-Pilot. O worker pega uma tarefa por vez, segue a conta, espera um atraso aleatório, confirma com o PR.Social e passa para a próxima tarefa. Pare a qualquer momento com Parar worker.

## Configurações em palavras simples

A velocidade do atraso é a pausa entre as ações — o Normal é o recomendado. O limite de ações / ciclo é quantos seguir com sucesso são feitos antes de descansar. O descanso automático é quanto dura esse descanso; depois, o worker continua sozinho. “Começar de novo automaticamente quando o descanso terminar” faz o mesmo. Se falhar: Parar deixa o worker desligado; Começar de novo tenta de novo até o número que você escolher.

## Carteira e saques

A página Carteira mostra seu saldo do PR.Social, os métodos de saque com os mínimos, os endereços salvos e o histórico. Para sacar, informe o valor, escolha um método, confira o endereço duas vezes e confirme. O PR.Social pode segurar saques novos por um tempo antes de pagar.

## Fique seguro

Cookies são como a sua senha: nunca compartilhe e nunca cole em sites em que você não confia. Este programa se liga ao 127.0.0.1 por padrão, então só o seu computador consegue abri-lo. Se você rodá-lo no seu próprio servidor com HOST=0.0.0.0, proteja-o com um firewall ou proxy reverso — qualquer pessoa que conseguir abrir a página poderá usar seus cookies. Use atrasos e descansos moderados para proteger sua conta do Instagram.

## Problemas comuns

“Cookies expirados”: entre no site de novo e cole cookies novos. “Sem tarefas”: o PR.Social às vezes pausa as tarefas ou limita por hora — o worker espera e tenta de novo sozinho. “Instagram limitado”: deixe a conta descansar por algumas horas e use um atraso mais lento. “Seguindo sendo verificado”: o PR.Social está verificando sua lista de seguidos; o worker espera 5 minutos e continua automaticamente.

## Idioma

A interface segue automaticamente o idioma do seu navegador. Você também pode escolher um idioma manualmente no topo da página; sua escolha fica lembrada neste computador.

## Atualizar

Baixe a nova versão, extraia sobre a pasta antiga e mantenha sua pasta data/ — seus cookies e configurações permanecem.
