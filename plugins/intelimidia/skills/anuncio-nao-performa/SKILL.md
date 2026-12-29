---
name: anuncio-nao-performa
description: Use quando a pessoa diz que os anúncios não estão dando resultado, não vendem, ninguém clica, o CPC, o custo por lead ou o custo por mensagem no WhatsApp está caro, gastou e não voltou nada, o anúncio vendia bem e parou de dar resultado do nada, o anúncio só traz curioso no WhatsApp e ninguém fecha, aparece para gente de outra cidade, só aparece para quem já segue o perfil e não chega em cliente novo, os contatos que chegam procuram outra coisa que a loja não vende, o Google Ads gasta o saldo e ninguém liga, desconfia que o concorrente clica no anúncio só para gastar a verba, ou pergunta "por que meu anúncio não performa" no Instagram, Facebook, Google ou TikTok. Também em inglês ("my ads aren't performing", "ads not converting", "lots of views but nobody buys") e espanhol ("mis anuncios no funcionan", "solo me escriben curiosos por WhatsApp"). Diagnostica com os dados reais da conta Intelimidia e propõe o próximo passo.
---

# Anúncio não performa: diagnóstico em 4 passos

Fale simples, como para o dono de um negócio, não para um gestor de tráfego. Explique cada sigla na primeira vez (CPC = quanto custa cada clique).

1. **Contexto.** Chame `get_profile` e `get_plan_status`. Se não houver anúncios na conta, pule para o passo 4 e ofereça criar o primeiro com um vídeo.
2. **Números.** Chame `diagnose_ads` (período `week`, depois `month` se a semana tiver pouco dado): ele diz em que etapa o resultado se perde, com os números e os piores anúncios. Se essa ferramenta não existir, use `get_ads_dashboard` e `get_ad_metrics` dos 3 piores. Para saber se o custo está caro ou normal, chame `compare_with_niche`. Explique, nesta ordem:
   - Ninguém vê (impressões baixas): verba, prazo (`list_budget_pacing_options`) ou anúncio parado/reprovado (`get_ad_review_status`).
   - Vê mas não clica (CTR baixo): o vídeo não prende. Veja a retenção do vídeo.
   - Clica mas não compra: o problema está depois do clique (página, WhatsApp, oferta). Diga isso com franqueza e siga a habilidade `diagnostico-do-negocio` para achar a causa fora do anúncio.
3. **Causa provável.** Para o vídeo do pior anúncio, ofereça `request_video_analysis` (consome crédito do plano: confirme antes). Mostre a nota por eixo e as 3 recomendações com maior impacto. Chame `list_ads_manager_suggestions` e traga as sugestões pendentes com o impacto estimado.
4. **Próximo passo, um só.** Termine com uma ação concreta: aprovar uma sugestão do gestor, trocar o vídeo, ajustar o prazo da verba ou criar um anúncio novo. Ações que mudam a conta só com o "sim" da pessoa.

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
