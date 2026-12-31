---
name: dar-certo-no-nicho
description: Use quando a pessoa pergunta como anunciar e dar certo no nicho ou ramo dela ("preciso entender como dar certo no meu nicho", "como anunciar uma clínica / pizzaria / loja de roupa / academia", "qual anúncio funciona no meu segmento", "tenho um delivery e quero pedido direto, não só pelo iFood", "quanto investir em anúncio para o meu tipo de negócio", "a agenda do meu salão está cheia de horário vago, anúncio resolve?", "meu restaurante fica vazio durante a semana, anúncio ajuda?"). Também "how to succeed with ads in my niche" e "cómo anunciar en mi nicho". Monta um plano de anúncios para o nicho e a cidade, com vídeo.
---

# Dar certo no nicho: plano de anúncios

1. **Nicho e cidade.** Pergunte o que a pessoa vende, para quem e em que cidade. Encaixe numa categoria com `list_ad_categories` e escolha o objetivo com `list_ad_objectives` (vender no WhatsApp, receber contatos, levar gente à loja, ser lembrado).
2. **O que funciona no nicho.** Antes do anúncio, confira se o negócio está nos lugares em que o cliente desse ramo já compra (aplicativo de entrega, Google Maps, marketplace); se não estiver, isso vem primeiro: siga `diagnostico-do-negocio`. Depois dê 3 padrões do ramo, curtos e práticos: gancho dos 3 primeiros segundos do vídeo, oferta que costuma converter, melhor rede para esse público. Chame `compare_with_niche` para trazer a média real de custo por clique, cliques e retenção de vídeo da categoria na cidade; se vier `insufficient`, diga que ainda não há anunciantes suficientes para comparar. Sem dado, diga que é ponto de partida, não garantia.
3. **Primeiro teste.** Proponha 2 a 3 vídeos curtos, com o roteiro de cada um em 3 linhas, verba por prazo (`list_budget_pacing_options`) e redes do plano (`get_plan_status`).
4. **Pôr no ar.** Com o vídeo da pessoa: `import_media_from_url` ou `create_media_upload`, depois `start_ad_autofill` e `create_ad` (só com o "sim" dela). Se o plano não permitir, use `get_upgrade_link`.
5. **Acompanhar.** Combine olhar de novo em 7 dias com `get_ad_metrics` e as sugestões do gestor (`list_ads_manager_suggestions`).

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
