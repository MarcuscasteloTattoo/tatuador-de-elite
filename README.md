# Tatuador de Elite — Plano de Vendas 2027

Página de captura: o tatuador se cadastra para receber um Plano de Vendas Personalizado para 2027,
entregue numa reunião individual e gratuita. Identidade preta e verde, ilustração em SVG (notebook com
gráfico em alta e o documento do plano) e formulário com primeiro nome, telefone
(país com bandeira e máscara), @ do Instagram e faturamento atual. Sem cronômetro.

Cada cadastro vai para o webhook do Make e para a planilha (aba **Aplicacoes**), com `campanha = plano-de-vendas-2027`.

Depois do cadastro:
- **Até R$ 10 mil:** tela "Caso a sua inscrição seja aprovada, nossa equipe entrará em contato pelo WhatsApp em até 24 horas".
- **R$ 10 mil para cima:** tela de prioridade + botão e redirecionamento (~1 s) para o WhatsApp da equipe (`whatsappComercial`),
  com nome, WhatsApp, Instagram e faturamento já na mensagem. Se a internet falhar no envio, vai para o WhatsApp mesmo assim.

Versões anteriores no histórico: LP Tattoo Week (`d5cad8d`) e "Concorra a uma análise gratuita" (`bc623f2`).

## Configuração (`window.LP_CONFIG`, no início do `index.html`)

| Campo | O que faz |
|---|---|
| `webhookMake` | Webhook do Make que recebe cada cadastro (campos: nome, whatsapp, whatsapp_numero, pais, instagram, instagram_link, faturamento, campanha, origem, utm_*, data_envio, pagina). |
| `endpoint` | URL `/exec` do Apps Script da planilha, cópia de segurança. A tela de sucesso aparece quando pelo menos um dos dois recebe. |
| `camposExtras.campanha` | Marca os cadastros desta oferta na planilha. |
| `instagramRedirect` | @ do Instagram para onde a pessoa vai depois de se cadastrar. Vazio = não redireciona. |
| `segundosAteRedirecionar` | Tempo na tela de sucesso antes de ir para o Instagram. |

Use `?origem=...` no link (ex.: `?origem=instagram`) para saber de onde veio cada cadastro.

## Publicar

**GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
Fica em `https://marcuscastelotattoo.github.io/tatuador-de-elite/`.

**Domínio do panfleto:** o QR code impresso aponta para `https://tatuadordeelite.com.br/`.
Para cair nesta LP, configure esse domínio em Settings → Pages → Custom domain e aponte o DNS
(registros A para 185.199.108.153, .109.153, .110.153, .111.153 e CNAME `www` → `marcuscastelotattoo.github.io`),
ou faça o site atual desse domínio redirecionar para o endereço do GitHub Pages.

## Configuração (`window.LP_CONFIG`, no início do `index.html`)

| Campo | O que faz |
|---|---|
| `endpoint` | URL que recebe as aplicações. Vazio = a página não envia e pede para falar no estande. |
| `formato` | `"json"`, `"form"` ou `"json-texto"` (use `"json-texto"` com Google Apps Script). |
| `vsl.url` | Link da VSL: YouTube (inclusive Shorts), Vimeo ou arquivo `.mp4`. Vazio = mostra a foto da equipe. |
| `vsl.formato` | `"vertical"` (9:16) ou `"horizontal"` (16:9). O player se ajusta à tela. |
| `vsl.capa` | Imagem de capa opcional. Sem capa, a vertical usa uma capa preta e dourada com "Assista antes de aplicar". |
| `vsl.duracao` | Ex.: `"2 min"`, aparece embaixo do botão de play. |
| `evento` / `fimDoEvento` | Nome do evento e data/hora de término (contagem regressiva). Hoje: 22/11/2026 23:59. |
| `encerrarAposPrazo` | `true` = depois do prazo o formulário some e aparece "Aplicações encerradas". |
| `estande` | Ex.: `"Estande 42"`. Aparece na tela de aprovado. |
| `whatsappComercial` | WhatsApp do comercial, só dígitos com DDI. Lead **quente** é levado direto para ele com os dados na mensagem. |

O vídeo só carrega quando a pessoa toca no play (a página abre rápido no 4G da feira).

## Rastrear de onde veio o lead

- QR do estande: `.../?origem=estande`
- QR do panfleto: `.../?origem=panfleto`
- Anúncios: `utm_source`, `utm_medium`, `utm_campaign`...

## Qualificação e caminhos do lead

Etapa 1: nome, WhatsApp e Instagram. Etapa 2: faturamento mensal, verba para anúncios e aceite das regras da garantia.

| Pergunta | Pontos |
|---|---|
| Faturamento | R$ 5–10 mil 1 · R$ 10–20 mil 2 · + de R$ 20 mil 3 |
| Verba para anúncios | até R$ 1.500 1 · R$ 1.500–3 mil 2 · + de R$ 3 mil 3 |

Todos os leads vão para a planilha (aba **Aplicacoes**, temperatura colorida, coluna `status_comercial` para a equipe).

| Temperatura | Pontos | Tela depois de enviar |
|---|---|---|
| **Quente** | 5–6 | "Perfil com prioridade" + botão para o WhatsApp do comercial (abre sozinho em ~2 s), com nome, @, faturamento e investimento já na mensagem. Se a internet falhar, vai para o WhatsApp mesmo assim. |
| **Morno / frio** | 2–4 | "Nosso comercial vai avaliar seu perfil e chamar você no WhatsApp em até 24 horas úteis." |

## Antes de divulgar, confirme com o contrato

Os trechos marcados com `<!-- CONFIRMAR -->` no `index.html`:

- As 5 obrigações da garantia.
- Que a devolução é do valor pago pelo serviço (não da verba de anúncios).
- Que a verba de anúncios é paga à parte, direto às plataformas.
- Que o preço só é apresentado depois da aplicação.

Pelo Código de Defesa do Consumidor, o que a página promete passa a valer como oferta,
então o texto precisa bater com o contrato.

### Google Planilhas

1. Planilha → **Extensões → Apps Script** → cole `integracao/apps-script-google-sheets.gs`.
2. **Implantar → Nova implantação → App da Web** (Executar como: Eu · Acesso: Qualquer pessoa).
3. Cole a URL `/exec` em `endpoint` (o `formato` já vem como `"json-texto"`).
