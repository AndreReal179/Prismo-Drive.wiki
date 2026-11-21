# Para desenvolvedores

Como o projeto está organizado e como uma versão nova chega aos celulares.

## Estrutura do repositório

```
PrismoDrive/                 app Android
  app/src/main/java/…        código nativo em Kotlin (assistente de rotas, GPS, notificações, atualizador)
  app/src/main/assets/       a interface do app (index.html em WebView) e o guia com prints
  supabase/migrations/       SQL do banco (rodar em ordem de data no SQL Editor do Supabase)
  supabase/functions/        funções do servidor: suporte, push, backup, mp-criar, mp-webhook
  NOVIDADES.md               o que mudou (vira a janela de Novidades do app)
  novidades/gerar.py         monta o novidades.js de cada versão
PrismoAdmin/                 programa do administrador (Electron, Windows)
docs/                        páginas públicas (GitHub Pages): privacidade, termos, pagamento, excluir conta
.github/workflows/           build-apk.yml · build-admin.yml · limpar-releases.yml
```

## Como sai uma versão nova do app

1. Uma mudança chega no `main` (fora das pastas `PrismoAdmin/`).
2. O workflow **Gerar APK Prismo Drive** monta o número da versão a partir das tags (sobe sozinho se já existir), gera as Novidades e assina o APK.
3. Ele publica o Release `vX.Y.Z` com o APK e o `versao.json`.
4. O app procura `releases/latest` ao abrir e oferece **Baixar agora**.

## Como sai uma versão nova do Prismo Admin

1. Uma mudança chega em `PrismoAdmin/`.
2. O workflow **Gerar Prismo Admin (Windows)** gera o instalador `.exe` e publica o Release `admin-v1.0.N` como **pré-lançamento** (nunca como "latest", para não confundir o atualizador do app).
3. O programa instalado acha a versão nova sozinho.

## Servidor (Supabase)

- **Conta e banco:** login por e-mail (e Google), perfis, planos, pagamentos, suporte, missões e insígnias.
- **Funções:** `suporte` (chamados e e-mail), `push` (notificações pelo Firebase), `backup`, `mp-criar` e `mp-webhook` (Mercado Pago).
- **Regras:** o que é só do administrador passa por funções que conferem a conta no servidor.

## Segurança

- Chaves de assinatura, senhas e chaves secretas ficam só nos **Secrets** do GitHub e do Supabase. **Nunca** no repositório nem no app.
- A chave que fica no app é a **pública** do Supabase: o acesso aos dados é protegido no servidor.
