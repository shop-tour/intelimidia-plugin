---
name: de-onde-vem-as-vendas
description: Use quando a pessoa quer saber de onde vêm os clientes ou as vendas, qual rede ou campanha traz mais gente, ou quer um link rastreável para a bio, o WhatsApp ou a loja ("de onde vêm minhas vendas?", "qual rede traz cliente?", "link rastreável", "medir resultado do anúncio", "o relatório da agência só tem clique e alcance, cadê o cliente?", "link pra bio", "o Facebook Ads mostra um número de vendas e a loja mostra outro"). Também em inglês ("track where my sales come from", "tracking link") e espanhol ("¿de dónde vienen mis ventas?"). Usa os links rastreáveis e as métricas da Intelimidia.
---

# De onde vêm as vendas

1. **Links que já existem.** Chame `list_tracking_links` e mostre os cliques por canal e campanha.
2. **Criar um link.** Pergunte para onde o link leva (site, WhatsApp, loja) e onde vai ser usado (bio, anúncio, story, grupo). Com o "sim", chame `create_tracking_link` com nomes de canal e campanha fáceis de ler.
3. **Cruzar com os anúncios.** Chame `get_ads_dashboard` e mostre o funil: quem viu, quem clicou, quem chegou.
4. **Ler junto.** Diga qual canal traz mais cliques pelo menor custo e onde a pessoa perde gente no caminho.
5. **Próximo passo.** Uma ação: colocar o link na bio, trocar o destino do anúncio ou mover a verba para o canal que rende mais.

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
