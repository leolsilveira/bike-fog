<p align="center">
  <img src="docs/screenshots/banner.png" alt="Desbrava: pedale, corra e revele sua cidade. Telas do jogo: criação do avatar, mapa coberto de névoa com uma clareira explorada, captura do MASP e gravação em 3D entre os prédios." width="100%">
</p>

<p align="center">
  <b>Um RPG de exploração em pixel art para quem pedala e corre.</b><br>
  A cidade começa coberta de névoa. Cada saída abre uma clareira no mapa.
</p>

<p align="center">
  <img alt="Expo SDK 57" src="https://img.shields.io/badge/Expo-SDK%2057-1d1730?logo=expo&logoColor=white">
  <img alt="React Native 0.86" src="https://img.shields.io/badge/React%20Native-0.86-1d1730?logo=react&logoColor=79c3ff">
  <img alt="MapLibre GL JS v6" src="https://img.shields.io/badge/MapLibre%20GL%20JS-v6-1d1730?logo=maplibre&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-opcional-1d1730?logo=supabase&logoColor=3fd3a0">
  <img alt="iOS, Android e Web" src="https://img.shields.io/badge/plataformas-iOS%20%7C%20Android%20%7C%20Web-ffc63d?labelColor=1d1730">
</p>

<p align="center">
  <a href="#-o-jogo">O jogo</a> ·
  <a href="#-mecânicas">Mecânicas</a> ·
  <a href="#-rodando">Rodando</a> ·
  <a href="#-arquitetura">Arquitetura</a> ·
  <a href="#-roadmap">Roadmap</a>
</p>

---

## 🌆 O jogo

**Desbrava** mistura Pokémon GO com *fog of war*. Você sai para pedalar ou correr e o jogo transforma o trajeto em progresso:

1. **Revele.** Tudo num raio de 38 m da sua rota sai da névoa, e o app calcula quanto da sua cidade você já desbravou.
2. **Capture.** Parques, museus, mirantes, arte urbana e estádios do OpenStreetMap viram pontos capturáveis. Basta passar perto.
3. **Colete.** A cada atividade nascem moedas sobre ruas de verdade, e as mais valiosas ficam longe de casa.
4. **Evolua.** Ganhe XP e títulos, desbloqueie conquistas, monte seu avatar e gaste as moedas na loja.
5. **Compare.** Com uma conta, o progresso vai para a nuvem e entra nos rankings com os amigos.

O app é feito em **Expo/React Native** para iOS e Android. A mesma base gera uma versão web estática, usada em testes e publicada no GitHub Pages. Sem conta, tudo funciona no **Modo Convidado**, salvo só no aparelho.

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/screenshots/titulo.png" alt="Tela de título com o logo e três heróis em pixel art"><br><sub><b>Título</b></sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/nova-atividade.png" alt="Folha Nova atividade sobre o mapa, com modalidade e tipo de rota"><br><sub><b>Nova atividade</b></sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/conquista.png" alt="Modal de conquista desbloqueada, Ritmo Constante, +15 moedas"><br><sub><b>Conquistas</b></sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/stats.png" alt="Tela de Stats com perfil, conta e totais"><br><sub><b>Stats</b></sub></td>
  </tr>
</table>

### Para quem é

Adultos de 22 a 40 anos que já pedalam ou correm por lazer (o público do Strava) e cresceram com Pokémon de Game Boy/DS, Zelda, Stardew Valley e Animal Crossing. Gostam de colecionar, de ver progresso e de descobrir a própria cidade, e acham metas de km/pace frias demais. Um público secundário são iniciantes que precisam de um empurrão lúdico para sair de casa.

### Direção de arte: "cidade de brinquedo HD-2D"

É a linguagem de Octopath Traveler e do remake de Dragon Quest III: personagens em pixel art 16-bit num mundo 3D com perspectiva, desfoque *tilt-shift* e luz quente. Conversa com a nostalgia desse público sem parecer infantil.

- **Personagens e ícones:** pixel art chibi, contorno escuro (`#2a1f3d`) e paletas saturadas. Na gravação, o herói aparece de costas, como num RPG.
- **Mapa:** terreno creme, parques com textura de pixel e flores, água com ondinhas, ruas cor de papel com borda marrom (como as rotas de Pokémon), ciclovias verde-menta, prédios extrudados em tons pastel e árvores *billboard* que ficam em pé na visão 3D.
- **Névoa:** nuvens índigo/lavanda animadas, com borda pontilhada (dithering Bayer), faíscas e brilho dourado na fronteira do que já foi explorado. É um pouco translúcida, para dar para planejar a rota.
- **Interface:** painéis escuros com cantos "pixelados", botões que afundam ao toque, fontes Pixelify Sans e Press Start 2P e sons chiptune sintetizados.

## 🎮 Mecânicas

| Sistema | Como funciona |
|---|---|
| **Névoa** | O mundo é dividido em células Web Mercator z21 (cerca de 17 m em SP). Durante uma atividade, tudo num raio de 38 m da rota é revelado. Movimentos rápidos são interpolados, então nenhum trecho fica com buraco. |
| **Moedas** | Ao iniciar uma atividade, as moedas antigas somem e nascem 26 novas **sobre ruas reais** num raio de 1,1 km. Ao se afastar 1,2 km de todos os centros de spawn, nasce um novo lote (até 6 por atividade). Bronze (1), prata (5), ouro (20) e gema (100); as mais valiosas aparecem mais longe do ponto de partida. |
| **Capturas** | Parques, arte urbana, templos, teatros, cinemas, bibliotecas, museus, monumentos, mirantes, estádios e atrações vêm do OpenStreetMap. O raio de captura depende da categoria (parque 70 m, estádio 120 m, arte 35 m). Na névoa, o ponto aparece como "?". |
| **Raridade** | Comum → Incomum → Raro → Épico → Lendário, de 25 a 300 XP. Zoológicos, aquários, parques temáticos e castelos são lendários. |
| **XP e níveis** | XP vem da distância (bike 8/km, corrida 20/km), de células novas, de moedas e de capturas, e rende parecido por minuto nas duas modalidades. A primeira corrida curta leva ao nível 2, uma semana de treinos ao 6 e um mês ao 10. Cada faixa de nível dá um título, de "Novato de bairro" a "Mestre da névoa". |
| **Cidades** | O município é identificado pelo Nominatim, que devolve o polígono oficial. O percentual é a área explorada dentro do município dividida pela área dele. |
| **Conquistas** | Conquistas em níveis (Papa-Léguas, Caça-Névoa, Número de Eddington…), recorrentes (mensais e por cidade) e especiais (Madrugador, Pedal Épico…). Cada nível paga moedas na hora. |
| **Avatar** | Onboarding em 3 etapas: modalidade, avatar e apelido. O editor tem 3 penteados, paletas 16-bit para 7 partes (cabelo, pele, camisa, shorts, tênis, capacete e bike), prévia girando em 4 direções, botão "Aleatório" e modelos prontos baseados nos seis heróis (Lia, Téo, Dandara, Kenji, Maya e Zeca). Dá para editar depois, em Stats. |
| **Loja** | Personagens e cosméticos em pixel art (chapéus, óculos, bikes, tênis, pets e paletas) que aparecem no avatar e no mapa, além de boosters de uma atividade: XP em dobro, névoa ampla e moedas em dobro. A compra é atômica no servidor e exige conta. |
| **Social** | Busca por `@username`, pedidos de amizade, perfil público (sem expor trilhas nem carteira), links de convite (`desbrava://add/<username>`) e rankings de amigos e global por XP, distância e células, no geral ou no mês. |
| **Importar e exportar** | Importa arquivos GPX e o ZIP de exportação do Strava para revelar a névoa retroativamente, com progresso e cancelamento. Exporta o histórico em GPX ou num ZIP. |
| **Anti-trapaça** | Acima de 60 km/h (bike) ou 25 km/h (corrida) a exploração pausa e aparece um aviso, e leituras de GPS piores que 45 m são ignoradas. Com conta, a Edge Function `verify-activity` revalida a trilha no servidor antes de creditar XP, moedas e capturas. |
| **Segurança** | Na gravação, capturas e subidas de nível aparecem num cartão compacto que some sozinho, sem precisar tocar na tela pedalando. A tela fica ligada e, no celular, o GPS continua em segundo plano se ela apagar. |

### Telas

1. **Título:** logo, heróis animados, "Começar/Continuar" e, com o Supabase configurado, "Entrar / Criar conta". Na web, esse toque também libera o áudio do navegador.
2. **Criação:** modalidade (ciclismo ou corrida) → avatar → apelido e `@username` opcional.
3. **Mapa:** visão geral em 2.5D com névoa, POIs, moedas e a lista "Por perto". Tocar num ponto abre um cartão.
4. **Social:** amigos, pedidos, busca e rankings.
5. **Gravar** (botão do meio da barra): abre a folha "Nova atividade" com modalidade e tipo de rota.
   - **Livre:** só sair pedalando.
   - **Até um endereço:** busca pelo Photon e traçado pelo OSRM do FOSSGIS, com perfil de bike ou a pé, só ida ou ida e volta, e tempo estimado pela sua velocidade média. Durante a atividade, uma faixa mostra quanto falta e recalcula a rota se você sair do trajeto.
   - **Automática:** uma volta com a distância escolhida, que sai e chega no mesmo ponto e prefere a direção com mais névoa.

   Ao iniciar, a câmera vai para 3D atrás do personagem e o HUD mostra tempo, distância, velocidade ou ritmo, moedas, capturas e área revelada. Pausar → Retomar/Finalizar, como no Strava, e no fim aparece um resumo.
6. **Loja:** catálogo, prévia do avatar equipado e mochila de boosters.
7. **Stats:** perfil e nível, conta e sincronização, totais, cidades com %, conquistas, coleção por categoria (estilo pokédex), histórico, importação/exportação e ajustes (som, vibração, simulador, apagar progresso).

## 🚲 Rodando

```bash
npm install          # o postinstall já gera o mapa embutido (npm run build:map)
npx expo start       # servidor de desenvolvimento (abre no development build)
npx expo start --go  # idem, abrindo no Expo Go
npm run web          # versão web no navegador
```

<details>
<summary><b>Todos os scripts</b></summary>

```bash
npm run typecheck    # tsc do app, do map-runtime e dos scripts
npm run lint         # expo lint
npm run build:map    # recompila a página do mapa depois de mexer em map-runtime/
npm run build:web    # export estático da web em dist/
npm run sprites      # valida as artes e regenera ícones e splash em assets/
node scripts/test-achievements.ts   # testes das conquistas
```

Os `scripts/verify-*.ts` testam sincronização, auth/migração, social e loja contra o Supabase e precisam do `.env.local`.
</details>

**Conta online (opcional).** Sem configuração, o app abre no Modo Convidado. Para ligar login, sincronização, social e loja, copie `.env.example` para `.env.local` e preencha `EXPO_PUBLIC_SUPABASE_URL` e `EXPO_PUBLIC_SUPABASE_ANON_KEY`. O schema, as RPCs e a Edge Function estão em [`supabase/`](supabase/), e o estado do backend em [`docs/BACKEND_STATUS.md`](docs/BACKEND_STATUS.md).

**No celular.** O jeito mais rápido é o **Expo Go**: rode `npx expo start --go` e leia o QR code. Ele roda o jogo inteiro, menos o GPS em segundo plano, porque no iOS o Expo Go não grava com a tela apagada. Para isso, gere um *development build* com o EAS (abaixo) ou, numa máquina com Xcode/Android Studio, `npx expo run:ios` / `npx expo run:android`. As pastas `ios/` e `android/` são geradas (Continuous Native Generation) e não devem ser editadas à mão: permissões e plugins nativos ficam no `app.json`.

**Simulador (para jogar sem sair de casa).** Ligue em *Stats → Ajustes → Modo simulador* (na web, abra com `?sim=1`). Use o joystick na tela (na web também WASD/setas, com Shift para turbo) e toque longo no mapa para se teletransportar (na web também o botão direito). Na tela de gravar a direção é de "tanque": frente acelera e os lados viram.

| Parâmetro de URL (web) | Efeito |
|---|---|
| `?sim=1&lat=-23.5614&lng=-46.6559` | Liga o simulador e começa onde você quiser (aqui, no MASP) |
| `?skip` | Pula a tela de título |
| `?debug` | Expõe `globalThis.__desbrava` no console |
| `?gallery` | Mostra a vitrine das primitivas de UI |
| `?add=<username>` | Abre um convite de amizade |

## 🚀 Deploy

**Apps (EAS Build).** Os perfis estão em `eas.json`, e não é preciso ter Xcode nem Android Studio:

```bash
npx eas-cli@latest login
npx eas-cli@latest build --profile development --platform ios   # development build (com GPS em segundo plano)
npx eas-cli@latest build --profile preview --platform android   # APK para instalar direto
npx eas-cli@latest build --profile production --platform all    # lojas
npx eas-cli@latest submit --platform ios                        # envia para a App Store Connect
```

No primeiro build o EAS pede as contas da Apple/Google e cuida dos certificados. Os identificadores do app estão no `app.json`.

**Web.** `npm run build:web` gera `dist/`. O workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) roda typecheck e lint e publica essa pasta no GitHub Pages a cada push na `main` (ative *Settings → Pages → Source: GitHub Actions*). Para publicar numa subpasta, defina `EXPO_BASE_URL`; o workflow já usa `/<repositório>`. Sem as variáveis do Supabase no build, a versão web roda só no Modo Convidado.

> [!NOTE]
> O GPS do navegador só funciona em **HTTPS** (ou `localhost`).

## 🧱 Arquitetura

O app é React Native de verdade: telas, HUD, modais, GPS, saves e sons. A exceção é o mapa, que roda em **MapLibre GL JS numa WebView** (num iframe, na web). A névoa é um shader WebGL2 próprio, uma camada custom que o MapLibre nativo não aceita, e é a assinatura visual do jogo. O mapa **só desenha**: toda regra roda no app, então a névoa, as moedas e as capturas continuam funcionando com a tela apagada, quando a WebView fica suspensa.

```mermaid
flowchart LR
  GPS["GPS ou simulador"] --> Tracker
  subgraph App["App React Native"]
    Tracker["tracker.ts<br/>névoa · moedas · capturas"] --> Store[("store.ts<br/>zustand")]
    Store --> Persist["persist.ts<br/>save local"]
    Store <--> Sync["services/sync.ts"]
  end
  Store -- "protocol.ts (postMessage)" --> Map["WebView<br/>MapLibre GL JS + névoa WebGL2"]
  Map -- "toques · posição suavizada" --> Store
  Sync <--> Supabase[("Supabase<br/>Postgres · Storage · Edge Function")]
  Tiles["Vector tiles<br/>OpenFreeMap"] --> Map
  Tiles --> Tracker
```

```
App.tsx         casca: fontes, splash, Título → Criação → Jogo, mapa por trás e HUD por cima
index.ts        entrada; registra a task de GPS em segundo plano antes de tudo
src/
  sprites/      pixel art como texto + paletas (puro: roda no app, no mapa e no Node)
  game/         regras, sem dependência de UI
    store.ts        estado global (zustand): perfil, carteira, XP, capturas, atividade, boosters
    tracker.ts      recebe cada posição: distância, névoa, moedas, capturas, anti-trapaça
    location.ts     fonte de posição: GPS real ou simulador; objeto `player` que a UI lê
    bgTask.ts       GPS em segundo plano durante a gravação (expo-task-manager)
    tiles.ts        baixa os vector tiles z14 e extrai POIs e ruas (tileDecode.ts)
    fog.ts          células exploradas (Map com dezenas de milhares de itens)
    coins.ts        geração de moedas sobre ruas
    cities.ts       Nominatim + polígono do município + % explorado
    achievements.ts conquistas em níveis, recorrentes e especiais
    gpxImport.ts    importação de GPX e ZIP do Strava (activitiesTransfer.ts faz o lote)
    persist.ts      save local (névoa e trilhas em binário, ver binary.ts)
  services/     adaptadores de plataforma (`foo.ts` no celular, `foo.web.ts` na web) e backend:
                supabase, auth, sync, migration, social, storeService, deepLink…
                (os `*Core.ts` são puros e testáveis no Node)
  bridge/       protocol.ts (mensagens app ↔ mapa) + mapHost.ts (barramento do lado do app)
  map/          MapView (WebView / iframe), sync.ts (estado do jogo → mapa), controller.ts (câmera)
  ui/           telas, HUD e modais (theme.ts, Px.tsx = design system pixel)
map-runtime/    a página do mapa: MapLibre + estilo + névoa + herói + câmera + física do simulador
                (Vite + vite-plugin-singlefile → um HTML só → src/map/mapHtml.generated.ts)
supabase/       migrações (schema, RLS, RPCs) e a Edge Function verify-activity
scripts/        sprites, sons, embed do mapa e testes/verificações
```

**Dados sem chave de API.** O mapa usa vector tiles do [OpenFreeMap](https://openfreemap.org) no schema OpenMapTiles. POIs e ruas saem da camada `poi` e de ruas desses mesmos tiles, baixados e decodificados pelo próprio app em volta do jogador, sem limite de uso (a API Overpass foi descartada por ser instável). As cidades vêm do [Nominatim](https://nominatim.org), com no máximo uma consulta a cada 20 s e cache no aparelho.

**Backend.** Supabase com RLS em todas as tabelas. Valores sensíveis (XP, carteira, capturas verificadas, inventário) só mudam por RPCs e pela Edge Function `verify-activity`, nunca por escrita direta do cliente. A sincronização é offline-first: o jogo roda sobre o save local e envia o progresso quando há conexão. Detalhes em [`docs/design/003-supabase-backend.md`](docs/design/003-supabase-backend.md).

<details>
<summary><b>Como a névoa é desenhada</b> (<code>map-runtime/fogLayer.ts</code>)</summary>

1. Num `prerender`, cada célula explorada vira uma "bolha" suave projetada no chão e desenhada numa textura de meia resolução com blending `MAX`. Células novas crescem com uma animação de abertura.
2. No `render`, um quadrilátero no plano do chão desenha nuvens procedurais (fbm) com tons em degraus pontilhados, faíscas e brilho dourado. A máscara da etapa 1 define a opacidade.
3. A matriz de projeção é recalculada em float64 relativa a uma origem local, para não tremer no zoom de rua.

**Detalhe do MapLibre v6:** acima do zoom máximo do tile (z14), o v6 "fatia" os tiles e descarta as camadas que o estilo não usa, como a `poi`. O motor do mapa usa `zoomLevelsToOverscale: 99` para manter os POIs disponíveis para os emblemas.
</details>

<details>
<summary><b>Sprites como código</b></summary>

Cada sprite é uma grade de caracteres (`'o'` contorno, `'s'` pele, `'h'` cabelo…) mais uma paleta. Trocar a paleta muda o personagem inteiro, e é assim que o editor de avatar e os cosméticos da loja funcionam, igual na interface e no mapa. `npm run sprites` valida as larguras das linhas e exporta PNGs.
</details>

### Documentação

- [`docs/ROADMAP.md`](docs/ROADMAP.md): tracker do roadmap até a publicação nas lojas
- [`docs/BACKEND_STATUS.md`](docs/BACKEND_STATUS.md): o que está implantado no Supabase e o que foi adiado
- [`docs/design/`](docs/design/): design docs (conquistas, avatar, backend)
- [`docs/decisions/`](docs/decisions/): ADRs
- [`CHANGELOG.md`](CHANGELOG.md)

## 🚧 Limitações conhecidas

- **GPS em segundo plano no iOS** exige um development build ou o app das lojas, porque o Expo Go não suporta. No Android, a gravação usa um serviço em primeiro plano com notificação e não pede a permissão "o tempo todo".
- **Web:** o navegador para de entregar posição com a tela apagada, então a tela fica ligada durante a gravação.
- **Nominatim** é um serviço comunitário com política de uso justo. Em produção, use um geocodificador próprio ou pago, ou pré-calcule os polígonos no backend.
- **Modo Convidado** guarda o progresso só no aparelho: desinstalar o app ou limpar os dados do site apaga tudo. Com conta, ele fica na nuvem.
- **Offline com conta:** ainda não há fila durável de envio. Loja, boosters e rankings precisam de conexão.

## 🧭 Roadmap

> O tracker completo, com prioridades e os itens necessários para publicar nas lojas, está em [`docs/ROADMAP.md`](docs/ROADMAP.md).

**Feito**
- [x] Contas por e-mail e senha, sincronização do save e migração local ↔ nuvem
- [x] Validação de atividades no servidor (`verify-activity`)
- [x] Amigos e rankings de amigos e global
- [x] Loja de cosméticos e boosters
- [x] Conquistas com recompensa em moedas
- [x] Editor de avatar e onboarding em etapas
- [x] Importação do Strava/GPX

**Próximos passos**
- [ ] Login com Apple e Google
- [ ] Fila offline durável e cache de amigos, rankings e loja
- [ ] Percentual por **bairro** (mesma lógica das cidades, com Nominatim zoom 14) e "territórios" (quem revelou mais um bairro)
- [ ] Rankings por cidade e por bairro
- [ ] Missões semanais ("capture 3 mirantes", "revele 2 km² novos"), eventos sazonais e sequências de dias
- [ ] Curadoria de POIs: lendários reais (cartões-postais da cidade), fotos e descrições
- [ ] Ver amigos no mapa e capturas em grupo
- [ ] Mapa offline (cache dos tiles visitados)
- [ ] Notificações na gravação ("moeda de ouro a 200 m!") e Live Activity / widget
