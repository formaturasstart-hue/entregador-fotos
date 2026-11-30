# Entregador de fotos da Start

Servidor pequeno (Node 22, sem dependências) que entrega as fotos do sistema **Agenda de Álbuns**
a partir de uma VPS, em vez da Vercel. Passo a passo de instalação para o Mateus: `docs/ENTREGADOR.md`
no projeto principal.

## O que ele faz

| Endereço | O que é |
|---|---|
| `GET /api/foto/<id>?s=320\|640\|1600\|orig&e=<vencimento>&a=<assinatura>[&dl=nome]` | A mesma rota que existe na Vercel. Confere a assinatura (HMAC de `foto:<id>:<tamanho>:<vencimento>` com `FOTO_SECRET`; desde a 1.3.0, 30/11/2026, o tamanho e o vencimento entram na conta: o link da miniatura não vira o original e nenhum link vale mais de 4 dias; os links antigos, sem `e`, valem só até `ASSINATURA_ANTIGA_ATE`, padrão 07/12/2026), busca no Google Drive (só leitura), **guarda uma cópia no disco** e entrega. Da segunda vez sai do disco (`X-Cache: HIT`). `/foto/<id>` também funciona. |
| `GET /zip?ids=a,b,c&exp=<unix>&nome=<arquivo>&pasta=<subpasta>&a=<assinatura>` | ZIP das fotos originais em streaming. O link é gerado pelo sistema (`urlZipEntregador`, vale 1 h): a Vercel valida o formando e redireciona para cá. |
| `GET /saude` | JSON com `ok`, teste do Drive, disco e contadores. 200 ok / 503 problema. É o que o vigia da página de status olha. |

- O sistema aponta para cá quando `NEXT_PUBLIC_FOTOS_BASE` está definido na Vercel. Sem a variável, nada muda.
- `FOTO_SECRET` tem que ser **o mesmo** nos dois lados.
- Cache em `cache/<2 letras>/<id>.<tamanho>` (+ `.meta` com o tipo). Faxina a cada 15 min: acima de `CACHE_MAX_GB`
  apaga os menos usados; com menos de `RESERVA_DISCO_GB` livres, entrega sem guardar (`X-Cache: BYPASS`).
- Pedidos simultâneos da mesma foto viram **um** download. No máximo `DRIVE_SIMULTANEOS` (12) conexões com o Drive.
- Limite por IP: 3 000 pedidos/min e 600 fotos novas/min (o que já está no disco não conta). Acima disso, 429.
- Miniaturas: `Cache-Control: public, max-age=604800, immutable`; originais: `public, max-age=86400`. CORS aberto
  (`*`), porque as fotos entram no `<canvas>` do diagramador. Os links continuam protegidos pela assinatura.

## Arquivos

| Arquivo | Para quê |
|---|---|
| `servidor.mjs` | o servidor (rotas, cache, limites, saúde) |
| `orientacao.mjs` | lê o tamanho e o giro (EXIF) no cabeçalho do JPEG, para conferir se a miniatura veio deitada (23/11/2026) |
| `drive.mjs` | token OAuth da conta de serviço (JWT assinado na mão) e chamadas ao Drive v3 |
| `zip.mjs` | ZIP em streaming (mesmo formato do `src/lib/zip-stream.ts` do sistema) |
| `Dockerfile`, `compose.yml`, `Caddyfile` | contêineres: entregador + Caddy (HTTPS automático) |
| `instalar.sh` | instala tudo numa VPS Ubuntu zerada (Docker, firewall, atualizações automáticas, `.env`, sobe) |
| `atualizar.sh` | `git pull` + reconstrói o contêiner do entregador |
| `testar.mjs`, `testar-estresse.mjs` | testes com um Drive falso: `node testar.mjs` e `node testar-estresse.mjs` |
| `.env.exemplo` | modelo do `.env` (o `.env` de verdade nunca vai para o GitHub) |

## Variáveis (.env)

| Nome | Obrigatória | O que é |
|---|---|---|
| `DOMINIO` | sim | ex.: `fotos.startfotos.com.br` (o Caddy pede o certificado para ele) |
| `FOTO_SECRET` | sim | igual ao da Vercel |
| `GOOGLE_SERVICE_ACCOUNT_JSON` | sim | o JSON da conta de serviço em uma linha (igual ao da Vercel) |
| `CACHE_MAX_GB` | não (60) | teto do cache |
| `RESERVA_DISCO_GB` | não (3) | abaixo disso não guarda |
| `DRIVE_SIMULTANEOS` | não (12) | downloads simultâneos do Drive |
| `MAX_ZIP` | não (200) | fotos por ZIP |
| `LOG` | não | `detalhado` registra também os acertos de cache |
| `ASSINATURA_ANTIGA_ATE` | não (2026-12-07T00:00:00Z) | até quando os links no formato antigo (sem vencimento) ainda valem |

## Operação (na VPS, em `/opt/entregador`)

```
docker compose ps                     # está no ar?
docker compose logs -f entregador     # acompanhar
docker compose logs -f caddy          # certificado/HTTPS
bash atualizar.sh                     # nova versão
docker compose restart entregador     # reiniciar
du -sh cache                          # quanto o cache ocupa
```

Desligar o entregador sem derrubar nada: apague `NEXT_PUBLIC_FOTOS_BASE` na Vercel e faça um redeploy —
as fotos voltam a sair da Vercel na hora. O cache pode ser apagado a qualquer momento (`rm -rf cache/*`);
ele se refaz sozinho.

## Fotos deitadas (23/11/2026, v1.1.0)

Em fotos de câmera (ex.: IMG_1871.JPG de um formando), o Google às vezes gera as miniaturas 320 e 640
**deitadas** (sem o giro EXIF) e a de 1600 em pé. O entregador agora compara a miniatura com as medidas
reais que o Drive informa (`imageMediaMetadata`: largura, altura e giro) e, se não bater, entrega a de 1600
no lugar (só nessas fotos, que são raras). A resposta da 1ª vez traz o cabeçalho `X-Giro`; o log mostra
`giro corrigida-1600`.

Miniaturas guardadas antes disso: quando alguém pede uma delas, o entregador confere **depois** de
entregar (sem atrasar). Em pé ou quadrada: só marca como conferida, sem consultar o Drive. Deitada:
1 consulta ao Drive; se estava errada, apaga do disco e o próximo pedido baixa certa. Os navegadores
guardam a foto por 7 dias: quem já viu a deitada aperta **Ctrl+F5** na página para buscar de novo.


## Espaço das fotos na página de status (23/11/2026, v1.2.0)

O `/saude` agora informa também o tamanho total do disco (`total_gb`) e a **vitrine das entregas**
(`vitrine_gb`, `vitrine_arquivos`): as miniaturas com logo que o separador grava em
`/opt/separador/dados/vitrine`. O entregador só **mede** essa pasta, montada **só leitura** no `compose.yml`
(`VITRINE_HOST` no `.env` troca o caminho, se o separador estiver em outro lugar). Mede de hora em hora.
O vigia da página de status (`status-start`, `scripts/disco.mjs`) lê esses números a cada 5 minutos,
guarda um ponto por dia e manda e-mail quando o disco fica com menos de 10 GB livres.
