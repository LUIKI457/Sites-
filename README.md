# Wingman Assist

Aplicativo web mobile-first de pedidos e colaboração entre Wingmen.

## GitHub Pages
Abra Settings → Pages e escolha **GitHub Actions** em Build and deployment. O workflow publica em `https://luiki457.github.io/Sites-/`.

## Supabase
Frontend conectado ao projeto JogoPerfeito usando apenas a publishable key. Nunca coloque service_role ou secrets no repositório.

Requer as tabelas `wingman_profiles`, `wingman_assist_requests`, a view `wingman_leaderboard`, as RPCs `claim_wingman_request`, `request_wingman_verification` e `review_wingman_request`, além da Edge Function `wingman-login` para login por usuário.

O cache offline guarda apenas a interface. Login, dados e ações precisam de internet.