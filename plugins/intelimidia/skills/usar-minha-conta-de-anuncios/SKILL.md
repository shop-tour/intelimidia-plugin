---
name: usar-minha-conta-de-anuncios
description: Use quando a pessoa já tem conta própria no Gerenciador de Anúncios da Meta ou no Google Ads e quer usar ela, ver quais contas estão conectadas, trocar a conta padrão ou entender a diferença entre a conta dela e a da Intelimidia ("já tenho conta no Meta Ads", "usar meu Google Ads", "conectar minha conta de anúncios", "a agência desligou minhas campanhas, como recomeço sozinho na minha conta?"). Também em inglês ("use my own Meta ad account") e espanhol ("usar mi cuenta de anuncios"). Gerencia as contas de anúncio conectadas à Intelimidia.
---

# Usar a minha conta de anúncios

1. **Contas conectadas.** Chame `list_ad_accounts`: quais contas Google Ads e Meta estão ligadas, o status e qual é a padrão.
2. **Explicar a diferença.** Na conta da Intelimidia, a verba já vem no plano. Na conta própria, a verba sai do cartão cadastrado na Meta ou no Google, e a Intelimidia cria e otimiza os anúncios lá.
3. **Conectar uma nova.** A conexão é feita no app https://web.intelimidia.com.br, em poucos cliques. Passe o caminho.
4. **Trocar a padrão.** Com o "sim", `set_default_ad_account`. Para um anúncio só, use `update_ad_placements`.
5. **Desconectar.** `disconnect_ad_account` só com pedido explícito, explicando o que deixa de rodar.

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
