 # ENTREGA SEMANAL DE REQUISITOS

**Versão:** 12.2  
**Laboratório de Inovação -** Prof. Edilberto Silva — 2026  
**Formato:** Markdown  
**Valor Total da Entrega:** 100%  
**Data de Entrega:** 06/12/2026 (AVALIAÇÃO FINAL — RF-FINAL01)  
**Grupo:** [Grupo 07 Receitas Culinárias] — Grupo [07]  
**Integrantes:** [João Gabriel Bortoleto Guimarães (joao61928856@edu.df.senac.br) ; Breno de Moraes Simoes (breno61841136@edu.df.senac.br) ; Davi Feitoza Santos (davi58034846@edu.df.senac.br) Pedro Hnenrique de Freitas Ferreira (pedro60270686@edu.df.senac.br)]

---

## ESTRUTURA DE DIRETÓRIOS

```text
GRUPO-[07]-AVALIACAO-FINAL.zip
├── RF-FINAL01/
│   ├── RF-FINAL01.md      (ESTE ARQUIVO - ENTREGAR)
│   └── index.html         (OBRIGATÓRIO - ENTREGAR; CSS e JavaScript embutidos)
└── RF-FINAL02/
    ├── RF-FINAL02.md
    └── index.html
```

**Localização deste arquivo:**  
`RF-FINAL01/RF-FINAL01.md`

**Localização do Protótipo HTML+CSS:**  
`RF-FINAL01/index.html` — página completa do site **Hora de Quadra**, com CSS embutido na tag `<style>` e JavaScript embutido na tag `<script>`. Para abrir, basta dar dois cliques no arquivo; não há instalação, servidor nem dependência externa.

---

## 1️ IDENTIFICAÇÃO DO REQUISITO (10%)

### RF-FINAL01: Banco de Tempo de Vizinhança — Publicar Ofertas e Solicitar Trocas em Horas

**ID:** RF-FINAL01  
**Título:** Site "Hora de Quadra" para publicação de ofertas de serviço e solicitação de trocas pagas em horas (moeda-tempo, 1h = 1h), com saldo do morador, bônus de estreia, filtro por categoria e validação de formulário em tempo real  
**Tipo:** Requisito Funcional  
**Prioridade:** ALTA — é o requisito central do site: sem ofertas publicadas e sem solicitação de troca não há circulação de horas  
**Complexidade:** MÉDIA — estimado em 8 story points (formulário com 7 campos validados, dois fluxos assíncronos simulados, controle de saldo e filtro)  
**Status:** CONCLUÍDO (protótipo front-end navegável)  
**Data de Criação:** 06/12/2026  
**Última Atualização:** 06/12/2026

### Breve Descrição

O sistema permite que moradores de uma região administrativa do Distrito Federal troquem serviços sem usar dinheiro. Cada morador começa com 3 horas de saldo, publica ofertas do que sabe fazer (aulas, reparos, cuidado com pessoas e ajuda com tecnologia) e solicita ofertas de outros moradores, que reservam horas do seu saldo. Este requisito é **inédito**: não consta em nenhuma entrega semanal anterior do grupo.

### Proposta Inovadora

| Característica | Como o site inova |
|---|---|
| Moeda-tempo igualitária | Uma hora de aula vale o mesmo que uma hora de conserto: não existe preço, só tempo. Isso inclui quem tem tempo e habilidade, mas pouca renda. |
| Saldo e reserva de horas | A solicitação só é aceita se houver saldo (RN-103) e reserva as horas na hora, o que evita pedidos sem retorno. |
| Hiperlocal | Cada oferta mostra a região administrativa de quem a publicou, favorecendo trocas a pé ou de transporte curto. |
| Bônus de estreia | A primeira oferta publicada rende 1h extra (RN-105), incentivando quem só quer receber a também ofertar. |
| Interface acessível | Link de pulo, foco visível, mensagens anunciadas por leitor de tela e respeito à redução de movimento. |

### Registro de Adições e Alterações

Toda adição feita ao site está listada abaixo e ligada ao elemento do arquivo `index.html` e às regras que a sustentam.

| ID | Tipo | Elemento no `index.html` | Descrição | Referências |
|---|---|---|---|---|
| ADD-01 | Adição | `header.topo` e `output#saldo` | Cabeçalho com marca, menu e saldo de horas atualizado a cada ação. | RN-101, RN-104 |
| ADD-02 | Adição | `input#falha` | Chave de modo demonstração que simula falha de conexão, permitindo ver o estado de erro sob demanda. | RN-110, UC-101 A3, UC-102 A3 |
| ADD-03 | Adição | `section.hero` | Abertura com a mensagem "1h = 1h" e dois botões de ação. | RN-102 |
| ADD-04 | Adição | `ul#lista` | Lista de 6 ofertas de demonstração, cada uma com horas, título, ofertante, região e categoria. | UC-102, UC-103 |
| ADD-05 | Adição | `button[data-f]` | Cinco filtros por categoria (Todas, Aulas, Reparos, Cuidado e Tecnologia) com estado `aria-pressed`. | UC-103 |
| ADD-06 | Adição | botão "Solicitar por Nh" | Solicitação com verificação de saldo, reserva de horas e marcação "Solicitada". | RN-103, RN-104, RN-106, UC-102 |
| ADD-07 | Adição | `form#form` | Formulário de publicação com 7 campos e validação em tempo real (borda verde e vermelha, mensagem por campo). | RN-108, UC-101 |
| ADD-08 | Adição | `small#cont` | Contador de caracteres da descrição (0/200). | RN-108 |
| ADD-09 | Adição | `div.banner` (`#status`, `#aviso`) | Faixas de mensagem em três estados: carregando (com spinner), erro e sucesso. | RNF-102, UC-101, UC-102 |
| ADD-10 | Adição | variável `bonus` | Bônus único de 1h na primeira oferta publicada. | RN-105 |
| ADD-11 | Adição | `section#como` | Seção "Como funciona" com três passos: saldo inicial, solicitar e ofertar. | RN-101, RN-104, RN-105 |
| ADD-12 | Adição | `a.pulo`, `:focus-visible`, `role="status"` | Recursos de acessibilidade: link de pulo, foco visível e anúncio de mensagens. | RNF-104, RNF-107 |
| ADD-13 | Adição | regras `@media` | Layout fluido com pontos de quebra em 640px e 1024px, desenhado a partir de 320px de largura. | RNF-103 |
| ADD-14 | Adição | função `esc()` | Escape de todo texto digitado antes de exibir na lista. | RN-109 |

---

## 2️DESCRIÇÃO E ATORES (15%)

### Descrição Detalhada

**Por que este requisito existe?**

O custo de vida e o isolamento entre vizinhos tornam difícil conseguir ajuda pontual. O requisito existe para:

- reduzir gastos de moradores que trocam serviços em vez de pagar por eles;
- fortalecer o vínculo entre vizinhos da mesma região administrativa;
- valorizar igualmente todas as habilidades, de uma aula de violão ao conserto de um chuveiro;
- incluir pessoas com tempo e habilidade, mas pouca renda, como pessoas aposentadas;
- criar um histórico simples de participação (o saldo) que torna a troca justa para os dois lados.

### Contexto do Negócio

Bancos de tempo são redes em que a unidade de troca é a hora de trabalho. O **Hora de Quadra** leva essa ideia para a vizinhança do Distrito Federal, com publicação de ofertas, solicitação por saldo e filtro por categoria em uma página só, sem cadastro prévio nem pagamento.

### Atores do Sistema

#### 1. MORADOR OFERTANTE — Ator Principal

- **Papel:** publicar ofertas do que sabe fazer.
- **Responsabilidade:** informar dados corretos e descrever a oferta com clareza, indicando as horas por sessão.
- **Permissões:**
  - CREATE (publicar oferta própria)
  - READ (ver todas as ofertas)
  - UPDATE (edição fica para a evolução do sistema)
  - DELETE (remoção fica para a evolução do sistema)

#### 2. MORADOR SOLICITANTE — Ator Principal

- **Papel:** buscar ofertas e solicitar uma troca usando o saldo de horas.
- **Responsabilidade:** manter saldo suficiente e não solicitar a própria oferta.
- **Permissões:**
  - REATE (solicitação, que reserva as horas)
  - READ (ofertas e saldo)
  - UPDATE (alterar solicitação)
  - DELETE (cancelar solicitação)

A mesma pessoa costuma exercer os dois papéis ao longo do uso.

#### 3. SISTEMA — Ator Automático

- **Papel:** validar campos, calcular o saldo, aplicar o bônus, filtrar a lista e exibir os estados de carregamento, erro e sucesso.
- **Responsabilidade:** impedir publicações inválidas ou duplicadas e solicitações sem saldo.
- **Permissões:**
  - Todas as operações sobre o estado da página

#### 4. COORDENAÇÃO DA COMUNIDADE — Ator Secundário (evolução prevista)

- **Papel:** moderar ofertas e mediar conflitos entre moradores.
- **Responsabilidade:** retirar ofertas impróprias.
- **Permissões:**
  - CREATE, READ, UPDATE, DELETE (previsto; não implementado no protótipo)

---

## 3️ESPECIFICAÇÃO DE CASOS DE USO (25%)

**Objetivo:** Descrever detalhadamente como o requisito é executado.

### UC-101: Publicar Oferta de Serviço

#### Pré-Condições

- Página `index.html` aberta no navegador.
- Formulário "Publicar uma oferta" disponível.
- JavaScript habilitado.

#### Pós-Condições — Sucesso

- Oferta exibida no topo da lista, marcada como "Sua oferta".
- Saldo acrescido de 1h se for a primeira oferta (RN-105).
- Formulário limpo e mensagem de confirmação exibida.

#### Pós-Condições — Falha

- Mensagem de erro exibida em faixa vermelha.
- Nenhuma oferta criada e saldo inalterado.
- Dados digitados preservados no formulário.

#### Fluxo Principal

1. Morador clica em "Publicar minha oferta" ou em "Publicar" no menu.
2. Sistema exibe o formulário vazio, com contador 0/200 (Tela 1).
3. Morador informa nome e e-mail.
4. Morador escolhe a categoria e a região administrativa.
5. Morador descreve o que oferece e informa as horas por sessão (de 1 a 4).
6. Morador escreve a descrição da troca.
7. A cada campo válido, sistema aplica borda verde e atualiza o contador (Tela 2).
8. Morador clica em "Publicar oferta".
9. Sistema valida todos os campos, desabilita o botão e exibe "Publicando sua oferta" com spinner (Tela 3).
10. Sistema adiciona a oferta ao topo da lista, aplica o bônus de estreia quando cabível e volta o filtro para "Todas".
11. Sistema limpa o formulário e exibe a confirmação de sucesso.
12. Morador vê a nova oferta na lista e o saldo atualizado no cabeçalho.

#### Fluxo Alternativo A1: Campo inválido

9a.1. Sistema marca cada campo inválido com borda vermelha e mostra a mensagem abaixo dele.  
9a.2. Sistema exibe a faixa "Revise N campos destacados em vermelho antes de publicar" (Tela 4).  
9a.3. Sistema leva o foco ao primeiro campo inválido e não publica nada.

#### Fluxo Alternativo A2: Oferta duplicada

9b.1. Sistema encontra oferta própria com o mesmo e-mail e o mesmo título (RN-107).  
9b.2. Sistema exibe "Você já publicou uma oferta com este título" e destaca o campo de título.  
9b.3. Morador altera o título e publica novamente.

#### Fluxo Alternativo A3: Falha de conexão (modo demonstração)

10a.1. Com a chave de demonstração ligada, sistema conclui o carregamento com erro.  
10a.2. Sistema exibe "Não foi possível conectar ao servidor" e mantém os dados no formulário.  
10a.3. Morador desliga a chave ou tenta novamente.

#### Fluxo Alternativo A4: Limpar formulário

2a.1. Morador clica em "Limpar formulário".  
2a.2. Sistema apaga os valores, remove bordas e mensagens e zera o contador.

### UC-102: Solicitar Troca em Horas

#### Pré-Condições

- Lista de ofertas exibida.
- Saldo do morador exibido no cabeçalho.

#### Pós-Condições — Sucesso

- Horas da oferta debitadas do saldo.
- Oferta marcada como "Solicitada", com botão desabilitado.
- Confirmação exibida com o primeiro nome do ofertante.

#### Pós-Condições — Falha

- Mensagem de erro exibida.
- Saldo inalterado e oferta ainda disponível.

#### Fluxo Principal

1. Morador navega pela lista de ofertas.
2. Sistema exibe, em cada oferta, as horas, o título, o ofertante, a região e a categoria.
3. Morador escolhe uma oferta de outra pessoa.
4. Morador clica em "Solicitar por Nh".
5. Sistema compara o saldo com as horas da oferta (RN-103).
6. Sistema exibe "Reservando Nh do seu saldo" com spinner.
7. Sistema debita as horas do saldo (RN-104).
8. Sistema marca a oferta como "Solicitada" e desabilita o botão.
9. Sistema exibe a confirmação de que o ofertante entrará em contato (Tela 6).
10. Morador confere o novo saldo no cabeçalho.

#### Fluxo Alternativo A1: Saldo insuficiente

5a.1. Sistema exibe "Saldo insuficiente: você tem Xh e esta troca custa Yh" (Tela 5).  
5a.2. Sistema orienta a publicar uma oferta para ganhar 1h de bônus e não altera o saldo.

#### Fluxo Alternativo A2: Oferta própria

3a.1. Sistema exibe o botão "Sua oferta" desabilitado nas ofertas publicadas pelo próprio morador (RN-106).

#### Fluxo Alternativo A3: Falha de conexão (modo demonstração)

7a.1. Com a chave de demonstração ligada, sistema exibe "Não foi possível conectar ao servidor".  
7a.2. Sistema mantém o saldo e a oferta disponíveis para nova tentativa.

#### Fluxo Alternativo A4: Oferta já solicitada

4a.1. Sistema exibe o botão "Solicitada" desabilitado, impedindo reserva repetida.

### UC-103: Filtrar Ofertas por Categoria

#### Pré-Condições

- Lista de ofertas exibida.

#### Pós-Condições — Sucesso

- Somente as ofertas da categoria escolhida são exibidas.
- Botão da categoria ativa marcado com `aria-pressed="true"`.

#### Pós-Condições — Falha

- Quando não há ofertas, a mensagem de lista vazia é exibida com link para publicar.

#### Fluxo Principal

1. Morador acessa a seção "Ofertas na sua região".
2. Sistema exibe o filtro "Todas" ativo e todas as ofertas.
3. Morador clica em uma categoria (Aulas, Reparos, Cuidado ou Tecnologia).
4. Sistema marca o botão clicado como ativo e desmarca os demais.
5. Sistema recalcula a lista apenas com as ofertas da categoria.
6. Sistema oculta a mensagem de lista vazia quando há resultados.
7. Morador solicita uma oferta da lista filtrada, se desejar (UC-102).
8. Morador clica em "Todas".
9. Sistema restaura a lista completa.

#### Fluxo Alternativo A1: Categoria sem ofertas

5a.1. Sistema exibe "Nenhuma oferta nesta categoria ainda" com link para "Publicar a primeira oferta".

#### Fluxo Alternativo A2: Nova oferta publicada com filtro ativo

5b.1. Sistema volta o filtro para "Todas" ao concluir a publicação, para que a oferta nova apareça (UC-101).

#### Fluxo Alternativo A3: Navegação por teclado

3a.1. Morador usa Tab para chegar ao filtro e Enter ou Espaço para ativá-lo.  
3a.2. Sistema mostra o contorno de foco e aplica o filtro normalmente.

### Regras de Negócio (RN)

**RN-101:** Todo morador começa com saldo de 3 horas (crédito de boas-vindas).  
**RN-102:** Uma hora de qualquer serviço vale uma hora; toda oferta informa de 1 a 4 horas por sessão.  
**RN-103:** A solicitação só é aceita se o saldo for maior ou igual às horas da oferta.  
**RN-104:** As horas são reservadas e debitadas do saldo no momento da solicitação.  
**RN-105:** A primeira oferta publicada gera um bônus único de 1 hora.  
**RN-106:** O morador não pode solicitar a própria oferta.  
**RN-107:** Não se aceita oferta com o mesmo e-mail e o mesmo título (sem diferenciar maiúsculas) de uma oferta própria já publicada.  
**RN-108:** Validação dos campos: nome com no mínimo 3 letras e sem números; e-mail em formato válido; título de 8 a 60 caracteres; descrição de 20 a 200 caracteres; horas inteiras de 1 a 4; categoria e região obrigatórias.  
**RN-109:** Todo texto digitado é exibido como texto puro, nunca interpretado como HTML.  
**RN-110:** Em caso de falha simulada, a lista e o saldo permanecem como estavam antes da ação.

### Requisitos Não-Funcionais (RNF)

**RNF-101:** A validação deve responder a cada digitação ou troca de campo, sem recarregar a página.  
**RNF-102:** As ações assíncronas simuladas devem mostrar carregamento visível: 0,9 s na solicitação e 1,2 s na publicação.  
**RNF-103:** O layout deve funcionar de 320px a 1024px ou mais, sem rolagem horizontal, com pontos de quebra em 640px e 1024px.  
**RNF-104:** A interface deve seguir os princípios da WCAG 2.1 nível AA: contraste, rótulos associados aos campos, foco visível e mensagens com `role="status"`.  
**RNF-105:** O protótipo deve abrir offline, direto do arquivo, sem CDN, fontes remotas ou bibliotecas externas.  
**RNF-106:** A entrega deve ser um único `index.html` com CSS e JavaScript embutidos, conforme o enunciado.  
**RNF-107:** A animação do spinner e a rolagem suave devem respeitar `prefers-reduced-motion`.  
**RNF-108:** O código deve funcionar em navegadores atuais com suporte a ES2015, CSS Grid e Flexbox.

---

## 4️ PROTÓTIPOS/FLUXOS DE TELAS (HTML+CSS) (20%)

**Objetivo:** Visualizar como o requisito aparece na interface por meio do protótipo HTML+CSS.

**Arquivo entregue:** `RF-FINAL01/index.html` (página completa, CSS e JavaScript embutidos).

### Tela 1 — Formulário Vazio (Estado Inicial)

```text
┌──────────────────────────────────────────────────────┐
│ Publicar uma oferta                                  │
├──────────────────────────────────────────────────────┤
│ Seu nome         [                          ]        │
│ Seu e-mail       [                          ]        │
│ Categoria        [ Selecione              v ]        │
│ Região           [ Selecione              v ]        │
│ O que oferece    [                          ]        │
│ Horas (1 a 4)    [      ]                            │
│ Descrição        [                          ]        │
│                   0/200                              │
│ Estado inicial: sem bordas coloridas e sem mensagens │
├──────────────────────────────────────────────────────┤
│ [ PUBLICAR OFERTA ]   [ LIMPAR FORMULÁRIO ]          │
└──────────────────────────────────────────────────────┘
```

### Tela 2 — Formulário Preenchido (Validação Visual)

```text
┌──────────────────────────────────────────────────────┐
│ Publicar uma oferta                                  │
├──────────────────────────────────────────────────────┤
│ Seu nome         [Marina Alves              ] (ok)   │
│ Seu e-mail       [marina@email.com          ] (ok)   │
│ Categoria        [ Aulas                  v ] (ok)   │
│ Região           [ Asa Sul                v ] (ok)   │
│ O que oferece    [Aulas de violão           ] (ok)   │
│ Horas (1 a 4)    [  2   ] (ok)                       │
│ Descrição        [Aulas às quintas à noite. ] (ok)   │
│                   25/200                             │
│ Campos válidos: borda verde (ok)                     │
├──────────────────────────────────────────────────────┤
│ [ PUBLICAR OFERTA ]   [ LIMPAR FORMULÁRIO ]          │
└──────────────────────────────────────────────────────┘
```

### Tela 3 — Carregando (Processando)

```text
┌──────────────────────────────────────────────────────┐
│ Publicar uma oferta                                  │
├──────────────────────────────────────────────────────┤
│ [spinner girando]  Publicando sua oferta             │
│ Campos mantidos na tela, já validados.               │
├──────────────────────────────────────────────────────┤
│ [ PUBLICAR OFERTA ] desabilitado durante a espera    │
└──────────────────────────────────────────────────────┘
```

### Tela 4 — Erro de Validação

```text
┌──────────────────────────────────────────────────────┐
│ Publicar uma oferta                                  │
├──────────────────────────────────────────────────────┤
│ (!) Revise 2 campos destacados em vermelho           │
│     antes de publicar.                               │
├──────────────────────────────────────────────────────┤
│ Seu nome         [Ma1                       ] (erro) │
│    Informe seu nome com pelo menos 3 letras,         │
│    sem números.                                      │
│ Seu e-mail       [marina@                   ] (erro) │
│    Informe um e-mail válido, como nome@email.com.    │
│ Categoria        [ Aulas                  v ] (ok)   │
├──────────────────────────────────────────────────────┤
│ [ PUBLICAR OFERTA ]   [ LIMPAR FORMULÁRIO ]          │
└──────────────────────────────────────────────────────┘
```

### Tela 5 — Lista de Ofertas com Erro de Saldo Insuficiente

```text
┌──────────────────────────────────────────────────────┐
│ Hora de Quadra      Ofertas  Publicar  Saldo: 1h     │
├──────────────────────────────────────────────────────┤
│ [Todas] [Aulas] [Reparos] [Cuidado] [Tecnologia]     │
│ (!) Saldo insuficiente: você tem 1h e esta           │
│     troca custa 2h. Publique uma oferta para         │
│     ganhar 1h de bônus.                              │
├──────────────────────────────────────────────────────┤
│ [2h]  Troca de resistência de chuveiro e pequenos    │
│       reparos elétricos                              │
│       Raimundo Souza, Ceilândia. Categoria: Reparos. │
│       [ SOLICITAR POR 2H ]                           │
├──────────────────────────────────────────────────────┤
│ [1h]  Aulas de violão para iniciantes                │
│       Marina Alves, Asa Sul. Categoria: Aulas.       │
│       [ SOLICITAR POR 1H ]                           │
└──────────────────────────────────────────────────────┘
```

### Tela 6 — Troca Solicitada com Sucesso

```text
┌──────────────────────────────────────────────────────┐
│ Hora de Quadra      Ofertas  Publicar  Saldo: 2h     │
├──────────────────────────────────────────────────────┤
│ (ok) Troca solicitada. Reservamos 1h do seu          │
│      saldo e Marina vai entrar em contato.           │
├──────────────────────────────────────────────────────┤
│ [1h]  Aulas de violão para iniciantes                │
│       Marina Alves, Asa Sul. Categoria: Aulas.       │
│       [ SOLICITADA ] (desabilitado)                  │
├──────────────────────────────────────────────────────┤
│ Saldo antes: 3h   Saldo depois: 2h                   │
└──────────────────────────────────────────────────────┘
```

### Descrição dos Elementos

| Elemento | Descrição | Estados |
|---|---|---|
| Saldo (`#saldo`) | Mostra as horas disponíveis; começa em 3h. | Atualizado a cada débito ou bônus |
| Modo demonstração (`#falha`) | Chave que simula falha de conexão. | Desligada (padrão) ou ligada |
| Filtros (`[data-f]`) | Cinco botões de categoria. | Ativo (`aria-pressed="true"`) ou inativo |
| Oferta (`li` em `#lista`) | Horas, título, ofertante, região, categoria e botão. | Disponível, "Solicitada" ou "Sua oferta" |
| Botão de solicitar | Reserva as horas da oferta. | Normal, desabilitado |
| Campos do formulário | Nome, e-mail, categoria, região, título, horas e descrição. | Neutro, válido (borda verde), inválido (borda vermelha com mensagem) |
| Contador (`#cont`) | Caracteres usados na descrição. | De 0/200 a 200/200 |
| Faixa de mensagem (`.banner`) | Informa o resultado da ação. | Carregando (spinner), erro (vermelha), sucesso (verde) |
| Botões do formulário | "Publicar oferta" e "Limpar formulário". | Normal, desabilitado durante o carregamento |

### Fluxo de Navegação

```text
Abertura (hero)
   ├── "Ver ofertas" ───────► Lista de ofertas ──► Filtro por categoria
   │                              │
   │                              └── "Solicitar por Nh" ──► Carregando ──► Sucesso
   │                                         │                       └────► Erro de conexão
   │                                         └── saldo menor que Nh ───────► Erro de saldo
   │
   └── "Publicar minha oferta" ──► Formulário vazio ──► Preenchido ──► Carregando ──► Sucesso
                                                │               │                └────► Erro de conexão
                                                │               └── campo inválido ───► Erro de validação
                                                └── "Limpar formulário" ──► Formulário vazio
```

### Critérios de Aceite

- [x] Arquivo `index.html` com CSS embutido entregue em `RF-FINAL01/`.
- [x] Seis telas representadas: vazio, preenchido, carregando, erro de validação, erro de saldo e sucesso.
- [x] HTML semântico (`header`, `nav`, `main`, `section`, `form`, `label`, `footer`).
- [x] CSS responsivo para 320px e 1024px.
- [x] Validação visual com borda verde e vermelha e mensagem por campo.
- [x] Spinner de carregamento nas duas ações assíncronas.
- [x] Todas as adições registradas na tabela ADD-01 a ADD-14.
- [ ] Gravação real das ofertas em banco de dados (fora do escopo do protótipo).

> O item não marcado representa uma pendência explícita da entrega e não deve ser apresentado como concluído.

---

## 5️ARQUITETURA E ADR (20%)

**Objetivo:** Descrever como o requisito será implementado.

### Arquitetura da Solução

```text
┌──────────────────────────────────────────────────────────┐
│ NAVEGADOR (abre RF-FINAL01/index.html direto)            │
├──────────────────────────────────────────────────────────┤
│ Interface: HTML5 semântico + CSS3                        │
│   cabeçalho | ofertas | formulário | mensagens           │
│            │ eventos do DOM                              │
│            ▼                                             │
│ Lógica: JavaScript puro                                  │
│   check()  solicitar()  tratador de envio  setFiltro()   │
│            │ lê e altera                                 │
│            ▼                                             │
│ Estado em memória                                        │
│   saldo | bonus | filtro | ofertas[ ]                    │
│            │ render()                                    │
│            ▼                                             │
│ (atualiza a Interface)                                   │
├──────────────────────────────────────────────────────────┤
│ Evolução prevista, fora do protótipo: API REST e banco   │
└──────────────────────────────────────────────────────────┘
```

### Padrão de Design Utilizado

**Estado único com renderização a partir do estado:** as variáveis `saldo`, `bonus`, `filtro` e `ofertas` concentram o estado; toda mudança chama `render()`, que redesenha a lista e o saldo. Os eventos do DOM (clique, digitação e envio) funcionam como o mecanismo de notificação (Observer).

### Fluxo de Dados

1. O morador age na interface (digita, clica ou envia o formulário).
2. O evento DOM aciona uma função de lógica (`check`, `solicitar` ou o tratador de envio).
3. A função valida as regras RN-103 a RN-108 e, se aprovado, altera o estado em memória.
4. `render()` lê o estado e atualiza a lista, o saldo e a faixa de mensagem.

### ADR-101: Arquivo Único com CSS e JavaScript Embutidos

**Status:** ACEITO

**Contexto:** o enunciado da avaliação exige HTML (página completa) com CSS embutido ou referenciado, entregue em um único ZIP, e o professor precisa abrir a página sem configurar nada.

**Decisão:** entregar um único `index.html` com `<style>` e `<script>` embutidos.

**Alternativas:**

- CSS e JavaScript em arquivos separados — não adotado, pois qualquer caminho quebrado derrubaria a página.
- Projeto com framework e etapa de build — não adotado, por exigir instalação.

**Consequências:** abre com dois cliques, sem dependências; arquivo único cresce com o tempo.

### ADR-102: JavaScript Puro com Estado em Memória

**Status:** ACEITO

**Contexto:** o requisito precisa de interação (validação, saldo, filtro), mas o protótipo não tem servidor.

**Decisão:** usar JavaScript sem framework, com o estado guardado em variáveis da página.

**Alternativas:**

- React ou Vue — não adotado, pelo custo de build para uma única tela.
- `localStorage` — não adotado nesta fase, para que cada abertura comece com o mesmo cenário de demonstração.

**Consequências:** simples e rápido; os dados se perdem ao recarregar a página.

### ADR-103: Validação em Tempo Real com Feedback Visual e Semântico

**Status:** ACEITO

**Contexto:** o formulário tem 7 campos e o morador precisa saber, no momento certo, o que corrigir.

**Decisão:** validar enquanto o morador digita (assim que o campo fica válido) e ao sair do campo; no envio, revalidar tudo, levar o foco ao primeiro erro e anunciar por `role="status"`.

**Alternativas:**

- Validação apenas no envio — não adotada, pois atrasa a correção.
- Validação nativa do navegador (`required`) — não adotada, pelas mensagens fora do padrão visual do site.

**Consequências:** correção imediata e acessível; as regras ficam duplicadas se houver backend no futuro.

### ADR-104: Moeda-Tempo com Reserva de Horas na Solicitação

**Status:** ACEITO

**Contexto:** é preciso evitar pedidos sem retorno e manter a troca justa entre os moradores.

**Decisão:** debitar as horas no momento da solicitação (reserva) e conceder bônus único na primeira oferta publicada.

**Alternativas:**

- Debitar apenas após a conclusão do serviço — não adotada no protótipo, por exigir confirmação das duas partes.
- Preço em reais — descartada, por contrariar a proposta do site.

**Consequências:** regra simples de demonstrar; a devolução das horas por cancelamento fica para a evolução.

### Tecnologias Escolhidas

| Camada | Tecnologia | Versão | Justificativa |
|---|---|---|---|
| Interface | HTML5 | Living Standard | Estrutura semântica e acessível |
| Estilo | CSS3 (Grid, Flexbox, variáveis) | Atual | Layout fluido e tema por variáveis |
| Lógica | JavaScript | ES2015+ | Interação sem dependências |
| Tipografia | Fontes do sistema (Rockwell, Georgia, system-ui) | — | Funciona offline, com alternativas em cada pilha |
| Documentação | Markdown (Template v12.2) | 12.2 | Padrão exigido pela disciplina |

---

## 6️⃣ QUALIDADE E CONFORMIDADE (10%)

**Objetivo:** Verificar se o documento e o protótipo seguem os padrões de qualidade definidos pelo template.

### Checklist de Qualidade

- [x] Estrutura compatível com o Template v12.2.
- [x] Identificação, atores, casos de uso, protótipos, arquitetura e qualidade presentes.
- [x] Markdown estruturado para renderização no GitHub.
- [x] Blocos de código com linguagem definida (`text`).
- [x] Diagramas ASCII legíveis e com quadros alinhados.
- [x] Nenhuma seção vazia ou pendente de preenchimento no conteúdo do requisito.
- [x] Referências internas consistentes: RF-FINAL01, UC-101 a UC-103, RN-101 a RN-110, RNF-101 a RNF-108, ADD-01 a ADD-14 e ADR-101 a ADR-104.
- [x] Arquivo `index.html` criado com CSS embutido.
- [x] Pendência registrada e visível.
- [ ] Persistência em banco de dados.

> A pendência é mantida visível para a evolução do projeto e não é contabilizada como funcionalidade concluída.

---

## 📊 RESUMO DE PONTUAÇÃO

| Tópico | Peso | Conteúdo entregue |
|---|---:|---|
| 1. Identificação do Requisito | 10% | RF-FINAL01, prioridade, complexidade, proposta inovadora e registro de adições |
| 2. Descrição e Atores | 15% | contexto, cinco benefícios e quatro atores com permissões |
| 3. Especificação de Casos de Uso | 25% | UC-101 a UC-103, RN-101 a RN-110 e RNF-101 a RNF-108 |
| 4. Protótipos/Telas (HTML+CSS) | 20% | `index.html`, seis telas, elementos, fluxo e critérios |
| 5. Arquitetura e ADR | 20% | componentes, padrão de design, fluxo de dados, ADR-101 a ADR-104 e tecnologias |
| 6. Qualidade e Conformidade | 10% | checklist e pendência |
| **TOTAL** | **100%** | **Estrutura completa para avaliação** |

> **Importante:** a tabela apresenta os pesos dos critérios, conforme o modelo. Ela não atribui antecipadamente nota 100/100 à entrega; a avaliação final cabe ao professor.

---

## PENDÊNCIAS E EVOLUÇÃO PREVISTA

1. Gravar ofertas, moradores e saldos em banco de dados, com API própria.
2. Permitir editar e cancelar ofertas e solicitações, devolvendo as horas reservadas.
3. Confirmar o serviço pelas duas partes antes de transferir as horas ao ofertante.
4. Criar o perfil de Coordenação da Comunidade para moderar ofertas.
5. Adicionar autenticação de moradores.

---

**Template v12.2 — Entrega Semanal de Requisitos**  
**Laboratório de Inovação Prof. Edilberto Silva — 2026**

*"Cada entrega vale 100%. Seja minucioso, justificado, exemplificado!"*

*"Fé, Força e Foco!"*
