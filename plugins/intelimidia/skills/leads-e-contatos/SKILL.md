---
name: leads-e-contatos
description: Use quando a pessoa pergunta quem se interessou pelos anúncios, quer ver os contatos, leads ou cadastros que chegaram, ou não sabe o que fazer com eles ("quem respondeu meu anúncio?", "meus leads", "chegou cliente?", "como responder os interessados", "o anúncio lotou meu WhatsApp e não dou conta de responder", "chamam pelo anúncio de noite, com a loja fechada, e eu perco o cliente", "marcam horário pelo anúncio e não aparecem"). Também em inglês ("show my leads") e espanhol ("mis contactos del anuncio"). Lista os leads da Intelimidia e ajuda a responder rápido.
---

# Leads e contatos

1. **Listar.** Chame `list_ad_leads`. Mostre os mais recentes primeiro: nome, de qual anúncio veio, data e as respostas do formulário. Não repita e-mail ou telefone completos sem a pessoa pedir.
2. **Prioridade.** Destaque quem chegou nas últimas 24 horas: lead respondido rápido fecha muito mais.
3. **Resposta pronta.** Ofereça uma mensagem curta de primeiro contato para WhatsApp, no tom do negócio, que a pessoa copia e envia ela mesma.
4. **Origem.** Se um anúncio traz muitos leads, chame `get_ad_metrics` dele e diga quanto custou cada lead.
5. **Sem leads.** Se não houver nenhum, veja se algum anúncio usa um objetivo de leads (`list_ads`, `list_ad_objectives`) e sugira o ajuste.

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
