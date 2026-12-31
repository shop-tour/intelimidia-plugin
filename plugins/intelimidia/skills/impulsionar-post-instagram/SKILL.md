---
name: impulsionar-post-instagram
description: Use quando a pessoa quer impulsionar, turbinar ou promover um post ou reels do Instagram, transformar um vídeo que já postou em anúncio, ou diz que o botão impulsionar do Instagram gasta e não traz cliente ("impulsionar post", "turbinar reels", "promover publicação", "na hora de impulsionar deixo o público no automático ou escolho eu?", "impulsiono pelo botão do Instagram ou pelo Gerenciador de Anúncios?"). Também em inglês ("boost my Instagram post", "promote my reel") e espanhol ("promocionar mi publicación"). Usa o vídeo do Instagram conectado para criar um anúncio que roda em várias redes, não só no Instagram.
---

# Impulsionar post do Instagram

1. **Conexão.** Chame `get_instagram_status`. Se não estiver conectado, explique que a conexão é feita uma vez no app https://web.intelimidia.com.br e pare aqui com o passo a passo.
2. **Escolher o post.** Chame `list_instagram_media` e mostre os 5 vídeos mais recentes, com data e legenda curta. Ajude a escolher: vale mais o vídeo que mostra o produto em uso nos primeiros 3 segundos.
3. **Checar o vídeo.** Ofereça `request_video_analysis` para o vídeo escolhido (consome crédito: veja `get_video_analysis_credits` e confirme antes). Mostre a nota e o ajuste mais importante.
4. **Preencher.** Chame `start_ad_autofill` com o vídeo e `get_ad_autofill` até `done`. Revise os campos com a pessoa.
5. **Criar.** Com o "sim", chame `create_ad_from_instagram`. Explique a diferença do botão impulsionar: aqui o mesmo vídeo roda em Instagram, Facebook, Google e TikTok, e a IA ajusta a verba para onde dá mais resultado.
6. **Acompanhar.** Combine ver `get_ad_metrics` em 3 a 7 dias.

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
