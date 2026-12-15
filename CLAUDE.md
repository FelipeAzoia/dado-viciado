# CLAUDE.md — Dado Viciado

## O projeto

Dado Viciado é uma mesa virtual (VTT) de RPG para o Felipe jogar com os amigos. É um projeto pessoal e de portfólio no GitHub, sem fins comerciais.

- **Visão:** uma mesa virtual onde o mestre narra sem caçar informação e os jogadores sentem que estão na mesma mesa.
- **Dois focos:** qualidade de vida para o mestre e sensação de mesa presencial para os jogadores, sem tirar a autonomia deles.
- **Sistemas:** a mesa é genérica. Ordem Paranormal é o primeiro sistema (começando pela ficha padrão). D&D, Call of Cthulhu e outros podem entrar depois.
- **Plataforma:** web primeiro, hospedada na nuvem, preparada para virar app depois.

A visão completa, as personas, os pilares e as decisões estão em `Docs/01-visao-do-produto.md`. **Leia esse arquivo antes de propor qualquer funcionalidade ou mudança de escopo.**

## Documentação

| Arquivo | Conteúdo | Status |
| --- | --- | --- |
| `Docs/01-visao-do-produto.md` | Visão, personas, pilares, fichas, fases, decisões | Pronto |
| `Docs/02-requisitos-funcionais.md` | 90 requisitos funcionais em 6 fases (histórias + critérios de aceite) | Pronto |
| `Docs/03-requisitos-nao-funcionais.md` | 44 requisitos não funcionais com metas testáveis | Pronto |
| `Docs/04-regras-de-negocio.md` | 43 regras da mesa (RN) + regras de Ordem Paranormal (OP) | Pronto |
| `Docs/05-modelo-de-dominio.md` | Modelo conceitual de domínio: 5 áreas, entidades e relações (diagramas Mermaid) | Pronto |
| `Docs/06-casos-de-uso.md` | 12 casos de uso dos fluxos complexos, com fluxos alternativos e exceções | Pronto |
| `Docs/07-drivers-arquiteturais.md` | Objetivos, restrições, atributos de qualidade com cenários testáveis, riscos | Pronto |
| `Docs/08-decisoes-tecnicas.md` | 22 decisões técnicas (DT-01 a DT-22) ligadas aos drivers | Pronto |

Atualize esta tabela quando um documento for criado ou mudar de status.

## Processo de modelagem

O projeto segue estas etapas, nesta ordem:

1. Visão do Produto / Personas
2. Requisitos Funcionais
3. Requisitos Não Funcionais
4. Regras de Negócio
5. Modelo Conceitual de Domínio
6. Casos de Uso (só para os fluxos complexos)
7. Drivers Arquiteturais
8. Decisões Técnicas
9. ADRs
10. Documento de Arquitetura Consolidado
11. Criação das Specs
12. Codificação

**As etapas 1 a 10 ficam completas, para todas as fases do produto, antes de qualquer spec ou código.** Não escreva código de produto, não crie a estrutura do monorepo e não instale dependências enquanto a etapa 10 não estiver concluída.

## Idioma

- **Tudo em português do Brasil:** specs, requisitos, regras de negócio, interface, mensagens e comentários de documentação.
- **Exceção:** o README existe em inglês (`README.md`) e em português (`README.pt-br.md`). Mantenha os dois em sincronia.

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

- **Biblioteca:** criaturas padrão do sistema disponíveis para todos. O resto é pessoal e pode ser compartilhado dentro do sistema ou exportado/importado em JSON.
- **Visibilidade:** o jogador vê só a própria ficha; o mestre vê as fichas que os jogadores trouxeram para a campanha; fichas de criatura só o mestre vê.

## Stack (decidida)

Tudo na nuvem, em planos gratuitos. Projeto sem fins comerciais (requisito do plano Hobby da Vercel).

| Camada | Escolha |
| --- | --- |
| Front | React + Vite + TypeScript |
| Mapa | PixiJS ou Konva (decidir na Fase 3) |
| Back | Node.js em funções da Vercel, só para o que precisa de servidor (upload, importar/exportar, validações) |
| Banco e login | Supabase (Postgres + Auth, login pelo Discord) |
| Tempo real | Supabase Realtime (broadcast e presence). **Não** usar WebSocket nas funções da Vercel: as conexões caem após alguns minutos |
| Arquivos | Cloudflare R2 (mapas, mapas animados, tokens, retratos, documentos) |
| Front: navegação e estilo | React Router + Tailwind CSS |
| Front: dados e estado | Cliente do Supabase com hooks próprios; estado com recursos do React. **Sem** TanStack Query, Zustand ou Radix UI (DT-19) |
| Validação | Zod, com esquemas compartilhados |
| Testes | Vitest (unitário) + Playwright (ponta a ponta) |
| Monorepo | pnpm workspaces (+ Turborepo, opcional) |
| Deploy | Vercel (plano Hobby) |

Estrutura do monorepo:

```
apps/web/                         ← React + Vite (a mesa)
apps/api/                         ← funções Node da Vercel
packages/shared/                  ← tipos, esquemas Zod, eventos de tempo real
packages/sistemas/ordem-paranormal/ ← ficha, cálculos e regras do sistema
Docs/
```

Princípios de arquitetura:

- **Regras de visibilidade no banco (RLS do Supabase)**, nunca só no front.
- **Canais privados por público** no Realtime: `todos`, `mestre` e um por jogador (DT-06).
- **Ações compartilhadas são funções no banco** que conferem permissão, gravam e publicam no canal certo, numa transação (DT-07). O sorteio dos dados acontece dentro delas (DT-08).
- **Neblina calculada no banco com PostGIS:** jogadores não recebem o que está sob a neblina (DT-09).
- **A ficha guarda só as escolhas do jogador;** os valores calculados vêm do módulo do sistema (DT-10).
- **O resultado do dado é sorteado antes da animação.** A física só mostra o resultado.
- **Eventos de tempo real** com nomes e tipos definidos em `packages/shared` (ex.: `token:mover`, `dado:rolar`, `neblina:revelar`).
- **Um módulo por sistema de RPG** em `packages/sistemas/`. Sistema novo = pasta nova, sem mexer no resto.
- **Arquivos:** envio direto ao R2 com URL assinada; imagens convertidas para WebP; vídeos aceitos em WebM ou MP4, até 50 MB, sem conversão; nome pelo conteúdo e cache permanente (DT-11, DT-12).
- **App futuro:** PWA e depois Capacitor. Não usar React Native.

Não troque nem adicione bibliotecas importantes sem propor antes ao Felipe.

## Em aberto

- Biblioteca de renderização do mapa (PixiJS ou Konva): definir na Fase 3.
- Visual detalhado (telas, tipografia, tons exatos): definido no início de cada fase.

Quando uma decisão for tomada, registre aqui e em `Docs/01-visao-do-produto.md`.
