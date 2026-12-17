<img src="img/banner.svg" alt="Heitor Diniz, desenvolvedor júnior. IA aplicada a negócios. Campina Grande, PB" width="100%">

<p align="center">
<a href="https://www.linkedin.com/in/heitor-do-nascimento-diniz-8206b9148/"><img src="https://img.shields.io/badge/Falar%20comigo%20no%20LinkedIn-0A66C2?style=for-the-badge" alt="Falar comigo no LinkedIn"></a>
</p>

Já fiz um software que projetou a parede de uma festa no ritmo do DJ, automações com IA para clínicas e uma ferramenta que confere crédito de imposto.

Curso Ciência da Computação na Estácio e começo o segundo período em janeiro de 2027. **Busco vaga de desenvolvedor júnior ou estágio**, remota ou em Campina Grande.

## Projetos em destaque

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/heitorndiniz/hdlux"><img src="img/hdlux.webp" alt="Tela do HDLux" width="100%"></a>
<h3><a href="https://github.com/heitorndiniz/hdlux">HDLux</a></h3>
<p>Projeção mapeada que segue o BPM da música, com cenas geradas por IA. Usado em uma festa em dezembro de 2026. Produto de código fechado.</p>
<p><sub>Electron · JavaScript · Ableton Link · MIDI · API da Claude</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/heitorndiniz/crivo"><img src="img/crivo.webp" alt="Tela do Crivo" width="100%"></a>
<h3><a href="https://github.com/heitorndiniz/crivo">Crivo</a></h3>
<p>Confere, fornecedor por fornecedor, quem dá direito a crédito de IBS/CBS. Protótipo com 70 testes automatizados.</p>
<p><sub>Next.js · TypeScript · Vitest</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/heitorndiniz/KEEPALIVE"><img src="img/keepalive.webp" alt="Tela do KEEPALIVE" width="100%"></a>
<h3><a href="https://github.com/heitorndiniz/KEEPALIVE">KEEPALIVE</a></h3>
<p>Os visitantes mantêm um sinal vivo juntos, em tempo real. O número de ouvintes é sempre o real.</p>
<p><sub>React · WebSocket · Durable Objects</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/heitorndiniz/KNOCK"><img src="img/knock.webp" alt="Tela do KNOCK" width="100%"></a>
<h3><a href="https://github.com/heitorndiniz/KNOCK">KNOCK</a></h3>
<p>Contador global de batidas na madeira, com limite por lote e por IP.</p>
<p><sub>React · TypeScript · Workers KV</sub></p>
</td>
</tr>
</table>

**Também fiz, com código privado:**

- **Clurn:** app de desktop que recupera saldo esquecido em carteiras Solana. Simula cada transação e só age depois da confirmação.
- **Ovomania BR:** jogo de Roblox com coleção, trocas, eventos e ranking global.

## Como trabalho com IA

```mermaid
flowchart LR
    A[Entender o problema] --> B[Dar contexto e regras à IA]
    B --> C[Gerar e revisar o código]
    C --> D[Testar]
    D --> E{Desligar a regra:<br>algum teste falha?}
    E -- Não --> F[Falta teste]
    F --> D
    E -- Sim --> G[Entregar e medir]
```

Uso o Claude Code todos os dias, e o código gerado só vale depois de testado. No HDLux, a IA também faz parte do produto: cada conta tem uma cota e, se a geração falha, a cota volta para o usuário.

**Estudando agora:** engenharia de prompt, engenharia de IA e uso de IA no comércio e em pequenas e médias empresas.

## Experiência

### Desenvolvedor júnior, HarmonizaPro
*2026 · presencial e remoto*

| Produto | O que fiz |
|---|---|
| **HarmonizaChat**<br>atendimento para clínicas pelo WhatsApp | Automações com IA, como follow-up e lembretes com o contexto da conversa. Telas de automações e integrações com Meta, Typeform e ClickUp |
| **Harmoniza Club**<br>área de membros | Cursos com progresso por aula, feed, grupos com chat e edição pelo administrador |
| **HPX**<br>plataforma interna | A parte de tickets, com apresentação para a reunião diária do time |

<details>
<summary><b>Decisões técnicas que tomei, e por quê</b></summary>
<br>

| Projeto | Decisão | Motivo |
|---|---|---|
| **Clurn** | Simular cada transação antes do envio e parar se o resultado mudar | Uma transação na blockchain não tem volta |
| **Crivo** | Dado ausente vira "pendente", nunca "aprovado" | Um erro aqui custaria imposto |
| **KEEPALIVE** | Um único Durable Object conta as conexões | Todos precisam ver o mesmo número |
| **KNOCK** | Workers KV, mesmo podendo perder cliques simultâneos | É mais simples, e a contagem não precisa ser exata |

</details>

## Tecnologias

**Linguagens**<br>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Luau](https://img.shields.io/badge/Luau-00A2FF?style=for-the-badge&logo=luau&logoColor=white)

**Web e desktop**<br>
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white)
![Next.js](https://img.shields.io/badge/Next%2Ejs-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node%2Ejs-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white)
![Three.js](https://img.shields.io/badge/Three%2Ejs-000000?style=for-the-badge&logo=threedotjs&logoColor=white)

**Dados e nuvem**<br>
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=for-the-badge&logo=cloudflareworkers&logoColor=white)

**IA e qualidade**<br>
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=claude&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

