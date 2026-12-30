# Intelimidia

Entenda como vender mais, por que o seu concorrente vende e você não, e como crescer o seu negócio. O diagnóstico diz o que corrigir primeiro, mesmo quando a resposta não é anúncio. E um gestor de anúncios com IA para negócios brasileiros, dentro do seu assistente. Este plugin liga o conector da Intelimidia (`https://mcp.intelimidia.com.br/mcp`) e traz 18 habilidades em português:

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

## Instalar no Claude Code

```
/plugin install intelimidia --marketplace shop-tour/intelimidia-plugin
```

## Como usar
1. Instale o plugin e entre com sua conta Intelimidia quando o assistente pedir (OAuth). Dá para autorizar só leitura.
2. Pergunte do seu jeito, por exemplo: "por que meu negócio não cresce?", "faz um anúncio pra mim", "meus anúncios não estão dando resultado" ou "tem um concorrente na minha cidade que aparece mais que eu".

Precisa de uma conta Intelimidia; a tela de login tem o link para criar uma. Criar e publicar anúncios depende do plano.

- Site: https://intelimidia.com.br/
- Privacidade: https://intelimidia.com.br/privacidade/
- Suporte: https://intelimidia.com.br/suporte/

## Dados e serviços externos
- **Conector da Intelimidia** (`https://mcp.intelimidia.com.br/mcp`): lê os dados da sua conta, como anúncios, resultados, clientes e contatos recebidos, só com a sua autorização. O registro de uso (qual ferramenta, quando, se deu certo) fica guardado por 90 dias, sem o conteúdo da conversa.
- **Bibliotecas públicas de anúncios** da Meta (`facebook.com/ads/library`) e do Google (`adstransparency.google.com`): a habilidade `concorrente-aparece-mais` busca nelas o nome de cada concorrente encontrado ou informado por você. Nenhum dado da sua conta é enviado.
- **Busca na web do seu assistente**: as habilidades `diagnostico-do-negocio` e `concorrente-aparece-mais` pedem ao assistente que procure em páginas públicas (Google Maps, aplicativo de entrega, marketplace, Instagram) os concorrentes do seu ramo na sua cidade e onde o cliente compra. Usam só o nome do seu negócio, o ramo, a cidade e o nome de concorrente que você informar. Nenhum dado da sua conta é enviado.

## English
Intelimidia is an AI ads manager for Brazilian businesses. This plugin connects the Intelimidia MCP server and adds 18 skills: find out why your business sells less than a competitor and what to fix first (even when the answer is not ads), create ads from a video, diagnose underperforming ads, compare with a local competitor and your niche, boost Instagram posts, review creatives, reports, leads, AI autopilot, agency client reports, budget, rejected ads, tracking links, multi-network ads and holiday campaigns.

**Data and external services.** The connector reads your Intelimidia account data (ads, results, clients, leads) with your authorization; the usage log (which tool, when, whether it worked) is kept for 90 days, without conversation content. The `concorrente-aparece-mais` skill also searches the public Meta Ad Library (`facebook.com/ads/library`) and Google Ads Transparency Center (`adstransparency.google.com`) for the competitor name you give; no account data is sent there. The `diagnostico-do-negocio` skill asks your assistant to check public web pages for where customers of your niche buy in your city, using only the niche, city and competitor name you give.
