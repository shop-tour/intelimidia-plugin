# Intelimidia para assistentes de IA

Gestor de anúncios com IA para negócios brasileiros, dentro do Claude, ChatGPT, Codex, Grok e outros assistentes. Pergunte do seu jeito:

- "meus anúncios não estão dando resultado"
- "tem um concorrente na minha cidade que aparece bem mais que eu"
- "preciso entender como dar certo no meu nicho"

A Intelimidia olha os números reais da sua conta, compara com o seu ramo e a sua cidade, e cria anúncios em vídeo para Instagram, Facebook, Google e TikTok.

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

O plugin liga o conector e traz 17 habilidades em português (também entendem inglês e espanhol):

| Habilidade | Para quando a pessoa diz |
|---|---|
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

## Conta e planos

Precisa de uma conta Intelimidia; a tela de login tem o link para criar uma. Criar e publicar anúncios depende do plano: veja os [planos](https://intelimidia.com.br/).

- Site: https://intelimidia.com.br/
- Privacidade: https://intelimidia.com.br/privacidade/
- Suporte: https://intelimidia.com.br/suporte/

## English

Intelimidia is an AI ads manager for Brazilian businesses. Connect the MCP server at `https://mcp.intelimidia.com.br/mcp` (OAuth) in any assistant that supports remote MCP connectors, or install the Claude Code plugin above. It diagnoses underperforming ads, compares you with your niche and a local competitor, and creates video ads for Instagram, Facebook, Google and TikTok.

## Licença

MIT
