# MedReview V4 - Gemini corrigido

Versão completa corrigida para usar Gemini sem SDK externo.

## Variáveis obrigatórias na Vercel

```env
NEXT_PUBLIC_SUPABASE_URL=sua_url_supabase
NEXT_PUBLIC_SUPABASE_ANON_KEY=sua_chave_publica_supabase
GEMINI_API_KEY=sua_chave_do_google_ai_studio
```

## Deploy

```bash
npm install
npm run build
git add .
git commit -m "MedReview V4 corrigido"
git push
```

Na Vercel, faça deploy normalmente.

## Importante

Esta versão não usa `@google/generative-ai`.
A rota `app/api/ia/route.ts` chama a API Gemini por `fetch`, evitando o erro:

`Cannot read properties of undefined (reading 'contents')`


## V5 - Revisão inteligente

Novidades:
- Botão para apagar provas.
- Cadastro de questão/erro por força da memória.
- Calendário automático conforme:
  - Nível 0: 1, 3, 7, 15 e 30 dias
  - Nível 1: 3, 7 e 21 dias
  - Nível 2: 7, 21 e 60 dias
  - Nível 3: 21 e 60 dias
- Revisões de questões aparecem no calendário.
- Lista de revisões de questões pendentes.

Execute no Supabase:

```text
supabase/schema_v5_revisao_inteligente.sql
```
