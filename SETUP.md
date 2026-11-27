# NutriTrack v0.6
1. Abra `config.js` em um editor de texto.
2. A URL do Supabase já está preenchida.
3. Substitua `COLE_AQUI_SUA_CHAVE_PUBLICAVEL` pela chave `sb_publishable_...`.
4. Salve o arquivo. Nunca use `sb_secret_` ou `service_role`.
5. O app precisa ser servido por HTTP/HTTPS; não abra o HTML diretamente como arquivo.
6. Para testar no computador com Python: `python -m http.server 8000` e abra `http://localhost:8000`.
O projeto inclui cadastro/login, registros de refeições e hidratação. Não inclui ainda IA real de fotos ou banco nutricional completo.
