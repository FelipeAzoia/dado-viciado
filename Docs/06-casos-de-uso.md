# Dado Viciado — Casos de Uso

> Última atualização: 15/12/2026

Os requisitos funcionais (`02`) já descrevem cada funcionalidade como história com critérios de aceite. Este documento detalha **só os fluxos complexos**: os que envolvem mais de uma pessoa, têm caminhos alternativos ou dependem do que cada um pode ver.

Cada caso de uso tem um fluxo principal e os desvios possíveis. Passos marcados com *(sugestão)* foram decididos pelo Claude e ainda podem mudar.

## Mapa dos casos de uso

```mermaid
flowchart LR
    M(("Mestre"))
    J(("Jogador"))
    S(("Sistema"))

    UC01["UC-01 Entrar na campanha<br/>pelo convite"]
    UC02["UC-02 Criar ficha<br/>pelo assistente"]
    UC03["UC-03 Subir de NEX"]
    UC04["UC-04 Adicionar item<br/>do catálogo à ficha"]
    UC05["UC-05 Rolar dados"]
    UC06["UC-06 Emprestar o dado<br/>do mestre"]
    UC07["UC-07 Revelar e esconder<br/>a neblina"]
    UC08["UC-08 Trocar o modo de cena"]
    UC09["UC-09 Mostrar documento<br/>ou retrato"]
    UC10["UC-10 Entregar documento<br/>e compartilhar da pasta"]
    UC11["UC-11 Conduzir um combate"]
    UC12["UC-12 Reconectar depois<br/>de uma queda"]

    J --- UC01
    J --- UC02
    J --- UC03
    J --- UC04
    J --- UC05
    M --- UC05
    M --- UC06
    J --- UC06
    M --- UC07
    M --- UC08
    M --- UC09
    M --- UC10
    J --- UC10
    M --- UC11
    J --- UC11
    S --- UC12
```

| Caso de uso | Atores | Fase |
| --- | --- | --- |
| UC-01 Entrar na campanha pelo convite | Jogador, mestre | 1 |
| UC-02 Criar ficha pelo assistente | Jogador | 2 |
| UC-03 Subir de NEX | Jogador | 2 |
| UC-04 Adicionar item do catálogo à ficha | Jogador, mestre | 2 |
| UC-05 Rolar dados | Jogador, mestre | 2 e 4 |
| UC-06 Emprestar o dado do mestre | Mestre, jogador | 4 |
| UC-07 Revelar e esconder a neblina | Mestre | 3 |
| UC-08 Trocar o modo de cena | Mestre | 5 |
| UC-09 Mostrar documento ou retrato | Mestre | 6 |
| UC-10 Entregar documento e compartilhar da pasta | Mestre, jogador | 6 |
| UC-11 Conduzir um combate | Mestre, jogadores | 6 |
| UC-12 Reconectar depois de uma queda | Sistema | Todas |

---

## UC-01 · Entrar na campanha pelo convite

**Atores:** jogador (principal), mestre.
**Objetivo:** o jogador entra na campanha e começa com um personagem.
**Pré-condição:** o mestre gerou o link de convite e mandou no Discord.

**Fluxo principal**

1. O jogador clica no link de convite.
2. O sistema verifica se o jogador está conectado. Se não estiver, pede o login com o Discord e volta para o convite depois.
3. O sistema verifica se o link ainda é válido.
4. O sistema cria a participação do jogador na campanha, com o papel de jogador (RN-01).
5. O sistema mostra as fichas de personagem do jogador que são do mesmo sistema da campanha (RN-02), indicando quais já estão em outra campanha (RN-04).
6. O jogador escolhe uma ficha livre.
7. O sistema vincula a ficha à campanha e avisa o mestre que um jogador entrou. *(sugestão: o aviso)*

**Fluxos alternativos**

- **6a. O jogador cria uma ficha nova:** segue o UC-02. Ao terminar, a ficha é vinculada à campanha.
- **6b. O jogador escolhe mais de uma ficha:** cada uma é vinculada (RN-05).
- **6c. O jogador pula esta etapa:** entra na campanha sem ficha e pode vincular depois. *(sugestão)*

**Exceções**

- **3a. Link inválido** (o mestre gerou outro): o sistema mostra "Este convite não vale mais. Peça um novo link ao mestre."
- **4a. O jogador já participa:** o sistema só abre a campanha.
- **4b. Quem clicou é o mestre da campanha:** o sistema só abre a campanha, sem mudar o papel.

**Pós-condição:** o jogador participa da campanha e, se escolheu, tem fichas vinculadas visíveis para o mestre (RN-07).
**Relacionados:** RF-08, RF-09, RF-20, RF-21 · RN-01, RN-02, RN-04, RN-05, RN-07.

---

## UC-02 · Criar ficha pelo assistente

**Ator:** jogador.
**Objetivo:** criar um personagem de Ordem Paranormal sem precisar fazer contas.
**Pré-condição:** o jogador está conectado.

**Fluxo principal**

1. O jogador escolhe criar uma ficha e o sistema Ordem Paranormal.
2. **Atributos:** o sistema mostra os 5 atributos em 1 e 4 pontos para distribuir (OP-01). O jogador distribui, e o sistema mostra quantos pontos sobram.
3. **Origem:** o sistema lista as origens do catálogo padrão e dos homebrews ativos na campanha, se a criação começou dentro de uma. O jogador escolhe uma, e o sistema marca as 2 perícias e adiciona o poder da origem (OP-04).
4. **Classe:** o jogador escolhe Combatente, Especialista, Ocultista ou Mundano. O sistema calcula PV, PE e Sanidade iniciais (OP-09), marca as perícias e proficiências da classe (OP-10) e adiciona as habilidades de NEX 5%.
5. **Toques finais:** o jogador preenche nome, aparência, personalidade, histórico e objetivo.
6. O jogador clica em "Finalizar". O sistema salva a ficha na biblioteca dele.

**Fluxos alternativos**

- **2a. O jogador baixa um atributo para 0:** o sistema dá 1 ponto extra.
- **2b. O jogador passa de um limite** (mais de 3 num atributo ou mais pontos do que tem): o sistema avisa e pede confirmação, sem bloquear (RN-14).
- **3a a 5a. O jogador volta a um passo anterior:** o que já foi preenchido continua lá. Se ele trocar a origem ou a classe, o sistema remove o que a escolha anterior tinha aplicado e aplica a nova. *(sugestão)*
- **Qualquer passo. O jogador sai no meio:** nada se perde. A ficha é salva automaticamente a cada alteração e pode ser continuada depois.
- **6a. A criação começou dentro de uma campanha:** a ficha também é vinculada a ela (UC-01, passo 6a).

**Pós-condição:** a ficha existe na biblioteca do jogador, com os valores calculados e a composição de cada um visível (RN-15).
**Relacionados:** RF-25 a RF-29 · RN-14, RN-15 · OP-01, OP-04, OP-09, OP-10.

---

## UC-03 · Subir de NEX

**Ator:** jogador (ou o mestre, se a ficha permitir edição por ele).
**Objetivo:** aumentar o NEX sem refazer contas e sem esquecer escolhas.

**Fluxo principal**

1. O jogador aumenta o NEX da ficha em 5% (OP-06).
2. O sistema recalcula PV, PE e Sanidade máximos com os valores da classe (OP-09), mostrando a composição (RN-15).
3. O sistema aumenta também os valores **atuais** de PV, PE e Sanidade na mesma quantidade que os máximos subiram. Por exemplo, 12/20 de PV com o máximo indo para 25 vira 17/25 (RN-15).
4. O sistema consulta a tabela de habilidades da classe e mostra o que o novo NEX libera, por exemplo "1 aumento de atributo disponível" ou "escolha sua trilha".
5. O jogador faz as escolhas: distribui o atributo, escolhe o poder, marca a perícia.
6. As pendências somem conforme são resolvidas.

**Fluxos alternativos**

- **5a. O jogador deixa uma escolha para depois:** a pendência continua visível na ficha até ser resolvida.
- **5b. O jogador passa do que tem direito:** o sistema avisa e pede confirmação, sem bloquear (RN-14).
- **1a. O jogador diminui o NEX** (por exemplo, corrigindo um erro): o sistema recalcula os máximos para baixo e não desfaz as escolhas já feitas. *(sugestão)*

**Relacionados:** RF-34 · RN-14, RN-15 · OP-06, OP-09.

---

## UC-04 · Adicionar item do catálogo à ficha

**Atores:** jogador (principal), mestre (ativa os homebrews).
**Objetivo:** colocar na ficha um ritual, item, habilidade ou poder já pronto.

**Fluxo principal**

1. Na aba Rituais, Habilidades ou Inventário, o jogador clica em "Adicionar".
2. O sistema lista os itens do catálogo padrão e dos homebrews **ativos na campanha** da ficha (RN-18), mostrando a fonte de cada um.
3. O jogador busca e escolhe um item.
4. O sistema copia o item para a ficha (RN-17).
5. Se o item tem efeitos (por exemplo, "+5 PV máximo"), eles só entram na lista de bônus quando o jogador marca o item como "em uso" (RN-16).

**Fluxos alternativos**

- **2a. A ficha não está em nenhuma campanha:** o sistema lista o catálogo padrão e o homebrew do próprio jogador. *(sugestão)*
- **4a. O jogador muda o item depois:** a mudança vale só para aquela ficha. Correções futuras no catálogo não mudam o item já copiado (RN-17).
- **1a. O jogador cria um item novo ("Novo ritual"):** preenche o formulário e escolhe se ele fica só na ficha ou também no catálogo de homebrew dele (RF-37).

**Relacionados:** RF-36, RF-37, RF-40, RF-49 · RN-16, RN-17, RN-18.

---

## UC-05 · Rolar dados

**Atores:** jogador ou mestre (quem rola), os outros participantes (quem vê).
**Objetivo:** rolar um teste, dano, ritual, ataque de criatura ou rolagem livre, com o resultado justo e visível só para quem deve ver.

**Fluxo principal**

1. Quem rola clica numa perícia, arma, ritual ou ataque, ou digita uma expressão como `3d20` no campo de rolagem livre.
2. Quem rola escolhe a visibilidade (RN-20): o jogador escolhe pública ou só para o mestre; o mestre escolhe pública, privada ou para um jogador. O padrão é pública. *(sugestão: o padrão)*
3. O sistema verifica se o modo de cena ativo permite esse tipo de rolagem (RF-77).
4. O **servidor** sorteia os dados (RNF-30) e monta a rolagem: cada dado, o dado usado (o maior ou menor, no caso de teste, OP-02), os bônus e o total.
5. O sistema grava a rolagem no registro da campanha.
6. O sistema envia a rolagem **só para quem pode ver** (RN-20).
7. Cada um que pode ver vê a rolagem do jeito definido pelo modo de cena ou pela própria preferência: a animação dos dados caindo na mesa, terminando no resultado sorteado, ou só o pop-up (RN-29, RN-33).
8. A rolagem aparece no registro de rolagens de quem pode ver.

**Fluxos alternativos**

- **1a. Expressão inválida:** o sistema explica o formato, por exemplo "Use algo como 2d6+3", e não rola.
- **1b. O jogador está segurando o dado emprestado do mestre:** a rolagem usa a aparência do dado do mestre (UC-06).
- **3a. O modo de cena bloqueia a rolagem:** o botão fica desabilitado, com o motivo ao passar o mouse, por exemplo "Bloqueado no modo Narração" (RF-80).
- **4a. O jogador está sem conexão:** a rolagem não acontece, e o indicador de conexão avisa (RNF-12). Nada é sorteado no navegador.

**Pós-condição:** a rolagem está no registro e foi vista só por quem tinha permissão.
**Relacionados:** RF-42 a RF-46, RF-69 a RF-71 · RN-20, RN-29, RN-33 · RNF-04, RNF-30 · OP-02.

---

## UC-06 · Emprestar o dado do mestre

**Atores:** mestre, jogador.
**Objetivo:** o mestre passa o próprio dado para um jogador numa rolagem importante, como na mesa física.

**Fluxo principal**

1. O mestre coloca o dado dele na mesa e escolhe para qual jogador ele é.
2. Todos veem o dado do mestre na mesa, com a aparência do mestre. O jogador escolhido vê um destaque indicando que o dado é para ele.
3. O jogador clica no dado.
4. O dado vai para a mão do jogador, e todos veem que ele está com o dado do mestre.
5. O jogador faz a próxima rolagem (UC-05), que usa a aparência do dado do mestre. O resultado é sorteado normalmente: o empréstimo não muda nada (RN-31).
6. Depois da rolagem, o dado volta para o mestre.

**Fluxos alternativos**

- **1a. O mestre não escolhe um jogador:** qualquer jogador pode pegar. Se dois clicarem ao mesmo tempo, fica com quem o servidor registrar primeiro, e o outro vê "Fulano pegou o dado". *(sugestão)*
- **3a. Outro jogador tenta pegar um dado que não é para ele:** o dado não reage. *(sugestão)*
- **4a. O mestre recolhe o dado antes da rolagem:** o dado volta para o mestre, esteja na mesa ou na mão do jogador. *(sugestão)*
- **4b. O jogador sai ou cai com o dado na mão:** o dado volta para o mestre. *(sugestão)*

**Relacionados:** RF-75 · RN-31.

---

## UC-07 · Revelar e esconder a neblina

**Ator:** mestre.
**Objetivo:** mostrar aos jogadores só o que eles já descobriram.

**Fluxo principal**

1. O mestre escolhe a ferramenta de neblina (retângulo, pincel ou polígono) e o modo: revelar ou esconder.
2. O mestre marca a área no mapa. Para ele, a neblina continua semitransparente.
3. O sistema grava a nova neblina na sessão (RN-23).
4. O sistema envia aos jogadores conectados à sessão a nova área revelada e **só então** os tokens e desenhos que ficaram visíveis nela (RNF-29).
5. Os jogadores passam a ver a área. Quem está acompanhando o mestre ou com a câmera presa vê pela câmera dele, sem nada que esteja sob a neblina (RN-25).

**Fluxos alternativos**

- **1a. "Revelar o mapa inteiro" ou "esconder tudo":** o sistema aplica de uma vez.
- **2a. O mestre esconde uma área que estava revelada:** os jogadores deixam de ver a área, e o sistema tira deles os tokens e desenhos que ficaram sob a neblina.
- **4a. Um jogador estava desconectado:** ao voltar, recebe a neblina atual (UC-12).

**Relacionados:** RF-57, RF-60, RF-61, RF-63 · RN-23, RN-25 · RNF-29.

---

## UC-08 · Trocar o modo de cena

**Ator:** mestre. **Afetados:** todos os jogadores da campanha.
**Objetivo:** mudar com um clique o que os jogadores podem fazer, conforme o momento da sessão.

**Fluxo principal**

1. O mestre clica no modo desejado, por exemplo "Narração".
2. O sistema grava o modo ativo na campanha e envia a mudança a todos os jogadores (RN-34).
3. Para cada jogador, o sistema aplica as regras do modo (RF-77):
    - **câmera presa:** a câmera passa a seguir a do mestre, e o jogador não move tokens (RN-24);
    - **abrir ficha, bandeja, rolagens:** o que foi bloqueado fica desabilitado, com o motivo (RF-80);
    - **exibição das rolagens:** passa a valer a do modo, sobre a preferência do jogador (RN-35).
4. Todos veem o indicador do modo ativo.

**Fluxos alternativos**

- **3a. O jogador estava arrastando um token quando a câmera foi presa:** o movimento é cancelado e o token volta para onde estava. *(sugestão)*
- **3b. O jogador estava com a ficha aberta e o modo bloqueia fichas:** a ficha fecha. *(sugestão)*
- **1a. O mestre cai:** o modo ativo continua valendo até ele voltar (RNF-14).

**Relacionados:** RF-58, RF-59, RF-77 a RF-80 · RN-24, RN-34, RN-35.

---

## UC-09 · Mostrar documento ou retrato

**Ator:** mestre. **Afetados:** os jogadores escolhidos.
**Objetivo:** mostrar na tela uma pista ou o rosto de um NPC, só para quem deve ver.

**Fluxo principal**

1. O mestre escolhe um documento da campanha ou o retrato de um NPC e clica em "Mostrar".
2. O mestre escolhe quem vê: todos os jogadores ou só alguns (RN-42).
3. Se já havia algo sendo mostrado, o sistema fecha antes (RN-42).
4. O sistema abre o documento ou o retrato na tela dos jogadores escolhidos.
5. O mestre clica em "Fechar", e o documento ou retrato some para todos (RN-38).

**Fluxos alternativos**

- **2a. O mestre muda quem vê com a exibição aberta:** quem saiu da lista deixa de ver na hora, e quem entrou passa a ver. *(sugestão)*
- **4a. Um jogador escolhido entra ou reconecta durante a exibição:** ele passa a ver o que está aberto (UC-12).

**Relacionados:** RF-85, RF-87 · RN-38, RN-39, RN-42.

---

## UC-10 · Entregar documento e compartilhar da pasta

**Atores:** mestre, jogador.
**Objetivo:** dar a um jogador uma pista que ele guarda e pode mostrar aos outros.

**Fluxo principal**

1. O mestre escolhe um documento da campanha e clica em "Entregar".
2. O mestre escolhe o jogador.
3. O documento entra na pasta de pistas daquele jogador na campanha (RN-38), e ele é avisado.
4. O jogador abre a pasta de pistas e lê o documento quando quiser.
5. O jogador clica em "Mostrar" e escolhe para quais jogadores. *(sugestão: a escolha)*
6. Os jogadores escolhidos veem o documento na tela, até o jogador fechar.

**Fluxos alternativos**

- **2a. O mestre entrega o mesmo documento a mais de um jogador:** cada um passa a ter na própria pasta.
- **1a. O mestre recolhe um documento da pasta de um jogador**, por exemplo porque a carta foi roubada ou destruída na história: o documento sai da pasta, e o jogador deixa de ter acesso a ele (RN-43).

**Relacionados:** RF-86, RF-88, RF-89 · RN-38, RN-39, RN-43.

---

## UC-11 · Conduzir um combate

**Atores:** mestre (controla), jogadores (rolam a iniciativa e cuidam dos próprios recursos).
**Objetivo:** saber sempre de quem é a vez, sem tirar a autonomia dos jogadores.

**Fluxo principal**

1. O mestre inicia o combate na sessão e adiciona os participantes: tokens de personagens, criaturas e NPCs.
2. Os jogadores rolam a iniciativa (UC-05). O mestre rola a das criaturas.
3. O mestre registra os valores, e o sistema ordena os participantes. O mestre pode ajustar a ordem na mão.
4. Todos veem a ordem completa, com nome e imagem de cada um (RN-40). A rodada começa em 1. *(sugestão: o contador de rodadas)*
5. O sistema destaca o participante da vez, no tracker e no mapa. *(sugestão: o destaque no mapa)*
6. Na vez de um jogador, ele diz o que faz e rola. Ele mesmo atualiza os próprios PV, PE e Sanidade. O mestre atualiza a vida das criaturas.
7. O mestre clica em "Próximo". Quando a ordem chega ao fim, a rodada aumenta.
8. O mestre encerra o combate.

**Fluxos alternativos**

- **5a. O mestre escolhe a vez na mão:** clica na imagem de um participante, e a vez passa para ele.
- **5b. O mestre reordena durante o combate:** arrasta os participantes. A vez atual continua com quem estava.
- **5c. Uma criatura entra no meio do combate:** o mestre adiciona o token, e ele entra na ordem.
- **5d. O token de um participante é apagado:** ele sai da ordem. *(sugestão)*
- **5e. A vida de uma criatura chega a 0:** nada muda sozinho. O mestre decide se remove o token. *(sugestão, seguindo RN-10)*
- **1a. A sessão é fechada no meio do combate:** o combate fica salvo e continua de onde parou quando a sessão for reaberta (RN-12, RN-21).

**Relacionados:** RF-90, RF-62, RF-63 · RN-10, RN-12, RN-21, RN-40.

---

## UC-12 · Reconectar depois de uma queda

**Ator:** sistema. **Afetado:** o usuário que caiu.
**Objetivo:** quem cai ou fecha a aba volta para a mesa sem perder nada e sem ninguém precisar refazer coisas.

**Fluxo principal**

1. A conexão do usuário cai ou ele fecha a aba.
2. Os outros veem o usuário como offline em até 30 s. Os tokens dele continuam no mapa (RNF-13).
3. A conexão volta ou o usuário reabre o site.
4. O sistema reconecta sozinho e leva o usuário para a campanha e a sessão em que ele estava (RNF-08, RNF-09).
5. O sistema envia o **estado atual completo**, sempre filtrado pelo que ele pode ver: mapas, tokens, neblina, desenhos, vida, modo de cena ativo, combate, exibição aberta e rolagens que aconteceram enquanto ele estava fora (RNF-10).
6. Edições de ficha que o usuário fez sem conexão são enviadas (RNF-11).
7. O usuário volta a aparecer como online.

**Fluxos alternativos**

- **6a. A ficha foi alterada por outra pessoa enquanto ele estava fora** (o mestre, com permissão): vale a alteração mais recente de cada campo, e o usuário é avisado. *(sugestão)*
- **1a. Quem caiu foi o mestre:** a sessão continua aberta, e o modo de cena ativo continua valendo (RNF-14).
- **1b. O usuário estava com o dado emprestado na mão:** o dado volta para o mestre (UC-06, 4b).

**Relacionados:** RNF-08 a RNF-14 · RN-07, RN-23.

## Decisões tomadas nesta etapa

- **Recolher documento:** o mestre pode tirar um documento da pasta de pistas de um jogador (RN-43).
- **Criação de ficha:** a ficha é salva automaticamente a cada alteração, inclusive no meio do assistente (RF-25).
- **Subida de NEX:** os valores atuais de PV, PE e Sanidade sobem junto com os máximos (RN-15).
