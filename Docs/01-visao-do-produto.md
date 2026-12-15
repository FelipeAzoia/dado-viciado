# Dado Viciado — Visão do Produto e Personas

> Última atualização: 06/12/2026

## O problema

Jogar RPG online hoje faz o mestre caçar informação e tira dos jogadores a sensação de estar na mesma mesa.

- **Fichas separadas da mesa:** o mestre precisa abrir a ficha de cada personagem, NPC e criatura em outro lugar, longe do token.
- **Tela compartilhada pelo Discord:** todos veem tudo o que o mestre faz no mapa, inclusive o que ainda deveria estar escondido.
- **Sem as pequenas interações da mesa física:** não dá para escolher um dado favorito, brincar com ele, nem o mestre passar o próprio dado para um jogador numa rolagem importante.
- **Anotações espalhadas:** cenas, diálogos e detalhes de NPCs não ficam à mão durante a narração.
- **Ferramentas existentes não ajudam o mestre:** o Owlbear Rodeo é bom como mesa, mas não oferece apoio para contar a história.

## Visão e proposta

**Visão:** uma mesa virtual onde o mestre narra sem caçar informação e os jogadores sentem que estão na mesma mesa.

O produto é uma mesa virtual de RPG **genérica**, que suporta vários sistemas. **Ordem Paranormal é o primeiro sistema**, não o único: D&D, Call of Cthulhu e outros podem entrar depois.

A proposta tem dois lados que andam juntos:

1. **Qualidade de vida para o mestre:** tudo a um clique (fichas, NPCs, criaturas, cenas, combate), para que ele se concentre em contar a história.
2. **Sensação de mesa presencial para os jogadores:** dados que eles escolhem e jogam na mesa, documentos que recebem na mão, o rosto do NPC com quem estão falando.

Tudo isso **sem tirar a autonomia dos jogadores**: cada um cuida da própria ficha e das próprias rolagens.

## Objetivos, princípios e anti-objetivos

### Objetivos do projeto

- Jogar RPG com o grupo de amigos, com eles também mestrando as próprias campanhas.
- Servir de portfólio no GitHub.
- Ter a cara do Felipe: as funcionalidades funcionam do jeito que ele imaginou.

### Princípios

- **Nada pela metade:** uma funcionalidade só está pronta quando está completa, polida e testada.
- **Todas as ideias entram:** o escopo não é cortado. O que se decide é a ordem de construção.
- **Sem prazo de campanha:** começa como projeto de férias e continua depois delas.
- **Clareza acima de quantidade:** quando duas ideias brigam, vence a que mantém a tela limpa e o mestre orientado.

### Anti-objetivos (o que faria o projeto dar errado, mesmo funcionando)

- **Poluição visual:** muitas ferramentas na tela ao mesmo tempo.
- **Mestre perdido:** não saber onde clicar durante a sessão. Ferramenta de apoio que ninguém acha é o mesmo que não ter.

### Fora de escopo

- Uso público por grupos desconhecidos e onboarding para quem nunca jogou RPG.
- Monetização: o projeto é para amigos e não terá fins comerciais.

## Personas

São três personas, todas dentro do mesmo grupo de amigos.

| Persona | Quem é | O que precisa | O que mais frustra hoje |
| --- | --- | --- | --- |
| **Mestre principal** | Felipe. Prepara cenas, NPCs e criaturas e conduz a sessão. | Tudo a um clique durante a narração. Controlar o ritmo da mesa (modo foco). Esconder o que os jogadores não devem ver. | Caçar fichas separadas da mesa. Transmitir a tela pelo Discord. |
| **Mestre amigo** | Alguém do grupo que mestra a própria campanha, talvez de outro sistema. | Entender a ferramenta sem precisar do Felipe explicando. Campanhas e bibliotecas que não se misturam com as dos outros. | Ferramenta confusa ou dependente de quem a criou. |
| **Jogador** | Amigo que joga nas campanhas. | Cuidar da própria ficha (PV, PE, Sanidade, bônus de itens). Rolar os próprios dados. Receber documentos. Explorar o mapa dentro do que foi liberado. | Ver só a tela do mestre. Perder a parte divertida dos dados físicos. |

## Pilares do produto

1. **Ficha integrada ao token:** clicar em qualquer jogador, NPC ou criatura no mapa abre a ficha, inclusive as personalizadas.
2. **Dados como objetos:** cada jogador escolhe o dado favorito, joga os dados em cima da mesa e pode brincar com eles. Numa rolagem importante, o mestre pode emprestar o próprio dado: ele coloca o dado em cima do mapa, e o jogador clica para segurá-lo e rolar.
3. **Controle do mestre (modo foco):** cada mestre monta o próprio modo foco, escolhendo o que entra nele: se os jogadores seguem exatamente o que o mestre está mostrando, se podem brincar com os dados e se podem abrir a ficha. Ele também pode:
    - desligar os dados na mesa (excesso de dados ou spam);
    - liberar rolagens só em cenas de combate ou investigação;
    - prender a câmera dos jogadores na visão dele.
4. **Visão de cada jogador:** cada um navega pelo mapa por conta própria ou segue a visão do mestre, por escolha própria ou forçado no modo foco. Só aparecem as áreas liberadas, com neblina nas partes cobertas. O mestre posiciona tokens sem que os jogadores vejam o que ele está selecionando.
5. **Caderno do mestre:** cenas e diálogos acessíveis a qualquer momento. NPCs com nome, foto, história, personalidade (introvertido, extrovertido), jeito de agir e falas prontas. Criaturas com os ataques à mão no combate.
6. **Combate com autonomia:** um tracker de ordem de iniciativa mostra de quem é a vez. Os jogadores rolam a iniciativa e o mestre registra a ordem. Cada jogador atualiza os próprios PV, PE e Sanidade, e o mestre atualiza as criaturas.
7. **Mostrar e entregar coisas:** criar documentos dentro da mesa (cartas, textos, enigmas) ou anexar imagens, para mostrar a todos ou entregar a um jogador. Mostrar o retrato do NPC na tela durante a narração, além do token.

Além disso, entram as funções básicas de qualquer mesa virtual, no nível do Owlbear Rodeo: mapa com grid, tokens, régua, desenho e **mapas animados** (vídeo em loop como fundo).

## Fichas e sistemas

As fichas seguem as regras do sistema, mas aceitam ajustes manuais. As criaturas são livres.

| Tipo | Como funciona | Quem edita |
| --- | --- | --- |
| **Ficha de personagem** | Valores calculados pelas regras do sistema (ex.: PV pela classe e vigor) + bônus e modificadores manuais (ex.: item que dá +5 PV). O valor final mostra de onde veio cada parte. Campo de observações. | O jogador dono da ficha |
| **Ficha de criatura** | Livre, sem regras de criação: vida, defesa, ataques e habilidades preenchidos à mão, porque cada monstro é único. Ataques fáceis de acessar no combate. Campo de observações. | O mestre |

### Sistema e biblioteca

- Ao criar uma ficha, escolhe-se o sistema: Ordem Paranormal, Ordem Paranormal 2, D&D, Call of Cthulhu etc.
- Uma ficha pode ser usada em **qualquer campanha do mesmo sistema**: as fichas ficam numa biblioteca por sistema.
- Cada campanha **escolhe** quais fichas, criaturas e tokens da biblioteca participam dela. Na hora de jogar, só aparece o que foi escolhido.
- Em Ordem Paranormal, começa-se pela **ficha padrão**.

### Arquitetura (decidida em 06/12/2026)

Cada sistema é um **módulo no código**, com ficha, cálculos e visual próprios. Um sistema novo é um módulo novo, sem mexer no resto da mesa. Não há editor visual de fichas.

Tudo hospedado na nuvem em planos gratuitos, sempre no ar, sem depender do PC de ninguém.

| Camada | Escolha |
| --- | --- |
| Front | React + Vite + TypeScript, com React Router e Tailwind CSS (sem TanStack Query, Zustand ou Radix UI) |
| Mapa | PixiJS ou Konva (decidir na Fase 3) |
| Back | Node.js em funções da Vercel, só para o que precisa de servidor |
| Banco e login | Supabase (Postgres + Auth, com login pelo Discord) |
| Tempo real | Supabase Realtime (broadcast e presence) |
| Arquivos | Cloudflare R2 |
| Validação | Zod, compartilhado entre front e back |
| Testes | Vitest + Playwright |
| Monorepo | pnpm workspaces (+ Turborepo, opcional) |
| Deploy | Vercel (plano Hobby) |

As decisões técnicas completas estão em `08-decisoes-tecnicas.md`.

Princípios de arquitetura:

- Regras de visibilidade aplicadas no banco (RLS do Supabase), nunca só no front.
- O resultado do dado é sorteado antes da animação; a física só mostra o resultado.
- Eventos de tempo real com nomes e tipos definidos em `packages/shared`.
- App futuro: PWA e depois Capacitor, reaproveitando a interface web.

## Identidade visual e referências

- **Tema:** roxo mais claro e preto como padrão, para não poluir o visual, com modo claro opcional.
- **Referência principal:** [Owlbear Rodeo](https://www.owlbear.rodeo). As funções básicas de mesa e a simplicidade dele são o modelo. O que falta lá é apoio ao mestre, e é essa lacuna que este projeto preenche.
- **Mapas animados:** funcionalidade desejada, ainda não testada em outras mesas.
- **Outras mesas pesquisadas:** Roll20, Foundry VTT e Fantasy Grounds. Serviram para mapear as funções que toda mesa virtual tem.

## Ordem de construção

Todas as ideias entram, em seis fases. Cada fase se apoia na anterior e só termina quando está completa e polida.

| Fase | O que entra |
| --- | --- |
| **1. Fundação** | Contas e campanhas · biblioteca por sistema · módulos de sistema |
| **2. Fichas** | Ficha padrão de Ordem Paranormal · bônus e modificadores · criatura livre e observações |
| **3. Mesa** | Mapa, grid e tokens · mapas animados · neblina e visão por jogador |
| **4. Dados** | Dados físicos na mesa · dado favorito · emprestar o dado do mestre |
| **5. Controle do mestre** | Modo foco · câmera presa na do mestre · rolagens por tipo de cena |
| **6. Narrativa** | Caderno do mestre e NPCs · documentos e retratos · tracker de combate |

As fichas vêm antes da mesa porque são o problema número um do mestre, e os tokens dependem delas para abrir a ficha com um clique.

## Decisões

### Decidido

- Ordem Paranormal começa pela ficha padrão.
- Cada mestre configura o próprio modo foco (ver pilar 3).
- Dado emprestado: o mestre coloca o dado dele no mapa e o jogador clica para segurá-lo e rolar.
- Visual: um roxo mais claro, para não poluir a interface.
- Sem monetização: o projeto é para amigos.
- Idioma: README em inglês e em português. Todo o resto (specs, requisitos, regras de negócio, interface) em português do Brasil.
- Hospedagem: na nuvem, em planos gratuitos. Stack na seção "Arquitetura".
- Biblioteca: criaturas padrão do sistema disponíveis para todos; o resto é pessoal e pode ser compartilhado dentro do sistema ou exportado em JSON.
- Visibilidade: o jogador vê só a própria ficha; o mestre vê as fichas que os jogadores trouxeram para a campanha; fichas de criatura só o mestre vê.

### Em aberto

- [ ] Visual detalhado (telas, tipografia, tons exatos): definir quando cada fase começar.
- [ ] Biblioteca de renderização do mapa (PixiJS ou Konva): definir na Fase 3.
