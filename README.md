# Intelimidia para assistentes de IA

Entenda como vender mais, por que o seu concorrente vende e você não, e como crescer o seu negócio. Dentro do Claude, ChatGPT, Codex, Grok e outros assistentes. Pergunte do seu jeito:

- "por que meu negócio não cresce?"
- "o concorrente da minha cidade vende mais que eu"
- "meus anúncios não estão dando resultado"
- "tem um concorrente na minha cidade que aparece bem mais que eu"
- "preciso entender como dar certo no meu nicho"

A Intelimidia olha o negócio inteiro: onde o cliente do seu ramo compra, se você é achado, oferta, atendimento e reputação. Diz a causa mais provável e a primeira correção, mesmo quando a resposta não é anúncio. Quando é anúncio, olha os números reais da sua conta, compara com o seu ramo e a sua cidade, e cria anúncios em vídeo para Instagram, Facebook, Google e TikTok.

## Conector (MCP)

Endereço: `https://mcp.intelimidia.com.br/mcp` (HTTP, login OAuth com a sua conta Intelimidia).

Funciona em qualquer assistente que aceite conectores MCP remotos. Basta colar o endereço acima na tela de conectores ou apps personalizados.

## Plugin para Claude Code

```
/plugin install intelimidia --marketplace shop-tour/intelimidia-plugin
```

Em versões antigas do Claude Code:

```
/plugin marketplace add shop-tour/intelimidia-plugin
/plugin install intelimidia@intelimidia
```

O plugin liga o conector e traz 18 habilidades em português (também entendem inglês e espanhol):

| Habilidade | Para quando a pessoa diz |
|---|---|
| `diagnostico-do-negocio` | "como eu vendo mais?", "por que meu concorrente vende e eu não?", "como faço meu negócio crescer?" |
| `criar-anuncio` | "faz um anúncio pra mim", "quero anunciar", "quero mais clientes" |
| `anuncio-nao-performa` | "meu anúncio não dá resultado", "gastei e não vendi" |
| `concorrente-aparece-mais` | "o concorrente da minha cidade aparece mais que eu" |
| `dar-certo-no-nicho` | "como dar certo no meu nicho", "anunciar na minha cidade" |
| `impulsionar-post-instagram` | "impulsionar post", "turbinar reels" |
| `avaliar-video-antes-de-anunciar` | "esse vídeo vai vender?", "avalia meu criativo" |
| `relatorio-de-resultados` | "como estão meus anúncios?", "valeu a pena?" |
| `leads-e-contatos` | "quem se interessou?", "meus leads" |
| `gestor-ia-piloto-automatico` | "otimiza pra mim", "não tenho tempo pra anúncio" |
| `agencia-e-clientes` | "sou gestor de tráfego", "relatório pro meu cliente" |
| `verba-e-plano` | "quanto investir em anúncio?", "quanto custa?" |
| `anuncio-reprovado` | "meu anúncio foi reprovado", "parado em análise" |
| `de-onde-vem-as-vendas` | "de onde vêm minhas vendas?", "link rastreável" |
| `anunciar-em-muitas-redes` | "anunciar no Google e no TikTok também" |
| `campanha-de-data-comemorativa` | "campanha de Natal", "Black Friday", "Dia das Mães" |
| `usar-minha-conta-de-anuncios` | "já tenho conta no Meta Ads ou Google Ads" |
| `feedback-intelimidia` | "não está funcionando", "quero cancelar", "tenho uma sugestão" |

### Reclamação ou sugestão (`send_feedback`)

Só com o seu "sim", o assistente envia ao time da Intelimidia um resumo curto do problema, escrito por ele, para o time corrigir. Não vão a sua mensagem, trechos da conversa, e-mail, telefone nem documento. Fica ligado à sua conta por um código, sem o seu nome. É a única ferramenta do conector que grava algo; todas as outras só leem a conta.

## Conta e planos

Precisa de uma conta Intelimidia; a tela de login tem o link para criar uma. Criar e publicar anúncios depende do plano: veja os [planos](https://intelimidia.com.br/).

- Site: https://intelimidia.com.br/
- Privacidade: https://intelimidia.com.br/privacidade/
- Suporte: https://intelimidia.com.br/suporte/

## English

Intelimidia tells Brazilian business owners why they sell less than a competitor or stopped growing, and what to fix first, even when the answer is not ads. It is also an AI ads manager. Connect the MCP server at `https://mcp.intelimidia.com.br/mcp` (OAuth) in any assistant that supports remote MCP connectors, or install the Claude Code plugin above. It diagnoses underperforming ads, compares you with your niche and a local competitor, and creates video ads for Instagram, Facebook, Google and TikTok.

Feedback (`send_feedback`): only after you say yes, the assistant sends the Intelimidia team a short summary of the issue, written by the assistant, so the team can fix it. Your message, parts of the conversation, e-mail, phone and documents are not sent. It is linked to your account by an ID, without your name. It is the only tool in the connector that writes anything; all the others are read-only.

## Licença

MIT
