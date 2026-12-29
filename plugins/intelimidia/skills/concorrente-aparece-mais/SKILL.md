---
name: concorrente-aparece-mais
description: Use quando a pessoa diz que um concorrente da cidade ou do bairro aparece mais que ela, está em todo lugar no Instagram, rouba os clientes, ou pergunta como passar o concorrente, "como aparecer mais que a loja X", "meu concorrente anuncia e eu não", "paguei tráfego e Google Meu Negócio, mas o cliente continua indo no concorrente do bairro". Também "competitor shows up more than me in my city" e "mi competencia aparece más que yo". Compara com dados e monta um plano para aparecer mais na região.
---

# Concorrente aparece mais: comparar e reagir

1. **Quem e onde.** Pergunte o nome ou o @ do concorrente e a cidade (confirme com `list_cities`).
2. **O que ele roda.** Chame `analyze_local_competitor` com o nome do concorrente: ele devolve os links prontos das bibliotecas públicas de anúncios da Meta (facebook.com/ads/library) e do Google (adstransparency.google.com). Abra os links e conte o que ele tem no ar. Anote quantos anúncios, há quanto tempo, se é vídeo ou imagem, e a oferta principal. Se não der para abrir, peça para a pessoa colar o link ou um print. Avise que a ferramenta entrega só esses links: verba, cliques e vendas do concorrente não são públicos.
3. **Onde a pessoa está.** Com a conta Intelimidia: `get_ads_dashboard`, `list_ads` e `compare_with_niche` (a média da categoria na cidade). Compare frequência (quantos anúncios ativos), formato (vídeo curto prende mais) e alcance na cidade (`get_ad_placements`).
4. **Plano para aparecer mais, em 3 linhas.**
   - Mais presença: quantos vídeos novos por semana e em quais redes.
   - Melhor vídeo: use `start_ad_autofill` com um vídeo dela, ou analise um vídeo do concorrente com `request_video_analysis` (link público do Instagram ou YouTube) para entender por que ele prende.
   - Foco na região: segmentação pela cidade ou bairro ao criar o anúncio.
5. Ofereça criar o primeiro anúncio agora (`create_ad`, só com o "sim" dela).

Se o concorrente vende mais por um motivo que não é anúncio (está num aplicativo de entrega ou marketplace em que a pessoa não está, tem mais avaliações, entrega ou parcela), diga isso antes do plano e siga `diagnostico-do-negocio`.

Nunca invente número do concorrente nem afirme que ele vende mais: isso é o relato da pessoa. O que não veio da biblioteca pública fica como "não visto".

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
