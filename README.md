<p align="center">
  <img src="docs/icone.png" width="96" alt="Ícone do Bora Correr Campeonato">
</p>

<h1 align="center">Bora Correr Campeonato</h1>

<p align="center">
  <b>Uma chave para a internet e um botão para abrir tudo.</b><br>
  A versão do <a href="https://github.com/alexandrecostamkt/bora-correr-app">Bora Correr</a> para quem corre com fibra e celular juntos num roteador OpenWrt.<br>
  Ela mostra se as duas conexões estão ativas, liga a redundância no roteador e abre os programas da prova.
</p>

<p align="center">
  <a href="https://github.com/alexandrecostamkt/bora-correr-campeonato-app/releases/latest"><img src="https://img.shields.io/github/v/release/alexandrecostamkt/bora-correr-campeonato-app?label=vers%C3%A3o&color=00272C" alt="Versão"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-00272C" alt="Windows 10 e 11">
  <img src="https://img.shields.io/badge/roteador-OpenWrt-00272C" alt="Roteador OpenWrt">
  <a href="https://github.com/alexandrecostamkt/bora-correr-campeonato-app/releases/latest/download/BoraCorrerCampeonato.exe"><img src="https://img.shields.io/badge/baixar-BoraCorrerCampeonato.exe-AAF76E" alt="Baixar"></a>
</p>

<p align="center">
  <img src="docs/tela-principal.png" width="860" alt="Tela principal com as duas internets ativas, a redundância ligada e os programas abertos">
</p>

---

## Para quem é

Esta versão nasceu do pedido de um piloto que corre com duas internets, a fibra de casa e o 5G do celular, juntas num túnel dentro do roteador. A ideia é que, se uma cair no meio da prova, a outra segure a conexão.

O Bora Correr Campeonato cuida da parte que fica para a hora da largada: conferir as duas conexões, mandar o tráfego da corrida pelo túnel e abrir os programas. A internet fica numa chave e os programas ficam nos botões, então você mexe em um sem alterar o outro.

**Não tem esse roteador?** Use o [Bora Correr](https://github.com/alexandrecostamkt/bora-correr-app), que abre os seus programas do mesmo jeito e não precisa de nada disso. Os dois podem ficar no mesmo PC.

## Funcionalidades

### 📶 As duas internets na tela
As luzes **Fibra** e **Celular (5G)** mostram a situação de cada conexão no roteador e se atualizam a cada 5 segundos. Verde é ativa, vermelho é inativa e cinza quer dizer que o roteador não respondeu. Quando falta alguma coisa, a dica logo abaixo diz o que conferir.

<p align="center">
  <img src="docs/internet-ativa.png" width="760" alt="Faixa com a fibra e o celular ativos">
  <br><br>
  <img src="docs/internet-sem-celular.png" width="760" alt="Faixa com o celular inativo e a dica de conferir o cabo e a ancoragem USB">
</p>

### 🔀 Chave da redundância
Ela liga e desliga a redundância no roteador e mostra o estado que o próprio roteador confirmou. Os programas não abrem nem fecham com ela. Ligue antes de entrar na sessão, para o iRacing já conectar pelo caminho certo.

### ⚠️ Avisa antes de trocar
Ao ligar a chave com a fibra ou o celular fora, o programa diz o que falta e pergunta se você quer continuar. Ele também avisa se o iRacing estiver aberto, porque a troca pode derrubar a conexão de quem está na pista. Para desligar, sempre pede confirmação.

<p align="center"><img src="docs/aviso-celular.png" width="760" alt="Aviso de que o celular está inativo, com a opção de continuar mesmo assim"></p>

### ⏹️ Fechar tudo no fim da prova
Um botão fecha os programas do perfil. A redundância continua como estava, até você mexer na chave. Ao desligar o Windows com ela ligada, o programa tenta desligá-la.

### 🚪 Fechou a janela sem querer?
Com a redundância ligada, o programa pergunta antes de sair: **Desligar e sair**, **Deixar ligada e sair** ou **Cancelar**. Um clique errado não derruba a sua conexão no meio da prova.

<p align="center"><img src="docs/ao-sair.png" width="760" alt="Pergunta que aparece ao fechar a janela com a redundância ligada"></p>

### 🔒 Senha do roteador protegida
O Windows guarda a senha protegida, e só o seu usuário, naquele PC, consegue abrir. Depois da primeira conexão, o programa também reconhece o seu roteador: se outro aparelho responder no mesmo endereço, a senha não é enviada.

### ⬆️ Atualização automática
O programa baixa a versão nova enquanto está aberto e instala quando você fecha. Nada é baixado com a redundância ligada ou com o iRacing aberto, para não gastar a internet da prova.

### ▶️ Tudo do Bora Correr continua aqui
Perfis, busca de programas instalados, ordem e tempo de espera, abrir como administrador, início com o Windows, atalho na Área de Trabalho, cores e logo da equipe. A [página do Bora Correr](https://github.com/alexandrecostamkt/bora-correr-app#funcionalidades) explica cada uma dessas funções.

## Instalação

1. Baixe o **[BoraCorrerCampeonato.exe](https://github.com/alexandrecostamkt/bora-correr-campeonato-app/releases/latest/download/BoraCorrerCampeonato.exe)**.
2. Crie a pasta `C:\BoraCorrerCampeonato\` e coloque o arquivo lá. Evite deixar em Downloads, para a atualização automática conseguir trocar o arquivo.
3. Dê dois cliques para abrir.
4. Se aparecer **"O Windows protegeu o computador"**, clique em **Mais informações** e depois em **Executar assim mesmo**. O aviso aparece porque o programa não tem assinatura digital paga.

Se o Bora Correr já estiver no PC, os perfis e o visual dele são copiados na primeira abertura.

## Configurar o roteador

Abra **⚙ Configurações**, preencha o endereço, a porta, o usuário e a senha do roteador e clique em **Salvar e testar conexão**. O resultado aparece ao lado do botão.

<p align="center"><img src="docs/configurar-roteador.png" width="760" alt="Configurações com os dados do roteador e o teste de conexão"></p>

O programa não monta a redundância. O roteador já precisa ter:

| O que | Como o programa procura |
|---|---|
| Fibra | interface `wan` |
| Celular, por ancoragem USB | interface `wwan` |
| Túnel que junta as duas | WireGuard `wg0` |
| Caminho do tráfego da corrida | tabela de rotas `100`, para os pacotes marcados com `0x1` |
| Acesso do PC ao roteador | SSH com usuário e senha |

## No dia da corrida

1. Conecte o celular no roteador e ligue a ancoragem USB.
2. Espere as luzes **Fibra** e **Celular (5G)** ficarem verdes.
3. Ligue a chave e confira se aparece **Redundância LIGADA**.
4. Clique em **BORA CORRER!** para abrir os programas.
5. Corra.
6. No fim, clique em **Fechar tudo** e desligue a chave.

## Faça este teste antes da primeira corrida

1. Teste a conexão em **⚙ Configurações**.
2. Tire o cabo do celular e veja a luz ficar vermelha. Conecte de novo.
3. Ligue a chave e veja se aparece **Redundância LIGADA**.
4. Desligue a chave e veja se volta para **Redundância desligada**.

## Perguntas frequentes

**A luz está verde. A internet está funcionando com certeza?**
Não necessariamente. O verde mostra que a conexão está ativa no roteador. Se a operadora cair com o cabo conectado, a luz pode continuar verde.

**A luz do celular está vermelha. O que eu confiro?**
O cabo e a ancoragem USB, que alguns celulares desligam quando o cabo é retirado.

**As luzes estão cinza. E agora?**
O roteador não respondeu ou ainda não foi configurado. O motivo aparece logo abaixo das luzes.

**O atalho da Área de Trabalho e o início com o Windows ligam a redundância?**
Não. Eles só abrem os programas do perfil. A redundância liga e desliga pela chave.

**O Fechar tudo desliga a redundância?**
Não. Até a versão 1.1.0 ele desligava. Agora só a chave faz isso, além da pergunta ao sair e do desligamento do Windows.

**A chave está apagada e não aceita clique. Por quê?**
O roteador não respondeu ou ainda não foi configurado. O motivo aparece abaixo das luzes.

**O que o programa envia pela internet?**
Ele consulta as versões novas aqui no GitHub e, quando você clica em **Enviar feedback**, manda a sua mensagem com a versão do programa e a do Windows, pelo serviço [FormSubmit](https://formsubmit.co). Os dados do roteador ficam no seu PC.

**Onde ficam as minhas configurações?**
Em `%APPDATA%\BoraCorrerCampeonato`, separadas das do Bora Correr. Os perfis e os dados do roteador continuam iguais depois de cada atualização.

**Como desinstalar?**
Desligue a redundância, desmarque **Iniciar com o Windows** e apague o `.exe`, os atalhos que criou e a pasta `%APPDATA%\BoraCorrerCampeonato`.

## Requisitos

- Windows 10 ou 11 (64 bits)
- Cerca de 70 MB de espaço
- Roteador OpenWrt já configurado com as duas internets

## Contato

Desenvolvido por **Alexandre Costa** ([@alexandrecostamkt](https://wa.me/5581988829809?text=Ol%C3%A1%20tudo%20bem%3F%20Quero%20saber%20mais%20sobre%20o%20Bora%20Correr%20Campeonato.)). Clique para falar comigo no WhatsApp ou use o botão **💬 Enviar feedback** dentro do programa.

## Novidades

| Versão | O que mudou |
|---|---|
| **1.2.0** | Chave própria para ligar e desligar a redundância, no lugar do botão CAMPEONATO. O Fechar tudo passa a fechar só os programas. |
| **1.1.0** | Atualização automática: o programa baixa a versão nova sozinho e instala quando é fechado. |
| **1.0.0** | Primeira versão: luzes da fibra e do celular, botão CAMPEONATO, modo corrida no roteador e pergunta ao sair. |
