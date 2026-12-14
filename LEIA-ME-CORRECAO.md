# Acolytus — por que não cadastrava nem salvava

## Causa
O site grava tudo no Firebase Realtime Database (`acolytus-3ae68-default-rtdb`).
O código de cadastro está correto. O que falha são as **regras de segurança do
Firebase**: no modo de teste elas expiram depois de 30 dias e passam a recusar
toda leitura/gravação (`PERMISSION_DENIED`).

Pior: o login do administrador tinha um "plano B" que deixava entrar mesmo sem o
banco responder. Por isso dava para entrar, mas nada salvava — e o aviso era só
"Não deu para salvar", sem dizer o motivo.

## O que você precisa fazer (2 minutos, é o passo principal)
1. Abra https://console.firebase.google.com e entre no projeto **acolytus-3ae68**.
2. Menu **Realtime Database** → aba **Regras**.
3. Apague o que estiver lá e cole o conteúdo de `database.rules.json`.
4. Clique em **Publicar**.
5. Se o banco não existir mais, crie um (modo bloqueado) e use a mesma URL, ou
   troque `databaseURL` no começo do `app.js`.

## O que foi corrigido no código (app.js)
- Mensagens de erro agora mostram o motivo real (ex.: regras bloqueando).
- Faixa vermelha no topo avisa quando o banco não aceita gravação.
- Gravações que ficavam "travadas" sem resposta agora dão erro após 12 s.
- Entrada do admin sem conexão avisa que nada será salvo.

## Como publicar
Suba os arquivos na raiz do repositório (sem pastas), como no README original.
Depois de publicar, aperte Ctrl+F5 para limpar o cache.

## Atenção (segurança)
Como o login é feito só no navegador (nome + data de nascimento) e as regras
precisam estar abertas para o site funcionar, qualquer pessoa que conheça a URL
do banco consegue ler e gravar. Os dados incluem nome, nascimento e telefone de
crianças e adolescentes. O ideal, a médio prazo, é usar o Firebase Authentication
e regras que exijam login. Posso ajudar a fazer isso depois.
