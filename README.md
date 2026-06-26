# Marketplace VSL — Agente de VSLs de Alta Conversão

Plugin do Claude Code / Cowork com o agente completo de VSL (offer-first): um maestro que
**guia bloco a bloco** + 7 skills especialistas (pesquisa → oferta → tese → construção do
produto → história → lead → revisão). Inclui barra sênior, trava de mineração real e o
"manual do diretor" por fase.

## Conteúdo
- `plugins/vsl-agent/` — o plugin com as 8 skills (v1.1.0).
- NÃO inclui a biblioteca de roteiros/swipes (material de terceiros — uso interno).

## Publicar (você, dono)
1. Crie um repositório no GitHub, ex.: `seu-usuario/vsl-marketplace`.
2. Suba na RAIZ do repo o conteúdo desta pasta — incluindo a pasta oculta `.claude-plugin/`.
3. Pronto: o repo já é um marketplace instalável.

## Instalar (outra pessoa)
```
/plugin marketplace add seu-usuario/vsl-marketplace
/plugin install vsl-agent@muriacy-vsl
```
Atualizar quando você publicar nova versão (suba a "version" no plugin.json):
```
/plugin marketplace update muriacy-vsl
```

## ⚠️ Conferir antes de publicar
Schema dos manifestos pode evoluir — confira em https://docs.claude.com/en/docs/claude-code/plugins

## Licença / uso
Skills = método do autor (distribua conforme sua licença). NÃO inclua aqui a biblioteca de
roteiros de concorrentes nem swipes de terceiros (direito autoral).
