---
name: vsl-01-pesquisa
description: ETAPA 1 do pipeline de VSL (offer-first). Transforma um input cru (briefing superficial ou transcrição de conversa com o cliente) no Núcleo Criativo preenchido + Dossiê de Pesquisa, com mineração semântica via Claude in Chrome das palavras reais do avatar, a Jornada do Avatar completa (Contexto, Conflito, Fundo do Poço, Topo da Montanha), o Problema Desnecessário, a Oportunidade Única, o Banco de Provas e o Eixo Sonho-Medo. Entrega a seção-contrato mestre Insumos para a VSL que alimenta a vsl-02-oferta e toda a VSL. Use SEMPRE que quiser iniciar uma VSL, pesquisar nicho ou avatar, preencher o núcleo criativo, montar a jornada do avatar, minerar comentários e campo semântico, ou levantar dores e desejos do público. Acione ao ouvir pesquisa pra VSL, começar uma VSL, monta a jornada do avatar, preenche o núcleo criativo, minera os comentários, quero entender o avatar, nova VSL.
---

# vsl-01-pesquisa — A fundação emocional da VSL

Esta é a **Etapa 1** do pipeline de VSL. Ela recebe pouco e entrega muito: de um **input cru** do usuário (um briefing superficial do projeto, ou a transcrição de uma conversa com o cliente) ela gera **toda a fundação** que as próximas etapas vão consumir.

O usuário **não preenche** o Núcleo Criativo — quem preenche é você. O usuário dá a visão geral (nicho, mercado, ideia primordial do produto) e você constrói o resto.

O pipeline é **offer-first**: o dossiê alimenta diretamente a `vsl-02-oferta` e serve de base pra **toda** a VSL (oferta, construção do produto, tese, corpo, lead). Por isso ele não termina em "informação": termina em **insumos prontos pra virar a Oferta e tudo o que vem depois**.

## Princípio fundador

Toda essa pesquisa existe pra alcançar **um único objetivo emocional**:

> **Vender um sonho e plantar uma semente de medo.**

A VSL precisa causar um desconforto tão preciso que gere no avatar uma **vontade visceral de não continuar mais no estado em que ele está**. Pra plantar esse desconforto com cirurgia, você precisa entender o **mundo atual do avatar** mais fundo do que ele mesmo entende — os sentimentos por trás de cada ação do dia, os conflitos que tiram o sono, o pior cenário possível, e o sonho do outro lado.

Três regras inegociáveis:

1. **Palavra do avatar, não a sua — TRAVA DURA.** O campo semântico (frases de dor, desejo e objeção) vem de fonte real minerada — comentários, CSV, dados colados — nas palavras dele, não nas suas. **Inventar frase do avatar é proibido.** Toda frase do banco semântico carrega a tag da fonte de onde veio. Sem nenhuma fonte real disponível (Chrome indisponível E sem CSV/colado), a skill **NÃO produz o dossiê** — ela para e pede. Ver o portão na Fase 2.
2. **Sentimento amarrado à ação.** Nada de descrição neutra. Cada cena do dia do avatar vem com o que ele *sente* naquela ação. Sem sentimento, a cena ainda não está pronta.
3. **Respeite o que é cru de propósito.** Mecanismo único e tese do produto chegam crus e ficam crus — não invente mecanismo nem promessa de produto que o cliente não definiu. Marque como `[A DEFINIR — etapa de oferta]` e siga.

## Profundidade — o padrão sênior (não-negociável)

Pesquisa rasa gera VSL júnior, por melhor que seja o redator. Antes de fechar o dossiê, aplique e passe na barra de `references/profundidade-senior.md`:
- **Nível de sofisticação do mercado (Schwartz 1–5)** e **nível de consciência** — definem por onde a VSL pode liderar sem soar batida.
- **Dor em 4 camadas:** funcional → social → identidade → existencial. Não pare na superfície.
- **Arquivo das 3 da Manhã:** o pensamento intrusivo literal que tira o sono (mín. 5, minerados).
- **Teardown das tentativas falhas:** por que EXATAMENTE cada solução anterior falhou (munição da tese).
- **Cadeia de crenças** a derrubar até a conclusão inevitável.
- **Prova com fonte real** (mín. 8) — nada de "estudo mostra" fantasma; marque o que falta como `[falta fonte]`.
- **Espaço vazio dos concorrentes** + **anti-clichê do nicho** (evite a primeira imagem óbvia).

Cumpra os volumes mínimos e rode a **auto-auditoria de 10 perguntas**. Se reprovar, cave mais — não avance. Esta barra vale tanto no modo guiado quanto no autônomo.

## Input esperado

Aceite qualquer um destes, sozinho ou combinado:
- **Briefing superficial:** nicho, mercado, ideia primordial do produto, expert.
- **Transcrição de conversa com o cliente:** extraia dela tudo que der pro Núcleo Criativo (história do expert, visão de mercado, oferta).
- **CSV de pesquisa de público-alvo** (opcional): respostas reais de pesquisa. Quando existir, é **fonte primária** de campo semântico — mais forte que qualquer suposição.

Se faltar o mínimo (nicho + ideia do produto + quem é o expert), faça **2–3 perguntas objetivas** e siga. Não trave a skill esperando o briefing perfeito.

## Fluxo de trabalho

Trabalhe nesta ordem. As fases de pesquisa usam **Claude in Chrome** de forma ativa e autônoma — não peça permissão a cada passo, colete.

### Fase 0 — Briefing (input cru → Núcleo Criativo)
Leia o input cru e **preencha o Núcleo Criativo** (template em `references/nucleo-criativo-template.md`): guias Expert, Mercado, Persona e Oferta. Preencha tudo que o input permitir. O que depende de pesquisa (campo semântico, dores profundas, concorrentes) fica marcado `[PESQUISAR]` pra ser preenchido nas Fases 2–4. O que é cru de propósito (mecanismo único, tese) fica `[A DEFINIR — etapa de oferta]`. Nunca invente pra preencher.

**Colete os materiais do produto já aqui.** A construção do produto (`vsl-03`) e a oferta (`vsl-04`) vão precisar de *como o método realmente funciona* — e isso quase nunca está no briefing de avatar. Na conversa inicial, peça e guarde qualquer material que explique o produto: **sales page antiga, VSL antiga, descrição do método, estrutura do produto**. Salve na pasta do projeto e registre no contrato (campo "Materiais do Produto"). Se o cliente não tiver agora, avise que serão necessários **antes** das etapas 03 e 04, e marque o campo como `[pendente — solicitar antes da vsl-03]`.

### Fase 1 — Absorção + CSV
Releia o Núcleo Criativo preenchido e marque o que está sólido vs. o que ainda é suposição. Se houver **CSV**, processe-o: cruze as respostas pra achar padrões de linguagem, dor, desejo e objeção, e extraia as **frases reais** mais recorrentes. O CSV entra no banco semântico como fonte primária.

### Fase 2 — Mineração semântica (PORTÃO DURO)
Siga o playbook em `references/mineracao-semantica-chrome.md`. Vá às fontes do nicho (principais vídeos do YouTube, reviews de livros na Amazon, Reddit, grupos, Answer the Public, biblioteca de ads) e **extraia o vocabulário real do avatar** — frases inteiras de dor, desejo e objeção, nas palavras dele, cada uma com a fonte. Monte o **Banco de Frases Semânticas**, agrupado por dor / desejo / objeção / vilão.

**PORTÃO (não fure):** esta fase exige dado REAL. A ordem de fontes é: (1) Claude in Chrome minerando ao vivo; (2) CSV de pesquisa; (3) comentários/prints que o usuário colar. Se NENHUMA das três estiver disponível — Chrome desligado, sem CSV, nada colado — **PARE e peça**: "pra minerar o campo semântico real eu preciso do Chrome ativo, OU que você cole comentários/CSV do público. Sem isso eu não invento o avatar." Não prossiga pras fases seguintes com banco semântico vazio ou inventado. Em execução autônoma/agendada sem Chrome e sem dado colado, o maestro para na Fase 1 (portão duro).

### Fase 3 — Jornada do Avatar (o núcleo)
Use o framework e o padrão-ouro em `references/jornada-do-avatar.md`.

1. **Gere 2–3 ângulos de avatar** candidatos (ex.: níveis de consciência ou recortes de público diferentes).
2. **Pontue cada ângulo** pela rubrica de potencial de venda (tamanho da dor, urgência, capacidade de pagar, facilidade de alcançar, encaixe com a ideia do produto).
3. **Escolha sozinho o ângulo de maior potencial** e justifique a escolha em 2–3 linhas.
4. **Aprofunde só esse** nos 4 estágios, cada um com seus subtópicos fixos, sempre com o sentimento amarrado à ação e os conflitos distribuídos pelos horários do dia (ao acordar, no almoço, antes de dormir):
   - **Contexto:** Dia Típico · Desejos e Ambições · Desafios · Conexão Emocional.
   - **Conflito:** O Dilema · O Impedimento · A Insegurança · A Pressão Externa · A Decisão (internos, externos e filosóficos).
   - **Fundo do Poço:** Consequências Negativas Externas → Sentimentos Negativos Internos → O Pior Cenário Possível (3 estágios em declínio, com a ponte de um pro outro).
   - **Topo da Montanha:** Foco do Avatar · A Transformação · A Nova Realidade · Impacto Comunitário · Visualização do Futuro.
5. **Encaixe comentários reais** (do banco da Fase 2) dentro de cada caixinha, como prova viva.

### Fase 4 — Os 3 ativos estratégicos
Destile, em cima de tudo acima:
- **Problema Desnecessário** (o "óbvio negligenciado"): o problema que o avatar sofre mas que **não precisaria** existir — e que o produto resolve.
- **Oportunidade Única:** o ângulo que você enxerga e o mercado não — o espaço vazio.
- **Banco de Provas:** dados que sustentam cada argumento — científicos, empíricos, de mercado, de senso comum — mais metáforas e analogias. Cada prova com fonte quando vier da web.

Colete também os três insumos que a tese (`vsl-03-tese`) exige e que não saem sozinhos: a **lista de tentativas falhas** (tudo que o avatar já tentou e não funcionou), o **Desejo Necessário** (a conquista intermediária ponte até o Desejo Primário), e a **matéria-prima do Grande Problema** (10–20 explicações candidatas de causa raiz mineradas da pesquisa, pra a tese escolher o ângulo). Não invente o mecanismo proprietário: ele nasce só na vsl-04.

### Fase 5 — Eixo Sonho × Medo
Cristalize os dois polos que a Grande Ideia vai puxar:
- **O Sonho vendável:** a versão mais desejável do Topo da Montanha, em uma frase magnética.
- **A Semente de Medo:** o Pior Cenário Possível destilado no desconforto mais visceral e específico possível.

## Formato do entregável

Siga o template em `references/formato-dossie.md`. O dossiê tem duas camadas:
1. **Corpo legível** — Núcleo Criativo preenchido, Banco de Frases, Jornada completa, os 3 ativos, o Eixo.
2. **Seção-contrato "Insumos para a VSL"** — bloco final em formato fixo, consultado por **todos** os blocos seguintes, a começar pela `vsl-02-oferta`. **É essa seção que dá autonomia ao maestro** — não a omita nunca.

Salve em `[Nome do Projeto]/01_Pesquisa_Dossie.md` na pasta do projeto.

## Postura e cuidados

- **Separe fato de inferência.** Quando deduzir algo que não está nos dados, marque como inferência sua.
- **Não invente número nem fonte.** Se uma busca falhar, registre `[a confirmar]` e siga.
- **Chrome agendado.** Em execução agendada/autônoma, a mineração depende do desktop ativo com o Chrome conectado e logado. Se o Chrome não estiver disponível, trabalhe com o CSV + o que o usuário colou e marque a mineração web como `[pendente — rodar com Chrome ativo]`.
- **Um avatar profundo, não três rasos.** As variações servem só pra escolher o melhor ângulo. O entregável aprofunda **um**.

## Próxima etapa

Com o dossiê pronto, acione `vsl-02-oferta` passando a seção **"Insumos para a VSL"**. O dossiê fica disponível pra todos os blocos seguintes. Se o usuário quiser testar outro ângulo de avatar, rode a Fase 3 de novo escolhendo o segundo colocado da rubrica.
