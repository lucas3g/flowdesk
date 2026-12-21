# FlowDesk

## Visão geral
Gerenciador de janelas e layouts de trabalho para desktop, em Flutter: layouts por regiões, workspaces (abrir/posicionar apps), perfis de monitor, regras por app, atalhos globais, encaixe rápido (snap), menu bar, histórico e backup.
Alvo principal é macOS (funcionalidade nativa em Swift em `macos/Runner/`); há também runner Windows (C++ em `windows/runner/`).
Recursos premium licenciados via Paddle + API de licenças própria (Cloudflare Worker em `backend/paddle-licenses/`). Convenções detalhadas: `CLAUDE.md`.

## Stack e versões
- Flutter 3.47.2 via FVM (`.fvmrc`); Dart SDK `^3.11.1` (pubspec.yaml); versão do app 1.0.0+1
- Dependências com pin exato no pubspec.yaml
- Estado: flutter_bloc 9.1.1 (Cubits); bloc_test 10.0.0 + mocktail 1.0.5 nos testes
- DI: get_it 9.2.1 + injectable 3.0.0 (injectable_generator 3.1.3, build_runner 2.16.1)
- Funcional: fpdart 1.2.0 (`Either`), equatable 3.0.0
- Banco local: Drift 2.35.0 (drift_flutter 0.3.1, sqlite3_flutter_libs, drift_dev 2.35.0)
- Outras: window_manager 0.5.2, http 1.6.0, cryptography 2.9.0 (verificação Ed25519), url_launcher, file_selector, path_provider, intl
- Ícones: fonte Material Symbols Rounded empacotada (`assets/fonts/MaterialSymbolsRounded.ttf`)
- Lints: flutter_lints 6.0.0 (`analysis_options.yaml` exclui `windows/**` e `macos/**`)
- Nativo macOS: Swift (App Sandbox desligado em Debug e Release); bundle `PRODUCT_NAME = FlowDesk` em `macos/Runner/Configs/AppInfo.xcconfig`
- Nativo Windows: C++/CMake (`windows/runner/managers/`)
- Backend de licenças: Cloudflare Worker em JavaScript (`wrangler.toml`, KV `LICENSES`)

## Estrutura de pastas
- `lib/core/` — DI (`di/`: `injection.dart`, `injection.config.dart` gerado, `register_module.dart`), constantes e nomes de canais (`constants/app_constants.dart`), ponte de plataforma (`platform/`), erros (`errors/`), `usecases/`, roteamento (`routing/`), tema (`theme/`), tour (`tour/`), widgets compartilhados e shell (`widgets/`), serviços globais (`services/`: banco Drift, auto-restore, status bar, snap, ciclo de regiões, fechamento de janela)
- `lib/features/<nome>/` — Clean Architecture com `data/`, `domain/`, `presentation/`. Features: `backup`, `dashboard`, `favorites`, `history`, `layout_editor`, `layouts`, `licensing`, `monitors`, `permissions`, `rules`, `settings`, `shortcuts`, `windows`, `workspaces`
- `lib/main.dart` — inicializa DI e cubits/serviços globais antes do `runApp`
- `macos/Runner/` — `Channels/ChannelRouter.swift` (registra canais) e `Managers/` (WindowManager, MonitorManager, ShortcutManager, SnapManager, StatusBarManager, WorkspaceManager, PermissionManager, AccessibilityManager, LaunchAtLoginManager)
- `windows/runner/managers/` — equivalentes em C++ (channel_router, window/monitor/shortcut/snap/workspace/permission/system managers)
- `backend/paddle-licenses/` — Worker de licenças (`src/worker.js`, `wrangler.toml`, `scripts/generate-keys.mjs`, `README.md`)
- `test/` — espelha `lib/` (`core/`, `features/`), fakes em `test/helpers/fakes.dart`, fontes em `test/helpers/test_fonts.dart`
- `.github/workflows/windows-release.yml` — CI do build Windows
- `FlowDesk.dmg` (raiz) — instalador macOS gerado; `*.dmg` está no `.gitignore` (não versionar)

## Comandos
```bash
fvm flutter pub get
fvm flutter run -d macos
fvm flutter analyze
fvm flutter test
fvm flutter test test/features/rules/                                     # uma feature
fvm flutter test test/features/rules/presentation/rules_cubit_test.dart   # um arquivo
fvm dart run build_runner build --delete-conflicting-outputs   # após mudar anotações DI ou tabelas Drift
fvm flutter build macos --release   # só quando houver mudança nativa (Swift) ou a pedido
fvm flutter build windows --release # feito no CI (windows-latest)
```
Backend de licenças (em `backend/paddle-licenses/`, conforme README):
```bash
node scripts/generate-keys.mjs
wrangler deploy
```
Para validar mudanças, `fvm flutter analyze` + `fvm flutter test` bastam (CLAUDE.md).

## API / Backend
- API Delphi: Não se aplica
- API de licenças própria (Cloudflare Worker `flowdesk-licenses`, `backend/paddle-licenses/src/worker.js`); URL base em `AppConstants.licenseApiBaseUrl` (`lib/core/constants/app_constants.dart`)
- Cliente no app: `lib/features/licensing/data/datasources/license_remote_datasource.dart` (http, JSON, timeout 15 s)
- Endpoints usados pelo app:
  - `POST /v1/licenses/activate` — `{key, deviceId, deviceName, platform}` → entitlement
  - `POST /v1/licenses/validate` — `{key, deviceId}` → entitlement renovado
  - `POST /v1/licenses/deactivate` — `{key, deviceId}` → libera o seat
- Outros endpoints do worker (não chamados pelo app): `POST /webhooks/paddle` (webhooks do Paddle, assinatura verificada com `PADDLE_WEBHOOK_SECRET`), `GET /v1/licenses/claim?transaction_id=` (página de sucesso do checkout)
- Autenticação: sem header de auth; a license key vai no corpo. O entitlement é `{payload, signature}` assinado com Ed25519 (chave privada no secret `ED25519_PRIVATE_KEY` do worker) e verificado offline no app com `AppConstants.licensePublicKeyBase64` (`lib/features/licensing/data/services/entitlement_verifier.dart`). Máx. 3 dispositivos por key; tolerância offline `licenseGraceDays`, revalidação `licenseRevalidationInterval`
- Checkout: link hospedado do Paddle em `AppConstants.checkoutUrl`
- Persistência do worker: Cloudflare KV (binding `LICENSES`, chaves `txn:*`, `sub:*`, `license:*`)

## Convenções do código
- Clean Architecture por feature (domain/data/presentation)
- Use cases implementam `UseCase<T, Params>` / `StreamUseCase<T, Params>` (`lib/core/usecases/usecase.dart`) e retornam `Either<Failure, T>`; failures selados em `lib/core/errors/failures.dart` (`PlatformFailure`, `DatabaseFailure`, `PermissionFailure`, `ValidationFailure`)
- Datasources lançam exceptions (`lib/core/errors/exceptions.dart`); repositories convertem em `Failure`
- DI via anotações injectable (`@lazySingleton`, `@injectable`) e `getIt<T>()`; infraestrutura não anotável em `RegisterModule`; `injection.config.dart` é gerado — não editar à mão
- Não usar `BlocProvider`/`context.read`: Cubits obtidos com `getIt<T>()` em campos do widget e passados via `bloc:` a `BlocBuilder`/`BlocListener`. Cubits são lazy singletons compartilhados (alguns dependem de outros cubits no construtor)
- Ponte nativa: `PlatformChannel`/`PlatformEventChannel` (`lib/core/platform/`) convertem `PlatformException`/`MissingPluginException` em `PlatformDatasourceException`. Canal novo: constante em `AppConstants` → registro nomeado no `RegisterModule` (`@Named(...)`) → registro no `ChannelRouter` → implementar o manager (macOS e, se aplicável, Windows)
- Ícones via widget `MsIcon` (Material Symbols Rounded), não `Icons.*`
- Comentários e documentação em português
- Testes: `bloc_test` + `mocktail`; widget tests com ícones chamam `loadMaterialSymbolsFont()`; `PlatformChannel.withChannel` injeta `MethodChannel` em testes de datasource
- Commits no padrão Conventional Commits em pt-BR (ex.: `fix(windows): ...`, `feat(snap): ...`)

## Banco de dados
- SQLite local via Drift: `lib/core/services/database/app_database.dart` (+ `tables.dart`; `app_database.g.dart` gerado)
- Tabelas: Layouts, LayoutRegions, AppliedLayouts, Workspaces, WorkspaceApps, MonitorProfiles, Rules, Shortcuts, HistoryEntries, WindowPositions, LicenseTable, SettingsTable
- `schemaVersion` atual: 13. Mudança de schema: incrementar `schemaVersion`, adicionar passo em `MigrationStrategy.onUpgrade` e regenerar com build_runner
- Testes usam `AppDatabase.withExecutor` com banco em memória
- Backend: Cloudflare KV (sem schema)

## Deploy
- Windows: `.github/workflows/windows-release.yml` — dispara em tag `v*` ou manual; roda pub get, build_runner, analyze, test, `flutter build windows --release`, gera zip portátil + instalador Inno Setup e anexa à GitHub Release
- macOS: `fvm flutter build macos --release`; existe `FlowDesk.dmg` na raiz (não versionado). Processo de geração/assinatura/notarização/distribuição do DMG: A preencher pelo Lucas
- Backend de licenças: `wrangler deploy` em `backend/paddle-licenses/` (secrets `ED25519_PRIVATE_KEY` e `PADDLE_WEBHOOK_SECRET` via `wrangler secret put`); configuração do Paddle descrita no README do backend

## Armadilhas conhecidas
Do CLAUDE.md:
- Sempre prefixar `flutter`/`dart` com `fvm`
- Após mudar anotações DI ou tabelas Drift, regenerar com build_runner
- Widget tests que renderizam ícones precisam de `loadMaterialSymbolsFont()`, senão os glifos viram texto e estouram o layout
- Só rodar `fvm flutter build` quando houver mudança no código nativo (Swift) ou a pedido
Demais: A preencher pelo Lucas

## Regras para agentes
- O código da API em /Volumes/192.168.254.200/ELINFO/Gerenciador é somente leitura; alterações na API são feitas pelo Lucas no Windows
- Ao mudar chamadas de API no app, conferir o endpoint correspondente no código Delphi antes
- Não alterar arquivos .dfm/.fmx manualmente
- Não editar migrations já aplicadas; criar novas
- Nunca executar comandos contra bancos de produção
- Perguntar antes de qualquer comando destrutivo
