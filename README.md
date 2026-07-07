# DJ Euro Management — Landing Page (EN)

Site institucional em página única (HTML/CSS/JS puro — sem build, sem dependências de node).

## Estrutura

```
/
├── index.html     ← o site inteiro (HTML + CSS + JS embutidos)
├── vercel.json     ← config opcional de deploy (headers/cache)
└── README.md
```

## Como rodar localmente

Não precisa de servidor nem `npm install`. É só abrir o `index.html` no navegador, ou:

```bash
npx serve .
```

## Deploy no GitHub

1. Criar um repositório novo (ex: `dj-euro-management`)
2. Subir estes arquivos para a branch `main`
3. Se for usar **GitHub Pages**: Settings → Pages → Deploy from branch → `main` / `root`

## Deploy no Vercel

1. Importar o repositório do GitHub em [vercel.com/new](https://vercel.com/new)
2. Framework preset: **Other** (é HTML estático, não precisa de build command)
3. Build command: (deixar vazio)
4. Output directory: `.` (raiz)
5. Deploy

O Vercel detecta o `index.html` automaticamente na raiz.

## ⚠️ Antes de publicar — 3 configurações pendentes

O formulário de inscrição (modal "Apply now") já está funcional, mas depende de 3 integrações externas que **ainda não foram conectadas**. Procure por `CONFIG` no `index.html` (~linha 1300):

```js
var CONFIG = {
  sheetsURL: 'PASTE_YOUR_APPS_SCRIPT_URL_HERE',
  emailjs_service:  'PASTE_YOUR_SERVICE_ID',
  emailjs_template: 'PASTE_YOUR_TEMPLATE_ID',
  emailjs_pubkey:   'PASTE_YOUR_PUBLIC_KEY',
  whatsapp_num: '353834764932'   // já configurado
};
```

| Campo | O que é | Onde pegar |
|---|---|---|
| `sheetsURL` | URL de um Google Apps Script (Web App) para salvar as respostas numa planilha | [developers.google.com/apps-script](https://developers.google.com/apps-script) — criar um script vinculado a uma Google Sheet, publicar como Web App |
| `emailjs_service` / `emailjs_template` / `emailjs_pubkey` | Credenciais do [EmailJS](https://www.emailjs.com/) para enviar email de notificação a cada inscrição | Criar conta gratuita no EmailJS → criar um Service + Template → copiar os 3 IDs |
| `whatsapp_num` | Número que recebe a mensagem pronta via WhatsApp Web | Já preenchido: `353834764932` (+353 083 476 4932) |

**Se essas 3 chaves não forem preenchidas**, o site funciona normalmente e o WhatsApp continua funcionando (ele é a integração principal), mas o e-mail automático e o salvamento em planilha ficam desativados — o console do navegador mostra um aviso (`⚠️ not configured yet`) em vez de dar erro, então não quebra nada.

## Domínio próprio

Depois do primeiro deploy, em Vercel → Project → Settings → Domains, é só apontar o domínio (ex: `djeuromanagement.com`) e seguir as instruções de DNS que o Vercel mostra.

## Contato do projeto

Pomadex Productions — pomadexproductions@gmail.com
