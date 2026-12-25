---
name: anuncio-reprovado
description: Use quando o anúncio foi reprovado, rejeitado, barrado, está parado em análise há muito tempo ou não começou a rodar ("meu anúncio foi reprovado", "anúncio em análise", "por que meu anúncio não está no ar?", "anúncio rejeitado no Facebook", "pesquiso no Google e não vejo meu anúncio, ele está rodando mesmo?"). Também em inglês ("my ad was rejected", "ad stuck in review") e espanhol ("mi anuncio fue rechazado"). Mostra o motivo na Intelimidia e ajuda a corrigir.
---

# Anúncio reprovado ou parado

1. **Achar o anúncio.** Chame `list_ads` e confirme qual é.
2. **Status.** Chame `get_ad_review_status`: processando, em análise, no ar, pausado, reprovado (com o motivo) ou erro, e o que fazer agora.
3. **Detalhes.** Chame `get_ad` para ver o texto, o vídeo e o motivo. Chame `get_ad_placements` para ver em quais redes falhou.
4. **Corrigir.** Explique o motivo em palavras simples e proponha a correção (texto, vídeo ou página de destino). `improve_ad_description` ajuda a reescrever o texto. Com o "sim", aplique com `update_ad`.
5. **Parado em análise.** Se estiver só em análise, diga o prazo normal e combine checar de novo depois.

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
