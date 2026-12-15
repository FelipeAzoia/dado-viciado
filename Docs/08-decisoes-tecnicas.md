# Dado Viciado — Decisões Técnicas

> Última atualização: 15/12/2026

Este documento lista as decisões técnicas do projeto e liga cada uma aos drivers (`07-drivers-arquiteturais.md`). As mais importantes vão virar ADRs na próxima etapa, com o contexto e as alternativas descritos em detalhe.

Cada decisão tem um status:

- **Decidida:** aprovada pelo Felipe.
- **Fase N:** fica para ser decidida no começo daquela fase, quando houver mais informação.

## Visão geral

```mermaid
flowchart LR
    U["Navegador<br/>React + Vite"]
    subgraph SB["Supabase (São Paulo)"]
        DB[("Postgres<br/>RLS + funções")]
        RT["Realtime<br/>canais privados"]
        AU["Auth<br/>login Discord"]
    end
    V["Funções Vercel<br/>Node.js"]
    R2[("Cloudflare R2<br/>arquivos")]
    D["Discord"]

    U -- "login" --> AU
    AU -- "OAuth" --> D
    U -- "leituras e comandos" --> DB
    DB -- "publica eventos" --> RT
    RT -- "eventos filtrados" --> U
    U -- "pedir URL de upload" --> V
    V -- "URL assinada" --> U
    U -- "envio e download" --> R2
    V -- "valida" --> DB
```

## Resumo

| ID | Decisão | Status | Drivers |
| --- | --- | --- | --- |
| DT-01 | Hospedagem na nuvem, em planos gratuitos | Decidida | O3, R1 |
| DT-02 | Front como SPA em React + Vite + TypeScript | Decidida | AQ9, R3 |
| DT-03 | O navegador fala direto com o Supabase; funções da Vercel só onde precisa | Decidida | AQ2, AQ7 |
| DT-04 | RLS do Postgres como fronteira de segurança | Decidida | AQ1 |
| DT-05 | Login pelo Discord via Supabase Auth | Decidida | R3 |
| DT-06 | Tempo real com canais privados por público | Decidida | AQ1, AQ2 |
| DT-07 | Ações compartilhadas como funções no banco | Decidida | AQ1, AQ2, AQ3 |
| DT-08 | Sorteio dos dados dentro do banco | Decidida | AQ1, AQ2 |
| DT-09 | Neblina calculada no banco, com PostGIS | Decidida | AQ1 |
| DT-10 | Ficha salva como JSON validado pelo módulo do sistema | Decidida | AQ4, AQ8 |
| DT-11 | Arquivos no R2 com envio direto e URL assinada | Decidida | AQ6, AQ7 |
| DT-12 | Arquivos com nome pelo conteúdo e cache permanente | Decidida | AQ6, AQ7 |
| DT-13 | Monorepo com módulos de sistema seguindo um contrato | Decidida | AQ4 |
| DT-14 | Biblioteca de renderização do mapa | Fase 3 | AQ6 |
| DT-15 | Biblioteca dos dados 3D | Fase 4 | AQ6 |
| DT-16 | Edições sem conexão guardadas no aparelho | Decidida | AQ3 |
| DT-17 | Tarefa agendada para o Supabase não pausar | Decidida | AQ7, R7 |
| DT-18 | Servidores na região de São Paulo | Decidida | AQ2 |
| DT-19 | Bibliotecas do front | Decidida | AQ5, R5 |
| DT-20 | PWA desde o início | Decidida | AQ9 |
| DT-21 | Testes de regras, de vazamento e de ponta a ponta | Decidida | AQ8 |
| DT-22 | Verificação automática em cada PR | Decidida | AQ8, O2 |

---

## DT-01 · Hospedagem na nuvem, em planos gratuitos · Decidida

Tudo fica na nuvem, sempre no ar, sem depender do PC de ninguém. A alternativa de rodar no PC de quem mestra (como o Foundry) foi descartada porque os amigos também vão mestrar e dependeriam de uma máquina ligada.

## DT-02 · Front como SPA em React + Vite + TypeScript · Decidida

A mesa é uma aplicação de página única, sem renderização no servidor. Não há conteúdo público para mecanismos de busca, e uma SPA pode ser empacotada como app depois (PWA e Capacitor) sem mudanças.

## DT-03 · O navegador fala direto com o Supabase · Decidida

- **Leituras** (fichas, campanhas, sessões) vão do navegador direto para o Supabase, protegidas pelas regras de acesso do banco (DT-04).
- **Ações que mudam o estado compartilhado** (mover token, rolar, revelar neblina) são funções no banco (DT-07).
- **Funções da Vercel** só para o que precisa de segredo ou de processamento fora do banco: gerar URLs de envio para o R2, importar e exportar JSON, tarefas do administrador.

**Por quê:** cada salto a menos reduz o atraso (C2.1) e o uso do plano gratuito da Vercel. **Alternativa descartada:** um servidor Node no meio de tudo, que dobraria o caminho de cada ação e teria partida a frio.

## DT-04 · RLS do Postgres como fronteira de segurança · Decidida

Toda tabela tem regras de acesso (RLS) que aplicam as regras de visibilidade (RN-07, RN-20, RN-23, RN-39, RN-42). A tela nunca é a única proteção. Um jogador que abra as ferramentas do navegador recebe do banco só o que pode ver (C1.1).

## DT-05 · Login pelo Discord via Supabase Auth · Decidida

O Supabase Auth já tem o login pelo Discord pronto. O sistema não guarda senha (RNF-26).

## DT-06 · Tempo real com canais privados por público · Decidida

O Supabase Realtime permite **canais privados**: a entrada em cada canal é autorizada por regras de acesso no banco. Cada campanha usa três tipos de canal:

| Canal | Quem entra | Exemplos de evento |
| --- | --- | --- |
| `campanha:{id}:todos` | Mestre e jogadores | Token movido em área revelada, rolagem pública, modo de cena trocado |
| `campanha:{id}:mestre` | Só o mestre | Rolagem "só para o mestre", token colocado sob a neblina |
| `campanha:{id}:jogador:{usuario}` | Só aquele jogador e o mestre | Rolagem "para um jogador", documento mostrado só para ele |

Quem decide em que canal cada evento vai é a função no banco (DT-07), nunca o navegador. A **presença** (quem está online) usa o canal `todos`.

**Por quê:** filtrar por canal resolve a confidencialidade (C1.2 a C1.4) sem que cada navegador receba e descarte mensagens. **Alternativa descartada:** um canal só, com o navegador ignorando o que não deve ver. Os segredos chegariam ao navegador e vazariam.

## DT-07 · Ações compartilhadas como funções no banco · Decidida

Toda ação que muda o que outras pessoas veem é uma **função no Postgres**. Na mesma transação, ela:

1. confere se quem chamou pode fazer aquilo (papel, modo de cena ativo);
2. grava a mudança;
3. publica o evento no canal certo (DT-06).

```mermaid
sequenceDiagram
    participant J as Navegador do jogador
    participant DB as Postgres (função rolar)
    participant RT as Realtime
    participant M as Navegador do mestre

    J->>DB: rolar(pericia, visibilidade = so mestre)
    DB->>DB: confere permissão e modo de cena
    DB->>DB: sorteia os dados (DT-08)
    DB->>DB: grava a rolagem
    DB->>RT: publica em campanha:id:mestre
    DB-->>J: resultado
    RT-->>M: rolagem
    Note over J,M: Os outros jogadores não recebem nada
```

**Por quê:** a mudança e o aviso acontecem juntos ou não acontecem, o que evita estados pela metade quando alguém cai (AQ3). Como o estado fica sempre gravado, quem reconecta só lê o estado atual (UC-12).

**Movimento de token:** só a posição final é gravada e enviada. *(sugestão: mostrar o arrasto em tempo real fica para depois, porque um token sob a neblina não pode aparecer no meio do caminho)*

## DT-08 · Sorteio dos dados dentro do banco · Decidida

A função de rolagem sorteia os dados com o gerador aleatório criptográfico do próprio Postgres (extensão `pgcrypto`). O resultado é gravado e publicado na mesma função. Só depois a animação acontece no navegador, terminando no número sorteado (RN-29).

**Por quê:** o sorteio fica no servidor (C1.5), sem o salto extra de uma função da Vercel, o que ajuda a cumprir o limite de 1 s (C2.2). **Alternativa descartada:** sortear numa função da Vercel, que acrescenta atraso e partida a frio.

## DT-09 · Neblina calculada no banco, com PostGIS · Decidida

As áreas reveladas de cada sessão são guardadas como formas geométricas, usando a extensão PostGIS do Postgres. Quando um token é movido ou a neblina muda, o banco calcula se o token está numa área revelada e marca se os jogadores podem vê-lo. As regras de acesso usam essa marca.

**Por quê:** é a única forma de o jogador **não receber** o que está sob a neblina (C1.3, RNF-29). **Alternativa descartada:** mandar tudo e esconder na tela, o que vazaria a posição de monstros escondidos.

## DT-10 · Ficha salva como JSON validado pelo módulo do sistema · Decidida

- O banco guarda a ficha como um JSON com **só o que o jogador escolheu ou digitou**: atributos, NEX, classe, perícias, bônus manuais e itens.
- Os **valores calculados** (PV máximo, Defesa, totais de perícia) não são guardados. O módulo do sistema calcula a partir do JSON, com funções que rodam igual no navegador e no servidor.
- O formato do JSON é definido pelo módulo com Zod. O banco também confere o formato ao gravar, com um JSON Schema gerado a partir do Zod (extensão `pg_jsonschema`).

**Por quê:** guardar só as escolhas evita valores desatualizados (RN-15) e permite corrigir uma regra sem migrar fichas (C4.2). O formato por módulo deixa o núcleo da mesa sem conhecer Ordem Paranormal (C4.1).

## DT-11 · Arquivos no R2 com envio direto e URL assinada · Decidida

1. O navegador pede a uma função da Vercel uma URL de envio, informando tipo e tamanho.
2. A função confere o tipo, o tamanho e a permissão, e devolve uma URL assinada, válida por poucos minutos.
3. O navegador envia o arquivo direto para o R2, sem passar pela Vercel.

**Imagens:** o navegador converte para WebP antes de enviar (RNF-32).

**Vídeos (mapas animados): opção A.** Converter vídeo no navegador é pesado e lento, e converter no servidor não cabe nas funções gratuitas. As opções consideradas foram:

| Opção | Como funciona | Custo |
| --- | --- | --- |
| **A** | Aceitar WebM ou MP4 já prontos, até 50 MB, sem converter | Nenhum; o mestre baixa os mapas já nesses formatos |
| **B** | Converter no navegador antes de enviar | Pode levar minutos num vídeo grande e travar celulares |
| **C** | Converter num serviço externo | Sai do plano gratuito |

**Escolhida: A.** Mapas animados normalmente já vêm em WebM ou MP4. O RNF-32 foi ajustado: imagens são convertidas, vídeos são aceitos como vieram.

## DT-12 · Arquivos com nome pelo conteúdo e cache permanente · Decidida

Cada arquivo é salvo com um nome tirado do próprio conteúdo (um hash). Assim, o mesmo arquivo nunca muda de conteúdo, e o navegador pode guardá-lo para sempre (RNF-34, C6.2). Enviar o mesmo mapa duas vezes não ocupa espaço de novo.

## DT-13 · Monorepo com módulos de sistema seguindo um contrato · Decidida

Todo módulo em `packages/sistemas/` segue o mesmo contrato:

| Parte do contrato | O que fornece |
| --- | --- |
| Esquema da ficha | O formato do JSON da ficha (DT-10) |
| Cálculos | Funções que tiram os valores derivados do JSON |
| Rolagens | Como montar cada rolagem do sistema (teste, dano) |
| Assistente de criação | Os passos e o que cada escolha aplica |
| Componentes de tela | A ficha e o assistente desenhados para aquele sistema |

O núcleo da mesa só conversa com o contrato (C4.1).

## DT-14 · Biblioteca de renderização do mapa · Fase 3

As opções são **PixiJS** (WebGL, melhor desempenho com vídeo e muitos objetos) e **Konva** (Canvas 2D, mais simples). A decisão fica para o começo da Fase 3, com um teste rápido de um mapa animado de 40 MB e 30 tokens no celular (C6.1).

## DT-15 · Biblioteca dos dados 3D · Fase 4

A exigência é que a biblioteca aceite **um resultado definido antes** e faça a animação terminar nele (RN-29). A escolha fica para o começo da Fase 4.

## DT-16 · Edições sem conexão guardadas no aparelho · Decidida

Edições de ficha feitas sem conexão entram numa fila no armazenamento do navegador (IndexedDB) e são enviadas ao reconectar (RNF-11, C3.3). As ações de mesa não entram na fila: ficam desabilitadas sem conexão (RNF-12).

## DT-17 · Tarefa agendada para o Supabase não pausar · Decidida

Uma tarefa agendada no GitHub Actions faz uma consulta simples ao banco a cada 3 dias, para o projeto nunca ficar uma semana sem uso (R7, RNF-37).

## DT-18 · Servidores na região de São Paulo · Decidida

O projeto do Supabase é criado na região de São Paulo, e as funções da Vercel rodam na mesma região. Como todo o grupo joga do Brasil, isso ajuda a cumprir o atraso de 300 ms (C2.1).

## DT-19 · Bibliotecas do front · Decidida

| Necessidade | Escolha |
| --- | --- |
| Navegação entre telas | React Router |
| Estilo | Tailwind CSS |
| Dados vindos do servidor | O cliente do Supabase direto, com hooks próprios do projeto |
| Estado da mesa em memória | Recursos do próprio React (Context, `useReducer`, `useSyncExternalStore`) |
| Componentes (menus, diálogos, abas) | Feitos no projeto, usando elementos nativos do navegador, como `<dialog>`, sempre que possível |

TanStack Query, Zustand e Radix UI (shadcn/ui) foram consideradas e **não entram**, por escolha do Felipe. Com isso, três coisas passam a ser escritas no projeto:

- o cache e a recarga dos dados ao reconectar (RNF-08), em hooks próprios;
- um estado da mesa que aguente atualizações frequentes sem deixar a tela lenta (RNF-05);
- a acessibilidade dos componentes, como foco do teclado e leitores de tela (RNF-23).

Se algum desses pontos ficar trabalhoso demais, a decisão pode ser revista com um ADR novo.

## DT-20 · PWA desde o início · Decidida

A aplicação já nasce instalável como app (PWA), usando o plugin de PWA do Vite. Isso também ajuda no cache dos arquivos (RNF-19).

## DT-21 · Testes de regras, de vazamento e de ponta a ponta · Decidida

Os testes são organizados em três camadas:

| Camada | O que testa | Ferramenta |
| --- | --- | --- |
| Regras | Cálculos e rolagens dos módulos de sistema | Vitest |
| Vazamento | Cada papel lendo cada tabela e cada canal: só recebe o que pode | Vitest contra um Supabase local |
| Ponta a ponta | Os fluxos críticos do RNF-40 | Playwright |

## DT-22 · Verificação automática em cada PR · Decidida

Cada pull request roda tipagem, lint e as três camadas de testes no GitHub Actions. Um PR só pode ser mesclado com tudo passando. Isso também mostra no portfólio que o projeto é verificado (O2).

## Decisões que ficam para depois

- **DT-14:** biblioteca de renderização do mapa, no começo da Fase 3.
- **DT-15:** biblioteca dos dados 3D, no começo da Fase 4.
