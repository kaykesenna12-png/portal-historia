# Históriando com o Prof. Elton

Plataforma educacional em português do Brasil, feita com React, Vite e Supabase.

## Publicação gratuita
O repositório usa GitHub Pages e um workflow automático. Cada atualização na branch main inicia uma nova publicação. O primeiro deploy pode exigir habilitar **Settings → Pages → Build and deployment → Source: GitHub Actions** no repositório.

## Banco de dados e segurança
O frontend usa somente a chave pública (publishable) do Supabase. Nunca coloque uma chave service_role no navegador. As tabelas usam Row Level Security.

## Liberar o primeiro administrador
1. Cadastre-se no site com o e-mail que será o administrador.
2. No Supabase, abra Authentication → Users, selecione o usuário e defina em **App Metadata** o campo `role` com valor `admin`.
3. No SQL Editor, execute, substituindo pelo seu e-mail:

```sql
update public.profiles set role = 'admin' where email = 'SEU_EMAIL';
```

4. Saia e entre novamente no site. Não use User Metadata para definir permissões: o papel administrativo deve ficar em App Metadata.

## Recursos
Biblioteca, temas, videoaulas, cadastro/login, área do aluno e painel inicial de coordenação. O recurso “Pergunte à História” está identificado como preparação para integração futura; esta versão não chama API de IA paga.

## Custos e limites
A hospedagem GitHub Pages e o projeto Supabase foram configurados em planos gratuitos. Os provedores podem alterar limites, regras de inatividade e condições dos planos; não há promessa de capacidade ilimitada. Não ativamos serviços pagos.
