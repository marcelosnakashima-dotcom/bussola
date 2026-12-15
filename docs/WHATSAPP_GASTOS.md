# Gastos pelo WhatsApp (UAZAPI)

O cliente manda uma mensagem para o WhatsApp da Arsen — texto (`mercado 85,90`), áudio ou foto de cupom —, o app
responde com o que entendeu e **só grava depois do "sim"**. Funciona apenas para números vinculados a uma conta.

## Como funciona

1. **Vínculo.** Em *Perfil → Gastos pelo WhatsApp*, o cliente informa o celular e recebe um código de 6 dígitos
   (vale 15 min). Ele envia `codigo 123456` **do próprio celular** para o número da Arsen. Isso prova que é dono da conta
   (gerou o código logado) e do número (a mensagem veio dele). Até 5 tentativas por código.
2. **Lançamento.** Mensagem → interpretação → resposta com descrição, valor, data e categoria → `sim` grava,
   `não` descarta. O rascunho expira em 30 min. `desfazer` apaga o último lançamento das últimas 24 h. `ajuda` mostra exemplos.
3. **Gravação.** O lançamento entra em `transactions` com `origem = 'whatsapp'`, `status = 'confirmada'`, no usuário e
   household **do vínculo** (nunca de algo escrito na mensagem). Receita entra sem categoria; transferências e faturas não
   são aceitas por aqui (o bot orienta a importar pelo app).

| Entrada | Como é lida | Observações |
|---|---|---|
| Texto | Regras locais (valor, data, palavras-chave); IA só para a categoria quando a palavra-chave não basta | Mais barato e confiável |
| Foto | Se a legenda tiver valor, usa a legenda; senão a IA (Anthropic) lê o **total** do cupom | Resposta pede para conferir o valor |
| Áudio | Transcrição na OpenAI (Whisper) e depois a mesma leitura do texto | **Desligado** enquanto não houver `OPENAI_API_KEY` |

## Arquivos

- `supabase/functions/_shared/whatsapp-core.ts` — regras puras (telefone, valor, data, categoria, validação, respostas,
  formato do payload da UAZAPI, endereço do servidor, mídia em base64). Testes em `whatsapp-core.test.ts` (`npm test`).
- `supabase/functions/whatsapp-webhook/index.ts` — recebe o evento da UAZAPI, aplica as regras, responde.
- `supabase/migrations/20261120120000_whatsapp_gastos.sql` — vínculos, mensagens (idempotência), rascunhos e RPCs.
- `src/components/WhatsAppCard.tsx` — tela de vínculo no Perfil.

## Segurança e privacidade

- **Webhook autenticado** pelo token da instância: a UAZAPI não permite cabeçalho nem segredo próprio, mas envia o `token`
  da instância na raiz de cada payload. A função compara com `UAZAPI_TOKEN` em tempo constante; sem ele igual: 401. Opcional:
  se `WHATSAPP_WEBHOOK_SECRET` existir, a URL também precisa de `?token=<segredo>` (só use se a UAZAPI preservar a query).
- **Idempotência:** cada `messageId` é processado uma vez (a UAZAPI pode reenviar).
- **Limite:** 30 mensagens por número por hora. Números não vinculados recebem no máximo um aviso por dia.
- **Isolamento:** RPCs com escopo explícito; tabelas do WhatsApp sem acesso pelo app (RLS sem policy); funções do
  webhook só para `service_role`. O hash do código de vínculo nunca sai do banco.
- **Mídia:** a UAZAPI entrega o arquivo em base64 pela própria API (`POST /message/download`); a função **não segue URL
  nenhuma** vinda da mensagem (sem SSRF). O endereço do servidor só vem de `UAZAPI_BASE_URL` (HTTPS, sem IP/localhost).
  Tipo e tamanho limitados (foto 5 MB; áudio 10 MB e 60 s), e a resposta é lida com teto de tamanho.
- **Conteúdo não é guardado** nem vai para log (só id, tipo e situação; telefone mascarado).
- **IA:** a mensagem é tratada como dado; a resposta da IA só preenche campos validados (valor, data, categoria da lista).
- **Terceiros:** texto e fotos vão para a Anthropic; áudios iriam para a OpenAI. Isso precisa constar no aviso de
  privacidade antes de ligar o áudio.
- **UAZAPI é não oficial** (WhatsApp Web): há risco de bloqueio do número. Use um número dedicado à Arsen, não o pessoal.

## Publicação (ordem obrigatória)

Nada disso foi aplicado nem publicado.

1. **Backup** (SQL Editor): `transactions`, como nos passos anteriores.
2. **Migração:** rodar `20261120120000_whatsapp_gastos.sql` no SQL Editor. Verificação:

```sql
select proname, has_function_privilege('anon', oid, 'execute') as anon,
       has_function_privilege('authenticated', oid, 'execute') as app
from pg_proc where proname like 'whatsapp_%' order by 1;
-- anon = false em todas; app = true só em iniciar_vinculo, meu_vinculo e revogar
```

3. **Secrets** da função (Supabase → Edge Functions → Secrets):
   - `UAZAPI_BASE_URL` — endereço HTTPS do servidor da sua conta UAZAPI, sem barra final.
   - `UAZAPI_TOKEN` — token da **instância** (não o admintoken). Valida o webhook e envia as respostas.
   - `WHATSAPP_WEBHOOK_SECRET` — opcional (`openssl rand -hex 32`); veja "Segurança".
   - `OPENAI_API_KEY` — só se for ligar áudio.
4. **Publicar a função:** `npx supabase@latest functions deploy whatsapp-webhook --no-verify-jwt`
   (ou pelo editor do painel, colando `index.ts` e `_shared/whatsapp-core.ts`; desmarque "Verify JWT").
5. **UAZAPI:** configurar o webhook da instância (`POST /webhook`, header `token`):
   `{"enabled": true, "url": "https://biipfchogxyzenyebtby.supabase.co/functions/v1/whatsapp-webhook", "events": ["messages"], "excludeMessages": ["wasSentByApi", "fromMeYes"]}`.
   `wasSentByApi` evita laço com as nossas respostas; `fromMeYes` ignora o que você digita no celular do número.
6. **Front:** criar o secret `VITE_WHATSAPP_NUMERO` no GitHub (Settings → Secrets → Actions) com o número da Arsen
   (só dígitos, ex.: `5511999999999`) e mesclar o PR.

## Teste de fumaça (com o seu próprio número, nunca o de um cliente)

1. Perfil → gerar código → enviar `codigo NNNNNN` → resposta "seu WhatsApp está vinculado".
2. `mercado 85,90` → confirmação com Alimentação → `sim` → aparece no painel com a data de hoje.
3. `desfazer` → some do painel.
4. `uber 99 15` → pede um valor só. `transferi 500` → orienta a importar pelo app.
5. Foto de um cupom → confira o total lido → `não` → nada gravado.
6. De outro número não vinculado: só um aviso por dia.

**Antes de ligar:** confirme o formato do payload real da UAZAPI. O parser segue docs.uazapi.com (`EventType`, `message.chatid`,
`message.messageid`, `message.messageType`, `message.text`), mas só texto tem exemplo oficial; foto e áudio e o `id` aceito
por `/message/download` (a função tenta `messageid` e depois `id`) precisam ser vistos numa mensagem real.
