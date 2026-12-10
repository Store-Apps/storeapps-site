# StoreApps — site institucional

Site estático publicado pelo GitHub Pages a partir de `main`, na raiz, com domínio `storeapps.com.br`. Não exige build; `index.html`, `styles.css`, `site.js` e `img/` são os arquivos publicados.

## Contato por chamado

O formulário envia JSON para `https://vumborala.com.br/api/public/contato` com `app: "site"`, nome, produto, tópico, mensagem e contatos. A API grava na fila existente **Chamados → Contato externo**, com origem **Site StoreApps**, e devolve o protocolo `CE-…`. O nome e o produto entram no relato no servidor e seguem a retenção existente. O visitante não precisa de conta. A equipe responde pelo e-mail/telefone informado; não existe conversa pública nem e-mail automático de confirmação.

Antes de publicar o formulário, publicar a alteração da API/painel do repositório Vumborala e aplicar `133_contato_site_storeapps.sql`. O CORS libera somente `https://storeapps.com.br` e `https://www.storeapps.com.br`, exclusivamente na rota pública do contato. Limites e sanitização são os mesmos do canal existente.

O site só mostra sucesso quando recebe HTTP de sucesso, `success: true` e um protocolo válido da API. Falhas preservam o formulário, sem reenvio automático. Não há credenciais no navegador. O comprovante pode ser copiado ou baixado como TXT.

Para visualizar localmente: `python -m http.server 4180 --bind 127.0.0.1`. A API permite CORS de localhost para desenvolvimento. Não enviar formulários de teste para produção; usar interceptação no navegador ou o banco local de testes do Vumborala.

Fonte Rubik distribuída com sua licença em `img/OFL-Rubik.txt`.

## Links para iPhone e iPad

Os dois aplicativos VumboraLá estão na App Store. Links confirmados na API pública da Apple pelo bundle ID e pelo vendedor STOREAPPS TECNOLOGIA LTDA:

- Passageiro (`br.com.vumborala.passenger`): https://apps.apple.com/br/app/vumborala/id6831323631
- Motorista (`br.com.vumborala.driver`): https://apps.apple.com/br/app/vumborala-motorista/id6831854412

Cada aplicativo apresenta seus próprios botões Google Play e App Store no site.

A seção é apresentada como **Nossas plataformas**, com blocos abertos sobre azul-marinho. As marcas VumboraLá e HubGamers aparecem sem cards ou molduras, mantendo os selos oficiais e os links separados por aplicativo. O endereço `#produtos` permanece para compatibilidade com links existentes.

## Artes oficiais

As imagens são cópias diretas dos arquivos usados pelos aplicativos, sem redesenho ou alteração de cores:

- `img/vumborala-oficial.png`: `vumboraLA/packages/shared/assets/images/passenger_mark.png`.
- `img/vumborala-motorista-oficial.png`: cópia direta de `repositorios/vumborala/packages/shared/assets/images/driver_mark.png`, na identidade vermelha aprovada em 10/12/2026, com V branco. A URL no HTML tem revisão própria para renovar o cache.
- `img/vumborala-motorista.png`: ícone vermelho de instalação, copiado de `repositorios/vumborala/apps/driver_app/android/app/src/main/res/mipmap-xxxhdpi/ic_launcher.png`.
- `img/vumborala-logo-oficial.png`: `vumboraLA/packages/shared/assets/images/logo_horizontal.png`.
- `img/hubgamers-enviado.png`: arquivo `hub_gamers_mark.png` enviado pelo usuário, copiado sem alterações.
- `img/storeapps-logo-oficial.jpeg`: logo horizontal enviado pelo usuário em `WhatsApp Image 2026-08-27 at 11.14.01.jpeg`.
- `img/storeapps-simbolo-oficial.jpeg`: símbolo enviado em `WhatsApp Image 2026-08-27 at 11.14.00 (1).jpeg`.

O visual usa a paleta das imagens da StoreApps: azul-marinho `#040A28`, azul vivo `#0646ED`, ciano `#00BFF3`, branco e os tons coloridos do símbolo original. O cabeçalho fixo e a página de privacidade usam o símbolo original com uma assinatura textual clara sobre azul-marinho; o rodapé preserva o logo horizontal enviado. Não redesenhar o símbolo nem substituir as artes fornecidas. O espaçamento das âncoras compensa a altura do cabeçalho fixo em computador e celular.

A apresentação principal integra a imagem original ao fundo com composição e máscara CSS, sem moldura quadrada. A malha e os caminhos de conexão são SVG/CSS decorativos. A animação dos sinais é desativada quando `prefers-reduced-motion` está ativo; os logos originais e seus arquivos não são modificados.

Os selos das lojas são arquivos oficiais em português, sem alterações:

- Apple: https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/pt-br → `img/app-store-oficial.svg`.
- Google: https://play.google.com/intl/en_us/badges/static/images/badges/pt-br_badge_web_generic.png → `img/google-play-oficial.png`.

Preservar a proporção e o espaço de proteção dos selos. As imagens ficam hospedadas no próprio site. A revisão da folha de estilos na URL deve ser atualizada quando o visual mudar, para evitar que o navegador conserve uma versão anterior.

## Favicon

O favicon usa o próprio símbolo fornecido, aproximado por um enquadramento SVG (`viewBox="150 130 950 950"`) sem redesenhar ou recolorir a arte. `img/storeapps-favicon-v2.svg` incorpora a imagem original; seus arquivos PNG de 16, 32, 48 e 180 px são renderizações desse enquadramento. `favicon.ico` reúne os tamanhos 16/32/48. As duas páginas referenciam os mesmos PNGs e o ICO versionado, para evitar o ícone antigo no cache da aba.

## Status dos serviços (`/services`)

`services/index.html` mostra a situação de todos os produtos (StoreApps, VumboraLá e a homologação dele, Hub Gamers, Oxe Sushi, Querido Delivery), no estilo das páginas de status: totais, busca, grupos por produto e 90 dias de barras por serviço. Ela só lê o JSON do verificador.

O verificador é o Cloudflare Worker `storeapps-status` (pasta `status-worker/`): a cada 5 minutos bate em cada serviço de `status-worker/src/servicos.js`, guarda o estado atual e o resumo de cada dia (90 dias) no KV e responde `GET /status` (sem URLs: a página pública só recebe nome e estado). Homologação marcada `sobDemanda` fora do ar aparece como **desligada**, não como offline.

- Incluir ou tirar um serviço: editar `status-worker/src/servicos.js` e publicar com `cd status-worker && npx wrangler@4 deploy` (conta StoreApps na Cloudflare).
- Endereço do verificador: `https://status.storeapps.com.br/status` (custom domain do Worker; constante `STATUS_URL` na página).

### Saldos, cotas e contas

O verificador também confere provedores (páginas de status da Cloudflare, GitHub, Claude, OpenAI, Firebase, Google Maps, AWS e Hostinger), o vencimento dos domínios no Registro.br e, com chave, as contas que fazem os produtos funcionarem: saldo do Claude e da OpenAI, saldo do SMS Fire, teto do X, saldo do proxy IPRoyal, FACEIT, Steam, push do Firebase, máquinas EC2, bancos no Neon, GitHub Actions (bloqueio por cobrança) e os buckets R2. Sem a chave, o item aparece como "Falta configurar" e não entra nos totais.

As chaves ficam como segredos do Worker. Para cadastrar ou trocar: `cd status-worker && .\configurar-segredos.ps1` (copia o que já está no AWS Secrets Manager, cria uma chave AWS só de leitura das máquinas e pergunta o resto, sem mostrar nada na tela).
