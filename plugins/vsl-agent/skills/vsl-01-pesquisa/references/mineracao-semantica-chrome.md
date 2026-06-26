# Mineração Semântica — Playbook (Claude in Chrome)

Objetivo: colher **as palavras reais do avatar** de forma autônoma, sem depender do usuário. O produto desta fase é o **Banco de Frases Semânticas** — frases inteiras de dor, desejo, objeção e vilão, nas palavras do público.

Use as ferramentas `mcp__Claude_in_Chrome__*` (navigate, get_page_text, find, scroll). Não peça permissão a cada página — colete.

## Pré-requisito de autonomia (PORTÃO DURO)
A mineração via Chrome exige o desktop ativo com o Chrome conectado e logado. Regra de fonte real:
- **Chrome disponível** → minere normalmente.
- **Chrome indisponível, MAS há CSV ou comentários colados** → trabalhe com esses dados reais e marque a parte web como `[pendente — rodar com Chrome ativo]`.
- **Chrome indisponível E sem CSV E sem nada colado** → **TRAVA. Pare e peça.** Não invente frases do avatar pra preencher o banco. Sem fonte real, não há dossiê. Esta é a regra que impede pesquisa fabricada.

## Fontes (em ordem de prioridade)

1. **YouTube — comentários dos vídeos campeões do nicho.** A fonte mais rica de campo semântico.
2. **Amazon — reviews dos livros mais vendidos do nicho** (especialmente 3 e 1 estrelas: dor e objeção cruas).
3. **Reddit** — subs do nicho; busque por dor + desejo.
4. **Answer the Public / Google "pessoas também perguntam"** — as perguntas reais.
5. **Grupos de Facebook/Telegram** públicos do nicho.
6. **Biblioteca de Anúncios (Meta)** — ângulos que os concorrentes já validam.

## Passo a passo — YouTube (modelo, replicar nas outras fontes)

1. `navigate` para a busca do YouTube com 2–3 termos do nicho (ex.: `youtube.com/results?search_query=<termo>`).
2. Identifique os **5–8 vídeos com mais views/comentários** alinhados ao avatar.
3. Para cada vídeo: `navigate` até ele, role a página pra carregar comentários (os comentários carregam por scroll — role várias vezes), e use `get_page_text` pra capturar o bloco de comentários.
4. Repita o scroll+captura até juntar um volume relevante (meta: dezenas a centenas de comentários por nicho, somando as fontes).
5. Capture também os **títulos** dos vídeos campeões — eles revelam os ângulos que já prendem atenção.

## Tratamento (o que fazer com o texto coletado)

1. **Limpe:** descarte spam, emojis soltos, autopromoção.
2. **Selecione frases com carga emocional** — as que mostram dor, desejo, objeção ou raiva de um vilão. Preserve a frase **inteira e literal** (é o valor do campo semântico).
3. **Dedupe por sentido**, mantendo a versão mais expressiva.
4. **Agrupe** em quatro baldes:
   - **DOR** — o que dói, o que tira o sono.
   - **DESEJO** — o que ele quer, como imagina a vida resolvida.
   - **OBJEÇÃO** — por que duvida / por que não comprou.
   - **VILÃO** — quem/o que ele culpa.
5. **Marque os mais fortes** (★) — as frases que serão munição direta de gancho e lead.

## Saída desta fase
Um bloco "Banco de Frases Semânticas" com os 4 baldes, cada frase com a fonte (ex.: `YT — vídeo "<título>"`). Esse banco alimenta a Jornada (Fase 3, encaixe de comentários reais) e a `vsl-06-lead` lá na frente.
