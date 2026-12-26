# Bora Correr Campeonato

Versão do [Bora Correr](https://github.com/alexandrecostamkt/bora-correr-app) para quem corre com duas internets ligadas a um roteador OpenWrt. Um clique liga a redundância no roteador e abre os programas da corrida.

[Baixar o BoraCorrerCampeonato.exe](https://github.com/alexandrecostamkt/bora-correr-campeonato-app/releases/latest/download/BoraCorrerCampeonato.exe) (Windows 10 e 11, 64 bits)

Se você não tem esse roteador, use o Bora Correr normal. Os dois podem ficar no mesmo PC.

## Instalar

1. Crie a pasta `C:\BoraCorrerCampeonato` e coloque o `.exe` nela.
2. Abra o programa. Se o Windows mostrar um aviso azul, clique em "Mais informações" e em "Executar assim mesmo".
3. Se o Bora Correr já estiver instalado, os perfis e o visual dele são copiados na primeira abertura.

## Configurar o roteador

Em Configurações, preencha o endereço, a porta, o usuário e a senha do roteador e clique em "Salvar e testar conexão". O Windows guarda a senha protegida, e só o seu usuário, naquele PC, consegue abrir.

O roteador precisa estar com as interfaces `wan` (fibra) e `wwan` (celular), o túnel WireGuard `wg0` e a tabela de rotas `100` já prontos. O programa não cria essa configuração.

## Usar

1. Conecte o celular no roteador e ligue a ancoragem USB.
2. Espere as luzes Fibra e Celular (5G) ficarem verdes. Elas são atualizadas a cada 5 segundos.
3. Clique em CAMPEONATO. O programa liga o modo corrida, confere se o roteador aceitou e abre os programas do perfil. Se uma das internets estiver fora, ele avisa e pergunta se você quer continuar.
4. No fim, clique em "Fechar tudo". Os programas fecham e o modo corrida é desligado.

O botão BORA CORRER só abre os programas, sem mexer na internet. Serve para treino.

Se você fechar a janela com o modo corrida ligado, o programa pergunta se deve desligar ou deixar como está.

A luz verde mostra que a conexão está ativa no roteador. Se a operadora cair com o cabo conectado, a luz pode continuar verde.

## Atualizações

O programa se atualiza sozinho. Ele baixa a versão nova enquanto está aberto e instala quando você fecha. Nada é baixado com o modo corrida ligado ou com o iRacing aberto.
