# Countab: controle de caixa da Ponto das Embalagens

Aplicativo de uma página só (`index.html`) para lançar vendas, despesas, retiradas e pedidos do dia, com meta de vendas, ponto de equilíbrio, resumo do ano, calculadora de preço (Simples Nacional, Anexo I) e backup.

## Usar fora do Claude (GitHub Pages, pelo celular)
1. No navegador do celular, abra o repositório no GitHub (modo computador, se o app do GitHub não mostrar Settings).
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**
3. Em 1 ou 2 minutos o endereço aparece no topo da mesma página (algo como `https://SEU-USUARIO.github.io/Countab/`).
4. Abra o endereço e use **Adicionar à tela de início** para ter o ícone e abrir como aplicativo, inclusive sem internet.

## Diferenças da versão do site
- Os dados ficam salvos **só no aparelho** (no navegador). Faça backup pela aba **Mais → Baixar backup completo**.
- Para levar os dados do app do Claude para o site: no Claude, baixe o backup; no site, use **Restaurar um backup**.
- O microfone usa o reconhecimento de voz do próprio navegador.
- "Organizar" usa o leitor rápido do app, sem IA. Confira os valores antes de salvar.

## Para o Claude Code
- `CLAUDE.md`: regras para gastar poucos tokens.
- `.claude/agents/`: `economico` (mudanças pequenas), `testador-ui`, `revisor-textos` e `conferente-contas`. Os três últimos foram adaptados de ideias de [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) (MIT).
