---
name: avaliar-video-antes-de-anunciar
description: Use quando a pessoa pergunta se um vídeo, criativo ou reels vai funcionar como anúncio, quer uma nota ou opinião sobre o vídeo antes de gastar, ou pergunta como melhorar o criativo ("esse vídeo vai vender?", "avalia meu criativo", "o que melhorar no vídeo", "por que ninguém assiste meu vídeo", "dá pra fazer o vídeo do anúncio com o celular?", "tenho vergonha de aparecer, dá pra anunciar sem mostrar meu rosto?"). Também em inglês ("will this video work as an ad?", "review my ad creative") e espanhol ("¿este video funciona como anuncio?"). Faz a análise de vídeo com IA da Intelimidia.
---

# Avaliar vídeo antes de anunciar

1. **Crédito.** Chame `get_video_analysis_credits`. Se não houver crédito, diga quando renova e o que o plano libera (`list_plans`).
2. **Vídeo.** Aceite anexo, link público, YouTube ou um vídeo do Instagram conectado (`list_instagram_media`).
3. **Analisar.** Pergunte o objetivo (vender, mensagens, visitas, ser conhecido). Com o "sim", chame `request_video_analysis` e depois `get_video_analysis` até `completed`.
4. **Mostrar.** Traga a nota geral, as notas por eixo em uma tabela curta e as 3 recomendações de maior impacto, na ordem em que a pessoa deve fazer.
5. **Comparar.** Se houver análises anteriores (`list_video_analyses`), diga se este vídeo está melhor ou pior que os outros.
6. **Próximo passo.** Se a nota estiver boa, ofereça criar o anúncio com este vídeo (habilidade criar-anuncio). Se não, sugira a regravação com um roteiro de 15 a 30 segundos.

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
