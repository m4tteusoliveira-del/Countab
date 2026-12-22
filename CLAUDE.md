# Regras deste projeto (economia de tokens)

- O app é um arquivo só: `index.html`. Ache trechos com Grep e leia com offset/limit, nunca o arquivo inteiro.
- Edite com trocas exatas e pequenas. Não reescreva o arquivo para mudar poucas linhas.
- Planeje a mudança completa antes de editar e teste uma vez no fim (Playwright curto, sem screenshot quando não for visual).
- Mudança pequena e clara: delegue ao agente `economico`. Depois de mudar cálculo, rode `conferente-contas`; depois de mudar tela, `testador-ui`. Mudança grande: faça direto, sem subagente (subagente começa do zero e relê tudo).
- Respostas curtas, sem repetir código já mostrado.
- Pergunte antes quando o pedido for ambíguo, em vez de fazer e desfazer.
