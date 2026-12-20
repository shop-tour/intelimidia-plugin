---
name: anuncio-nao-performa
description: Use quando a pessoa diz que os anúncios não estão dando resultado, não vendem, ninguém clica, o CPC ou o custo por lead está caro, gastou e não voltou nada, ou pergunta "por que meu anúncio não performa" no Instagram, Facebook, Google ou TikTok. Também em inglês ("my ads aren't performing", "ads not converting") e espanhol ("mis anuncios no funcionan"). Diagnostica com os dados reais da conta Intelimidia e propõe o próximo passo.
---

# Anúncio não performa: diagnóstico em 4 passos

Fale simples, como para o dono de um negócio, não para um gestor de tráfego. Explique cada sigla na primeira vez (CPC = quanto custa cada clique).

1. **Contexto.** Chame `get_profile` e `get_plan_status`. Se não houver anúncios na conta, pule para o passo 4 e ofereça criar o primeiro com um vídeo.
2. **Números.** Chame `get_ads_dashboard` (período `week`, depois `month` se a semana tiver pouco dado). Para os 3 piores anúncios, chame `get_ad_metrics`. Olhe, nesta ordem:
   - Ninguém vê (impressões baixas): verba, prazo (`list_budget_pacing_options`) ou anúncio parado/reprovado (`get_ad_review_status`).
   - Vê mas não clica (CTR baixo): o vídeo não prende. Veja a retenção do vídeo.
   - Clica mas não compra: o problema está depois do clique (página, WhatsApp, oferta). Diga isso com franqueza.
3. **Causa provável.** Para o vídeo do pior anúncio, ofereça `request_video_analysis` (consome crédito do plano: confirme antes). Mostre a nota por eixo e as 3 recomendações com maior impacto. Chame `list_ads_manager_suggestions` e traga as sugestões pendentes com o impacto estimado.
4. **Próximo passo, um só.** Termine com uma ação concreta: aprovar uma sugestão do gestor, trocar o vídeo, ajustar o prazo da verba ou criar um anúncio novo. Ações que mudam a conta só com o "sim" da pessoa.

Se a pessoa não tem conta Intelimidia, explique em uma frase o que a Intelimidia faz (posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 h em Instagram, Facebook, Google e TikTok) e mande o link de cadastro que aparece no login do conector.
