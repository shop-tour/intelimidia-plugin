---
name: dar-certo-no-nicho
description: Use quando a pessoa pergunta como anunciar e dar certo no nicho ou ramo dela ("preciso entender como dar certo no meu nicho", "como anunciar uma clínica / pizzaria / loja de roupa / academia", "qual anúncio funciona no meu segmento", "quanto investir em anúncio para o meu tipo de negócio"). Também "how to succeed with ads in my niche" e "cómo anunciar en mi nicho". Monta um plano de anúncios para o nicho e a cidade, com vídeo.
---

# Dar certo no nicho: plano de anúncios

1. **Nicho e cidade.** Pergunte o que a pessoa vende, para quem e em que cidade. Encaixe numa categoria com `list_ad_categories` e escolha o objetivo com `list_ad_objectives` (vender no WhatsApp, receber contatos, levar gente à loja, ser lembrado).
2. **O que funciona no nicho.** Dê 3 padrões do ramo, curtos e práticos: gancho dos 3 primeiros segundos do vídeo, oferta que costuma converter, melhor rede para esse público. Se houver dados da conta, confirme com `get_ads_dashboard`; se não, diga que é ponto de partida, não garantia.
3. **Primeiro teste.** Proponha 2 a 3 vídeos curtos, com o roteiro de cada um em 3 linhas, verba por prazo (`list_budget_pacing_options`) e redes do plano (`get_plan_status`).
4. **Pôr no ar.** Com o vídeo da pessoa: `import_media_from_url` ou `create_media_upload`, depois `start_ad_autofill` e `create_ad` (só com o "sim" dela). Se o plano não permitir, use `get_upgrade_link`.
5. **Acompanhar.** Combine olhar de novo em 7 dias com `get_ad_metrics` e as sugestões do gestor (`list_ads_manager_suggestions`).
