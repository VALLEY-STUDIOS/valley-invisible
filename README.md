<h1 align="center">valley-invisible</h1>

<div align="center">
  Base de bot para WhatsApp em Node.js, feita com Baileys — comandos de grupo, mensagens privadas e utilitários.
</div>

<p align="center">
  <img alt="node" src="https://img.shields.io/badge/node-%3E%3D20-brightgreen">
  <img alt="baileys" src="https://img.shields.io/badge/baileys-7.0.0--rc13-blue">
  <img alt="license" src="https://img.shields.io/badge/license-ISC-lightgrey">
</p>

## Aviso importante

Este projeto inclui comandos (`!msg` e `!pv`) que **injetam mensagens atribuídas a outro
participante** de um grupo, via `relayMessage` com o ID de uma mensagem alheia. Isso é
falsificação de identidade: viola os Termos de Serviço do WhatsApp, pode derrubar a conta do bot e,
dependendo do conteúdo, configura crime (calúnia, difamação, fraude).

Use apenas em grupos que você administra, com o conhecimento dos participantes, para demonstração
ou teste. A recomendação é remover `commands/msg.js` e `commands/pv.js` antes de usar esta base em
produção — o restante do projeto (`ping`, `grupos`, `partcjid`) é um bot comum.

## Visão geral

`valley-invisible` é uma base mínima e legível: um único `index.js` que conecta pelo Baileys,
carrega os comandos de `commands/` e despacha por prefixo `!`. Serve como ponto de partida para
bots próprios — sem framework, sem banco, sem dependências além do Baileys e do Express.

## Requisitos

- Node.js 20+
- npm e Yarn (o `install.sh` instala o Yarn se faltar)

## Instalação

```bash
git clone https://github.com/VALLEY-STUDIOS/valley-invisible.git valley-invisible
cd valley-invisible
bash install.sh
```

## Iniciar

```bash
sh start.sh     # roda node index.js em loop, reiniciando após quedas
```

Na primeira execução o bot pede o número (com código do país + DDD) e o código de pareamento.
A sessão fica em `auth/`.

## Comandos

Todos usam o prefixo `!`.

| Comando | Onde roda | O que faz |
| --- | --- | --- |
| `!ping` | qualquer chat | responde `Pong!` — teste de vida |
| `!grupos` | PV com o bot | lista os grupos do bot com JID e número de membros |
| `!partcjid <jid>` | PV com o bot | lista os membros do grupo, com marcação de admins |
| `!msg <@pessoa> <texto>` | grupo ou PV | envia no chat uma mensagem atribuída à pessoa marcada (veja o aviso acima) |
| `!pv <jid do grupo> \| <número> \| <texto>` | PV com o bot | fica aguardando a pessoa falar no grupo e então injeta a mensagem (veja o aviso acima) |

## Estrutura

```
index.js            conexão Baileys, leitura do terminal e despacho de comandos
commands/
  ping.js           teste de vida
  grupos.js         lista grupos do bot
  partcjid.js       lista membros de um grupo
  msg.js            injeção de mensagem (ver aviso)
  pv.js             injeção aguardando mensagem da pessoa (ver aviso)
install.sh          checagem de Node/Yarn e instalação das dependências
start.sh            loop de execução com reinício automático
valley.studios      créditos do estúdio
```

## Como adicionar um comando

Crie um arquivo em `commands/` exportando `name` e `execute`:

```js
module.exports = {
  name: 'oi',
  async execute({ sock, msg }) {
    await sock.sendMessage(msg.key.remoteJid, { text: 'Olá!' })
  }
}
```

O `index.js` carrega automaticamente todo `.js` da pasta que exporte `name`.

## Créditos

- [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys) — biblioteca de conexão com o WhatsApp Web
- Valley Studios — Reizon, Éder e Gusxtyz

## Licença

ISC — veja `package.json`.
