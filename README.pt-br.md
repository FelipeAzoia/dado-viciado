<div align="center">

# 🎲 Dado Viciado

**Uma mesa virtual onde o mestre narra sem caçar informação, e os jogadores sentem que estão na mesma mesa.**

[🇺🇸 English](README.md) | 🇧🇷 Português

![Status](https://img.shields.io/badge/status-planejamento-8b5cf6)

</div>

---

## Sobre

O Dado Viciado é uma mesa virtual (VTT) para RPG de mesa, feita para jogar com os amigos.

Jogar RPG online costuma significar fichas separadas da mesa, o mestre transmitindo a tela pelo Discord e a perda das pequenas interações que deixam a sessão presencial divertida: escolher o seu dado favorito, ficar brincando com ele, o mestre passar o próprio dado para um jogador numa rolagem importante.

O Dado Viciado quer resolver isso em duas frentes:

- **Qualidade de vida para o mestre:** tudo a um clique (fichas, NPCs, criaturas, cenas, combate), para que ele se concentre em contar a história.
- **Sensação de mesa presencial para os jogadores:** dados que eles escolhem e jogam na mesa, documentos entregues na mão, o rosto do NPC com quem estão falando.

Tudo isso sem tirar a autonomia dos jogadores: cada um cuida da própria ficha e das próprias rolagens.

O primeiro sistema suportado é **Ordem Paranormal**. A mesa em si é genérica, então outros sistemas (D&D, Call of Cthulhu etc.) podem entrar depois.

## Funcionalidades planejadas

- **Ficha integrada ao token:** clique em qualquer jogador, NPC ou criatura no mapa para abrir a ficha.
- **Fichas flexíveis:** a ficha de personagem segue as regras do sistema, mas aceita bônus e modificadores manuais (ex.: um item que dá +5 de PV). A ficha de criatura é livre.
- **Biblioteca por sistema:** cada ficha pertence a um sistema e pode ser usada em qualquer campanha dele. Cada campanha escolhe quais fichas, criaturas e tokens vai usar.
- **Dados com cara de dados físicos:** escolha o seu dado favorito, jogue-o em cima da mesa, e o mestre pode emprestar o dado dele a um jogador.
- **Modo foco:** cada mestre configura o que os jogadores podem fazer nos momentos de foco: seguir a visão do mestre, brincar com os dados, abrir a ficha.
- **Visão por jogador:** neblina, áreas liberadas e camada oculta do mestre.
- **Caderno do mestre:** cenas, diálogos e NPCs com retrato, história, personalidade e falas prontas; criaturas com os ataques à mão.
- **Tracker de combate:** ordem de iniciativa para o mestre, enquanto os jogadores cuidam dos próprios PV, PE e Sanidade.
- **Documentos:** crie cartas, textos e enigmas dentro da mesa, ou anexe imagens, para mostrar ou entregar aos jogadores.
- **Mapas animados** e as ferramentas básicas de qualquer mesa virtual: grid, tokens, régua e desenho.
- **Tema roxo e preto**, com modo claro opcional.

## Roadmap

| Fase | Foco |
| --- | --- |
| 1. Fundação | Contas, campanhas, biblioteca por sistema, módulos de sistema |
| 2. Fichas | Ficha padrão de Ordem Paranormal, bônus e modificadores, criaturas livres |
| 3. Mesa | Mapa, grid, tokens, mapas animados, neblina e visão por jogador |
| 4. Dados | Dados na mesa, dado favorito, emprestar o dado do mestre |
| 5. Controle do mestre | Modo foco, câmera presa, rolagens liberadas por tipo de cena |
| 6. Narrativa | Caderno do mestre, NPCs, documentos, retratos, tracker de combate |

Cada fase só é considerada pronta quando está completa, polida e testada.

## Documentação

A documentação do projeto fica em [`Docs/`](Docs):

- [Visão do produto e personas](Docs/01-visao-do-produto.md)
- [Requisitos funcionais](Docs/02-requisitos-funcionais.md)
- [Requisitos não funcionais](Docs/03-requisitos-nao-funcionais.md)
- [Regras de negócio](Docs/04-regras-de-negocio.md)
- [Modelo de domínio](Docs/05-modelo-de-dominio.md)
- [Casos de uso](Docs/06-casos-de-uso.md)
- [Drivers arquiteturais](Docs/07-drivers-arquiteturais.md)
- [Decisões técnicas](Docs/08-decisoes-tecnicas.md)

## Stack técnica

- **Front-end:** React, Vite, TypeScript, React Router, Tailwind CSS
- **Back-end:** Node.js em funções da Vercel
- **Banco, login e tempo real:** Supabase (Postgres, login pelo Discord, Realtime)
- **Arquivos:** Cloudflare R2
- **Validação:** Zod
- **Testes:** Vitest, Playwright
- **Monorepo:** pnpm workspaces

Web primeiro, pensada para virar app depois (PWA e, em seguida, Capacitor).

## Status

🚧 Em planejamento: visão, requisitos, regras de negócio e modelo de domínio, casos de uso, drivers arquiteturais e decisões técnicas concluídos; os ADRs são o próximo passo.

## Aviso

O Dado Viciado é um projeto de fã, sem fins comerciais. Ordem Paranormal pertence aos seus respectivos criadores.
