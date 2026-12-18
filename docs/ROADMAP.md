# Roadmap — Desbrava

**Última revisão:** 2026-11-22 · **Estado atual:** POC funcional de ponta a ponta (M1–M5, ver [`BACKEND_STATUS.md`](BACKEND_STATUS.md))

Este arquivo é o tracker único do que falta para o Desbrava sair de POC e virar um produto publicado nas lojas. Cada item tem um ID estável (`ÁREA-NN`) para virar issue no GitHub Projects depois.

**Prioridades**

| | Significado |
|---|---|
| **P0** | Bloqueia a publicação nas lojas ou expõe risco legal/de dados |
| **P1** | Necessário para operar com usuários reais nas primeiras semanas |
| **P2** | Crescimento e retenção depois do lançamento |

**Status:** `[ ]` a fazer · `[~]` em andamento · `[x]` feito

---

## 1. Lojas e conformidade (LOJA, LGPD)

- [ ] **LOJA-01 · P0 · Exclusão de conta dentro do app.** A Apple (guideline 5.1.1(v)) e o Google exigem. Criar RPC/Edge Function que apaga `auth.users`, as linhas em cascata e os arquivos em `fog-snapshots` e `activity-tracks`. Também exige uma URL pública de exclusão para a ficha do Google Play.
- [ ] **LOJA-02 · P0 · Política de privacidade e termos de uso** publicados numa URL e linkados no app (tela de cadastro e Ajustes). Precisam citar localização em segundo plano, trilhas GPS, perfil público e rankings.
- [ ] **LGPD-01 · P0 · Base legal e consentimento** para dados de localização (dado pessoal sensível na prática). Registrar o aceite dos termos com versão e data em `profiles`.
- [ ] **LGPD-02 · P1 · Exportação dos dados do usuário** (direito de acesso/portabilidade). Pode reaproveitar a exportação GPX existente e incluir um JSON do perfil.
- [ ] **LGPD-03 · P1 · Política de retenção das trilhas** em `activity-tracks`. Definir prazo ou manter só enquanto a conta existir, e documentar.
- [ ] **LOJA-03 · P0 · Unificar o identificador do app.** Hoje o iOS usa `com.leolsilveira.desbrava.app` e o Android `com.desbrava.app`. Decidir antes da primeira publicação, porque depois não muda mais.
- [ ] **LOJA-04 · P0 · Conta Apple Developer paga** (o Personal Team expira em 7 dias e não publica) e conta Google Play Console.
- [ ] **LOJA-05 · P0 · Justificativa de localização em segundo plano.** Na Apple, um texto de review explicando o uso "Sempre". No Google, se `ACCESS_BACKGROUND_LOCATION` for reativado, o formulário de declaração e o vídeo exigidos.
- [ ] **LOJA-06 · P1 · Material das fichas:** screenshots por tamanho de tela, ícone 1024, descrição, palavras-chave, classificação etária, questionário de privacidade (App Privacy / Data safety).
- [ ] **LOJA-07 · P1 · Sign in with Apple** passa a ser obrigatório no iOS assim que existir login Google (guideline 4.8).

## 2. Ambientes, CI/CD e releases (OPS)

- [ ] **OPS-01 · P0 · Separar ambientes.** Hoje há um único projeto Supabase (`hrynpmsbgrgfqkvqmsgd`) usado por dev, testes ao vivo e o app. Criar staging e produção (ou usar Supabase Branching), com variáveis por perfil no `eas.json`.
- [ ] **OPS-02 · P0 · CI em pull requests.** O único workflow (`deploy.yml`) roda só em push na `main`. Rodar typecheck, lint, `build:map`, testes unitários e `expo-doctor` em todo PR.
- [ ] **OPS-03 · P1 · Migrações via pipeline.** Aplicar `supabase/migrations` com `supabase db push` no CI (staging automático, produção com aprovação manual), em vez de aplicar à mão via MCP/dashboard.
- [ ] **OPS-04 · P1 · Deploy da Edge Function `verify-activity` pelo CI**, com o mesmo controle de ambientes.
- [ ] **OPS-05 · P1 · EAS Build e Submit automatizados.** Builds de produção disparados por tag e `eas submit` para TestFlight e trilha interna do Play.
- [ ] **OPS-06 · P1 · EAS Update** (atualizações OTA) com `runtimeVersion` definida e canais por ambiente, para corrigir bugs de JS sem passar pela review.
- [ ] **OPS-07 · P1 · Versão mínima e atualização forçada.** Um registro no backend com a versão mínima suportada e uma tela "atualize o app", para poder mudar o protocolo de sync com segurança.
- [ ] **OPS-08 · P2 · Processo de release documentado:** versionamento semântico, `CHANGELOG.md` por versão, checklist de regressão manual.

## 3. Qualidade e testes (QA)

- [ ] **QA-01 · P0 · Testes unitários sem dependência do Supabase ao vivo.** Hoje os `scripts/verify-*.ts` misturam unidade e integração contra o projeto real e quebram por ordem de execução (`verify-sync-core` teste 6). Separar e rodar as partes puras (`geo`, `fog`, `binary`, `syncCore`, `gameMath`) no CI.
- [ ] **QA-02 · P1 · Testes de integração contra Supabase local** (`supabase start` no CI) cobrindo RLS, RPCs e `verify-activity`.
- [ ] **QA-03 · P1 · Testes de RLS negativos** (usuário A tentando ler/escrever dados de B, cliente tentando mudar `xp`/`wallet`) como suíte obrigatória.
- [ ] **QA-04 · P1 · E2E em dispositivo** (Maestro) para os fluxos críticos: onboarding, gravar atividade simulada, login, sync, compra na loja.
- [ ] **QA-05 · P1 · Teste de campo de GPS em segundo plano** em iOS e Android reais (tela apagada, economia de bateria, Doze, perda de sinal).
- [ ] **QA-06 · P2 · Medir consumo de bateria e memória** numa atividade de 2 h (WebView + WebGL2 + GPS).

## 4. Observabilidade (OBS)

- [ ] **OBS-01 · P0 · Relato de crashes e erros** no app e na WebView do mapa (ex.: Sentry com `@sentry/react-native` e upload de sourcemaps no EAS).
- [ ] **OBS-02 · P1 · Logs e alertas do backend:** erros da `verify-activity`, falhas de `upsert_fog_state` por conflito, uso de Storage. Usar os logs do Supabase com alertas.
- [ ] **OBS-03 · P1 · Analytics de produto** com respeito à LGPD (funil de onboarding, retenção D1/D7/D30, atividades por usuário). Sem enviar coordenadas.
- [ ] **OBS-04 · P2 · Painel de saúde do sync:** taxa de sucesso, tempo médio, tamanho dos snapshots de névoa.

## 5. Backend, escala e custos (BE)

- [ ] **BE-01 · P0 · SMTP próprio para e-mails de auth.** O SMTP padrão do Supabase tem limite muito baixo de envios por hora e não serve para produção (confirmação de cadastro, reset de senha). Configurar um provedor (Resend, SES etc.) com templates em PT-BR.
- [ ] **BE-02 · P0 · Plano e backups do Supabase:** plano pago com backups diários (ou PITR) e um teste de restauração documentado.
- [ ] **BE-03 · P1 · Snapshot de névoa incremental.** Hoje cada sync envia o arquivo `fog.bin.gz` inteiro. Com muitos km² explorados isso cresce. Avaliar envio de deltas ou particionar por região/tile.
- [ ] **BE-04 · P1 · Rate limiting** nas RPCs e na `verify-activity` (por usuário e por IP) contra abuso e custo.
- [ ] **BE-05 · P1 · Tiles e geocodificação para produção.** O OpenFreeMap e o Nominatim públicos têm política de uso justo. Definir um provedor com SLA ou hospedar os próprios (ex.: PMTiles em CDN, polígonos de cidades pré-calculados no backend).
- [ ] **BE-06 · P1 · Auditoria de segurança final** (adiada no POC): rodar os advisors do Supabase, revisar `SECURITY DEFINER`, grants e políticas de Storage.
- [ ] **BE-07 · P2 · Estimativa de custo por usuário ativo** (Storage, egress, invocações de Edge Function) e alertas de orçamento.

## 6. Robustez do app (APP)

- [ ] **APP-01 · P1 · Fila offline durável** (`sync:outbox`) e caches de amigos, rankings, loja e inventário. Hoje, com conta e sem rede, essas telas não funcionam.
- [ ] **APP-02 · P1 · Recuperação de atividade interrompida:** se o app for morto durante a gravação, retomar ou salvar a atividade parcial ao reabrir.
- [ ] **APP-03 · P1 · Tratamento de erros visível ao usuário:** estados vazios, de carregamento e de erro consistentes em todas as abas, com ação de "tentar de novo".
- [ ] **APP-04 · P1 · Moderação de `@username` e nome de exibição** (lista de termos proibidos, denúncia de perfil), já que existem busca pública e rankings.
- [ ] **APP-05 · P1 · Anti-cheat contínuo:** revisar as regras da `verify-activity` com dados reais, sinalizar contas suspeitas e permitir tirá-las dos rankings.
- [ ] **APP-06 · P2 · Acessibilidade:** rótulos para leitor de tela, contraste das fontes em pixel art, tamanhos de toque.
- [ ] **APP-07 · P2 · Internacionalização** (extrair textos para i18n e adicionar inglês), se houver plano de lançar fora do Brasil.
- [ ] **APP-08 · P2 · Suporte a tablet** (`supportsTablet: false` hoje) e orientação paisagem.

## 7. Funcionalidades do jogo (FEAT)

Vindas do roadmap do README.

- [ ] **FEAT-01 · P1 · Login com Apple e Google** (ver LOJA-07).
- [ ] **FEAT-02 · P1 · Notificações push:** pedidos de amizade, conquistas, durante a gravação ("moeda de ouro a 200 m!").
- [ ] **FEAT-03 · P2 · Percentual por bairro** (mesma lógica das cidades) e "territórios" (quem revelou mais um bairro).
- [ ] **FEAT-04 · P2 · Rankings por cidade e por bairro.**
- [ ] **FEAT-05 · P2 · Missões semanais, eventos sazonais e sequências de dias.**
- [ ] **FEAT-06 · P2 · Curadoria de POIs:** lendários reais, fotos e descrições.
- [ ] **FEAT-07 · P2 · Amigos no mapa e capturas em grupo.**
- [ ] **FEAT-08 · P2 · Mapa offline** (cache dos tiles visitados).
- [ ] **FEAT-09 · P2 · Live Activity (iOS) e widget.**

## 8. Monetização (MON)

Modelo proposto: **freemium**. A versão grátis tem o jogo completo com anúncios discretos. A assinatura **Desbrava+** tira os anúncios e dá vantagens que não desequilibram os rankings.

### Como funciona na prática

**Versão paga = assinatura dentro do app, não um segundo app.** Ter dois apps ("Desbrava" e "Desbrava Pro") divide avaliações, downloads e o save. O padrão é um só app com um *entitlement* (direito) `plus` que libera recursos.

- **Bens digitais precisam usar o pagamento das lojas** (StoreKit na Apple, Play Billing no Google). Não dá para cobrar com Pix ou cartão próprio dentro do app para destravar algo digital. A comissão é de 15% para quem fatura até US$ 1 milhão por ano (Small Business Program da Apple e a faixa inicial do Google; no Google, assinaturas já são 15%). As regras de pagamento alternativo mudam por país, então vale conferir na época do lançamento.
- **O app não fala direto com StoreKit/Play Billing.** Usa-se uma camada como o **RevenueCat** (`react-native-purchases`, tem plugin Expo e é grátis até um certo faturamento) ou o `expo-iap`. Essa camada unifica as duas lojas, valida recibos, trata renovação, cancelamento, reembolso e período de teste.
- **Quem decide se o usuário é pago é o servidor.** As lojas avisam o RevenueCat, que chama um webhook (Edge Function no Supabase), que grava `plus_until` numa coluna protegida de `profiles`, do mesmo jeito que `wallet` e `xp` já são protegidos hoje. O app só lê esse valor. Assim a assinatura vale em qualquer aparelho em que a pessoa entrar com a conta.
- **Modo Convidado:** a compra funciona sem conta (fica presa ao Apple ID / conta Google, com o botão "Restaurar compras", obrigatório na Apple). Ao criar a conta, a compra é vinculada ao usuário.
- **Web (GitHub Pages):** não tem loja. Ou a assinatura só é vendida no celular, ou se usa Stripe na web, com o mesmo webhook gravando o mesmo `plus_until`.

**Anúncios na versão grátis** via **Google AdMob** (`react-native-google-mobile-ads`, com plugin Expo; exige development build).

- **Formato principal: anúncio recompensado** ("assista a um vídeo e ganhe um booster ou dobre as moedas desta atividade"). A pessoa escolhe assistir, combina com o jogo e é o formato que mais paga.
- **Intersticial** só em pausas naturais (depois de salvar uma atividade, no máximo um a cada X minutos). **Nunca durante a gravação**: a pessoa está pedalando ou correndo, e o Google proíbe anúncios que atrapalhem o uso.
- **Banner** evitar no mapa. Paga pouco e ocupa a tela principal.
- **Consentimento:** no iOS, o pedido de rastreamento (App Tracking Transparency) é obrigatório para anúncios personalizados. No Brasil, a LGPD exige informar e permitir recusa. O SDK do AdMob já traz o formulário de consentimento (UMP).
- **Expectativa realista:** o valor por mil impressões no Brasil é bem menor que nos EUA. Anúncio sozinho raramente sustenta um app de nicho. Ele serve mais para monetizar quem nunca vai pagar e para empurrar a assinatura.

### Itens

- [ ] **MON-01 · P1 · Definir o que é grátis e o que é Desbrava+.** Sugestão para o plus: sem anúncios, um booster grátis por semana, cosméticos exclusivos (só visuais), estatísticas avançadas, mapa offline (FEAT-08). Não vender vantagem em ranking: a fog, o XP e as moedas da atividade são iguais para todos.
- [ ] **MON-02 · P1 · Definir preço e período de teste** (mensal e anual, com o anual mais barato por mês; teste de 7 dias). Os preços são cadastrados nas lojas por país.
- [ ] **MON-03 · P1 · Cadastrar produtos** no App Store Connect e no Google Play Console (grupo de assinatura, contrato de apps pagos, dados bancários e fiscais).
- [ ] **MON-04 · P1 · Integrar RevenueCat (ou `expo-iap`)** no app: paywall, compra, "Restaurar compras", estado de carregamento e erro.
- [ ] **MON-05 · P1 · Entitlement autoritativo no servidor:** coluna protegida `profiles.plus_until`, Edge Function de webhook com verificação de assinatura, e RPCs que leem esse valor.
- [ ] **MON-06 · P1 · Tela do paywall e pontos de entrada** (Loja, Perfil, depois do resumo da atividade). Inclui os textos legais exigidos: preço, renovação automática, como cancelar, links de termos e privacidade.
- [ ] **MON-07 · P1 · Integrar AdMob com anúncio recompensado** ligado aos boosters/moedas, com a recompensa concedida pelo servidor (verificação SSV do AdMob), para não ser burlada.
- [ ] **MON-08 · P1 · Consentimento de anúncios:** ATT no iOS, formulário UMP, atualizar a política de privacidade (LOJA-02) e os questionários de privacidade das lojas (LOJA-06).
- [ ] **MON-09 · P2 · Intersticial com limite de frequência** depois de salvar uma atividade, desligado para assinantes e nunca durante a gravação.
- [ ] **MON-10 · P2 · Compra de moedas avulsas** (pacotes consumíveis via loja). Avaliar o impacto no equilíbrio da loja de cosméticos antes.
- [ ] **MON-11 · P2 · Medir e ajustar:** conversão do paywall, receita por usuário, retenção de quem vê anúncio vs. quem não vê (depende de OBS-03).
- [ ] **MON-12 · P2 · Assinatura na web via Stripe**, se a versão web continuar relevante.

---

## Caminho sugerido até a primeira versão nas lojas

1. **Fundação:** OPS-01, OPS-02, QA-01, OBS-01, BE-02
2. **Conformidade:** LOJA-01 a LOJA-05, LGPD-01, BE-01
3. **Beta fechado (TestFlight / teste interno):** OPS-05, OPS-06, QA-05, APP-02, APP-04
4. **Lançamento:** LOJA-06, LOJA-07 + FEAT-01, OPS-07, BE-05
5. **Monetização** (pode entrar já no beta para testar a compra no sandbox das lojas): MON-01 a MON-08
