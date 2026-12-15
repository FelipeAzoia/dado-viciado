# Dado Viciado — Drivers Arquiteturais

> Última atualização: 15/12/2026

Drivers arquiteturais são as forças que mais pesam na hora de desenhar o sistema. Nem todo requisito muda a arquitetura: este documento separa os que mudam e define, para cada um, como saber se a arquitetura atende.

## 1. Objetivos do projeto

| # | Objetivo | Por que pesa na arquitetura |
| --- | --- | --- |
| O1 | Jogar com o grupo de amigos, com sessões de 4 a 5 h | Exige tempo real estável e tolerância a quedas |
| O2 | Servir de portfólio no GitHub | Exige código organizado, testado e com decisões documentadas |
| O3 | Custo zero | Limita a escolha de serviços aos planos gratuitos |
| O4 | Crescer para outros sistemas de RPG | Exige que o núcleo da mesa não conheça as regras de Ordem Paranormal |

## 2. Restrições

Restrições não são escolhas: são condições dadas, que a arquitetura precisa respeitar.

| # | Restrição | Origem |
| --- | --- | --- |
| R1 | Usar só planos gratuitos: Vercel Hobby, Supabase Free e Cloudflare R2 Free | RNF-35 |
| R2 | Uso não comercial, exigido pelo plano Hobby da Vercel | Visão do produto |
| R3 | Stack já decidida: React, Vite, TypeScript, Node.js na Vercel, Supabase, R2, Zod, pnpm | Visão do produto |
| R4 | Tempo real pelo Supabase Realtime. Funções da Vercel não servem para conexões longas | Visão do produto |
| R5 | Um desenvolvedor, trabalhando nas férias e no tempo livre | Visão do produto |
| R6 | Conteúdo de Identidade do Produto de Ordem Paranormal fora do repositório | RN-08 |
| R7 | O projeto gratuito do Supabase pausa depois de 1 semana sem uso | RNF-37 |
| R8 | Interface em português, funcionando em PC, tablet e celular | RNF-15 a RNF-24 |

## 3. Atributos de qualidade, em ordem de prioridade

A prioridade cruza **importância para o produto** com **dificuldade para a arquitetura**. Os itens com as duas altas são os que mais definem o desenho.

| # | Atributo | Importância | Dificuldade | Requisitos |
| --- | --- | --- | --- | --- |
| AQ1 | **Confidencialidade:** nenhum segredo vaza | Alta | Alta | RN-07, RN-20, RN-23, RN-25, RN-39, RN-42 · RNF-27 a RNF-30 |
| AQ2 | **Tempo real:** todos veem as mudanças quase na hora | Alta | Alta | RNF-01 a RNF-04, RF-68 |
| AQ3 | **Confiabilidade:** quedas e abas fechadas não perdem nada | Alta | Alta | RNF-08 a RNF-14 |
| AQ4 | **Extensibilidade:** um sistema de RPG novo entra sem mexer no núcleo | Alta | Média | RNF-41 · O4 |
| AQ5 | **Usabilidade:** o mestre nunca fica perdido | Alta | Média | RNF-20 a RNF-25 |
| AQ6 | **Desempenho do mapa:** fluido com mapas animados e muitos tokens | Média | Alta | RNF-05, RNF-06, RNF-33 |
| AQ7 | **Custo:** tudo cabe nos planos gratuitos | Alta | Média | RNF-35 a RNF-37 |
| AQ8 | **Testabilidade:** regras e segredos verificados automaticamente | Média | Média | RNF-28, RNF-38 a RNF-40 |
| AQ9 | **Portabilidade:** o mesmo código vira app de celular | Média | Baixa | RNF-16 a RNF-19 |

## 4. Cenários de qualidade

Cada cenário descreve uma situação concreta e a resposta esperada, com uma medida que dá para testar.

### AQ1 · Confidencialidade

| Cenário | Estímulo | Resposta esperada | Medida |
| --- | --- | --- | --- |
| C1.1 | Um jogador abre as ferramentas do navegador e tenta ler a ficha de uma criatura | O banco recusa a leitura | 0 registros devolvidos |
| C1.2 | O mestre faz uma rolagem privada | Só o navegador do mestre recebe a rolagem | Nenhuma mensagem chega aos jogadores |
| C1.3 | O mestre coloca um token numa área com neblina | Os jogadores não recebem o token | O token não aparece em nenhuma mensagem enviada aos jogadores |
| C1.4 | O mestre mostra um documento só para o jogador A | Só o jogador A recebe o documento | O jogador B não recebe nada |
| C1.5 | Um jogador modifica o navegador para "rolar" um 20 | O resultado não é aceito: quem sorteia é o servidor | 100% dos resultados vêm do servidor |

### AQ2 · Tempo real

| Cenário | Estímulo | Resposta esperada | Medida |
| --- | --- | --- | --- |
| C2.1 | O mestre move um token com 8 pessoas conectadas | Todos veem o movimento | Em até 300 ms na maioria dos casos |
| C2.2 | Um jogador rola uma perícia | O resultado chega a quem pode ver | Em até 1 s |
| C2.3 | Sessão de 5 h com uso normal | A mesa continua fluida e sem recarregar | Nenhuma degradação perceptível |

### AQ3 · Confiabilidade

| Cenário | Estímulo | Resposta esperada | Medida |
| --- | --- | --- | --- |
| C3.1 | A internet de um jogador cai por 2 min durante um combate | Ao voltar, ele vê o estado atual completo | Nada do que aconteceu fica faltando |
| C3.2 | Um jogador fecha a aba sem querer | Ao reabrir, volta para a mesma sessão | Em até 5 s, sem precisar navegar |
| C3.3 | O jogador edita a ficha sem conexão | As edições são enviadas ao voltar | Nenhuma edição perdida |
| C3.4 | O mestre cai | A sessão continua aberta e o modo de cena vale | Os jogadores não percebem diferença além do indicador de presença |

### AQ4 · Extensibilidade

| Cenário | Estímulo | Resposta esperada | Medida |
| --- | --- | --- | --- |
| C4.1 | Adicionar D&D como novo sistema | Criar um módulo novo em `packages/sistemas/` | Nenhuma alteração no núcleo da mesa |
| C4.2 | Corrigir uma regra de Ordem Paranormal | Mudar só o módulo de Ordem | A correção vale no front e no servidor ao mesmo tempo |

### AQ5 a AQ9

| Cenário | Estímulo | Resposta esperada | Medida |
| --- | --- | --- | --- |
| C5.1 | O mestre precisa abrir a ficha de um token durante a narração | Um clique no token abre a ficha | No máximo 2 cliques (RNF-20) |
| C6.1 | Um mapa animado de 40 MB com 30 tokens | O mapa roda liso | 60 quadros por segundo no PC, 30 no celular |
| C6.2 | O mesmo mapa animado é aberto em 4 sessões seguidas | O arquivo vem do cache depois da primeira vez | 1 download por aparelho |
| C7.1 | Um mês de uso normal do grupo | Nenhum serviço passa do limite gratuito | Alerta ao passar de 80% |
| C8.1 | Alguém muda uma regra de visibilidade sem querer | Um teste automático falha | Os testes de vazamento cobrem todos os papéis |
| C9.1 | Abrir a mesa no celular | A versão reduzida funciona sem instalar nada | Instalável como app (PWA) |

## 5. Funcionalidades que moldam a arquitetura

Estas funcionalidades são as mais difíceis de encaixar e, por isso, definem boa parte do desenho:

| Funcionalidade | Por que é difícil | Atributos |
| --- | --- | --- |
| **Visibilidade filtrada em tempo real:** neblina, rolagens privadas, exibição para jogadores escolhidos | Cada mensagem precisa chegar só a quem pode ver, e a filtragem tem que acontecer no servidor | AQ1, AQ2 |
| **Rolagem sorteada no servidor** | O sorteio precisa ser rápido (até 1 s) e não pode ser falsificado | AQ1, AQ2 |
| **Estado completo da sessão salvo** | Tudo precisa sobreviver a quedas, sem depender da memória de um navegador | AQ3 |
| **Ficha com cálculos do sistema** | As mesmas regras precisam valer no navegador (para mostrar) e no servidor (para validar) | AQ4, AQ8 |
| **Mapas animados e arquivos grandes** | Vídeos pesam e o download gratuito tem limite | AQ6, AQ7 |
| **Modos de cena** | Uma mudança do mestre muda o que todos podem fazer, na hora | AQ2, AQ5 |

## 6. Riscos

| # | Risco | Impacto | Como reduzir |
| --- | --- | --- | --- |
| K1 | Uma regra de visibilidade mal escrita vaza um segredo | Alto | Testes automatizados de vazamento por papel (RNF-28) |
| K2 | Limites do plano gratuito do Supabase Realtime (conexões, mensagens) | Médio | Eventos pequenos e agrupados; medir o uso real nas primeiras sessões |
| K3 | O Supabase pausa entre sessões | Médio | Uma tarefa agendada que mantém o projeto ativo, ou reativar antes de jogar (DT-17) |
| K4 | Comprimir vídeo no navegador é pesado | Médio | Ver DT-11 |
| K5 | Um desenvolvedor só e muito escopo | Alto | Construir por fases, sem começar uma antes de fechar a anterior |
| K6 | Dados 3D pesados no celular | Médio | O modo só pop-up já existe (RF-70); o celular pode usá-lo por padrão |

## 7. Premissas

- O grupo joga com no máximo 8 pessoas por campanha e poucas campanhas ao mesmo tempo.
- Todos jogam do Brasil, perto da região de São Paulo.
- Os navegadores são atuais (RNF-18).
