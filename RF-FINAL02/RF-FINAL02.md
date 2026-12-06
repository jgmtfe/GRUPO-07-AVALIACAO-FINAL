# ENTREGA SEMANAL DE REQUISITOS

**Versão:** 12.2  
**Laboratório de Inovação -** Prof. Edilberto Silva — 2026  
**Formato:** Markdown  
**Valor Total da Entrega:** 100%  
**Data de Entrega:** 06/12/2026 (AVALIAÇÃO FINAL — RF-FINAL02)  
**Grupo:** [Grupo 07 Receitas Culinárias] — Grupo [07]  
**Integrantes:** [João Gabriel Bortoleto Guimarães (joao61928856@edu.df.senac.br) ; Breno de Moraes Simoes (breno61841136@edu.df.senac.br) ; Davi Feitoza Santos (davi58034846@edu.df.senac.br) Pedro Hnenrique de Freitas Ferreira (pedro60270686@edu.df.senac.br)]

---

## ESTRUTURA DE DIRETÓRIOS

```text
GRUPO-[07]-AVALIACAO-FINAL.zip
├── RF-FINAL01/
│   ├── RF-FINAL01.md
│   └── index.html
└── RF-FINAL02/
    ├── RF-FINAL02.md      (ESTE ARQUIVO - ENTREGAR)
    └── index.html         (OBRIGATÓRIO - ENTREGAR; CSS e JavaScript embutidos)
```

**Localização deste arquivo:**  
`RF-FINAL02/RF-FINAL02.md`

**Localização do Protótipo HTML+CSS:**  
`RF-FINAL02/index.html` — página completa do site **Caminho Livre**, com CSS embutido na tag `<style>` e JavaScript embutido na tag `<script>`. Para abrir, basta dar dois cliques no arquivo; não há instalação, servidor nem dependência externa.

---

## 1️IDENTIFICAÇÃO DO REQUISITO (10%)

### RF-FINAL02: Mapa Colaborativo de Acessibilidade — Avaliar Locais por Checklist e Calcular o Índice

**ID:** RF-FINAL02  
**Título:** Site "Caminho Livre" para avaliação colaborativa da acessibilidade de locais do Distrito Federal por checklist objetivo de seis itens, com Índice de Acessibilidade de 0 a 100, nível de confiança pelo número de avaliações e ajustes de leitura (tamanho do texto e alto contraste)  
**Tipo:** Requisito Funcional  
**Prioridade:** ALTA — é o requisito central do site: sem avaliações não existe índice, e sem índice a consulta não tem valor  
**Complexidade:** ALTA — estimado em 8 story points (checklist ponderado, cálculo do índice, consolidação de avaliações por local, três filtros e ajustes de leitura)  
**Status:** CONCLUÍDO (protótipo front-end navegável)  
**Data de Criação:** 06/12/2026  
**Última Atualização:** 06/12/2026

### Breve Descrição

O sistema permite que qualquer pessoa que tenha estado em um local avalie sua acessibilidade respondendo a seis perguntas objetivas (vaga, entrada sem degraus, portas largas, piso tátil, banheiro adaptado e sinalização). Cada resposta soma pontos e gera um índice de 0 a 100. Quando várias pessoas avaliam o mesmo local, o índice passa a ser a média das avaliações e ganha um selo de confiança. Quem consulta vê, antes de sair de casa, se o caminho é livre. Este requisito é **inédito**: não consta em nenhuma entrega semanal anterior do grupo.

### Proposta Inovadora

| Característica | Como o site inova |
|---|---|
| Checklist no lugar de estrelas | Estrelas medem opinião; o checklist mede fatos (existe rampa? o banheiro é adaptado?). Pessoas diferentes chegam ao mesmo resultado. |
| Índice ponderado | Cada item tem peso conforme o impacto no percurso (RN-201): a entrada sem degraus vale 25 pontos e a vaga reservada vale 10. |
| Confiança por quantidade | O local é "Em análise" com 1 avaliação, "Parcial" com 2 e "Verificado" com 3 ou mais (RN-205), o que evita decidir com base em um único relato. |
| Compromisso de presença | Só avalia quem confirma ter estado no local nos últimos 6 meses (RN-206). |
| Site acessível por construção | Botões A− e A+ para o tamanho do texto, modo de alto contraste, alvos de toque grandes e informação que nunca depende só da cor. |

### Registro de Adições e Alterações

Toda adição feita ao site está listada abaixo e ligada ao elemento do arquivo `index.html` e às regras que a sustentam.

| ID | Tipo | Elemento no `index.html` | Descrição | Referências |
|---|---|---|---|---|
| ADD-01 | Adição | `header.topo` | Cabeçalho com marca e grupo de ajustes de leitura. | UC-203 |
| ADD-02 | Adição | `button#menos` e `button#mais` | Botões A− e A+ que alteram o tamanho do texto de 90% a 150%, em passos de 10%. | RN-210, UC-203 |
| ADD-03 | Adição | `button#hc` | Alternância de alto contraste com `aria-pressed`. | RN-210, UC-203 |
| ADD-04 | Adição | `input#falha` | Chave de modo demonstração que simula falha de conexão no envio. | RN-209, UC-201 A3 |
| ADD-05 | Adição | `section.hero` e `ol.trilha` | Abertura com a proposta do site e os seis trechos do percurso com seus pontos. | RN-201 |
| ADD-06 | Adição | `ul#lista` | Lista de 5 locais fictícios de demonstração, cada um com anel de índice, região, tipo, faixa, selo de confiança e itens presentes ou ausentes. | RN-202 a RN-205, UC-202 |
| ADD-07 | Adição | `div.anel` | Anel de progresso em CSS (`conic-gradient`) que desenha o índice, nas cores verde, laranja e vermelha. | RN-204 |
| ADD-08 | Adição | `input#q` e `select#modo` | Busca por nome ou região e filtro por "Todos", "Verificados" ou "Índice 70 ou mais". | UC-202 |
| ADD-09 | Adição | `form#form` | Formulário de avaliação com nome do local, região, tipo, checklist, comentário e confirmação de presença. | RN-206 a RN-208, UC-201 |
| ADD-10 | Adição | `output#prev` | Índice da avaliação calculado ao vivo, a cada item marcado. | RN-201, RN-202 |
| ADD-11 | Adição | validação por campo | Borda verde e vermelha, mensagem abaixo do campo e contador de 0 a 200 caracteres no comentário. | RN-207 |
| ADD-12 | Adição | `div.banner` (`#status`) | Faixa de mensagem em três estados: carregando (spinner), erro (✖) e sucesso (✔). | RNF-202, UC-201 |
| ADD-13 | Adição | função `resumo()` | Consolidação das avaliações do mesmo local (nome e região) em um índice médio com faixa e confiança. | RN-202 a RN-205 |
| ADD-14 | Adição | `a.pulo`, `:focus-visible`, `role="status"`, `aria-label` | Link de pulo, foco visível, mensagens anunciadas e rótulo falado no anel de índice. | RNF-204 |
| ADD-15 | Adição | regras `@media` | Layout fluido com pontos de quebra em 720px e 1024px, desenhado a partir de 320px de largura. | RNF-203 |
| ADD-16 | Adição | função `esc()` | Escape de todo texto digitado antes de exibir na lista. | RN-211 |

---

## 2️ DESCRIÇÃO E ATORES (15%)

### Descrição Detalhada

**Por que este requisito existe?**

Pessoas com deficiência ou mobilidade reduzida costumam descobrir as barreiras de um local apenas ao chegar. O requisito existe para:

- permitir planejar o trajeto com informação confiável antes de sair de casa;
- substituir opiniões subjetivas por fatos verificáveis em um checklist padronizado;
- dar visibilidade a locais que já são acessíveis e pressão positiva sobre os que não são;
- reunir o conhecimento de quem frequenta o local em um único índice comparável;
- tornar o próprio site utilizável por quem tem baixa visão, com ajuste de texto e alto contraste.

### Contexto do Negócio

O **Caminho Livre** funciona como um mapa feito pela comunidade. Quem esteve em um local avalia; quem vai ao local consulta. O índice de 0 a 100 resume a acessibilidade e a confiança mostra quantas pessoas o sustentam. Os locais e avaliações do protótipo são fictícios.

### Atores do Sistema

#### 1. AVALIADOR — Ator Principal

- **Papel:** registrar o que encontrou de acessibilidade em um local que visitou.
- **Responsabilidade:** marcar apenas o que viu funcionando e confirmar que esteve no local nos últimos 6 meses.
- **Permissões:**
  - CREATE (enviar avaliação)
  - READ (consultar locais e índices)
  - UPDATE (alterar avaliações enviadas)
  - DELETE (apagar avaliações)

#### 2. CONSULENTE — Ator Principal

- **Papel:** pesquisar locais e decidir se o percurso é viável para si ou para quem acompanha.
- **Responsabilidade:** considerar o selo de confiança ao interpretar o índice.
- **Permissões:**
  - READ (buscar, filtrar e ler detalhes)
  - CREATE, UPDATE, DELETE

Uma pessoa costuma exercer os dois papéis em momentos diferentes.

#### 3. SISTEMA — Ator Automático

- **Papel:** validar o formulário, calcular o índice, consolidar avaliações por local, definir faixa e confiança e exibir os estados de carregamento, erro e sucesso.
- **Responsabilidade:** impedir avaliações incompletas, sem confirmação de presença ou repetidas para o mesmo local na sessão.
- **Permissões:**
  - Todas as operações sobre o estado da página

#### 4. MODERAÇÃO — Ator Secundário (evolução prevista)

- **Papel:** analisar avaliações denunciadas e tratar abusos.
- **Responsabilidade:** retirar avaliações falsas ou ofensivas.
- **Permissões:**
  - CREATE, READ, UPDATE, DELETE (previsto; não implementado no protótipo)

---

## 3️ESPECIFICAÇÃO DE CASOS DE USO (25%)

**Objetivo:** Descrever detalhadamente como o requisito é executado.

### UC-201: Avaliar a Acessibilidade de um Local

#### Pré-Condições

- Página `index.html` aberta no navegador.
- Formulário "Avaliar a acessibilidade de um local" disponível.
- JavaScript habilitado.

#### Pós-Condições — Sucesso

- Avaliação somada ao local existente ou novo local criado no topo da lista.
- Índice, faixa e confiança do local recalculados.
- Formulário limpo e mensagem de confirmação exibida.

#### Pós-Condições — Falha

- Mensagem de erro exibida em faixa com o símbolo ✖.
- Nenhuma avaliação registrada.
- Dados preenchidos preservados no formulário.

#### Fluxo Principal

1. Avaliador clica em "Avalie o primeiro local" ou rola até a seção de avaliação.
2. Sistema exibe o formulário vazio, com índice 0 de 100 e contador 0/200 (Tela 1).
3. Avaliador informa o nome do local.
4. Avaliador escolhe a região administrativa e o tipo de local.
5. Avaliador marca no checklist os itens que encontrou.
6. Sistema recalcula e exibe o índice da avaliação a cada item marcado (Tela 2).
7. Avaliador escreve o que ajudou ou atrapalhou.
8. Avaliador marca "Estive neste local nos últimos 6 meses".
9. Avaliador clica em "Enviar avaliação".
10. Sistema valida os campos, desabilita o botão e exibe "Enviando sua avaliação" com spinner (Tela 3).
11. Sistema soma a avaliação ao local (ou cria o local) e recalcula índice, faixa e confiança.
12. Sistema limpa o formulário, atualiza a lista e exibe a confirmação com o novo índice (Tela 6).

#### Fluxo Alternativo A1: Campo inválido

10a.1. Sistema marca cada campo inválido com borda vermelha e mostra a mensagem abaixo dele.  
10a.2. Sistema exibe a faixa "Revise N campos destacados antes de enviar" (Tela 4).  
10a.3. Sistema leva o foco ao primeiro campo inválido e não registra nada.

#### Fluxo Alternativo A2: Local já avaliado na sessão

10b.1. Sistema encontra o mesmo local (nome e região) entre os já avaliados na sessão (RN-208).  
10b.2. Sistema exibe "Você já avaliou este local nesta sessão" e destaca o campo de nome.  
10b.3. Avaliador escolhe outro local ou consulta este na lista.

#### Fluxo Alternativo A3: Falha de conexão (modo demonstração)

11a.1. Com a chave de demonstração ligada, sistema conclui o carregamento com erro.  
11a.2. Sistema exibe "Não foi possível conectar ao servidor" e mantém a avaliação no formulário.  
11a.3. Avaliador desliga a chave ou tenta novamente.

#### Fluxo Alternativo A4: Limpar formulário

2a.1. Avaliador clica em "Limpar formulário".  
2a.2. Sistema apaga valores, bordas e mensagens e volta o índice da avaliação para 0.

### UC-202: Consultar Locais e Índice de Acessibilidade

#### Pré-Condições

- Página aberta e lista de locais carregada.

#### Pós-Condições — Sucesso

- Locais que atendem à busca e ao filtro exibidos com índice, faixa, confiança e itens.

#### Pós-Condições — Falha

- Mensagem de lista vazia exibida com link para avaliar um local.

#### Fluxo Principal

1. Consulente acessa a seção "Locais avaliados".
2. Sistema exibe todos os locais, cada um com anel de índice, nome, região, tipo e número de avaliações.
3. Sistema colore o anel: verde (75 ou mais), laranja (de 40 a 74) ou vermelho (abaixo de 40).
4. Sistema exibe, ao lado do nome, a faixa em texto e o selo de confiança.
5. Sistema lista os seis itens, com ✔ para presente e ✖ para ausente (RN-203).
6. Consulente digita parte do nome do local ou da região no campo de busca.
7. Sistema refaz a lista a cada letra digitada.
8. Consulente escolhe "Somente verificados" ou "Índice 70 ou mais" em "Mostrar".
9. Sistema aplica busca e filtro juntos e atualiza a lista.

#### Fluxo Alternativo A1: Nenhum resultado

7a.1. Sistema exibe "Nenhum local encontrado com esse filtro" com link para "Avalie o primeiro local".

#### Fluxo Alternativo A2: Local com uma só avaliação

4a.1. Sistema exibe o selo "Em análise" e o consulente entende que o índice ainda tem pouca sustentação (RN-205).

#### Fluxo Alternativo A3: Leitor de tela

2a.1. Sistema fornece ao anel o rótulo falado "Índice N de 100", para que a informação não dependa da cor ou do desenho.

### UC-203: Ajustar a Leitura (Tamanho do Texto e Alto Contraste)

#### Pré-Condições

- Página aberta.

#### Pós-Condições — Sucesso

- Texto maior ou menor, e/ou página em alto contraste, até o recarregamento.

#### Pós-Condições — Falha

- Tamanho mantido no limite quando o consulente tenta passar de 150% ou ficar abaixo de 90%.

#### Fluxo Principal

1. Consulente localiza o grupo "Ajustes de leitura" no cabeçalho.
2. Consulente clica em "A+".
3. Sistema aumenta o tamanho do texto em 10 pontos percentuais.
4. Sistema redimensiona toda a página, pois os tamanhos usam unidades relativas.
5. Consulente clica em "A−".
6. Sistema reduz o tamanho do texto em 10 pontos percentuais.
7. Consulente clica em "Alto contraste".
8. Sistema aplica fundo preto, texto branco e destaque amarelo.
9. Sistema marca o botão com `aria-pressed="true"`.
10. Consulente clica novamente para voltar ao tema normal.

#### Fluxo Alternativo A1: Limite máximo

3a.1. Com o texto em 150%, sistema mantém o tamanho e não aumenta mais.

#### Fluxo Alternativo A2: Limite mínimo

6a.1. Com o texto em 90%, sistema mantém o tamanho e não reduz mais.

#### Fluxo Alternativo A3: Uso por teclado

2a.1. Consulente usa Tab para chegar aos botões e Enter ou Espaço para acioná-los, com contorno de foco visível.

### Regras de Negócio (RN)

**RN-201:** O checklist tem seis itens fixos com pesos que somam 100: entrada sem degraus ou com rampa (25), banheiro adaptado (20), portas com 80 cm ou mais (15), piso tátil (15), sinalização em braille, Libras ou alto contraste (15) e vaga reservada (10).  
**RN-202:** O índice de uma avaliação é a soma dos pesos dos itens marcados; o índice do local é a média arredondada dos índices de suas avaliações.  
**RN-203:** Um item aparece como presente (✔) quando pelo menos metade das avaliações do local o marcou; caso contrário, aparece como ausente (✖).  
**RN-204:** Faixas do índice: 75 ou mais, "Caminho livre"; de 40 a 74, "Atenção"; abaixo de 40, "Barreiras".  
**RN-205:** Confiança pelo número de avaliações: 1, "Em análise"; 2, "Parcial"; 3 ou mais, "Verificado".  
**RN-206:** A avaliação só é enviada se o avaliador confirmar que esteve no local nos últimos 6 meses.  
**RN-207:** Validação dos campos: nome do local de 3 a 60 caracteres; comentário de 10 a 200 caracteres; região e tipo de local obrigatórios.  
**RN-208:** Um local é identificado pelo nome (sem diferenciar maiúsculas) e pela região; avaliar um local existente soma a avaliação, e a mesma pessoa avalia o mesmo local uma única vez por sessão.  
**RN-209:** Em caso de falha simulada, a lista e os índices permanecem como estavam antes do envio.  
**RN-210:** O tamanho do texto varia de 90% a 150%, em passos de 10%, e o alto contraste usa fundo preto, texto branco e destaque amarelo.  
**RN-211:** Todo texto digitado é exibido como texto puro, nunca interpretado como HTML.  
**RN-212:** Nenhuma informação depende somente da cor: faixas e itens usam também texto e os símbolos ✔ e ✖.

### Requisitos Não-Funcionais (RNF)

**RNF-201:** A validação e o índice da avaliação devem responder a cada digitação ou marcação, sem recarregar a página.  
**RNF-202:** O envio simulado deve mostrar carregamento visível de 1,2 s, com spinner.  
**RNF-203:** O layout deve funcionar de 320px a 1024px ou mais, sem rolagem horizontal, com pontos de quebra em 720px e 1024px.  
**RNF-204:** A interface deve seguir os princípios da WCAG 2.1 nível AA: rótulos associados aos campos, foco visível, link de pulo, mensagens com `role="status"` e anel com texto alternativo.  
**RNF-205:** Os alvos de toque (botões, itens do checklist e campos) devem ter altura mínima de 44px.  
**RNF-206:** O protótipo deve abrir offline, direto do arquivo, sem CDN, fontes remotas ou bibliotecas externas.  
**RNF-207:** A entrega deve ser um único `index.html` com CSS e JavaScript embutidos, conforme o enunciado.  
**RNF-208:** A animação do spinner e a rolagem suave devem respeitar `prefers-reduced-motion`.

---

## 4️PROTÓTIPOS/FLUXOS DE TELAS (HTML+CSS) (20%)

**Objetivo:** Visualizar como o requisito aparece na interface por meio do protótipo HTML+CSS.

**Arquivo entregue:** `RF-FINAL02/index.html` (página completa, CSS e JavaScript embutidos).

### Tela 1 — Formulário Vazio (Estado Inicial)

```text
┌──────────────────────────────────────────────────────────┐
│ Avaliar a acessibilidade de um local                     │
├──────────────────────────────────────────────────────────┤
│ Nome do local    [                          ]            │
│ Região           [ Selecione              v ]            │
│ Tipo de local    [ Selecione              v ]            │
│ O que você encontrou no local?                           │
│  [ ] Vaga reservada perto da entrada                     │
│  [ ] Entrada sem degraus ou com rampa                    │
│  [ ] Portas com 80 cm ou mais                            │
│  [ ] Piso tátil até o atendimento                        │
│  [ ] Banheiro adaptado                                   │
│  [ ] Sinalização em braille, Libras ou alto contraste    │
│ Índice desta avaliação: 0 de 100                         │
│ Comentário       [                          ]            │
│                   0/200                                  │
│  [ ] Estive neste local nos últimos 6 meses              │
├──────────────────────────────────────────────────────────┤
│ [ ENVIAR AVALIAÇÃO ]   [ LIMPAR FORMULÁRIO ]             │
└──────────────────────────────────────────────────────────┘
```

### Tela 2 — Formulário Preenchido (Validação Visual e Índice ao Vivo)

```text
┌──────────────────────────────────────────────────────────┐
│ Avaliar a acessibilidade de um local                     │
├──────────────────────────────────────────────────────────┤
│ Nome do local    [Mercadinho da 405         ] (ok)       │
│ Região           [ Asa Sul                v ] (ok)       │
│ Tipo de local    [ Comércio               v ] (ok)       │
│ O que você encontrou no local?                           │
│  [x] Vaga reservada perto da entrada                     │
│  [x] Entrada sem degraus ou com rampa                    │
│  [x] Portas com 80 cm ou mais                            │
│  [ ] Piso tátil até o atendimento                        │
│  [x] Banheiro adaptado                                   │
│  [x] Sinalização em braille, Libras ou alto contraste    │
│ Índice desta avaliação: 85 de 100                        │
│ Comentário: Rampa larga e banheiro com barras. (ok)      │
│                   34/200                                 │
│  [x] Estive neste local nos últimos 6 meses (ok)         │
├──────────────────────────────────────────────────────────┤
│ [ ENVIAR AVALIAÇÃO ]   [ LIMPAR FORMULÁRIO ]             │
└──────────────────────────────────────────────────────────┘
```

### Tela 3 — Carregando (Processando)

```text
┌──────────────────────────────────────────────────────────┐
│ Avaliar a acessibilidade de um local                     │
├──────────────────────────────────────────────────────────┤
│ [spinner girando]  Enviando sua avaliação                │
│ Campos e checklist mantidos na tela.                     │
├──────────────────────────────────────────────────────────┤
│ [ ENVIAR AVALIAÇÃO ] desabilitado durante a espera       │
└──────────────────────────────────────────────────────────┘
```

### Tela 4 — Erro de Validação

```text
┌──────────────────────────────────────────────────────────┐
│ Avaliar a acessibilidade de um local                     │
├──────────────────────────────────────────────────────────┤
│ (X) Revise 2 campos destacados antes de enviar.          │
├──────────────────────────────────────────────────────────┤
│ Nome do local    [ba                        ] (erro)     │
│    Informe o nome do local com 3 a 60 caracteres.        │
│ Região           [ Asa Sul                v ] (ok)       │
│  [ ] Estive neste local nos últimos 6 meses (erro)       │
│    Confirme que esteve no local nos últimos 6 meses.     │
├──────────────────────────────────────────────────────────┤
│ [ ENVIAR AVALIAÇÃO ]   [ LIMPAR FORMULÁRIO ]             │
└──────────────────────────────────────────────────────────┘
```

### Tela 5 — Lista de Locais com Índice e Confiança

```text
┌──────────────────────────────────────────────────────────┐
│ Locais avaliados                                         │
├──────────────────────────────────────────────────────────┤
│ Buscar [                  ]  Mostrar [Todos os locais v] │
├──────────────────────────────────────────────────────────┤
│ ( 88 )  Biblioteca Comunitária da Quadra                 │
│         Asa Norte, Educação. 4 avaliações.               │
│         Caminho livre   [Verificado]                     │
│         Itens presentes: os seis                         │
├──────────────────────────────────────────────────────────┤
│ ( 50 )  Clínica Bem Viver                                │
│         Taguatinga, Saúde. 2 avaliações.                 │
│         Atenção   [Parcial]                              │
│         Itens presentes: vaga, entrada, banheiro         │
├──────────────────────────────────────────────────────────┤
│ ( 15 )  Padaria Pão de Quadra                            │
│         Asa Sul, Comércio. 1 avaliação.                  │
│         Barreiras   [Em análise]                         │
│         Itens presentes: portas largas                   │
└──────────────────────────────────────────────────────────┘
```

### Tela 6 — Avaliação Registrada com Sucesso

```text
┌──────────────────────────────────────────────────────────┐
│ Locais avaliados                                         │
├──────────────────────────────────────────────────────────┤
│ (ok) Avaliação registrada. Clínica Bem Viver agora       │
│      tem 3 avaliações e índice 67.                       │
├──────────────────────────────────────────────────────────┤
│ ( 67 )  Clínica Bem Viver                                │
│         Taguatinga, Saúde. 3 avaliações.                 │
│         Atenção   [Verificado]                           │
│         Itens presentes: vaga, entrada, banheiro         │
├──────────────────────────────────────────────────────────┤
│ Antes: 2 avaliações, índice 50   Depois: 3, índice 67    │
└──────────────────────────────────────────────────────────┘
```

### Descrição dos Elementos

| Elemento | Descrição | Estados |
|---|---|---|
| Ajustes de leitura | Botões A−, A+ e "Alto contraste". | Normal; alto contraste ligado (`aria-pressed="true"`) |
| Modo demonstração (`#falha`) | Chave que simula falha de conexão no envio. | Desligada (padrão) ou ligada |
| Trilha (`ol.trilha`) | Seis trechos do percurso com seus pontos. | Fixo |
| Busca (`#q`) e filtro (`#modo`) | Procuram por nome ou região e filtram por confiança ou índice. | Vazio, com texto, sem resultado |
| Anel de índice (`.anel`) | Mostra o índice de 0 a 100 em círculo. | Verde, laranja ou vermelho |
| Selo de confiança (`.sel`) | Em análise, Parcial ou Verificado. | Muda com o número de avaliações |
| Itens do local (`.c`) | Seis itens com ✔ presente ou ✖ falta. | Presente ou ausente |
| Campos do formulário | Local, região, tipo, comentário e confirmação. | Neutro, válido (borda verde), inválido (borda vermelha com mensagem) |
| Checklist | Seis caixas de marcação com os itens avaliados. | Marcado ou desmarcado |
| Índice da avaliação (`#prev`) | Soma dos itens marcados, ao vivo. | De 0 a 100 |
| Faixa de mensagem (`.banner`) | Informa o resultado do envio. | Carregando (spinner), erro (✖), sucesso (✔) |
| Botões do formulário | "Enviar avaliação" e "Limpar formulário". | Normal, desabilitado durante o carregamento |

### Fluxo de Navegação

```text
Abertura (hero + trilha)
   │
   ├── Locais avaliados ──► Busca por nome ou região ──► Filtro de confiança ou índice
   │                              └── sem resultado ──► "Avalie o primeiro local"
   │
   ├── Avaliar um local ──► Formulário vazio ──► Preenchido ──► Carregando ──► Sucesso (lista atualizada)
   │                              │                   │                └────► Erro de conexão
   │                              │                   └── campo inválido ───► Erro de validação
   │                              │                   └── local já avaliado ─► Erro de repetição
   │                              └── "Limpar formulário" ──► Formulário vazio
   │
   └── Ajustes de leitura ──► A− / A+ (90% a 150%) e Alto contraste
```

### Critérios de Aceite

- [x] Arquivo `index.html` com CSS embutido entregue em `RF-FINAL02/`.
- [x] Seis telas representadas: vazio, preenchido, carregando, erro, lista de locais e sucesso.
- [x] HTML semântico (`header`, `main`, `section`, `form`, `fieldset`, `legend`, `label`, `footer`).
- [x] CSS responsivo para 320px e 1024px.
- [x] Validação visual com borda verde e vermelha e mensagem por campo.
- [x] Spinner de carregamento no envio da avaliação.
- [x] Índice calculado ao vivo e consolidado por local.
- [x] Alto contraste e ajuste de tamanho do texto.
- [x] Todas as adições registradas na tabela ADD-01 a ADD-16.
- [ ] Gravação real das avaliações em banco de dados (fora do escopo do protótipo).

> O item não marcado representa uma pendência explícita da entrega e não deve ser apresentado como concluído.

---

## 5️ARQUITETURA E ADR (20%)

**Objetivo:** Descrever como o requisito será implementado.

### Arquitetura da Solução

```text
┌──────────────────────────────────────────────────────────────┐
│ NAVEGADOR (abre RF-FINAL02/index.html direto)                │
├──────────────────────────────────────────────────────────────┤
│ Interface: HTML5 + CSS3 (tema normal e alto contraste)       │
│   ajustes | busca | lista | formulário | mensagens           │
│            │ eventos do DOM                                  │
│            ▼                                                 │
│ Lógica: JavaScript puro                                      │
│   prev()  check()  resumo()  render()  ap()                  │
│            │ lê e altera                                     │
│            ▼                                                 │
│ Estado em memória                                            │
│   locais[ ] com as avaliações | avaliados (Set)              │
│            │ resumo() e render()                             │
│            ▼                                                 │
│ (atualiza a Interface)                                       │
├──────────────────────────────────────────────────────────────┤
│ Evolução prevista, fora do protótipo: API REST e banco       │
└──────────────────────────────────────────────────────────────┘
```

### Padrão de Design Utilizado

**Estado único com renderização a partir do estado:** o vetor `locais` guarda cada local e o texto de suas avaliações (por exemplo, `vrptb` indica vaga, rampa, portas, piso tátil e banheiro). A função `resumo()` deriva dele índice, faixa, confiança e itens presentes, e `render()` redesenha a lista. Os eventos do DOM (digitação, marcação, clique e envio) funcionam como o mecanismo de notificação (Observer).

### Fluxo de Dados

1. O avaliador marca itens ou digita no formulário.
2. O evento DOM aciona `prev()` ou `check()`, que atualizam o índice ao vivo e as bordas.
3. No envio, o tratador valida as regras RN-206 a RN-208 e acrescenta a avaliação ao vetor `locais`.
4. `resumo()` recalcula índice, faixa e confiança do local, e `render()` atualiza a lista e a faixa de mensagem.

### ADR-201: Checklist Ponderado no Lugar de Notas por Estrelas

**Status:** ACEITO

**Contexto:** notas por estrelas misturam opinião e fato, e dois avaliadores podem dar notas muito diferentes ao mesmo local acessível.

**Decisão:** substituir as estrelas por seis perguntas objetivas com pesos, cuja soma é o Índice de Acessibilidade (RN-201 e RN-202).

**Alternativas:**

- Nota de 1 a 5 estrelas — não adotada, por ser subjetiva.
- Checklist sem pesos — não adotada, por tratar a vaga reservada e a entrada sem degraus como se tivessem o mesmo impacto.

**Consequências:** resultado comparável entre locais, fácil de explicar; os pesos refletem uma escolha do grupo e devem ser revistos com a comunidade.

### ADR-202: Índice Derivado de Avaliações Brutas

**Status:** ACEITO

**Contexto:** o mesmo local recebe várias avaliações e o índice precisa mudar quando chega uma nova.

**Decisão:** guardar cada avaliação como texto de itens marcados e calcular índice, faixa, confiança e itens presentes sempre que a lista é desenhada.

**Alternativas:**

- Guardar apenas o índice final do local — não adotada, pois impediria recalcular a média.
- Guardar contadores por item — não adotada, por ocultar o histórico de cada avaliação.

**Consequências:** média sempre correta, regras de faixa e confiança em um só lugar; o cálculo se repete a cada desenho da lista, sem custo perceptível para poucos locais.

### ADR-203: Acessibilidade como Requisito de Primeira Classe

**Status:** ACEITO

**Contexto:** um site sobre acessibilidade que seja inacessível perderia a credibilidade e excluiria o público que deseja atender.

**Decisão:** usar fonte legível (Verdana como alternativa à Atkinson Hyperlegible), tamanhos em `rem`, alvos de toque de 44px, símbolos ✔ e ✖ além da cor, ajustes A−, A+ e alto contraste por variáveis CSS, e `role="status"` nas mensagens.

**Alternativas:**

- Delegar o zoom ao navegador — não adotada, por não atender quem não sabe usá-lo.
- Entregar a versão acessível depois — não adotada, por contrariar a proposta do site.

**Consequências:** público-alvo atendido desde a primeira versão; exige testar dois temas a cada alteração visual.

### ADR-204: Arquivo Único com CSS e JavaScript Embutidos e Estado em Memória

**Status:** ACEITO

**Contexto:** o enunciado exige HTML (página completa) com CSS embutido ou referenciado, em um único ZIP, e o protótipo não tem servidor.

**Decisão:** entregar um único `index.html` com `<style>` e `<script>` embutidos, em JavaScript puro, com os dados em memória.

**Alternativas:**

- Arquivos separados e framework com build — não adotados, por exigirem instalação e caminhos.
- `localStorage` — não adotado nesta fase, para que cada abertura mostre o mesmo cenário de demonstração.

**Consequências:** abre com dois cliques, sem dependências; as avaliações se perdem ao recarregar a página.

### Tecnologias Escolhidas

| Camada | Tecnologia | Versão | Justificativa |
|---|---|---|---|
| Interface | HTML5 | Living Standard | Estrutura semântica, com `fieldset`, `legend` e `output` |
| Estilo | CSS3 (Grid, Flexbox, variáveis, `conic-gradient`) | Atual | Tema normal e de alto contraste por variáveis; anel de índice sem imagens |
| Lógica | JavaScript | ES2015+ | Cálculo do índice e interação sem dependências |
| Tipografia | Fontes do sistema (Atkinson Hyperlegible se instalada, Verdana e Tahoma) | — | Alta legibilidade e funcionamento offline |
| Documentação | Markdown (Template v12.2) | 12.2 | Padrão exigido pela disciplina |

---

## 6️QUALIDADE E CONFORMIDADE (10%)

**Objetivo:** Verificar se o documento e o protótipo seguem os padrões de qualidade definidos pelo template.

### Checklist de Qualidade

- [x] Estrutura compatível com o Template v12.2.
- [x] Identificação, atores, casos de uso, protótipos, arquitetura e qualidade presentes.
- [x] Markdown estruturado para renderização no GitHub.
- [x] Blocos de código com linguagem definida (`text`).
- [x] Diagramas ASCII legíveis e com quadros alinhados.
- [x] Nenhuma seção vazia ou pendente de preenchimento no conteúdo do requisito.
- [x] Referências internas consistentes: RF-FINAL02, UC-201 a UC-203, RN-201 a RN-212, RNF-201 a RNF-208, ADD-01 a ADD-16 e ADR-201 a ADR-204.
- [x] Arquivo `index.html` criado com CSS embutido.
- [x] Pendência registrada e visível.
- [ ] Persistência em banco de dados.

> A pendência é mantida visível para a evolução do projeto e não é contabilizada como funcionalidade concluída.

---

## RESUMO DE PONTUAÇÃO

| Tópico | Peso | Conteúdo entregue |
|---|---:|---|
| 1. Identificação do Requisito | 10% | RF-FINAL02, prioridade, complexidade, proposta inovadora e registro de adições |
| 2. Descrição e Atores | 15% | contexto, cinco benefícios e quatro atores com permissões |
| 3. Especificação de Casos de Uso | 25% | UC-201 a UC-203, RN-201 a RN-212 e RNF-201 a RNF-208 |
| 4. Protótipos/Telas (HTML+CSS) | 20% | `index.html`, seis telas, elementos, fluxo e critérios |
| 5. Arquitetura e ADR | 20% | componentes, padrão de design, fluxo de dados, ADR-201 a ADR-204 e tecnologias |
| 6. Qualidade e Conformidade | 10% | checklist e pendência |
| **TOTAL** | **100%** | **Estrutura completa para avaliação** |

> **Importante:** a tabela apresenta os pesos dos critérios, conforme o modelo. Ela não atribui antecipadamente nota 100/100 à entrega; a avaliação final cabe ao professor.

---

## PENDÊNCIAS E EVOLUÇÃO PREVISTA

1. Gravar locais e avaliações em banco de dados, com API própria.
2. Permitir fotos e comprovações em cada avaliação.
3. Criar o perfil de Moderação para tratar denúncias.
4. Mostrar os locais em mapa, com busca por proximidade.
5. Rever os pesos do checklist em conjunto com pessoas com deficiência.

---

**Template v12.2 — Entrega Semanal de Requisitos**  
**Laboratório de Inovação Prof. Edilberto Silva — 2026**

*"Cada entrega vale 100%. Seja minucioso, justificado, exemplificado!"*

*"Fé, Força e Foco!"*
