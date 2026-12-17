# Heitor do Nascimento Diniz

Desenvolvedor júnior com foco em inteligência artificial aplicada, em Campina Grande, PB. Faço aplicações web e desktop com TypeScript, JavaScript, React e Cloudflare Workers. Curso Ciência da Computação na Estácio e começo o segundo período em janeiro de 2027.

## Como trabalho com IA

- **No desenvolvimento:** uso o Claude Code todos os dias, com instruções por projeto, revisão do código e sessões em paralelo em branches separadas.
- **Na conferência:** código gerado só vale depois de testado. Desligo cada regra nova e confiro se algum teste falha.
- **No produto:** o HDLux gera cenas a partir de um texto, pela API da Claude, com cota por conta. Se a IA falha, a cota volta para o usuário.

**Estudando agora:** engenharia de prompt, engenharia de IA e uso de IA no comércio e em pequenas e médias empresas.

## Projetos

| Projeto | O que é | Tecnologias |
|---|---|---|
| [**HDLux**](https://github.com/heitorndiniz/hdlux) | Produto de código fechado: app de Windows para projeção mapeada no BPM da música. Usado em uma festa em dezembro de 2026 | Electron, JavaScript, Ableton Link, MIDI, Cloudflare Workers |
| **Clurn** (código privado) | App de desktop que recupera saldo esquecido em carteiras Solana. Simula cada transação e só age depois da confirmação | TypeScript, Node.js, Electron, Solana |
| [**Crivo**](https://github.com/heitorndiniz/crivo) | Protótipo que confere crédito de IBS/CBS por fornecedor. 70 testes automatizados | Next.js, TypeScript, Vitest |
| [**KEEPALIVE**](https://github.com/heitorndiniz/KEEPALIVE) | Site em que todos os visitantes conectados atuam juntos em tempo real | React, TypeScript, WebSocket, Durable Objects |
| [**KNOCK**](https://github.com/heitorndiniz/KNOCK) | Contador global de cliques com limite por lote e por IP | React, TypeScript, Workers KV, Vitest |
| **Ovomania BR** (código privado) | Jogo de Roblox com coleção, trocas, eventos e ranking global | Luau |

## Decisões técnicas

- **Clurn:** cada transação é simulada antes do envio. Se o resultado for diferente do plano, o app para e mostra o motivo.
- **Crivo:** dado ausente ou consulta com falha vira "pendente", nunca "aprovado". Errar aqui custaria imposto.
- **KEEPALIVE:** um único Durable Object conta as conexões reais e remove as que param de responder.
- **KNOCK:** o contador usa Workers KV, mais simples, e aceita perder alguns cliques simultâneos. Se a contagem precisar ser exata, o caminho é um Durable Object.

## Experiência

**Desenvolvedor júnior, HarmonizaPro** (2026, presencial e remoto)

- **HarmonizaChat**, atendimento para clínicas pelo WhatsApp: automações com IA, como follow-up e lembretes com o contexto da conversa, telas de automações e integrações com Meta, Typeform e ClickUp.
- **Harmoniza Club**, área de membros: cursos com progresso por aula, feed, grupos com chat e edição pelo administrador. Feito com Next.js, Supabase e Three.js.
- **HPX**, plataforma interna: a parte de tickets, com apresentação para a reunião diária do time.

TypeScript, React, Supabase (PostgreSQL), Git e GitHub, com testes automatizados, pull requests e validação de QA.

## Contato

[LinkedIn](https://www.linkedin.com/in/heitor-do-nascimento-diniz-8206b9148/)
