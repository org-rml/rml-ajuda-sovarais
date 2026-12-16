# Acompanhar os técnicos pelo app

Administrador e gerente podem acompanhar os técnicos **pelo celular**, no mesmo app **Sóvarais Rota**: o mapa mostra onde cada técnico está, por qual visita ele está passando e quais já terminou.

**Neste artigo, você vai ver:**

1. [Quem vê a aba Acompanhar](#_1-quem-ve-a-aba-acompanhar)
2. [O mapa e a lista de técnicos](#_2-o-mapa-e-a-lista-de-tecnicos)
3. [Ligar ou ir até o cliente](#_3-ligar-ou-ir-ate-o-cliente)
4. [Aviso "Técnico chegando"](#_4-aviso-tecnico-chegando)

## 1. Quem vê a aba Acompanhar

A aba **Acompanhar** aparece para quem entra com perfil **Administrador** ou **Gerente**.

- Se o usuário também tem a permissão **App do técnico**, aparecem duas abas embaixo: **Minha rota** e **Acompanhar**.
- Se não tem, o app abre direto em **Acompanhar**.

O usuário precisa poder ver a **Rota do dia** na web. Sem isso, o app mostra *"Seu usuário não pode ver a rota do dia."* Veja [Gestão de usuários e permissões](../configuracoes/gestao-usuarios).

## 2. O mapa e a lista de técnicos

- O **marcador laranja** é o técnico. Os outros marcadores são as visitas, com a cor do andamento.
- A tela se atualiza sozinha a cada 15 segundos enquanto está aberta. Toque em **Atualizar** para forçar.
- Toque em **Acompanhar técnico** para o mapa seguir o técnico. Arrastar o mapa desliga esse modo.

Abaixo do mapa fica uma linha por técnico, por exemplo:

| Linha | O que quer dizer |
| --- | --- |
| *a caminho de Bia (PED-1377) · saiu 09:05* | Saiu para essa visita às 9h05 |
| *em andamento na Ana (PED-1376) · chegou 08:30* | Está no cliente desde 8h30 |
| *ainda não iniciou a rota* | Ainda não começou o dia |
| *3 de 5 visitas feitas* | Andamento do dia |

Ao lado aparece há quanto tempo veio a última posição (**agora**, **há 4 min** ou **sem sinal**). Toque no técnico para ver as visitas dele.

## 3. Ligar ou ir até o cliente

Em cada visita da lista há três botões:

- **Ligar**: abre o discador com o telefone do cliente (você ainda confirma a ligação).
- **Abrir no Waze** e **Maps**: levam até o endereço do cliente.

## 4. Aviso "Técnico chegando"

Quando falta **cerca de 10 minutos** para um técnico chegar ao cliente (pelo trânsito do momento), o celular do administrador e do gerente recebe a notificação **Técnico chegando**, por exemplo *"Carlos chega na Ana (PED-1376) em ~10 min"*.

- O botão **Ligar para o cliente** abre o discador, para avisar o cliente.
- Tocar na notificação abre a aba **Acompanhar**.

Cada visita gera no máximo um aviso por dia.

::: tip Receber o aviso
O aviso só chega se o app tiver permissão de notificação e você tiver aberto a aba **Acompanhar** pelo menos uma vez depois de entrar.
:::
