# Dado Viciado — Requisitos Não Funcionais

> Última atualização: 15/12/2026

Como o sistema precisa se comportar, com metas que dá para testar. Valores marcados com *(sugestão)* foram propostos pelo Claude.

## Contexto de uso

Os números abaixo vêm de como o grupo joga hoje e servem de base para as metas das próximas seções.

| Item | Valor |
| --- | --- |
| Pessoas por sessão | Normalmente até 6, contando o mestre. Máximo de 8 |
| Duração de uma sessão | 4 a 5 horas |
| Aparelhos | PC, tablet e celular |
| Conexão | Há jogadores com internet instável, e é comum alguém fechar a aba sem querer |

## Desempenho e tempo real

| ID | Requisito | Meta |
| --- | --- | --- |
| RNF-01 | Capacidade por campanha | 8 pessoas conectadas ao mesmo tempo, sem perda de desempenho |
| RNF-02 | Sessões longas | 5 horas seguidas sem a mesa ficar lenta ou precisar recarregar |
| RNF-03 | Atraso do tempo real | Um token movido ou uma neblina revelada aparece para os outros em até 300 ms na maioria dos casos *(sugestão)* |
| RNF-04 | Rolagens | O resultado chega a todos em até 1 s *(sugestão)* |
| RNF-05 | Fluidez do mapa | 60 quadros por segundo no PC e pelo menos 30 no tablet e no celular, com 2 mapas e 30 tokens na tela *(sugestão)* |
| RNF-06 | Abrir a mesa | Até 5 s num 4G, sem contar mapas que ainda não estão em cache *(sugestão)* |
| RNF-07 | Animação dos dados | No máximo 3 s, para não atrasar o jogo *(sugestão)* |

O banco e o tempo real ficam hospedados na região de São Paulo, perto do grupo, para manter o atraso baixo. *(sugestão)*

## Confiabilidade e reconexão

Como há jogadores com internet instável e abas fechadas sem querer, o sistema trata queda de conexão como algo normal, não como erro.

| ID | Requisito | Meta |
| --- | --- | --- |
| RNF-08 | Reconexão automática | Ao voltar a conexão, o cliente reconecta sozinho e recebe o estado atual completo, sem perder nada do que aconteceu enquanto estava fora |
| RNF-09 | Voltar depois de fechar a aba | Ao reabrir, o usuário volta direto para a campanha e a sessão em que estava, com as preferências mantidas |
| RNF-10 | Fonte da verdade no banco | Todo estado da mesa (tokens, neblina, vida, desenhos, tracker) é salvo no banco. Nada importante vive só na memória de um navegador |
| RNF-11 | Ficha nunca perde edição | Salvamento automático em até 2 s depois de editar. Edições feitas sem conexão ficam guardadas no aparelho e são enviadas ao reconectar *(sugestão)* |
| RNF-12 | Indicador de conexão | O usuário vê quando está sem conexão. Ações de mesa ficam desabilitadas até voltar |
| RNF-13 | Presença | Todos veem quem está online. Quem fecha a aba aparece offline em até 30 s, e os tokens dele continuam no mapa *(sugestão)* |
| RNF-14 | Mestre caiu | Se o mestre cair, a sessão continua aberta e o modo de cena ativo continua valendo até ele voltar *(sugestão)* |

## Aparelhos e compatibilidade

| ID | Requisito | Meta |
| --- | --- | --- |
| RNF-15 | PC e tablet | Todas as funcionalidades, para mestre e jogadores |
| RNF-16 | Celular | Funcionalidades essenciais para o jogador (lista abaixo). O mestre usa PC ou tablet *(sugestão)* |
| RNF-17 | Toque | No tablet e no celular: pinça para zoom, arrastar para mover a câmera e os tokens |
| RNF-18 | Navegadores | Chrome, Edge, Firefox e Safari, nas duas versões mais recentes *(sugestão)* |
| RNF-19 | Futuro app | A aplicação pode ser instalada como app (PWA) desde o início, preparada para virar app de loja depois |

**O que o jogador faz no celular** *(sugestão)*

- Ver e editar a ficha completa, incluindo PV, PE e Sanidade.
- Rolar perícias, dano e rolagem livre, e ver o registro de rolagens.
- Ver o mapa e mover os próprios tokens.
- Ver documentos e retratos mostrados pelo mestre, e abrir a pasta de pistas.
- Ver o tracker de combate e o modo de cena ativo.

Fica fora do celular: desenhar, régua, bandeja de brincar e todas as ferramentas do mestre.

## Usabilidade

Estas metas transformam os anti-objetivos da visão (poluição visual e mestre perdido) em algo que dá para testar.

| ID | Requisito | Meta |
| --- | --- | --- |
| RNF-20 | Ações do mestre em até 2 cliques | Abrir a ficha de um token, trocar o modo de cena, mostrar um retrato, passar a vez no tracker, revelar neblina e abrir as notas do mapa: cada uma em no máximo 2 cliques |
| RNF-21 | Tela limpa | Painéis laterais abrem e fecham sob demanda. Durante a sessão, o mapa ocupa a maior parte da tela *(sugestão)* |
| RNF-22 | Tema | Escuro (roxo mais claro + preto) por padrão, com modo claro opcional |
| RNF-23 | Leitura | Contraste mínimo de 4,5:1 entre texto e fundo nos dois temas (nível AA) *(sugestão)* |
| RNF-24 | Idioma | Interface toda em português do Brasil |
| RNF-25 | Mensagens claras | Erros dizem o que aconteceu e o que fazer, sem código técnico na tela |

## Segurança e privacidade

Num RPG de investigação, um segredo vazado estraga a campanha. Por isso, o que é escondido precisa ser protegido no servidor, não só na tela.

| ID | Requisito | Meta |
| --- | --- | --- |
| RNF-26 | Login | Só pelo Discord. O sistema não guarda senha |
| RNF-27 | Regras de visibilidade no banco | Toda tabela tem regras de acesso (RLS) que aplicam as RNs de visibilidade. Um jogador que abra as ferramentas do navegador não consegue ler fichas alheias, criaturas, notas do mestre, documentos não mostrados ou rolagens privadas |
| RNF-28 | Teste de vazamento | Testes automatizados verificam que cada papel só recebe o que pode ver, incluindo os eventos de tempo real |
| RNF-29 | Neblina no servidor | Os jogadores não recebem tokens nem desenhos que estejam sob a neblina *(sugestão)* |
| RNF-30 | Dados justos | O resultado de toda rolagem é sorteado no servidor, com gerador aleatório seguro, e não no navegador de quem rola |
| RNF-31 | Uploads | Tipo e tamanho de arquivo são validados no servidor antes de aceitar |

## Arquivos e custos

| ID | Requisito | Meta |
| --- | --- | --- |
| RNF-32 | Compressão no envio | Imagens são convertidas para WebP antes de guardar. Vídeos (mapas animados) são aceitos em WebM ou MP4, como vieram, sem conversão (DT-11) |
| RNF-33 | Limite por arquivo | Imagem até 10 MB e vídeo (mapa animado) até 50 MB, já depois da compressão *(sugestão)* |
| RNF-34 | Cache no aparelho | Cada arquivo é baixado uma vez por aparelho. Nas sessões seguintes, vem do cache |
| RNF-35 | Custo zero | Tudo cabe nos planos gratuitos: Vercel Hobby, Supabase Free e Cloudflare R2 Free |
| RNF-36 | Alerta de limite | O administrador é avisado quando algum serviço passar de 80% do limite gratuito *(sugestão)* |
| RNF-37 | Pausa por inatividade | O plano gratuito do Supabase pausa o projeto depois de 1 semana sem uso. Deve haver uma forma simples de evitar ou desfazer a pausa antes de uma sessão *(sugestão)* |

## Manutenção e qualidade

Estas metas traduzem o princípio "nada pela metade" em critérios objetivos.

| ID | Requisito | Meta |
| --- | --- | --- |
| RNF-38 | Tipagem | TypeScript em modo estrito em todo o código. Dados que entram no sistema (formulários, JSON importado, eventos de tempo real) são validados com Zod |
| RNF-39 | Regras da ficha testadas | Todos os cálculos do módulo de Ordem Paranormal têm testes unitários: atributos, PV, PE, Sanidade por NEX, bônus e rolagens |
| RNF-40 | Fluxos críticos testados | Testes de ponta a ponta para: entrar pelo convite, criar ficha, rolar com cada tipo de visibilidade, revelar neblina e trocar o modo de cena |
| RNF-41 | Sistemas em módulos | Um sistema de RPG novo entra como um módulo novo, sem alterar o núcleo da mesa |
| RNF-42 | Formato de exportação versionado | O JSON exportado tem um número de versão. Versões antigas continuam importando depois de mudanças no formato |
| RNF-43 | Documentação | Cada fase só fecha com os documentos de `Docs/` atualizados |
| RNF-44 | Licença | O repositório traz o texto da licença de Ordem Paranormal e os créditos, e nenhum conteúdo de Identidade do Produto (RN-08) |
