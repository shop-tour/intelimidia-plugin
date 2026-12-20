---
name: relatorio-de-resultados
description: Use quando a pessoa quer saber como estão os anúncios, quanto gastou, quantas pessoas viram ou clicaram, qual anúncio é o melhor, ou pede um resumo ou relatório da semana ou do mês ("como estão meus anúncios?", "valeu a pena?", "qual anúncio está melhor?", "quanto rendeu"). Também em inglês ("how are my ads doing?", "ads report") e espanhol ("¿cómo van mis anuncios?"). Lê os números reais da conta Intelimidia.
---

# Relatório de resultados

1. **Período.** Use a semana por padrão; o mês se a pessoa pedir ou se a semana tiver pouco dado.
2. **Visão geral.** Chame `get_ads_dashboard`. Traga em até 5 linhas: quanto apareceu (impressões), quantos clicaram, quanto custou cada clique (CPC), a taxa de clique (CTR) e os alertas.
3. **Ranking.** Mostre o melhor e o pior anúncio do período. Para o pior, chame `get_ad_metrics` e diga em uma frase o motivo provável.
4. **Onde rende mais.** Compare as redes (Instagram, Facebook, Google, TikTok) e diga qual traz o clique mais barato.
5. **O que a IA já fez.** Chame `get_ads_manager_summary` e `list_ads_manager_outcomes`: quantas ações foram aplicadas e o ganho medido.
6. **Próximo passo.** Uma ação só: aprovar uma sugestão pendente, trocar o vídeo do pior anúncio ou mover a verba.

## Sempre
- Fale simples, para o dono do negócio. Explique cada sigla na primeira vez.
- Nunca invente números, nem do usuário nem de concorrente. Sem dado, diga que não há dado.
- Mudanças na conta (criar, editar, pausar, gastar crédito, enviar mensagem) só com o "sim" da pessoa. Se a ferramenta de mudança não estiver disponível ou voltar erro de permissão, entregue o passo a passo para fazer no app https://web.intelimidia.com.br.
- Erro `plan_required`: explique em uma frase o que o plano libera e mande o `upgrade_url` que veio no erro.
- Sem conta Intelimidia: explique em uma frase o que ela faz (você posta um vídeo uma vez e a IA cria, distribui e otimiza o anúncio 24 horas em Instagram, Facebook, Google e TikTok) e mande o link de cadastro da tela de login do conector.
