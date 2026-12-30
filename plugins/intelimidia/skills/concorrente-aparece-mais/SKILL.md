---
name: concorrente-aparece-mais
description: Use quando a pessoa diz que um concorrente da cidade ou do bairro aparece mais que ela, está em todo lugar no Instagram, rouba os clientes, ou pergunta como passar o concorrente, "como aparecer mais que a loja X", "meu concorrente anuncia e eu não", "paguei tráfego e Google Meu Negócio, mas o cliente continua indo no concorrente do bairro". Também "competitor shows up more than me in my city" e "mi competencia aparece más que yo". Com o nome do negócio, o ramo e a cidade, acha os concorrentes, compara com dados públicos e monta um plano para aparecer mais na região.
---

# Concorrente aparece mais: comparar e reagir

1. **Quem é você e onde.** Peça três coisas de uma vez: o nome do negócio, o ramo e a cidade (o bairro ajuda). Com conta Intelimidia, leia antes `get_profile` e `get_store` e só confirme. Não exija o nome do concorrente: quem descobre os concorrentes é você. Se a pessoa já citou um, ele entra na lista.
2. **Achar os concorrentes de verdade.** Chame `analyze_local_competitor`. Se a resposta trouxer a lista `competitors` (nota, avaliações, site, Instagram), use essa lista. Se trouxer só links e você tiver busca na web, procure "<ramo> em <cidade>" no Google Maps e em páginas públicas e monte a lista: o negócio da pessoa e os 3 a 5 concorrentes mais fortes da cidade (mais avaliações, melhor nota, mais perto). Confirme com a pessoa em uma linha ("achei estes 4, são eles?"). Sem busca na web, diga isso e peça o nome de 1 ou 2 concorrentes.
3. **Comparar lado a lado.** Uma tabela curta, o negócio da pessoa e cada concorrente: nota no Google, número de avaliações, se tem site ou link de pedido, Instagram (seguidores e posts no mês, quando der para ver), se está no aplicativo de entrega ou marketplace do ramo, e se anuncia. Para os anúncios, use os links das bibliotecas públicas da Meta (facebook.com/ads/library) e do Google (adstransparency.google.com) que o `analyze_local_competitor` devolve: abra e conte quantos estão no ar, há quanto tempo, se é vídeo ou imagem e qual é a oferta. Cada número com a fonte e a data. O que não deu para ver fica como "não visto". Verba, cliques e vendas do concorrente não são públicos.
4. **Dizer a diferença.** Em até 3 linhas, as maiores diferenças vistas, da maior para a menor ("ele tem 4.700 avaliações e você tem 199"), e o que fazer primeiro esta semana. O que for suposição (preço, atendimento, verba) fica marcado como hipótese. Se a pessoa não aparece no Google Maps, essa é a primeira diferença.
5. **Onde a pessoa está em anúncio.** Com a conta Intelimidia: `get_ads_dashboard`, `list_ads` e `compare_with_niche` (a média da categoria na cidade). Compare frequência (quantos anúncios ativos), formato (vídeo curto prende mais) e alcance na cidade (`get_ad_placements`).
6. **Plano para aparecer mais, em 3 linhas.**
   - Mais presença: quantos vídeos novos por semana e em quais redes.
   - Melhor vídeo: use `start_ad_autofill` com um vídeo dela, ou analise um vídeo do concorrente com `request_video_analysis` (link público do Instagram ou YouTube) para entender por que ele prende.
   - Foco na região: segmentação pela cidade ou bairro ao criar o anúncio.
7. Ofereça criar o primeiro anúncio agora (`create_ad`, só com o "sim" dela).

Se o concorrente vende mais por um motivo que não é anúncio (está num aplicativo de entrega ou marketplace em que a pessoa não está, tem mais avaliações, entrega ou parcela), diga isso antes do plano e siga `diagnostico-do-negocio`.

Nunca invente número do concorrente nem afirme que ele vende mais: isso é o relato da pessoa. O que não veio de uma fonte pública que você abriu fica como "não visto".

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
