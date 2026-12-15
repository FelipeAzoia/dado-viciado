# Dado Viciado — Modelo Conceitual de Domínio

> Última atualização: 15/12/2026

Este documento descreve **as coisas que existem no sistema** e como elas se relacionam, sem falar de tabelas, telas ou código. Ele é a ponte entre os requisitos (`02`, `03`, `04`) e a arquitetura.

Itens marcados com *(sugestão)* foram decididos pelo Claude para fechar o modelo e ainda podem mudar.

## Visão geral

O domínio se divide em cinco áreas. As setas mostram quem depende de quem.

```mermaid
flowchart LR
    C["Contas e campanhas<br/>Usuário, Campanha, Participação, Modo de cena"]
    B["Biblioteca e catálogos<br/>Ficha, Criatura, Catálogo, Homebrew"]
    M["Mesa<br/>Sessão, Mapa, Token, Neblina, Desenho"]
    R["Rolagens e dados<br/>Rolagem, Dado emprestado, Dado marcador"]
    N["Narrativa<br/>Nota, NPC, Documento, Exibição, Combate"]

    C --> B
    C --> M
    B --> M
    M --> R
    B --> R
    C --> N
    M --> N
```

## 1. Contas e campanhas

```mermaid
classDiagram
    class Usuario {
        nomeExibicao
        avatar
        discordId
        ehAdministrador
        aparenciaDados
        exibicaoRolagens
    }
    class Campanha {
        nome
        descricao
        capa
        sistema
        arquivada
        linkConvite
    }
    class Participacao {
        papel: mestre | jogador
    }
    class ModoDeCena {
        nome
        camera: livre | presa
        moverTokens
        abrirFicha
        bandeja
        rolagens: nenhuma | pericia | todas
        exibicao: escolha | animacao | popup
    }

    Usuario "1" --> "*" Participacao
    Campanha "1" *-- "*" Participacao
    Usuario "1" --> "*" ModoDeCena : mestre cria
    Campanha "*" --> "0..1" ModoDeCena : modo ativo
```

| Conceito | O que é | Regras |
| --- | --- | --- |
| **Usuário** | Uma pessoa com conta, criada no primeiro login pelo Discord. Guarda o perfil, a aparência dos dados e a preferência de exibição das rolagens. | RN-09 (administrador) |
| **Campanha** | Um jogo de um sistema (por enquanto, Ordem Paranormal). Tem um link de convite, que pode ser trocado. | RN-02 |
| **Participação** | Liga um usuário a uma campanha com um papel: mestre ou jogador. Cada campanha tem exatamente um mestre. | RN-01 |
| **Modo de cena** | Um conjunto de regras que o mestre aplica a todos os jogadores. Pertence ao mestre e vale em todas as campanhas dele. A campanha guarda qual modo está ativo. | RN-34, RN-35 |

## 2. Biblioteca e catálogos

```mermaid
classDiagram
    class FichaPersonagem {
        sistema
        dadosDoSistema
        permiteEdicaoMestre
    }
    class Bonus {
        valorAlvo
        quantidade
        descricao
        origem: manual | item
        ativo
        adicionadoPeloMestre
    }
    class ItemNaFicha {
        tipo: item | ritual | habilidade | poder
        dados
        emUso
        efeitos
    }
    class Criatura {
        sistema
        camposLivres
        ataques
        ehPadrao
    }
    class Catalogo {
        nome
        sistema
        tipo: padrao | homebrew
    }
    class ItemDeCatalogo {
        tipo: item | ritual | habilidade | poder
        dados
    }

    Usuario "1" --> "*" FichaPersonagem : dono
    Usuario "1" --> "*" Criatura : dono
    Usuario "1" --> "*" Catalogo : dono
    FichaPersonagem "*" --> "0..1" Campanha : vinculada a
    FichaPersonagem "1" *-- "*" Bonus
    FichaPersonagem "1" *-- "*" ItemNaFicha
    Catalogo "1" *-- "*" ItemDeCatalogo
    ItemDeCatalogo ..> ItemNaFicha : copiado para
    Campanha "*" --> "*" Criatura : escolhidas
    Campanha "*" --> "*" Catalogo : homebrews ativos
```

| Conceito | O que é | Regras |
| --- | --- | --- |
| **Ficha de personagem** | O personagem de um jogador. Pertence a um sistema, e o conteúdo dela (atributos, perícias, NEX...) é definido pelo módulo do sistema. Fica em **no máximo uma** campanha por vez. | RN-04, RN-05, RN-06, RN-07, RN-10, RN-19 |
| **Bônus** | Uma parcela somada a um valor calculado da ficha. Pode vir de um item em uso (automático) ou ser manual. | RN-15, RN-16 |
| **Item na ficha** | Um item, ritual, habilidade ou poder **dentro** da ficha. É sempre uma cópia: mudar aqui não muda o catálogo. | RN-17 |
| **Criatura** | O modelo de um monstro: campos livres e ataques. Pode estar em várias campanhas ao mesmo tempo. Se for padrão, todos veem. | RN-03, RN-11 |
| **Catálogo** | Uma coleção de itens prontos. O **padrão** é mantido pelo administrador e fica só no banco. Cada usuário tem seu **homebrew**, que o mestre ativa ou não na campanha. | RN-08, RN-09, RN-18 |
| **Item de catálogo** | O modelo de um item, ritual, habilidade ou poder. Ao ser adicionado a uma ficha, vira um Item na ficha. | RN-17 |

Compartilhar uma ficha, criatura ou homebrew **cria uma cópia** independente para quem recebe. Por isso não existe uma entidade de "compartilhamento": o resultado é só um objeto novo com outro dono (RN-13).

## 3. Mesa

```mermaid
classDiagram
    class Sessao {
        nome
        abertaParaJogadores
    }
    class Mapa {
        arquivo
        tipo: imagem | video
        posicao
        escala
        rotacao
        travado
        tamanhoGrid
    }
    class Token {
        tipo: personagem | criatura | npc
        posicao
        nomeExibido
    }
    class InstanciaCriatura {
        vidaAtual
        vidaMaxima
    }
    class Neblina {
        areasReveladas
    }
    class Desenho {
        forma
        autor
    }

    Campanha "1" *-- "*" Sessao
    Sessao "1" *-- "*" Mapa
    Sessao "1" *-- "*" Token
    Sessao "1" *-- "1" Neblina
    Sessao "1" *-- "*" Desenho
    Token "1" *-- "0..1" InstanciaCriatura
    Token "*" --> "0..1" FichaPersonagem : personagem
    InstanciaCriatura "*" --> "1" Criatura : modelo
    Token "*" --> "0..1" NPC : npc
```

| Conceito | O que é | Regras |
| --- | --- | --- |
| **Sessão** | Um espaço da campanha onde ficam os mapas daquele encontro. Guarda todo o estado como estava. Pode estar aberta ou fechada para os jogadores. | RN-21, RN-22 |
| **Mapa** | Uma imagem ou vídeo posicionado no espaço da sessão, com o próprio grid. | RF-55, RF-56 |
| **Token** | Uma peça no espaço da sessão. Representa um personagem, uma criatura ou um NPC. O nome exibido pode ser diferente do nome real *(sugestão, RF-84)*. | RN-26, RN-27, RN-37 |
| **Instância de criatura** | A vida própria de um token de criatura. Nasce com o token e some com ele. | RN-12 |
| **Neblina** | As áreas reveladas de uma sessão. É uma só para todos os jogadores. | RN-23 |
| **Desenho** | Um traço feito por alguém no espaço da sessão. Fica até ser apagado. | RF-67 |

Um token de personagem **não** guarda vida: a vida vem da ficha, e vários tokens do mesmo personagem mostram o mesmo valor (RN-28). O token fica no espaço da sessão, e não preso a um mapa *(sugestão)*: assim ele pode ser movido livremente entre os mapas lado a lado.

## 4. Rolagens e dados

```mermaid
classDiagram
    class Rolagem {
        tipo: pericia | dano | ritual | ataque | livre
        expressao
        resultadosDosDados
        total
        visibilidade: publica | soMestre | privada | paraJogador
        usouDadoEmprestado
        momento
    }
    class DadoEmprestado {
        tipoDado
        estado: na mesa | na mao | usado
    }
    class DadoMarcador {
        tipoDado
        faceAtual
        posicao
    }

    Campanha "1" *-- "*" Rolagem : registro
    Usuario "1" --> "*" Rolagem : autor
    Rolagem "*" --> "0..1" Usuario : destinatario
    Rolagem "*" --> "0..1" FichaPersonagem : origem
    Sessao "1" *-- "*" DadoEmprestado
    DadoEmprestado "*" --> "0..1" Usuario : para quem
    Sessao "1" *-- "*" DadoMarcador
```

| Conceito | O que é | Regras |
| --- | --- | --- |
| **Rolagem** | Um sorteio já feito e registrado. O resultado é decidido no servidor antes de qualquer animação. Guarda quem rolou, o quê, cada dado, o total e quem pode ver. | RN-20, RN-29, RN-31 |
| **Dado emprestado** | O dado do mestre colocado na mesa para um jogador pegar. Muda só a aparência da rolagem seguinte. | RN-31 |
| **Dado marcador** | Um dado parado na mesa, mostrando uma face escolhida pelo mestre. | RN-32 |

A **bandeja de brincar** não aparece no modelo de propósito: ela só existe na tela de cada usuário e não guarda nada (RN-30).

## 5. Narrativa

```mermaid
classDiagram
    class Nota {
        titulo
        conteudo
    }
    class NPC {
        nome
        retrato
        comoFalaEAge
    }
    class Documento {
        tipo: texto | imagem
        conteudo
    }
    class Exibicao {
        oQue: documento | retrato
        quemVe: todos | jogadores escolhidos
    }
    class PastaDePistas
    class Combate {
        rodada
        vezAtual
    }
    class ParticipanteDoCombate {
        ordem
        iniciativa
    }

    Campanha "1" *-- "*" Nota : notas gerais
    Sessao "1" *-- "*" Nota : notas da sessao
    Mapa "1" --> "*" Nota : notas do mapa
    Usuario "1" --> "*" NPC : mestre dono
    Campanha "*" --> "*" NPC : escolhidos
    Campanha "1" *-- "*" Documento
    Campanha "1" --> "0..1" Exibicao : na tela agora
    Exibicao "*" --> "*" Usuario : quem ve
    Usuario "1" --> "1" PastaDePistas : por campanha
    PastaDePistas "*" --> "*" Documento : entregues
    Sessao "1" *-- "0..1" Combate
    Combate "1" *-- "*" ParticipanteDoCombate
    ParticipanteDoCombate "*" --> "1" Token
```

| Conceito | O que é | Regras |
| --- | --- | --- |
| **Nota** | Uma anotação do mestre. Pode ser geral da campanha *(sugestão)*, da sessão ou de um mapa. | RN-39 |
| **NPC** | Um personagem para narrar: nome, retrato e como fala e age. Não tem ficha de combate. Fica na biblioteca pessoal do mestre, numa aba própria, e cada campanha escolhe quais usa. | RN-36, RN-37, RN-39, RN-41 |
| **Documento** | Uma carta, texto, enigma ou imagem criado pelo mestre. Pertence à campanha toda, não a uma sessão. | RN-38, RN-39 |
| **Exibição** | O que o mestre está mostrando na tela agora: um documento ou um retrato de NPC, um de cada vez. O mestre escolhe quem vê: todos ou só alguns jogadores. Some quando ele fecha. | RN-38, RN-42 |
| **Pasta de pistas** | Os documentos entregues a um jogador numa campanha. Ele acessa a qualquer momento. | RN-38 |
| **Combate** | O tracker de uma sessão: a rodada e de quem é a vez. | RN-40 |
| **Participante do combate** | Um token na ordem de iniciativa. | RN-40 |

## Decisões tomadas nesta etapa

- **NPCs** ficam na biblioteca pessoal do mestre e são reusados entre campanhas (RN-41).
- **Documentos** pertencem à campanha toda (RN-38).
- **Exibição:** uma coisa por vez na tela, e o mestre escolhe quem vê (RN-42).
