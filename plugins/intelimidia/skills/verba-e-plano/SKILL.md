---
name: verba-e-plano
description: Use quando a pessoa pergunta quanto investir em anúncios, quanto custa anunciar, qual plano escolher, se a verba está acabando rápido demais ou como dividir o orçamento no mês ("quanto devo gastar com anúncio?", "quanto custa a Intelimidia?", "minha verba acaba rápido", "tenho só 10 reais por dia, dá resultado?", "a Meta cobra imposto no anúncio, com pouca verba ainda compensa?", "orçamento de tráfego pago", "vale a pena pagar anúncio ou só postar de graça?", "pago um influenciador da cidade ou faço anúncio?", "panfleto e rádio da cidade ou anúncio na internet?", "aumentei a verba e o resultado piorou", "pago o selo de verificado do Instagram ou coloco esse dinheiro em anúncio?", "apareceu uma cobrança de anúncio no cartão que não reconheço"). Também em inglês ("how much should I spend on ads?") e espanhol ("¿cuánto invertir en anuncios?"). Usa os planos e o ritmo de verba da Intelimidia.
---

# Verba e plano

1. **Onde está.** Chame `get_plan_status`: plano atual, renovação, o que libera e quantos anúncios ativos ao mesmo tempo.
2. **Opções.** Chame `list_plans` e mostre os planos numa tabela curta (preço em reais, o que inclui). O preço vem em centavos: divida por 100.
3. **Recomendar.** Escolha pelo objetivo e pelo tamanho do negócio, sem empurrar o mais caro. Diga em uma frase por que aquele plano serve.
4. **Ritmo da verba.** Chame `list_budget_pacing_options`. Explique que a verba do plano pode ser espalhada em mais ou menos dias. Mude com `set_budget_pacing` só com o "sim".
5. **Assinar.** `get_upgrade_link` traz o link da tela de planos. O pagamento acontece só no app ou na web.
6. **Histórico.** Se a pessoa perguntar das cobranças, use `list_billing_history`.

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
