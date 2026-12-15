# Dado Viciado — Requisitos Funcionais

> Última atualização: 15/12/2026

## Como ler

Cada requisito tem um ID fixo (RF-01, RF-02…), a fase em que entra, uma história no formato "como… quero…" e os **critérios de aceite**. O requisito só está pronto quando todos os critérios passam.

- Itens marcados com *(sugestão)* foram propostos pelo Claude e ainda podem mudar.
- Regras que valem para várias telas ficam no documento de Regras de Negócio e são citadas aqui pelo ID (RN-01, RN-02…).
- O conteúdo da ficha (atributos, cálculos, bônus) é da Fase 2. Aqui a ficha aparece só como um item da biblioteca.

## Fase 1 · Conta e perfil

**RF-01 · Entrar com o Discord**

Como usuário, quero entrar com a minha conta do Discord, para não precisar criar senha.

- A tela inicial tem um botão "Entrar com Discord".
- Na primeira entrada, a conta é criada automaticamente com o nome e o avatar do Discord.
- Ao reabrir o site, o usuário continua conectado.
- O usuário pode sair da conta.

**RF-02 · Editar perfil** *(sugestão)*

Como usuário, quero mudar meu nome de exibição e meu avatar, para aparecer do jeito que eu quiser na mesa.

- O nome e o avatar começam iguais aos do Discord.
- A mudança aparece em todas as campanhas de que o usuário participa.
- O avatar enviado segue os limites de arquivo (ver RNF).

## Fase 1 · Campanhas

**RF-03 · Criar campanha**

Como mestre, quero criar uma campanha escolhendo o sistema, para começar a preparar o jogo.

- Campos: nome (obrigatório), sistema (obrigatório, por enquanto só Ordem Paranormal) e descrição (opcional).
- Imagem de capa opcional. *(sugestão)*
- Quem cria a campanha é o mestre dela (RN-01).

**RF-04 · Ver minhas campanhas**

Como usuário, quero ver todas as campanhas de que participo, para entrar rapidamente na certa.

- A lista separa "Mestrando" de "Jogando".
- Campanhas arquivadas ficam numa seção à parte.
- Cada campanha mostra nome, sistema e capa.

**RF-05 · Editar campanha**

Como mestre, quero editar o nome, a descrição e a capa da campanha.

- Só o mestre edita.
- O sistema não pode ser trocado depois de criada a campanha, porque as fichas pertencem a um sistema (RN-02). *(sugestão)*

**RF-06 · Arquivar e desarquivar campanha**

Como mestre, quero arquivar uma campanha encerrada, para tirá-la da lista principal sem perdê-la.

- A campanha arquivada fica só para leitura.
- O mestre pode desarquivar a qualquer momento.

**RF-07 · Excluir campanha**

Como mestre, quero excluir uma campanha de vez.

- Só o mestre pode excluir.
- O sistema pede confirmação, digitando o nome da campanha. *(sugestão)*
- As fichas dos jogadores são desvinculadas e continuam nas bibliotecas deles (RN-06).
- As criaturas do mestre continuam na biblioteca dele.

## Fase 1 · Convites e participantes

**RF-08 · Gerar link de convite**

Como mestre, quero um link de convite para mandar no Discord, para meus amigos entrarem na campanha.

- Cada campanha tem um link de convite, sem data de validade.
- O mestre pode gerar um link novo. O antigo para de funcionar na hora.

**RF-09 · Entrar na campanha pelo convite**

Como jogador, quero clicar no link e entrar na campanha.

- Quem não está conectado entra com o Discord primeiro e depois cai na campanha.
- Quem entra pelo link vira jogador da campanha.
- Se a pessoa já participa, o link só abre a campanha.
- Depois de entrar, o jogador é levado a escolher ou criar uma ficha (RF-20 e RF-21).

**RF-10 · Ver participantes**

Como participante, quero ver quem está na campanha.

- A lista mostra nome, avatar e papel (mestre ou jogador) de cada um.

**RF-11 · Sair da campanha**

Como jogador, quero sair de uma campanha.

- O sistema pede confirmação.
- As fichas do jogador são desvinculadas e continuam na biblioteca dele (RN-06).

**RF-12 · Remover jogador**

Como mestre, quero remover um jogador da campanha.

- Só o mestre pode remover.
- O efeito é o mesmo de o jogador sair (RF-11).
- O jogador removido pode voltar se receber um link de convite válido. *(sugestão)*

## Fase 1 · Biblioteca

**RF-13 · Ver minha biblioteca por sistema**

Como usuário, quero ver tudo o que criei, separado por sistema, para achar rápido o que preciso.

- A biblioteca é pessoal: cada usuário vê só os próprios itens (RN-03).
- Os itens são separados por sistema e por tipo (ficha de personagem, ficha de criatura).
- Cada item mostra o nome e, se estiver vinculado, a campanha em que está.
- Busca por nome. *(sugestão)*

**RF-14 · Criar, duplicar e excluir itens**

Como usuário, quero criar, duplicar e excluir fichas na minha biblioteca.

- Ao criar, escolhe-se o sistema e o tipo. O conteúdo da ficha é da Fase 2.
- Duplicar cria uma cópia independente, com "(cópia)" no nome.
- Excluir pede confirmação. Se o item estiver vinculado a uma campanha, o aviso diz qual, e o item é desvinculado antes de ser apagado.

**RF-15 · Usar criaturas padrão**

Como mestre, quero acessar as criaturas padrão do sistema sem precisar cadastrá-las.

- As criaturas padrão aparecem para todos os usuários, numa seção própria da biblioteca.
- Ninguém edita a criatura padrão direto. Para mudar algo, o usuário duplica para a própria biblioteca. *(sugestão)*
- Criaturas oficiais ficam só no banco de dados, nunca no repositório (RN-08).

**RF-16 · Marcar criatura como padrão**

Como administrador, quero transformar uma criatura da minha biblioteca em criatura padrão, para o grupo todo usar.

- Só o administrador (Felipe) tem essa opção (RN-09).
- A criatura passa a aparecer como padrão para todos.
- O administrador pode desmarcar.

**RF-17 · Compartilhar item com outro usuário**

Como usuário, quero mandar uma ficha ou criatura para um amigo dentro do sistema.

- Vale para fichas de personagem e fichas de criatura.
- Escolho o item e o amigo, entre os usuários cadastrados.
- O amigo recebe uma cópia independente na biblioteca dele. O original continua meu, e o que um muda não afeta o outro (RN-13).
- O amigo é avisado de que recebeu um item. *(sugestão)*

**RF-18 · Exportar item em JSON**

Como usuário, quero baixar uma ficha ou criatura num arquivo, para guardar ou mandar por fora do sistema.

- O arquivo é um JSON que contém o sistema, o tipo, a versão do formato e os dados do item.

**RF-19 · Importar item de JSON**

Como usuário, quero importar um arquivo exportado, para ter o item na minha biblioteca.

- O arquivo é validado antes de entrar.
- Se estiver inválido, aparece uma mensagem clara dizendo o que está errado, e nada é importado.
- O item importado entra como item novo na biblioteca.

## Fase 1 · Fichas e criaturas na campanha

**RF-20 · Vincular ficha à campanha**

Como jogador, quero escolher uma ficha da minha biblioteca para usar na campanha.

- Só aparecem fichas de personagem do mesmo sistema da campanha (RN-02).
- Uma ficha só pode estar em uma campanha por vez (RN-04). Fichas já vinculadas aparecem indisponíveis, com o nome da campanha em que estão.
- O jogador pode vincular mais de uma ficha na mesma campanha (RN-05).
- A ficha vinculada é a mesma da biblioteca, não uma cópia: o que muda em um lugar muda no outro.

**RF-21 · Criar ficha direto na campanha**

Como jogador, quero criar uma ficha nova já dentro da campanha.

- A ficha é criada na biblioteca do jogador e vinculada à campanha na mesma hora.

**RF-22 · Desvincular ficha da campanha**

Como jogador ou mestre, quero tirar uma ficha da campanha, por exemplo quando a ficha errada foi vinculada.

- O dono da ficha e o mestre podem desvincular.
- Desvincular nunca apaga a ficha: ela continua na biblioteca do dono (RN-06).

**RF-23 · Ver fichas da campanha**

Como mestre, quero ver todas as fichas que os jogadores trouxeram para a campanha.

- O mestre vê e acompanha as fichas vinculadas (RN-07).
- Cada jogador vê só as próprias fichas.

**RF-24 · Adicionar criaturas à campanha**

Como mestre, quero escolher quais criaturas, da minha biblioteca ou das padrão, entram na campanha, para que só elas apareçam na hora de jogar.

- Só aparecem criaturas do mesmo sistema da campanha.
- O mestre pode adicionar e remover criaturas a qualquer momento.
- Só o mestre vê as criaturas da campanha (RN-07).
- A mesma criatura pode estar em várias campanhas ao mesmo tempo (RN-11). Cada vez que entra no mapa, vira uma instância com vida própria (RN-12, detalhado na Fase 3).

## Fase 2 · Criação de ficha

A criação segue o modelo do C.R.I.S.: um assistente em 4 passos (Atributos → Origem → Classe → Toques finais). As regras de criação orientam, mas não bloqueiam (RN-14).

**RF-25 · Assistente de criação**

Como jogador, quero criar meu personagem passo a passo, para não esquecer nada.

- Os 4 passos aparecem numa barra no topo, com o passo atual destacado.
- Dá para voltar a um passo anterior sem perder o que já foi preenchido.
- A ficha é salva automaticamente a cada alteração. O jogador pode sair no meio e continuar depois.

**RF-26 · Passo 1: Atributos**

- Os 5 atributos (AGI, FOR, INT, PRE, VIG) começam em 1, com 4 pontos para distribuir.
- Baixar um atributo para 0 dá 1 ponto extra. O máximo inicial é 3.
- A tela mostra quantos pontos ainda sobram.
- Se o jogador passar de algum limite, aparece um aviso com confirmação (RN-14).

**RF-27 · Passo 2: Origem**

- As origens aparecem numa lista com busca, separadas por fonte: catálogo padrão e homebrews ativos na campanha.
- Cada origem abre para mostrar a descrição, as perícias treinadas e o poder.
- Ao escolher, as 2 perícias treinadas e o poder da origem são aplicados automaticamente.

**RF-28 · Passo 3: Classe**

- As opções são Combatente, Especialista, Ocultista ou começar como Mundano.
- Cada classe mostra PV, PE e Sanidade iniciais e por NEX, perícias, proficiências, a tabela de habilidades por NEX e as trilhas.
- Ao escolher, o sistema aplica os valores iniciais, as perícias concedidas, as proficiências e as habilidades de NEX 5%.
- As perícias à escolha do jogador podem ser marcadas depois, na ficha.

**RF-29 · Passo 4: Toques finais**

- Campos: nome do personagem, nome do jogador, aparência, personalidade, histórico e objetivo.
- O botão "Finalizar" salva a ficha na biblioteca. Se a criação começou dentro de uma campanha, a ficha também é vinculada a ela (RF-21).

## Fase 2 · Ficha

A ficha também segue o layout do C.R.I.S.: uma coluna fixa com os dados principais, a tabela de perícias e abas ao lado. A aba Combate do C.R.I.S. não entra.

**RF-30 · Cabeçalho e atributos**

- Retrato, nome do personagem, nome do jogador, origem e classe.
- Os 5 atributos ficam visíveis e editáveis.

**RF-31 · Vida, Sanidade e Esforço**

Como jogador, quero ajustar meus PV, SAN e PE rapidamente durante a sessão.

- Cada recurso aparece como uma barra com o valor atual e o máximo.
- Os botões ‹ › mudam 1 ponto e os botões « » mudam 5 pontos. *(sugestão para os valores)*
- Também dá para digitar o valor direto.
- PV em 0 não muda mais nada na ficha (RN-10).

**RF-32 · Valores calculados e lista de bônus**

Como jogador, quero ver de onde vem cada número da minha ficha.

- PV máximo, PE máximo, SAN máxima, Defesa, PE por turno, deslocamento, esquiva e bloqueio são calculados pelas regras do sistema (RN-15).
- Cada valor tem uma lista de bônus com dois tipos de entrada:
  - **de item:** aparece sozinha quando um item com efeito está marcado "em uso" (RN-16);
  - **manual:** o jogador adiciona com uma descrição, por exemplo "+3 · Bênção". Pode ser positiva ou negativa e pode ser desativada sem ser apagada. *(sugestão)*
- Ao abrir um valor, a ficha mostra a conta: base + cada bônus = total.

**RF-33 · Perícias**

- Tabela com as perícias do sistema: atributo, treino, "outros" (lista de bônus) e total.
- Marcações de "somente treinada" e "penalidade de carga".
- Cada perícia tem um botão de rolagem (RF-42).

**RF-34 · Subir de NEX**

Como jogador, quero subir o NEX do meu personagem sem refazer as contas.

- Ao mudar o NEX, o sistema recalcula PV, PE e Sanidade máximos sozinho, e os valores atuais sobem na mesma quantidade (12/20 com o máximo indo para 25 vira 17/25).
- O resto (atributos, perícias, poderes, trilha) fica com o jogador. A ficha mostra o que ainda falta escolher naquele NEX, como "1 aumento de atributo disponível".
- Se o jogador passar do que tem direito, aparece um aviso com confirmação, sem bloquear (RN-14).

**RF-35 · Permitir edição pelo mestre**

Como jogador, quero decidir se o mestre pode mexer na minha ficha.

- Cada ficha tem a opção "Permitir que o mestre edite", que começa desligada (RN-19).
- Desligada, o mestre só vê a ficha. Ligada, o mestre edita tudo: valores, bônus e inventário.
- O que o mestre muda fica marcado, por exemplo "+3 · Bênção · adicionado pelo mestre".

## Fase 2 · Abas da ficha

As abas de Habilidades, Rituais e Inventário funcionam do mesmo jeito: **Adicionar** puxa do catálogo (padrão ou homebrew ativo na campanha), e **Novo** cria do zero.

**RF-36 · Adicionar do catálogo**

- A lista tem busca e mostra a fonte de cada item (padrão ou nome do homebrew).
- O item escolhido é copiado para a ficha (RN-17). O jogador pode alterá-lo, e a mudança vale só para aquela ficha.

**RF-37 · Criar novo na ficha**

- O botão "Nova habilidade", "Novo ritual" ou "Novo item" abre um formulário.
- Ao salvar, o jogador escolhe: **só nesta ficha** ou **também no meu catálogo de homebrew**.

**RF-38 · Aba Habilidades**

- Lista de habilidades e poderes da ficha, com filtro por nome.
- Cada uma abre para mostrar a descrição.

**RF-39 · Aba Rituais**

- Campos do ritual: nome, elemento, círculo, execução, alcance, área, alvo, duração, efeito, resistência, dados (normal, discente e verdadeiro), imagem e descrição.
- Os dados do ritual podem ser rolados com um clique.

**RF-40 · Aba Inventário**

- Tipos de item: arma, munição, proteção, geral e item amaldiçoado.
- Cada item pode ter efeitos (ex.: "+5 PV máximo", "+2 Defesa") que entram na lista de bônus enquanto ele estiver marcado "em uso" (RN-16).
- A marcação "em uso" é livre: o sistema não limita quantos itens ou de que tipo.
- Controles do C.R.I.S.: patente, pontos de prestígio, limite de itens por categoria, limite de crédito e carga máxima. Passar de um limite gera aviso, sem bloquear (RN-14).
- Clicar numa arma rola **só o dano** dela (RF-43).

**RF-41 · Aba Descrição**

- Campos de texto livre: anotações, aparência, personalidade, histórico e objetivo.

## Fase 2 · Rolagens

Na Fase 2 as rolagens aparecem em texto, num registro. Na Fase 4 os dados físicos passam a fazer a exibição, mas as regras abaixo continuam valendo.

**RF-42 · Rolar perícia**

Como jogador, quero clicar numa perícia e rolar o teste com tudo já somado.

- O teste segue a regra do sistema. Em Ordem Paranormal: rola-se uma quantidade de d20 igual ao atributo e fica o maior. Com atributo 0, rolam-se 2d20 e fica o menor.
- O bônus da perícia (treino + outros) é somado ao resultado.
- O resultado mostra cada dado, qual foi usado, o bônus e o total.

**RF-43 · Rolar dano de arma**

- Clicar numa arma do inventário rola só o dano cadastrado nela, com os bônus de dano.
- O teste de ataque é feito à parte, pela perícia (Luta ou Pontaria).

**RF-44 · Rolagem livre por texto**

Como jogador ou mestre, quero digitar uma rolagem, como nos bots do Discord.

- Um campo aceita a notação de dados, por exemplo `3d20`, e rola.
- O resultado mostra o valor de cada dado e o total.
- Aceita somas e modificadores, como `2d6+3` e `1d8+1d6`. *(sugestão)*
- Aceita "pegar o maior/menor", como `3d20kh1` (maior de 3d20), que é como Ordem rola os testes. *(sugestão)*
- Notação inválida mostra uma mensagem explicando o formato.

**RF-45 · Escolher quem vê a rolagem**

Como jogador ou mestre, quero decidir quem vê o resultado de cada rolagem (RN-20).

| Quem rola | Opções | Quem vê |
| --- | --- | --- |
| Jogador | Pública | Todos |
| Jogador | Só para o mestre | O jogador e o mestre |
| Mestre | Pública | Todos |
| Mestre | Privada | Só o mestre |
| Mestre | Para um jogador | O mestre e o jogador escolhido |

- Quem rola escolhe a opção na hora. O padrão é pública. *(sugestão)*

**RF-46 · Registro de rolagens**

- Cada campanha tem um registro com as rolagens, da mais recente para a mais antiga.
- Cada linha mostra quem rolou, o que rolou (perícia, dano, ritual ou rolagem livre), cada dado e o total.
- Cada pessoa só vê as rolagens que pode ver (RN-20).
- As rolagens aparecem para todos em tempo real.

## Fase 2 · Criaturas, homebrew e catálogo padrão

**RF-47 · Ficha de criatura**

Como mestre, quero montar a ficha de uma criatura livremente e rolar os ataques dela com um clique.

- Campos: nome, imagem, vida, defesa, resistências, presença perturbadora, ataques e observações.
- Cada ataque tem nome, teste e dano, e rola com um clique, como a ficha do jogador.
- O mestre pode adicionar campos extras livres, já que cada criatura é única. *(sugestão)*
- Não há regras de criação: nenhum valor é calculado.

**RF-48 · Meu catálogo de homebrew**

Como usuário (jogador ou mestre), quero ter o meu próprio catálogo de homebrew.

- O catálogo tem um nome e abas: Rituais, Itens, Habilidades e poderes, e Criaturas.
- Os itens podem ser criados direto no catálogo ou vindos de uma ficha (RF-37).
- Homebrew cria só conteúdo, nunca regras como classe, origem ou trilha (RN-18).
- O catálogo pode ser compartilhado como cópia (RN-13) e exportado em JSON (RF-18).

**RF-49 · Ativar homebrew na campanha**

Como mestre, quero escolher quais homebrews valem na minha campanha.

- O mestre ativa o próprio homebrew e os homebrews dos jogadores daquela campanha.
- Só os homebrews ativos aparecem no "Adicionar" das fichas da campanha (RF-36) e no passo de Origem (RF-27).

**RF-50 · Catálogo padrão**

Como administrador, quero manter o catálogo oficial que todos usam.

- Contém rituais, itens, habilidades, poderes e criaturas oficiais.
- Só o administrador cadastra, edita e remove (RN-09).
- O administrador pode importar o catálogo em lote por JSON.
- O conteúdo oficial fica só no banco de dados, nunca no repositório (RN-08).
- Classes, origens e trilhas são regras e fazem parte do módulo do sistema (RN-08).

## Fase 3 · Sessões, mapas e visão

Cada campanha tem várias sessões. Cada sessão é um espaço próprio, onde o mestre coloca vários mapas lado a lado, e tudo fica salvo como estava (RN-21).

**RF-51 · Criar sessão**

Como mestre, quero criar uma sessão para cada encontro do grupo.

- A sessão tem um nome, como "Sessão 2 · Casa Y".
- Pode ser criada em branco ou duplicando outra sessão, para reaproveitar mapas. *(sugestão)*

**RF-52 · Abrir e fechar sessões para os jogadores**

Como mestre, quero decidir quais sessões os jogadores podem ver.

- Cada sessão tem a opção "aberta para os jogadores", que o mestre liga e desliga.
- Os jogadores veem todas as sessões abertas e navegam entre elas. Isso permite dividir o grupo, um jogador em cada sessão.
- Sessões fechadas só o mestre vê (RN-22).

**RF-53 · Preparar sessões em silêncio**

- O mestre pode abrir qualquer sessão, aberta ou fechada, sem levar os jogadores junto.
- Assim ele prepara a próxima sessão enquanto o grupo joga a atual.

**RF-54 · Estado salvo da sessão**

- Mapas, tokens, neblina, desenhos e vida das criaturas ficam salvos na sessão.
- Ao reabrir uma sessão antiga, tudo está como estava.

**RF-55 · Adicionar e ajustar mapas**

Como mestre, quero montar o espaço da sessão com os mapas daquele dia.

- O mapa pode ser uma imagem ou um vídeo (mapa animado). O vídeo toca em loop e sem som.
- O mestre move, redimensiona, gira e trava cada mapa.
- Vários mapas ficam no mesmo espaço, lado a lado, como o andar de cima e o de baixo de uma casa.
- Só o mestre adiciona, ajusta e remove mapas.

**RF-56 · Grid**

- Grid quadrado, com o tamanho ajustável por mapa para alinhar com o desenho do mapa.
- Os tokens encaixam no grid. Dá para desligar o encaixe. *(sugestão)*
- Cada quadrado vale 1,5 m, a medida de Ordem Paranormal.

**RF-57 · Navegar livremente**

- O jogador arrasta e dá zoom pelo espaço da sessão por conta própria.
- Ele só enxerga as áreas sem neblina (RN-23).

**RF-58 · Acompanhar o mestre**

Como jogador, quero seguir a câmera do mestre quando ele estiver narrando.

- O jogador liga e desliga o "acompanhar o mestre" quando quiser.
- Enquanto acompanha, a câmera dele segue a do mestre, e ele não move nenhum token (RN-24).

**RF-59 · Câmera forçada pelo modo foco**

- No modo foco, o mestre obriga todos os jogadores a ver o que ele está vendo, e eles não movem tokens (RN-24).
- O que mais entra no modo foco é configurado pelo mestre (Fase 5).

**RF-60 · A câmera do mestre não vaza nada**

- Quando um jogador vê pela câmera do mestre, por vontade própria ou no modo foco, ele vê só o que poderia ver sozinho: nada sob a neblina, nenhuma ficha, nenhuma vida que não seja a dele (RN-25).

## Fase 3 · Neblina, tokens e ferramentas

**RF-61 · Neblina**

Como mestre, quero esconder e revelar partes do espaço, para os jogadores verem só o que já descobriram.

- Só o mestre coloca e tira neblina, à mão. Não há revelação automática.
- Ferramentas: retângulo, pincel livre e polígono, cada uma para revelar ou esconder. *(sugestão)*
- Atalhos "esconder tudo" e "revelar o mapa inteiro". *(sugestão)*
- A neblina é única para a sessão: o que o mestre revela, todos os jogadores veem (RN-23).
- Tudo que fica sob a neblina some para os jogadores: mapa, tokens e desenhos.
- O mestre vê a neblina semitransparente, para enxergar o mapa por baixo. *(sugestão)*

**RF-62 · Tokens de jogador**

- O token nasce da ficha, com o retrato e o nome do personagem.
- O mestre e o dono da ficha podem colocar o token no mapa.
- O mesmo personagem pode ter vários tokens na sessão, por exemplo um em cada mapa.
- Todos os tokens do mesmo personagem usam a vida da ficha: o que muda em um vale para todos (RN-28).

**RF-63 · Tokens de criatura**

- O mestre coloca no mapa as criaturas adicionadas à campanha (RF-24).
- Cada token de criatura é uma instância com vida própria (RN-12).
- Colocar e apagar tokens não aparece para os jogadores enquanto acontece. Eles só veem o resultado, se estiver numa área revelada.

**RF-64 · Permissões de token** (RN-26)

| Ação | Mestre | Dono da ficha | Outros jogadores |
| --- | --- | --- | --- |
| Colocar token de jogador | Sim | Sim, os dele | Não |
| Mover token de jogador | Sim | Sim | Não *(sugestão)* |
| Apagar token de jogador | Sim | Sim, os dele | Não |
| Colocar e apagar criatura | Sim | Não | Não |
| Mover criatura | Sim | Sim | Sim |

- Ninguém move tokens enquanto acompanha o mestre ou no modo foco (RN-24).

**RF-65 · O que aparece sobre o token** (RN-27)

| Informação | Mestre | Jogador |
| --- | --- | --- |
| Nome | De todos | De todos |
| Vida em número ("12/30") | De todos | Só a do próprio personagem |

- O mestre e o jogador podem ocultar os números que veem, com um clique, para limpar a tela.
- Os atributos da ficha só o dono e o mestre veem (RN-07).

**RF-66 · Régua**

- Mede distâncias em quadrados e em metros.
- Todos veem a medição enquanto alguém está medindo. *(sugestão)*

**RF-67 · Desenho**

- Todos podem desenhar no mapa.
- O desenho fica salvo na sessão até ser apagado.
- Cada um apaga os próprios desenhos, e o mestre apaga qualquer um. *(sugestão)*
- Desenhos sob a neblina ficam escondidos dos jogadores.

**RF-68 · Tudo em tempo real**

- Mover token, mudar neblina, desenhar e adicionar mapa aparecem para todos que podem ver, em tempo real.

**Fora da mesa:** token oculto não é necessário. Para uma surpresa, o mestre simplesmente coloca o token na hora.

## Fase 4 · Dados

Os dados existem em dois lugares: as **rolagens de verdade**, que todos veem, e a **bandeja de brincar**, que é só de quem a usa. O resultado de qualquer rolagem é sorteado antes da animação, e a física só mostra esse resultado (RN-29).

**RF-69 · Animação da rolagem**

Como jogador, quero ver meus dados sendo jogados em cima da mesa, como na mesa física.

- Os dados são jogados por cima da mesa, rolam e param, mostrando o resultado junto com um pop-up.
- Depois de alguns segundos, os dados somem. O resultado fica no registro de rolagens (RF-46).
- A animação aparece só para quem pode ver aquela rolagem (RN-20).
- Vale para todas as rolagens: perícia, dano, ritual, ataque de criatura e rolagem livre.

**RF-70 · Modo só pop-up**

- Cada usuário pode desligar a animação e ver só o pop-up com o resultado.

**RF-71 · Mestre define o modo de exibição**

- O mestre pode obrigar todos a usar a animação ou só o pop-up. A escolha do mestre vale sobre a preferência de cada um (RN-33).

**RF-72 · Bandeja de dados para brincar**

Como jogador, quero ter meus dados parados num canto para ficar mexendo, como faço na mesa.

- Cada usuário tem uma bandeja na própria tela com os dados dele.
- Dá para pegar, girar e jogar os dados da bandeja à vontade.
- Só o próprio usuário vê a bandeja. Nada dela é transmitido aos outros, e jogar os dados da bandeja não gera rolagem no registro (RN-30).

**RF-73 · Aparência dos dados**

- Cada usuário escolhe a aparência dos seus dados entre opções prontas: cor do dado, cor dos números e material (fosco, metálico, translúcido, pedra...).
- A escolha fica salva no perfil e vale em todas as campanhas.
- Os outros veem os seus dados com a sua aparência quando você rola.
- Enviar imagem própria como textura fica fora por enquanto.

**RF-74 · Tipos de dado**

- d4, d6, d8, d10, d12 e d20. *(sugestão: d100 também, para a rolagem livre)*

**RF-75 · Emprestar o dado do mestre**

Como mestre, quero passar o meu dado para um jogador numa rolagem importante, como faço na mesa física.

1. O mestre coloca o dado dele em cima do mapa e pode escolher para qual jogador ele é, ou deixar para quem pegar primeiro.
2. O jogador clica no dado, e o dado vai para a mão dele, com destaque para todos verem.
3. A próxima rolagem do jogador usa o dado do mestre, com a aparência do mestre.
4. Depois da rolagem, o dado volta para o mestre.

- O empréstimo é só o gesto: não muda nada no resultado (RN-31).

**RF-76 · Dado marcador**

Como mestre, quero deixar um dado na mesa mostrando um número, para marcar o tempo de uma investigação.

- O mestre coloca um dado na mesa (por exemplo, um d8) e escolhe a face que fica para cima.
- Só o mestre muda o número e tira o dado. Ninguém mais interage com ele (RN-32).
- Todos veem o dado marcador, com o número atual.
- O sistema não faz nada sozinho com esse número: o significado é do mestre.
- Pode haver mais de um dado marcador na mesa. *(sugestão)*

## Fase 5 · Controle do mestre (modos de cena)

O "modo foco" virou um sistema de **modos de cena**: o mestre monta alguns modos e, durante a sessão, troca entre eles com um clique.

**RF-77 · Regras de um modo**

Como mestre, quero definir o que os jogadores podem fazer em cada momento da sessão.

Cada modo é uma lista de regras:

| Regra | Opções |
| --- | --- |
| Câmera | Livre / presa na do mestre |
| Mover tokens | Sim / não |
| Abrir ficha | Sim / não |
| Bandeja de brincar | Sim / não |
| Rolagens permitidas | Nenhuma / só perícia / todas |
| Exibição das rolagens | Escolha de cada jogador / só animação / só pop-up |

- Com a câmera presa, os jogadores nunca movem tokens, seja qual for a regra de tokens (RN-24).

**RF-78 · Modos prontos e personalizados**

- Já vêm prontos: **Livre** (sem restrição), **Narração**, **Investigação** e **Combate**.
- O mestre edita os modos prontos e cria, renomeia e exclui os próprios.
- Os modos ficam salvos no perfil do mestre e valem em todas as campanhas dele. *(sugestão)*

**RF-79 · Trocar de modo**

- O mestre troca o modo ativo com um clique, durante a sessão.
- O modo vale para todos os jogadores da campanha ao mesmo tempo (RN-34).
- O mestre nunca é afetado pelo modo.
- Todos veem qual modo está ativo, num indicador discreto.

**RF-80 · O que está bloqueado aparece desabilitado**

- O que o modo bloqueia continua na tela, mas desabilitado, com o motivo ao passar o mouse, por exemplo "Bloqueado no modo Narração". *(sugestão)*
- Assim o jogador entende o que está acontecendo, sem procurar botões que sumiram.

## Fase 6 · Narrativa

**RF-81 · Caderno do mestre**

Como mestre, quero ter minhas anotações à mão durante a sessão, organizadas do jeito que eu já trabalho.

- O caderno abre num painel lateral, sem tirar o mestre do mapa.
- As notas são organizadas **por sessão** e, dentro dela, **por mapa**.
- Ao clicar num mapa, as notas dele abrem no painel. *(sugestão)*
- Um espaço de notas gerais da campanha, para o que não pertence a nenhuma sessão. *(sugestão)*
- Só o mestre vê o caderno (RN-39).

**RF-82 · NPCs**

Como mestre, quero consultar rapidamente como cada NPC fala e age, para atuar na hora.

- Campos: nome, retrato e uma descrição livre de como ele fala e age.
- O NPC é só para narrar e não tem ficha de combate. Se ele for lutar, o mestre cria uma criatura separada (RN-36).
- Os NPCs ficam na biblioteca pessoal do mestre, numa aba própria, e podem ser reusados em outras campanhas (RN-41).
- O mestre escolhe quais NPCs entram em cada campanha. Na hora de jogar, a lista mostra só esses, com busca.
- Só o mestre vê os NPCs (RN-39).

**RF-83 · Token de NPC**

- O mestre pode colocar um NPC no mapa como token.
- Para os jogadores, o token de NPC é idêntico ao de criatura: os dois mostram só o nome (RN-37).

**RF-84 · Nome exibido no token** *(sugestão)*

- O mestre pode mudar o nome que aparece em cima de um token específico, por exemplo "Homem encapuzado" em vez de "Cultista de Sangue".
- O nome de verdade continua na ficha. O mestre pode revelar quando quiser.

**RF-85 · Mostrar o retrato do NPC**

Como mestre, quero mostrar o rosto do NPC enquanto narro, para os jogadores saberem com quem estão falando.

- O mestre abre o retrato do NPC na tela e escolhe quem vê: todos os jogadores ou só alguns (RN-42).
- O retrato fica aberto até o mestre fechar.
- Só uma coisa fica na tela por vez: abrir um retrato fecha o que estava sendo mostrado antes (RN-42).

**RF-86 · Criar documentos**

- O mestre cria documentos dentro da mesa: cartas, textos e enigmas, ou anexa imagens.
- Os documentos ficam na campanha toda, não numa sessão. A lista só o mestre vê até mostrar ou entregar.

**RF-87 · Mostrar documento**

- O mestre mostra um documento na tela, por exemplo algo escrito numa parede, e escolhe quem vê: todos os jogadores ou só alguns (RN-42).
- Só uma coisa fica na tela por vez: mostrar um documento fecha o que estava sendo mostrado antes (RN-42).
- Quando o mestre fecha, ninguém vê mais (RN-38).

**RF-88 · Entregar documento**

- O mestre entrega um documento a um jogador, por exemplo uma carta ou um item.
- O documento fica na **pasta de pistas** do jogador, para reler quando quiser (RN-38).
- O mestre pode recolher um documento da pasta de um jogador, por exemplo se a carta foi roubada ou destruída na história (RN-43).

**RF-89 · Compartilhar da pasta de pistas**

- O jogador pode mostrar um documento da pasta dele aos outros jogadores, como na mesa física.

**RF-90 · Tracker de combate**

Como mestre, quero ver e controlar de quem é a vez no combate, sem tirar a autonomia dos jogadores.

- Os jogadores rolam a iniciativa, e o mestre monta a ordem com os tokens de jogadores, criaturas e NPCs.
- Todos veem a ordem completa, com o nome e a imagem de cada um.
- Só o mestre controla o tracker (RN-40): passa a vez, reordena durante as rodadas e escolhe de quem é a vez clicando na imagem.
- O tracker mostra o número da rodada. *(sugestão)*
- O token da vez fica destacado no mapa. *(sugestão)*
- Os jogadores continuam atualizando os próprios PV, PE e Sanidade, e o mestre atualiza as criaturas.

## Regras de negócio levantadas

Estas regras vão para o documento de Regras de Negócio. Aqui ficam só listadas, para os RFs poderem citá-las.

| ID | Regra |
| --- | --- |
| RN-01 | O papel é por campanha: quem cria a campanha é o mestre, quem entra pelo convite é jogador. A mesma pessoa pode ser mestre numa campanha e jogadora em outra. |
| RN-02 | Toda ficha pertence a um sistema e só entra em campanhas desse sistema. O sistema de uma campanha não muda depois de criada. *(sugestão)* |
| RN-03 | A biblioteca é pessoal. A exceção são as criaturas padrão, que todos veem. |
| RN-04 | Uma ficha de personagem fica em uma campanha por vez. Para usar o mesmo personagem em outra, o jogador duplica a ficha. |
| RN-05 | Um jogador pode ter várias fichas na mesma campanha. |
| RN-06 | Desvincular ficha, sair da campanha, ser removido ou excluir a campanha nunca apaga uma ficha. Ela volta a ficar livre na biblioteca do dono. |
| RN-07 | Visibilidade: o jogador vê só as próprias fichas; o mestre vê as fichas vinculadas à campanha; as criaturas só o mestre vê. A regra é aplicada no banco de dados (RLS), não só na tela. |
| RN-08 | As regras de Ordem Paranormal (mecânicas abertas pela licença do livro) vão para o repositório, com o texto da licença e os créditos. Criaturas oficiais e demais itens de Identidade do Produto ficam só no banco de dados. |
| RN-09 | Existe um papel de administrador, exclusivo do Felipe. Só ele pode marcar e desmarcar criaturas como padrão e manter o catálogo padrão. |
| RN-10 | Não existe estado "morto": um personagem com PV 0 continua igual, vinculado e editável. |
| RN-11 | A ficha de criatura é um modelo: a mesma criatura pode estar em várias campanhas ao mesmo tempo. A regra "uma campanha por vez" (RN-04) vale só para fichas de personagem. |
| RN-12 | Cada token de criatura colocado no mapa é uma instância com vida própria, mostrada em cima do token. Mudar a vida de uma instância não altera o modelo nem as outras instâncias. A instância fica salva no banco de dados junto com a sessão enquanto o token existir, e é apagada junto com o token. |
| RN-13 | Compartilhar uma ficha (de personagem ou de criatura) ou um homebrew sempre gera uma cópia independente na biblioteca de quem recebe. O que um muda não afeta o outro. |
| RN-14 | As regras de criação, de subida de NEX e de limites do inventário orientam, mas não bloqueiam: o sistema mostra o que sobra e pede confirmação quando um limite é ultrapassado. |
| RN-15 | Todo valor calculado da ficha é base (regras do sistema) + soma dos bônus ativos, e a ficha mostra essa composição. Na subida de NEX, só PV, PE e Sanidade máximos são recalculados sozinhos, e os valores atuais sobem na mesma quantidade. |
| RN-16 | O bônus de um item só entra na conta quando o item está marcado "em uso". A marcação é livre, sem limite de quantidade ou tipo. |
| RN-17 | Adicionar algo do catálogo (padrão ou homebrew) copia o item para a ficha. Mudanças na ficha valem só para ela, e correções no catálogo não mudam fichas que já usam o item. |
| RN-18 | Por enquanto, homebrew cria só conteúdo (rituais, itens, habilidades, poderes, criaturas), nunca regras (classe, origem, trilha). Só os homebrews ativados pelo mestre valem na campanha. |
| RN-19 | A ficha começa com a edição pelo mestre desligada. Quando o jogador liga, o mestre edita tudo, e cada mudança dele fica marcada. |
| RN-20 | Visibilidade das rolagens: o jogador rola pública ou só para o mestre; o mestre rola pública, privada ou para um jogador específico. Quem rola escolhe. |
| RN-21 | Uma campanha tem várias sessões. Cada sessão é um espaço com estado próprio (mapas, tokens, neblina, desenhos, vida das criaturas), que fica salvo como estava. |
| RN-22 | Os jogadores só veem as sessões que o mestre deixou abertas. Sessões fechadas são só do mestre. |
| RN-23 | A neblina é única por sessão e só o mestre a edita. Tudo que está sob a neblina é invisível para os jogadores, inclusive pela câmera do mestre. |
| RN-24 | Enquanto acompanha o mestre ou está no modo foco, o jogador não move nenhum token. |
| RN-25 | A câmera do mestre, vista pelos jogadores, nunca mostra o que eles não poderiam ver sozinhos. |
| RN-26 | Tokens: o mestre coloca, move e apaga qualquer token. O dono da ficha coloca, move e apaga os tokens dele. Todos os jogadores podem mover criaturas, mas só o mestre coloca e apaga criaturas. |
| RN-27 | Todos veem o nome dos tokens. O mestre vê a vida de todos em número; o jogador vê só a vida do próprio personagem. Cada um pode ocultar os números que vê. |
| RN-28 | Vários tokens do mesmo personagem compartilham a vida da ficha. É o oposto das criaturas, em que cada token tem vida própria (RN-12). |
| RN-29 | O resultado de uma rolagem é sorteado antes da animação. A física dos dados só mostra esse resultado e nunca o decide. |
| RN-30 | Os dados da bandeja de brincar existem só na tela do próprio usuário: não são transmitidos e não geram rolagem no registro. |
| RN-31 | Emprestar o dado do mestre é só um gesto: muda a aparência da rolagem, nunca o resultado. |
| RN-32 | Só o mestre coloca, altera e retira dados marcadores. O sistema não reage ao número mostrado. |
| RN-33 | Quando o mestre define o modo de exibição das rolagens (animação ou só pop-up), a escolha dele vale sobre a preferência de cada jogador. |
| RN-34 | O modo de cena ativo vale para todos os jogadores da campanha ao mesmo tempo. O mestre nunca é afetado por ele. |
| RN-35 | As regras do modo ativo valem sobre as preferências dos jogadores: câmera presa vale sobre navegar livre, e a exibição definida pelo modo vale sobre a escolha de cada um (RN-33). |
| RN-36 | NPC serve só para narrar e não tem ficha de combate. Para lutar, o mestre cria uma criatura separada. |
| RN-37 | Para os jogadores, tokens de NPC e de criatura são indistinguíveis: os dois mostram só o nome. |
| RN-38 | Documentos pertencem à campanha toda. Documento mostrado some para todos quando o mestre fecha. Documento entregue fica na pasta de pistas do jogador, que pode acessá-lo a qualquer momento e mostrá-lo aos outros. |
| RN-39 | O caderno do mestre, os NPCs e os documentos ainda não mostrados só o mestre vê. |
| RN-40 | Só o mestre controla o tracker de combate. Todos veem a ordem completa, com nome e imagem. |
| RN-41 | NPCs ficam na biblioteca pessoal do mestre e podem ser reusados em várias campanhas. Cada campanha escolhe quais NPCs usa. |
| RN-43 | O mestre pode recolher um documento da pasta de pistas de um jogador. O jogador deixa de ter acesso a ele. |
| RN-42 | O mestre mostra uma coisa por vez na tela (um documento ou um retrato de NPC) e escolhe quem vê: todos os jogadores ou só alguns. Mostrar algo novo fecha o anterior. |

## Pontos em aberto

- [x] Criaturas em várias campanhas: permitido (RN-11).
- [x] Várias cópias da mesma criatura no mapa: cada uma tem vida própria (RN-12).
- [x] Onde a vida da instância fica guardada: no banco de dados, junto com a cena, enquanto o token existir (RN-12).
- [x] Administrador: só o Felipe (RN-09).
- [x] Compartilhar: sempre como cópia independente, para fichas de personagem e criaturas (RN-13).
- [ ] Quem ativa homebrew na campanha: o mestre, para o homebrew dele e os dos jogadores (RF-49).
- [ ] Fora de escopo por enquanto: a ficha "Sobrevivendo ao Horror" e a aba Combate do C.R.I.S.

## Próximos passos

Todas as fases estão levantadas: 90 requisitos funcionais e 43 regras de negócio. A versão completa e atualizada das regras está em `04-regras-de-negocio.md`.
