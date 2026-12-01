# CLAUDE.md — Dado Viciado

## O projeto

Dado Viciado é uma mesa virtual (VTT) de RPG para o Felipe jogar com os amigos. É um projeto pessoal e de portfólio no GitHub, sem fins comerciais.

- **Visão:** uma mesa virtual onde o mestre narra sem caçar informação e os jogadores sentem que estão na mesma mesa.
- **Dois focos:** qualidade de vida para o mestre e sensação de mesa presencial para os jogadores, sem tirar a autonomia deles.
- **Sistemas:** a mesa é genérica. Ordem Paranormal é o primeiro sistema (começando pela ficha padrão). D&D, Call of Cthulhu e outros podem entrar depois.
- **Plataforma:** web primeiro, preparada para virar app depois.

A visão completa, as personas, os pilares e as decisões estão em `docs/01-visao-do-produto.md`. **Leia esse arquivo antes de propor qualquer funcionalidade ou mudança de escopo.**

## Documentação

| Arquivo | Conteúdo | Status |
| --- | --- | --- |
| `docs/01-visao-do-produto.md` | Visão, personas, pilares, fichas, fases, decisões | Pronto |
| `docs/02-requisitos-funcionais.md` | Requisitos funcionais (histórias + critérios de aceite) | A fazer |
| `docs/03-requisitos-nao-funcionais.md` | Requisitos não funcionais | A fazer |
| `docs/04-regras-de-negocio.md` | Regras da mesa + regras de cada sistema | A fazer |

Atualize esta tabela quando um documento for criado ou mudar de status.

## Idioma

- **Tudo em português do Brasil:** specs, requisitos, regras de negócio, interface, mensagens e comentários de documentação.
- **Exceção:** o README existe em inglês (`README.md`) e em português (`README.pt-BR.md`). Mantenha os dois em sincronia.

## Princípios (não negociáveis)

- **Nada pela metade:** uma funcionalidade só está pronta quando está completa, polida e testada. Prefira entregar menos coisas redondas do que muitas quebradas.
- **Todas as ideias entram:** não corte escopo. O que se decide é a ordem de construção.
- **As funcionalidades funcionam do jeito que o Felipe imaginou.** Quando um comportamento não estiver definido nos documentos, pergunte antes de inventar. Deixe claro o que é sugestão sua.
- **Clareza acima de quantidade:** evite poluição visual. O mestre nunca pode ficar perdido sem saber onde clicar.
- **Autonomia dos jogadores:** cada jogador cuida da própria ficha (PV, PE, Sanidade) e das próprias rolagens. O mestre cuida das criaturas.

## Ordem de construção

1. **Fundação:** contas, campanhas, biblioteca por sistema, módulos de sistema
2. **Fichas:** ficha padrão de Ordem Paranormal, bônus e modificadores, criatura livre, observações
3. **Mesa:** mapa, grid, tokens, mapas animados, neblina, visão por jogador
4. **Dados:** dados físicos na mesa, dado favorito, emprestar o dado do mestre
5. **Controle do mestre:** modo foco configurável, câmera presa, rolagens por tipo de cena
6. **Narrativa:** caderno do mestre, NPCs, documentos, retratos, tracker de combate

Não comece uma fase antes de a anterior estar pronta.

## Decisões importantes

- **Fichas de personagem:** valores calculados pelas regras do sistema + bônus e modificadores manuais editáveis pelo jogador. O valor final mostra de onde veio cada parte.
- **Fichas de criatura:** livres, sem regras de criação.
- **Biblioteca:** fichas pertencem a um sistema e podem ser usadas em qualquer campanha dele. Cada campanha escolhe o que entra.
- **Modo foco:** cada mestre configura o que entra no modo foco dele (seguir a visão do mestre, brincar com dados, abrir ficha).
- **Dado emprestado:** o mestre coloca o dado dele no mapa, e o jogador clica para segurá-lo e rolar.
- **Visual:** roxo mais claro e preto, com modo claro opcional. Referência de simplicidade: Owlbear Rodeo.

## Em aberto

- **Arquitetura e stack técnica: ainda não decididas.** Não escolha frameworks, bibliotecas ou banco de dados por conta própria. Proponha opções com prós e contras e espere a decisão do Felipe. Sugestão inicial registrada: cada sistema de RPG como um módulo isolado no código.
- Visual detalhado (telas, tipografia, tons exatos): definido no início de cada fase.

Quando uma decisão for tomada, registre aqui e em `docs/01-visao-do-produto.md`.