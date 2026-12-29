# Históriando com o Prof. Elton

Plataforma educacional de História em português do Brasil.

## Tecnologias
- React 19 e Vite 7 na interface.
- Supabase (PostgreSQL, autenticação, Row Level Security e Edge Functions).
- Gemini por meio da Edge Function `ask-history`; a chave fica no ambiente seguro do Supabase, nunca no navegador.
- GitHub Pages para publicação do frontend estático.

## Recursos
- Biblioteca de coleções e temas históricos.
- Videoaulas e podcasts.
- Assistente do Prof. Elton.
- Cadastro, login e área do estudante.
- Envio e acompanhamento de sugestões.
- Painel administrativo para gerenciar conteúdos.
- Desafios históricos com correção no banco de dados.
- Ranking público com pontuação agregada, sem expor e-mails dos estudantes.

## Formato das questões dos desafios
No painel administrativo, em **Atividades → Questões**, use JSON neste formato:

```json
[
  {
    "question": "Em que ano começou a Primeira Guerra Mundial?",
    "options": ["1912", "1914", "1916", "1918"],
    "answer": 1
  }
]
```

O campo `answer` é o índice da opção correta, começando em zero. A pontuação é calculada pela função segura `submit_activity_attempt` no Supabase; não é confiável aceitar a pontuação enviada pelo navegador.

## Publicação
A branch `main` utiliza GitHub Actions para gerar e publicar o diretório `dist` no GitHub Pages. O site é estático; autenticação, banco de dados e IA continuam sendo atendidos pelo Supabase e Gemini.

## Custos e limites
A configuração busca permanecer nos planos gratuitos. GitHub Pages, Supabase e Gemini têm cotas, limites de uso e regras que podem mudar. Não há garantia de uso ilimitado nem de custo zero caso os limites gratuitos sejam ultrapassados. Nenhum serviço pago deve ser ativado sem autorização.
