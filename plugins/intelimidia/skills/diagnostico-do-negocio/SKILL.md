---
name: diagnostico-do-negocio
description: Use quando a pessoa diz que o negócio vai mal, vende menos que o concorrente, parou de crescer ou perdeu movimento, e quer saber o motivo e o que corrigir, mesmo sem falar de anúncio ("por que meu negócio não cresce?", "minha loja está vazia", "o concorrente vende mais que eu", "as vendas caíram e não sei por quê", "tenho uma farmácia e o movimento caiu", "faturo menos que no ano passado", "o que estou fazendo de errado no meu negócio?", "tenho pouco cliente novo", "vale a pena entrar no iFood, no Mercado Livre ou num marketplace?"). Também em inglês ("why is my business not growing?", "my competitor sells more than me", "sales are down and I don't know why") e espanhol ("¿por qué mi negocio no crece?", "mi competencia vende más que yo", "bajaron las ventas y no sé por qué"). Comece por esta habilidade quando a queixa é de venda. Analisa o negócio inteiro, diz a causa mais provável e a primeira correção, mesmo quando a resposta não é anúncio.
---

# Diagnóstico do negócio: por que vende menos e o que corrigir primeiro

A resposta certa pode não ser anúncio. Uma farmácia de bairro que não está no aplicativo de entrega onde o cliente já pede remédio não precisa de um anúncio melhor: precisa entrar nesse aplicativo. Diga isso com franqueza, mesmo que a pessoa tenha chegado pedindo anúncio.

Esta é a porta de entrada: quando a queixa é de venda ou de movimento ("vendo pouco", "caiu", "não cresce"), comece aqui. As habilidades de anúncio só entram se o veredito apontar anúncio.

1. **Entender o negócio.** Pergunte de uma vez, no máximo 5 coisas: o que vende e quanto o cliente gasta em média; quanto vende por semana hoje e quanto vendia antes (total do caixa, pedidos no WhatsApp ou cupons, pode ser aproximado); cidade e bairro; como o cliente compra hoje (balcão, WhatsApp, aplicativo, site); desde quando caiu ou travou e o que mudou nessa época; quem é o concorrente que vende mais. Com conta Intelimidia, leia antes `get_profile` e `get_store` e não pergunte o que já está lá.
2. **Onde o cliente desse ramo já compra.** Liste de 2 a 4 lugares em que o cliente desse ramo decide e compra nessa cidade: aplicativo de entrega (iFood para restaurante, farmácia, mercado e pet), busca no mapa (Google Maps), marketplace de produto (Mercado Livre, Shopee), site de reserva ou de agenda do ramo (Booking para pousada, Doctoralia para consultório). São exemplos: se você tiver busca na web, confira se o canal atende essa cidade e aceita esse tipo de negócio antes de recomendar. Sem busca, diga que a pessoa precisa conferir. Depois veja, para cada lugar, se o negócio está lá e se o concorrente está.
3. **As 7 causas, nesta ordem.** Marque cada uma como "ok", "problema" ou "não sei", sempre com o que você viu ou o que a pessoa contou:
   - **Canal:** não está no lugar em que o cliente compra (passo 2).
   - **Ser achado:** perfil no Google Maps sem horário, telefone, fotos ou categoria certa; Instagram sem endereço e sem botão de contato (`get_instagram_status`, `list_instagram_media`).
   - **Oferta e preço:** o concorrente entrega, parcela, aceita convênio ou tem o produto que falta.
   - **Atendimento:** demora para responder no WhatsApp, fecha cedo, falta estoque. Muitos contatos e pouca venda em `list_ad_leads` apontam para cá.
   - **Reputação:** nota e número de avaliações bem abaixo do concorrente.
   - **Cliente que volta:** ninguém chama de novo quem já comprou.
   - **Visibilidade e anúncio:** só agora. Com conta, `diagnose_ads` e `compare_with_niche`; para o concorrente, `analyze_local_competitor`, que só devolve os links das bibliotecas públicas de anúncios: mostra o que ele anuncia, não quanto gasta nem quanto vende. Se o `diagnose_ads` disser "clica mas não compra", a causa está em oferta ou atendimento, não no anúncio.
4. **Veredito.** Uma frase: "Seu maior problema hoje é X". Depois: por que (o que foi visto e o que foi só relatado), a primeira correção com o passo a passo para esta semana, e o que olhar em 14 dias para saber se funcionou. No máximo mais 2 correções, em ordem. Sem número de venda, ou sem prova do que você apontou, diga "a causa mais provável é X" e qual número confirmaria (pedidos por semana no aplicativo, venda do caixa por dia). "O concorrente vende mais" é relato da pessoa até haver dado: não afirme. Peça para ela anotar a venda desta semana, para comparar em 14 dias.
5. **Onde o anúncio entra.** Se a causa for uma das 6 primeiras, diga com todas as letras "não anuncie agora": é pagar para levar gente a um caminho quebrado. Nessa resposta não ofereça plano, crédito nem aumento de verba; sem conta Intelimidia, deixe o link de cadastro para o fim, em uma linha, como o passo de depois da correção. O anúncio entra depois, apontando para o canal certo. Aí ofereça criar o anúncio (habilidade `criar-anuncio`) e medir com um link rastreável (`list_tracking_links`). Se a causa for visibilidade, siga `anuncio-nao-performa` ou `concorrente-aparece-mais`.

Os passos 1 a 4 valem mesmo sem conta Intelimidia e sem nenhum anúncio. Não empurre plano nem anúncio antes do veredito. O que você não conseguiu ver fica como "não visto".

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
