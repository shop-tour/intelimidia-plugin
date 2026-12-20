---
name: agencia-e-clientes
description: Use quando a pessoa é agência, gestor de tráfego, social media ou freelancer e cuida de anúncios de vários clientes, quer cadastrar um cliente, ver os resultados de um cliente ou mandar relatório para ele ("sou gestor de tráfego", "relatório pro meu cliente", "mandar resultado no WhatsApp do cliente", "gerenciar vários clientes"). Também em inglês ("agency client reporting") e espanhol ("reporte para mi cliente"). Usa a gestão de clientes e relatórios da Intelimidia.
---

# Agência e clientes

1. **Clientes.** Chame `list_clients`. Se o cliente não existir, ofereça `create_client` (com o "sim").
2. **Resultados do cliente.** Chame `get_client_ad_metrics` para o período pedido. Resuma em até 5 linhas, em linguagem que o cliente final entende.
3. **Relatório.** Chame `get_client_report_settings`. Mostre a frequência e quem recebe. Para mudar, `update_client_report_settings`.
4. **Enviar agora.** `send_client_report` manda mensagem de verdade para o cliente por WhatsApp ou e-mail (até 5 por dia por cliente): só com o "sim" explícito. O PDF fica em `get_client_report_pdf` e o histórico em `list_client_reports`.
5. **Próximo passo.** Aponte o cliente com o pior resultado e ofereça o diagnóstico (habilidade anuncio-nao-performa).

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
