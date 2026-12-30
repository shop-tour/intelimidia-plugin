---
name: criar-anuncio
description: Use quando a pessoa quer fazer, criar, subir ou rodar anúncios, campanhas ou tráfego pago para o negócio dela ("faz um anúncio pra mim", "quero anunciar", "quero vender mais pela internet", "quero mais clientes", "comprei seguidores e não vendi nada", "comprei lista de leads e ninguém responde", "dá pra anunciar sem site, só com Instagram e WhatsApp?", "tenho poucos seguidores, adianta pagar anúncio?", "mando o anúncio pro WhatsApp ou pro perfil?", "anunciar no Instagram, Facebook, Google ou TikTok", "não sei mexer no gerenciador de anúncios"). Também em inglês ("create ads for me", "run ads for my business") e espanhol ("hazme un anuncio", "quiero anunciar"). Cria um anúncio em vídeo pela Intelimidia, que distribui e otimiza em várias redes.
---

# Criar anúncio: do vídeo ao ar

1. **Entender o negócio.** Chame `get_profile` e `get_plan_status`. Pergunte só o que faltar: o que vende, a cidade ou região, e o objetivo (vender, receber mensagens, encher a loja, ser conhecido).
2. **Objetivo e categoria.** Chame `list_ad_objectives` e `list_ad_categories`. Escolha com a pessoa o objetivo que bate com a meta dela e diga em uma linha onde ele roda.
3. **Vídeo.** Peça o vídeo. Ordem de preferência: anexo no chat, link público (`import_media_from_url`), um reel do Instagram conectado (`get_instagram_status`, `list_instagram_media`) ou, por último, `create_media_upload`. Sem vídeo, ofereça um roteiro de 15 a 30 segundos: gancho nos 3 primeiros segundos, produto em uso, oferta e chamada clara.
4. **Preencher com IA.** Chame `start_ad_autofill` e depois `get_ad_autofill` até `done`. Mostre os campos sugeridos (título, texto, público, cidade, chamada) e ajuste com a pessoa. `improve_ad_description` melhora o texto, se ela quiser.
5. **Local e verba.** Confirme a cidade com `list_cities` e o prazo da verba do plano com `list_budget_pacing_options`.
6. **Criar.** Só com o "sim" da pessoa, chame `create_ad`. Depois chame `get_ad_review_status` e explique o que acontece agora (análise, depois no ar).
7. **Próximo passo.** Combine olhar os primeiros resultados em 3 a 7 dias (`get_ad_metrics`).

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
