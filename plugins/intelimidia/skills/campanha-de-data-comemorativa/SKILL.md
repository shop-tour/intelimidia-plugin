---
name: campanha-de-data-comemorativa
description: Use quando a pessoa quer anunciar uma promoção, um lançamento ou uma data comemorativa (Natal, Ano Novo, volta às aulas, Carnaval, Páscoa, Dia das Mães, Dia dos Namorados, Dia dos Pais, Dia das Crianças, Black Friday) ou um evento da loja ("campanha de Natal", "promoção de Black Friday", "anúncio para o Dia das Mães", "lançamento de produto", "janeiro é fraco na minha loja, vale anunciar depois do Natal?", "abri minha loja agora, como faço o bairro saber que inaugurei?"). Também em inglês ("holiday ad campaign") e espanhol ("campaña de Navidad", "acabo de abrir mi tienda, ¿cómo se entera el barrio?"). Monta a campanha com prazo certo na Intelimidia.
---

# Campanha de data comemorativa

1. **Data e prazo.** Confirme a data, a oferta e até quando vale. Conte os dias até lá.
2. **Começar antes.** Recomende começar 7 a 14 dias antes, para a IA aprender, e não no dia.
3. **Criativo.** Sugira 2 ou 3 roteiros curtos de vídeo com o tema da data, a oferta nos 3 primeiros segundos e o prazo dito em voz alta ("só até sábado").
4. **Ritmo da verba.** Chame `list_budget_pacing_options` e escolha o prazo que termina na data. Com o "sim", `set_budget_pacing`.
5. **Criar.** Siga os passos da habilidade criar-anuncio para cada vídeo.
6. **Depois da data.** Combine pausar (`pause_ad`, com o "sim") os anúncios da promoção quando ela acabar, para não gastar com oferta vencida.

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
