# Graph Report - Guia-UBS  (2026-12-26)

## Corpus Check
- Large corpus: 514 files · ~536,603 words. Semantic extraction will be expensive (many Claude tokens). Consider running on a subfolder.

## Summary
- 4366 nodes · 7353 edges · 223 communities (209 shown, 14 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 138 edges (avg confidence: 0.83)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- App UI Screen Tests
- UI Contrast & Provenance Tests
- CMS Test Support & Approval
- Documents & Venues Screen
- Sync Service Swap
- Core Invariants (CLAUDE/log)
- Seed Icon Assets
- CMS Package Manifest
- CMS Initial Migration
- user.db & LGPD Surface
- SLM Inference Bench
- App Scope & Theme State
- Triage Session
- CMS Web Package Manifest
- Spec Architecture & Phases
- Content Repository & Active Pack
- About & Composition Screens
- Project Survey Issues & Plans
- Model Download & Provisioning Tests
- Preferences Repository
- Llama Runner
- Pack Store
- Build & Onboarding Tests
- Golden Review & Audit Actions
- Pack Schema Localized Audio
- Packer CLI & Validation
- Root package.json
- content_models cluster
- App Bootstrap (main)
- Packer Worker & Release
- Sync Service Tests
- Gubs Color Tokens
- Institutional Realignment & ADR-005
- CMS App Routes & Errors
- Pack Schema JSON
- Model Catalog
- Resumable Downloader
- Resumable Downloader Tests
- release_version cluster
- Onboarding & Model Provisioning
- Pack Manifest Parsing
- app_routes cluster
- Listen Button (TTS)
- How-To Screen
- Contract Manifest & Telemetry
- Content Providers
- Gemma Legal Notices
- Guidance Provenance Badge
- rule_only_engine_test cluster
- Triage Controller
- approval-workflow cluster
- Manifest Verification Tests
- llama_bindings cluster
- Binary Asset Validation
- CMS Content Registry
- build-pack cluster
- conteudo cluster
- sync_fsm cluster
- Language Screen
- middleware cluster
- telas.test cluster
- entrada cluster
- Pack Schema Translations
- static_content_test cluster
- app_scope cluster
- destination_lock cluster
- gemma_documents_screen cluster
- Packer Package Manifest
- model_downloader cluster
- Contract Package Manifest
- model_background_sync cluster
- triage_fsm cluster
- app_router cluster
- conteudo-regras.test cluster
- CMS Web API Client
- tsconfig cluster
- Pack Schema Definitions
- user_database cluster
- Locale Store
- triage_engine cluster
- legal_pages cluster
- legal cluster
- Release Identity & Versioning
- triage_controller cluster
- destination_lock_test cluster
- no_endorsement_test cluster
- CMS Env & Admin Scripts
- Better Auth Config & Schema
- Pack Schema PackMeta
- content-schema cluster
- Packer Extract & Worker
- disk_space cluster
- assistant_lifecycle_test cluster
- speaker_test cluster
- triage_session_test cluster
- acoes cluster
- Pack Schema Icons & Documents
- speaker cluster
- Sync Schedulers
- sync_retry_state cluster
- routing_rule cluster
- Triage Engine Prompt & Decoder
- Consumer Widgets & Speech Locale
- router_provider cluster
- rule-validation cluster
- 0000_content cluster
- Pack Schema Rule Terms
- gubs_llama cluster
- inference_bench cluster
- more_screen cluster
- privacy_screen cluster
- model_url_check cluster
- release_permissions cluster
- client cluster
- severity cluster
- token_tile cluster
- in_memory_pack cluster
- triggers cluster
- campos cluster
- 2026-10-28-issue-31-escritor-unico-parcial cluster
- ic_launcher_monochrome cluster
- telemetry_recorder cluster
- llama_engine cluster
- legal_document cluster
- wcag cluster
- Telemetry & L10n Tests
- llama_engine_test cluster
- db cluster
- TS Config
- Manifest Schema Properties
- Pack Schema Routing Rules
- Contract TypeScript Config
- models-policy cluster
- legal_text cluster
- manifest_verifier cluster
- pack_sync_scheduler_test cluster
- Manifest Schema Artifact Refs
- Pack Schema Venue Flow Steps
- Packer TypeScript Config
- pack_background_sync cluster
- Triage & Sync FSM Tests
- golden-import.test cluster
- CMS Roles & Permissions
- golden-routes.test cluster
- Pack Schema Routing Outcomes
- app_build cluster
- legal_pages_test cluster
- golden cluster
- Manifest Schema Pack Items
- gubs_theme cluster
- check_release_permissions cluster
- Pack Schema Asset Fields
- Pack Schema Asset Kinds
- Telemetry Schema Cohort Fields
- Telemetry Schema Metric Keys
- endpoint_config cluster
- assistant_lifecycle cluster
- manifest_signing cluster
- release_permissions_test cluster
- schema-conformance.test cluster
- publishing cluster
- Manifest Schema Signature Fields
- Pack Schema Service Documents
- app_paths cluster
- UI Metrics Constants
- Manifest Schema Required Fields
- imagem-docker.test cluster
- sqlite_native cluster
- red_flag_gate cluster
- gen_launcher_icon cluster
- Telemetry Schema Bucket Fields
- design cluster
- Manifest Schema Signature
- Telemetry Schema Root
- Telemetry Schema Metrics
- Telemetry Schema Cohort
- publish-model.test cluster
- SLM Model Catalog
- gen_about_logos cluster
- Manifest Schema Root
- check-model-endpoint cluster
- publish-model cluster
- generate-placeholders cluster
- CMS Governance Tables
- Telemetry Schema Required Fields
- SLM Benchmark & ADR-003
- brainstorm cluster
- about_logo_prism cluster
- metric_key cluster
- Manifest Schema Min App Build
- MainActivity cluster
- terms cluster
- README cluster
- build_apk cluster
- fetch_model cluster
- main cluster
- CHANGELOG cluster
- CMakeLists cluster
- analysis_options cluster
- Flutter App README
- Asset Table Reference A
- Asset Table Reference B
- index cluster
- Venue Table Reference
- Venue Concept

## God Nodes (most connected - your core abstractions)
1. `Seed Asset Placeholder SVG Convention` - 47 edges
2. `createDb()` - 39 edges
3. `Plano de levantamento do estado do projeto (2026-10-28)` - 34 edges
4. ``admin_user`` - 32 edges
5. `Especificacao Tecnica de Engenharia` - 25 edges
6. `freshApp()` - 24 edges
7. `pedido()` - 24 edges
8. `scripts` - 24 edges
9. `processar()` - 23 edges
10. `recordAudit()` - 23 edges

## Surprising Connections (you probably didn't know these)
- `substituir()` --references--> `PUT traducao com If-Match / If-None-Match (428/409)`  [INFERRED]
  cms/web/src/api/api.ts → docs/superpowers/plans/2026-11-20-traducao-travamento-issue-16.md
- `LGPD-RF02 Base legal e consentimento (estudo e operadores CMS)` --conceptually_related_to--> `ADR-010 Lancamento e estudo de impacto separados`  [INFERRED]
  spec/lgpd.md → docs/aprovacoes.md
- `Usuarios-alvo (rurais, imigrantes, baixo letramento)` --conceptually_related_to--> `ADR-005 Enquadramento institucional`  [INFERRED]
  spec/brainstorm.md → docs/superpowers/plans/2026-11-02-realinhamento-institucional-implantacao.md
- `Fluxo do SLM (icon tokens -> sorted prompt -> validated outcome id)` --semantically_similar_to--> `severity_level scale belongs to the pack (severityFor)`  [INFERRED] [semantically similar]
  log.md → CLAUDE.md
- `signatureIsValid()` --calls--> `canonicalPayload()`  [EXTRACTED]
  packer/test/packer.test.ts → contract/src/manifest.ts

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **ADRs do realinhamento institucional revisados pelo ADR-010** — spec_stack_adr_005, spec_stack_adr_004, spec_stack_adr_006, spec_stack_adr_007, spec_stack_adr_008, spec_stack_adr_009, spec_stack_adr_010 [EXTRACTED 1.00]
- **CI workflows** — github_workflows_app_release, github_workflows_app, github_workflows_contract, github_workflows_pages [EXTRACTED 1.00]
- **Compose production topology (db, storage, cms, packer, edge)** — infra_compose_db, infra_compose_storage, infra_compose_cms, infra_compose_packer, infra_compose_edge [EXTRACTED 1.00]
- **ADRs de release e implantacao** — spec_stack_adr_006, spec_stack_adr_007, spec_stack_adr_009, spec_implantacao_versionamento, spec_implantacao_vps_plano_controle, spec_implantacao_assinatura_custodia [EXTRACTED 1.00]
- **Guardas de build do release (permissões, URLs, revisão golden)** — docs_superpowers_plans_2026_10_28_p0_1_internet_release_closed_permission_list, docs_superpowers_plans_2026_10_29_p45_pack_manifest_url_model_url_check, docs_superpowers_plans_2026_10_28_p0_2_golden_revisor_bloqueante_golden_review_gate [INFERRED 0.75]
- **Institutional logos on the About screen (SVG sources rasterized to PNG)** — app_assets_branding_about_logo_prism_image, app_assets_branding_about_telessaude_ufrr_image, app_tool_icon_about_logo_prism_image, app_tool_icon_about_telessaude_ufrr_image [INFERRED 0.85]
- **Care venues for triage routing (UBS, UPA, hospital)** — seed_assets_icon_ubs_image, seed_assets_icon_upa_image, seed_assets_icon_hospital_image [INFERRED 0.85]
- **Gemma redistribution compliance bundle (notice + ToU + prohibited use + app terms)** — app_assets_legal_gemma_notice, app_assets_legal_gemma_terms_en, app_assets_legal_gemma_prohibited_use_en, app_assets_legal_termos_pt_modelo_gemma, app_assets_legal_gemma_terms_en_section_3_1_distribution [INFERRED 0.85]
- **Golden suite clinical review gate** — seed_golden_clinical_cases, seed_golden_atestados, docs_revisao_golden, github_workflows_contract_pack, docs_operacao_portao_vermelho [INFERRED 0.85]
- **Portao de revisao clinica golden** — docs_superpowers_issues_2026_10_28_p0_2_golden_gate_blocking, docs_superpowers_issues_2026_10_28_p0_2_reviewed_by_structured, cms_golden_case_review_reviewed_hash, cms_golden_case_review_revocation, cms_golden_case_deactivated_at, seed_golden_atestados [INFERRED 0.85]
- **Issues de governanca LGPD dependentes do encarregado/controlador** — docs_superpowers_issues_2026_10_28_p1_9_encarregado_canal_titular, docs_superpowers_issues_2026_10_28_p1_10_inventario_operadores_dpa, docs_superpowers_issues_2026_10_28_p2_8_retencao_expurgo, spec_f_11_controlador_lgpd [INFERRED 0.85]
- **Caminho de download do modelo SLM (ADR-003/004)** — offline_only_runtime_adr_003, docs_superpowers_plans_2026_10_29_p1_1_gemma_storage_proprio_model_url_define, docs_superpowers_plans_2026_10_28_issue_31_escritor_unico_parcial_resumabledownloader, docs_superpowers_plans_2026_10_29_p45_pack_manifest_url_endpoint_config, docs_superpowers_plans_2026_10_28_p0_1_internet_release_closed_permission_list [INFERRED 0.85]
- **Cadeia de confianca do content pack** — spec_espec_fsm_b_ciclo_pack, spec_espec_swap_atomico, spec_arquitetura_manifest_json, spec_arquitetura_content_db, spec_espec_inv_3, spec_espec_inv_7, spec_implantacao_assinatura_pack_sem_vps [INFERRED 0.85]
- **Superficie de rede do app: allowlist, modelo self-host e backup** — docs_superpowers_issues_2026_10_28_p1_1, docs_superpowers_issues_2026_10_28_p1_2, docs_superpowers_issues_2026_10_28_p1_3, docs_superpowers_issues_2026_10_28_p1_2_endpoint_allowlist [INFERRED 0.85]
- **Documents required at the UBS (SUS card, ID, proof of address)** — seed_assets_icon_card_docs_image, seed_assets_icon_doc_sus_image, seed_assets_icon_doc_id_image, seed_assets_icon_doc_address_image, seed_assets_img_doc_sus_image, seed_assets_img_doc_id_image, seed_assets_img_doc_address_image [INFERRED 0.85]
- **Cadeia de confianca do pack assinado** — contract_keys_readme, infra_compose_packer, github_workflows_app_interop, app_test_fixtures_sync_readme [INFERRED 0.85]
- **Cadeia de seguranca da triagem** — spec_espec_red_flag_gate, spec_espec_rule_only_engine, spec_espec_degradacao_em_escada, spec_espec_inv_1, spec_espec_inv_2, spec_espec_fsm_a_triagem [INFERRED 0.85]
- **UBS care flow steps (reception, triage, consult, pharmacy)** — seed_assets_icon_card_flow_image, seed_assets_icon_step_reception_image, seed_assets_icon_step_triage_image, seed_assets_icon_step_consult_image, seed_assets_icon_step_pharmacy_image [INFERRED 0.85]
- **Android adaptive launcher icon set generated from icone_app.svg** — app_android_app_src_main_res_mipmap_xxxhdpi_ic_launcher_image, app_android_app_src_main_res_mipmap_xxxhdpi_ic_launcher_foreground_image, app_android_app_src_main_res_mipmap_xxxhdpi_ic_launcher_monochrome_image, app_tool_icon_icone_app_image [INFERRED 0.95]
- **Four versioned legal documents gated by termsVersion** — app_assets_legal_termos_pt, app_assets_legal_termos_es, app_assets_legal_privacidade_pt, app_assets_legal_privacidade_es [INFERRED 0.95]

## Communities (223 total, 14 thin omitted)

### Community 0 - "App UI Screen Tests"
Cohesion: 0.04
Nodes (72): brightness, extraOverrides, harness, locale, routedHarness, router, textScale, gubsTabCount (+64 more)

### Community 1 - "UI Contrast & Provenance Tests"
Cohesion: 0.04
Nodes (59): _emergencyGate, _emergencySuggestion, main, _routineGate, _routineSuggestion, main, _resultado, button (+51 more)

### Community 2 - "CMS Test Support & Approval"
Cohesion: 0.11
Nodes (33): CONTENT_ENTITIES, novaRelease(), SHA_DO_SVG, aceitar(), bloqueado(), ler(), FORA_DO_MANUAL, MANUAL (+25 more)

### Community 3 - "Documents & Venues Screen"
Cohesion: 0.07
Nodes (44): RequiredDocument, resultCardsProvider, document, _DocumentCard, selected, services, build, EmergencyScreen (+36 more)

### Community 4 - "Sync Service Swap"
Cohesion: 0.04
Nodes (47): SyncState, appBuild, _attemptSwap, body, circuitOpen, _client, close, committed (+39 more)

### Community 5 - "Core Invariants (CLAUDE/log)"
Cohesion: 0.05
Nodes (47): CLAUDE.md project guidance, Offline-only runtime (exactly two network calls), Packer service without ports holds Ed25519 private key, Red flag => EMERGENCY (gate before LLM, max severity), severity_level scale belongs to the pack (severityFor), Ed25519 signed pack + dual clinical review (INV-4), Zero personal data of end user (INV-2), Estagio packer no cms/Dockerfile (+39 more)

### Community 6 - "Seed Icon Assets"
Cohesion: 0.07
Nodes (48): Icon: Arm (placeholder), Icon: Back (placeholder), Icon: Belly (placeholder), Icon: Bleeding (placeholder), Icon: Shortness of Breath (placeholder), Icon: Documents Card (placeholder), Icon: Emergency Card (placeholder), Icon: Care Flow Card (placeholder) (+40 more)

### Community 7 - "CMS Package Manifest"
Cohesion: 0.04
Nodes (46): better-auth, dependencies, better-auth, drizzle-orm, drizzle-zod, @guia-ubs/contract, hono, @hono/node-server (+38 more)

### Community 8 - "CMS Initial Migration"
Cohesion: 0.10
Nodes (41): `admin_user`, `approval`, `asset`, `audit_entry`, `card`, `card_translation`, `consent_record`, `document` (+33 more)

### Community 9 - "user.db & LGPD Surface"
Cohesion: 0.06
Nodes (40): , @DriftDatabase, UserDatabase, allowedUserDataColumns, allowedUserDataTables, avisoDePrivacidadeAcompanhaOBanco, db, main (+32 more)

### Community 10 - "SLM Inference Bench"
Cohesion: 0.05
Nodes (40): _budgetMillis, _contextTokens, _filesDir, _iterations, main, _modelPath, _packPath, _rssBudgetMb (+32 more)

### Community 11 - "App Scope & Theme State"
Cohesion: 0.05
Nodes (43): GubsThemeMode, accepted, activeContentProvider, answer, BuildOrigins, contentProvider, contentRevisionProvider, ensureInitialized (+35 more)

### Community 12 - "Triage Session"
Cohesion: 0.05
Nodes (43): abandon, addToken, _cancelIdleTimer, _clear, confirm, _controller, dispose, _emergencyResult (+35 more)

### Community 13 - "CMS Web Package Manifest"
Cohesion: 0.05
Nodes (43): dependencies, qrcode, react, react-dom, react-router-dom, description, devDependencies, @guia-ubs/cms (+35 more)

### Community 14 - "Spec Architecture & Phases"
Cohesion: 0.08
Nodes (44): content.db (device, read-only, assinado), Arquitetura de Implementacao (Blueprint), Fase 0 Fundacao, Fase 1 PoC, Fase 2 App (CAP-01..13), Fase 3 Plano de controle (CAP-14/15), Fase 4 Endurecimento e GA, Contrato de artefato manifest.json (+36 more)

### Community 15 - "Content Repository & Active Pack"
Cohesion: 0.05
Nodes (40): close, _db, hasContent, packVersion, reload, _repository, store, _version (+32 more)

### Community 16 - "About & Composition Screens"
Cohesion: 0.06
Nodes (41): aboutLogos, allowed, AppRelease, _AssistantToggle, _BuildDiagnostics, _ClinicalNotice, credit, disable (+33 more)

### Community 17 - "Project Survey Issues & Plans"
Cohesion: 0.08
Nodes (42): ADR-005 (sem vínculo com unidades de saúde), P0-1 #1: APK release sem permissao INTERNET, Manifest mesclado de release, android.permission.INTERNET, P1-1 #3: Servir GGUF do storage proprio com termos Gemma, P1-11 #13: Ensaio de 72 h offline e crash-free (RNF-07), Ensaio de 72 h offline (RNF-07), Gemma Terms of Use / Politica de Uso Proibido (+34 more)

### Community 18 - "Model Download & Provisioning Tests"
Cohesion: 0.05
Nodes (40): ResumableDownloader, artifact, calls, close, connectTimeout, _FakeDownloader, fetch, hash (+32 more)

### Community 19 - "Preferences Repository"
Cohesion: 0.05
Nodes (38): 1, allowMeteredDownload, database, defaults, fontScale, fontScaleSteps, fromStorage, locale (+30 more)

### Community 20 - "Llama Runner"
Cohesion: 0.05
Nodes (39): _alive, async, _buffer, _busy, cancel, candidates, _cmdClose, _cmdGenerate (+31 more)

### Community 21 - "Pack Store"
Cohesion: 0.05
Nodes (38): _activeManifestFile, _activeManifestName, ActivePack, activeVersion, clearRetryState, commit, directory, dropUnreferenced (+30 more)

### Community 22 - "Build & Onboarding Tests"
Cohesion: 0.06
Nodes (31): main, build, configValido, flutterFalso, main, marcador, tmp, edge (+23 more)

### Community 23 - "Golden Review & Audit Actions"
Cohesion: 0.09
Nodes (34): importarGolden(), Plano, RelatorioImportacao, acoesDoCodigo(), arquivosTs(), SRC, ACOES_QUE_NAO_REABREM, ACOES_QUE_REABREM (+26 more)

### Community 24 - "Pack Schema Localized Audio"
Cohesion: 0.08
Nodes (39): type, type, properties, type, FlowStepTranslation, properties, additionalProperties, properties (+31 more)

### Community 25 - "Packer CLI & Validation"
Cohesion: 0.09
Nodes (32): Atestado, EntradaRegistro, MIN_REVISORES, AmbienteCli, Args, EstadoCli, executarCli(), modoDoComando() (+24 more)

### Community 26 - "Root package.json"
Cohesion: 0.05
Nodes (36): description, engines, node, license, name, private, scripts, cms:check (+28 more)

### Community 27 - "content_models cluster"
Cohesion: 0.06
Nodes (35): AssetRef, audioRef, body, builtAt, bytes, colorToken, ContentCard, defaultOutcomeId (+27 more)

### Community 28 - "App Bootstrap (main)"
Cohesion: 0.06
Nodes (35): content, createState, currentNetworkClass, didChangeAppLifecycleState, dispose, main, migrateFromFile, path (+27 more)

### Community 29 - "Packer Worker & Release"
Cohesion: 0.10
Nodes (33): buildDate(), buildManifest(), chavePublicaDe(), conferirChaveRegistrada(), CONTENT_TYPES, contentTypeFor(), ManifestInput, publish() (+25 more)

### Community 30 - "Sync Service Tests"
Cohesion: 0.06
Nodes (34): SyncService, advance, build, clock, cutPackAfterBytes, _devKeys, estadoGravado, etag (+26 more)

### Community 31 - "Gubs Color Tokens"
Cohesion: 0.06
Nodes (34): amber, blue, blueSoft, copyWith, dark, focus, forSeverity, green (+26 more)

### Community 32 - "Institutional Realignment & ADR-005"
Cohesion: 0.10
Nodes (25): Tabela consent_record (append-only), Desativacao definitiva de caso golden por gatilho, golden_case_review.reviewed_hash, Tabela golden_case_review_revocation (append-only), Script cms:publish-legal, Middleware require2fa (2FA obrigatoria), Middleware requireConsent, Golden sem revisor clinico vira bloqueante (+17 more)

### Community 33 - "CMS App Routes & Errors"
Cohesion: 0.11
Nodes (29): App, createApp(), Auth, AuthVariables, require2fa(), requireConsent(), requirePermission(), requireSession() (+21 more)

### Community 34 - "Pack Schema JSON"
Cohesion: 0.07
Nodes (35): properties, enum, type, Service, Venue, maximum, minimum, type (+27 more)

### Community 35 - "Model Catalog"
Cohesion: 0.06
Nodes (33): allowMeteredNetworks, _alwaysSupported, artifact, blockReason, blocksClinicalScreen, checkPrerequisites, continueWithoutModel, copyWith (+25 more)

### Community 36 - "Resumable Downloader"
Cohesion: 0.06
Nodes (33): bytes, bytesSoFar, _client, close, connectTimeout, _diskLength, _download, DownloadCompleted (+25 more)

### Community 37 - "Resumable Downloader Tests"
Cohesion: 0.06
Nodes (33): blockDelay, bytesServed, cutAfterBytes, cutFirstRequestOnly, dest, dl, downloader, _FakeOrigin (+25 more)

### Community 38 - "release_version cluster"
Cohesion: 0.07
Nodes (31): applicationId br.com.prismrr.guiasaude, l10n.yaml (ARB pt template, classe L), Guarda minAppBuild do pack, app pubspec.yaml (Flutter dependencies), checkRelease, code, esperado, i (+23 more)

### Community 39 - "Onboarding & Model Provisioning"
Cohesion: 0.06
Nodes (32): SetupState, _askImport, _Blocked, _body, build, busy, _Centered, _confirmingImport (+24 more)

### Community 40 - "Pack Manifest Parsing"
Cohesion: 0.06
Nodes (32): _artifact, ArtifactRef, assets, assetsRaw, bytes, canonicalPayload, isSchemaSupported, jsonEncode (+24 more)

### Community 41 - "app_routes cluster"
Cohesion: 0.06
Nodes (31): about, depth, documents, emergency, flow, gemmaDocuments, GubsRouteSpec, GubsTab (+23 more)

### Community 42 - "Listen Button (TTS)"
Cohesion: 0.07
Nodes (30): color, HomeScreen, icon, id, label, left, onTap, right (+22 more)

### Community 43 - "How-To Screen"
Cohesion: 0.06
Nodes (32): _b1, _b2, _b3, _b4, _b5, build, createState, _current (+24 more)

### Community 44 - "Contract Manifest & Telemetry"
Cohesion: 0.12
Nodes (24): telemetryBatch, definitions, ROOT, sortKeys(), writeJson(), PACK_SCHEMA_VERSION, artifactRefSchema, canonicalPayload() (+16 more)

### Community 45 - "Content Providers"
Cohesion: 0.08
Nodes (31): cardById, cardsOfKind, content, documentsFor, documentsProvider, flowsProvider, infoCardProvider, lang (+23 more)

### Community 46 - "Gemma Legal Notices"
Cohesion: 0.09
Nodes (31): Gemma Notice (gemma_notice.txt), gemma-3-1b-it-Q4_K_M.gguf model file, Notice of modification: gemma-3-1b-it-Q4_K_M.gguf (ggml-org quantization, SHA-256 pinned), Gemma Prohibited Use Policy (en), Politica de Uso Prohibido del Gemma (es, cortesia), Politica de Uso Proibido do Gemma (pt, cortesia), Gemma Terms of Use (en), Gemma ToU 3.1 Distribution and Redistribution (+23 more)

### Community 47 - "Guidance Provenance Badge"
Cohesion: 0.07
Nodes (28): GuidanceProvenance, provenanceFor, announcement, body, createState, _EmergencyCall, _FallibilityNote, iconRef (+20 more)

### Community 48 - "rule_only_engine_test cluster"
Cohesion: 0.08
Nodes (27): RuleModel, main, _model, _seedLike, db, engine, main, model (+19 more)

### Community 49 - "Triage Controller"
Cohesion: 0.06
Nodes (30): TriageSession, TriageSnapshot, begin, cardForOutcome, confirm, content, dispose, finish (+22 more)

### Community 50 - "approval-workflow cluster"
Cohesion: 0.19
Nodes (27): AdminRole, createDb(), packRelease, atorDaSessao(), novaRelease, releaseRoutes(), responder(), alteracao (+19 more)

### Community 51 - "Manifest Verification Tests"
Cohesion: 0.07
Nodes (26): ActiveContent, devPackSigningKeyK1, _k1, _k2, packSigningKeys, PackStore, active, _devKeys (+18 more)

### Community 52 - "llama_bindings cluster"
Cohesion: 0.07
Nodes (28): _abiVersion, _AbiVersionC, _AbiVersionDart, _close, _CloseC, _CloseDart, code, expectedAbiVersion (+20 more)

### Community 53 - "Binary Asset Validation"
Cohesion: 0.16
Nodes (25): ASSINATURAS, caminhoPublicado(), entregarBinario(), EXTENSOES, Linha, receberBinario(), Recusa, validarSvg() (+17 more)

### Community 54 - "CMS Content Registry"
Cohesion: 0.21
Nodes (23): AUTHORING_FIELDS, Binario, Traducao, EntradaDeConteudo, SemAutoria, asset, card, cardTranslation (+15 more)

### Community 55 - "build-pack cluster"
Cohesion: 0.13
Nodes (24): carregarModelo(), comProposta(), ModeloDeRegras, MudancaDeCaso, simularRegra(), desfechoPadrao(), evaluate(), Outcome (+16 more)

### Community 56 - "conteudo cluster"
Cohesion: 0.15
Nodes (22): CAMPOS, PUT traducao com If-Match / If-None-Match (428/409), ler(), substituir(), versaoDoEtag(), caminhoDaLinha(), formularioTravado(), paraEnvio() (+14 more)

### Community 57 - "sync_fsm cluster"
Cohesion: 0.13
Nodes (27): @immutable, actions, appBuildSupported, backoffElapsed, circuitClosed, CommitFinished, DownloadComplete, DownloadWindowClosed (+19 more)

### Community 58 - "Language Screen"
Cohesion: 0.08
Nodes (25): build, label, _LanguageButton, locale, onPressed, child, _ChoiceButton, _Choices (+17 more)

### Community 59 - "middleware cluster"
Cohesion: 0.14
Nodes (22): BASE_DELAY_SECONDS, clearFailures(), FREE_ATTEMPTS, isLocked(), lockoutDelaySeconds(), LockoutState, MAX_DELAY_SECONDS, readLockout() (+14 more)

### Community 60 - "telas.test cluster"
Cohesion: 0.12
Nodes (18): aoExigirConsentimento(), aoExigirSegundoFator(), aoPerderSessao(), App(), Barra(), useAvisosDeSessao(), dispensaSessao(), navegacaoPara() (+10 more)

### Community 61 - "entrada cluster"
Cohesion: 0.15
Nodes (23): sondar(), tentar(), conferirCodigo(), CREDENCIAL_INVALIDA, entrar(), EstadoDaEntrada, estadoDaSessao(), mensagemDeTrava() (+15 more)

### Community 62 - "Pack Schema Translations"
Cohesion: 0.11
Nodes (27): additionalProperties, required, type, CardTranslation, DocumentTranslation, TokenTranslation, additionalProperties, required (+19 more)

### Community 63 - "static_content_test cluster"
Cohesion: 0.09
Nodes (23): ContentRepository, content, db, main, tmp, content, db, main (+15 more)

### Community 64 - "app_scope cluster"
Cohesion: 0.15
Nodes (26): build, _GuiaUbsAppState, initState, assistantAllowedProvider, flutterLocaleProvider, fontScaleProvider, localeControllerProvider, meteredDownloadProvider (+18 more)

### Community 65 - "destination_lock cluster"
Cohesion: 0.08
Nodes (25): acquire, _beat, confirmHeld, _content, _describeOwner, DestinationLock, _file, fileFor (+17 more)

### Community 66 - "gemma_documents_screen cluster"
Cohesion: 0.10
Nodes (24): contentLanguageProvider, build, gemmaDocumentsProvider, GemmaDocumentsScreen, message, _NoticeBox, onBack, text (+16 more)

### Community 67 - "Packer Package Manifest"
Cohesion: 0.08
Nodes (25): dependencies, @guia-ubs/contract, @libsql/client, yaml, description, devDependencies, @guia-ubs/cms, tsx (+17 more)

### Community 68 - "model_downloader cluster"
Cohesion: 0.09
Nodes (24): artifact, bytesSoFar, close, destination, detail, _downloader, ensureAvailable, file (+16 more)

### Community 69 - "Contract Package Manifest"
Cohesion: 0.08
Nodes (24): dependencies, drizzle-orm, drizzle-zod, zod, description, devDependencies, drizzle-kit, tsx (+16 more)

### Community 70 - "model_background_sync cluster"
Cohesion: 0.09
Nodes (22): @pragma, gubsCallbackDispatcher, initBackgroundSync, cancelModelSync, _constraintsFrom, dir, downloader, frequency (+14 more)

### Community 71 - "triage_fsm cluster"
Cohesion: 0.12
Nodes (23): AbandonSession, actions, AddToken, atCapacity, Confirm, engineAvailable, GateDone, GateFailed (+15 more)

### Community 72 - "app_router cluster"
Cohesion: 0.08
Nodes (23): buildGubsRouter, gubsRoutes, initialLocation, looseRoutes, refreshListenable, shellRoutes, state, content/documents_screen.dart (+15 more)

### Community 73 - "conteudo-regras.test cluster"
Cohesion: 0.11
Nodes (16): Permission, Falha, Lido, Operador, Rota, Contexto, Sessao, EDITOR (+8 more)

### Community 74 - "CMS Web API Client"
Cohesion: 0.16
Nodes (19): acionar(), bruto(), buscar(), classificar(), conferir(), criar(), gravar(), Opcoes (+11 more)

### Community 75 - "tsconfig cluster"
Cohesion: 0.08
Nodes (23): compilerOptions, esModuleInterop, jsx, lib, module, moduleResolution, noEmit, noUncheckedIndexedAccess (+15 more)

### Community 76 - "Pack Schema Definitions"
Cohesion: 0.08
Nodes (23): additionalProperties, required, type, additionalProperties, type, definitions, Asset, Card (+15 more)

### Community 77 - "user_database cluster"
Cohesion: 0.09
Nodes (22): allowMeteredDownload, fontScale, id, localeCode, migration, Preferences, primaryKey, readPreferences (+14 more)

### Community 78 - "Locale Store"
Cohesion: 0.10
Nodes (20): AppLocale, code, file, FileLocaleStore, fromCode, _locale, LocaleStore, MemoryLocaleStore (+12 more)

### Community 79 - "triage_engine cluster"
Cohesion: 0.10
Nodes (20): decide, dispose, id, infer, isAvailable, _model, timeout, dispose (+12 more)

### Community 80 - "legal_pages cluster"
Cohesion: 0.09
Nodes (21): b, buildLegalSite, charset, _css, emLista, _head, htmlEscape, i (+13 more)

### Community 81 - "legal cluster"
Cohesion: 0.16
Nodes (17): Tabela legal_document (append-only), client, contentMd, env, { values }, aceite, consentRoutes(), SEM_TERMO (+9 more)

### Community 82 - "Release Identity & Versioning"
Cohesion: 0.12
Nodes (21): Q-A RIPD antes do estudo de impacto, Q-B criterio de promocao para producao, Q-C mitigacao do R2 sem pesquisa (aberta), Q-D testadores do teste fechado da Play sao QA, Q-E titular do registro do software (F-21), PROGRESS.md (pointer to spec/arquitetura.md §5), RNF-11 Operacao do plano de controle, RNF-12 Prazo de correcao de conteudo (+13 more)

### Community 83 - "triage_controller cluster"
Cohesion: 0.13
Nodes (21): GuiaUbsApp, _loadEngine, speechAvailabilityProvider, build, ListenButton, build, CompositionScreen, _CompositionScreenState (+13 more)

### Community 84 - "destination_lock_test cluster"
Cohesion: 0.10
Nodes (20): LockTiming, commands, dest, dir, dispose, events, isolate, lock (+12 more)

### Community 85 - "no_endorsement_test cluster"
Cohesion: 0.10
Nodes (20): atribuiAUnidade, _citaModelo, erros, _ligueSemTelefone, main, mencaoDaLoja, mencaoNeutra, negaEndosso (+12 more)

### Community 86 - "CMS Env & Admin Scripts"
Cohesion: 0.11
Nodes (15): client, env, REPO_ROOT, { values }, client, env, REPO_ROOT, { values } (+7 more)

### Community 87 - "Better Auth Config & Schema"
Cohesion: 0.18
Nodes (16): AuthOptions, createAuth(), MIN_PASSWORD_LENGTH, SESSION_MAX_AGE_SECONDS, hashPassword(), PARAMETROS, verifyPassword(), account (+8 more)

### Community 88 - "Pack Schema PackMeta"
Cohesion: 0.10
Nodes (21): type, type, PackMeta, packVersion, schemaVersion, additionalProperties, properties, required (+13 more)

### Community 89 - "content-schema cluster"
Cohesion: 0.10
Nodes (20): asset, card, cardTranslation, COLOR_TOKENS, document, documentTranslation, flowStep, flowStepTranslation (+12 more)

### Community 90 - "Packer Extract & Worker"
Cohesion: 0.14
Nodes (18): hashConteudoGolden(), SQL_REVISAO_NAO_REVOGADA, Uf, ExtracaoOptions, extrairConteudo(), lerAtestadosDoBanco(), lerGoldenDoBanco(), literal() (+10 more)

### Community 91 - "disk_space cluster"
Cohesion: 0.10
Nodes (19): buf, checkDiskSpace, DiskSpaceVerdict, free, freeDiskBytes, _idxBavail, _idxBlocks, _idxFrsize (+11 more)

### Community 92 - "assistant_lifecycle_test cluster"
Cohesion: 0.11
Nodes (19): LlamaEngine, RuleOnlyEngine, TriageEngine, _UnavailableEngine, _FakeEngine, cancelamentos, carga, carregamentos (+11 more)

### Community 93 - "speaker_test cluster"
Cohesion: 0.11
Nodes (19): awaitSpeakCompletion, _CountingTts, _FakeTts, getLanguages, hangForever, language, languageQueries, languages (+11 more)

### Community 94 - "triage_session_test cluster"
Cohesion: 0.10
Nodes (19): available, build, db, dispose, hangForever, id, infer, inferCalls (+11 more)

### Community 95 - "acoes cluster"
Cohesion: 0.15
Nodes (14): RULE_STATUSES, RELEASE_STATUSES, Ator, ReleaseStatus, Transicao, TRANSICOES, Acao, acaoDe() (+6 more)

### Community 96 - "Pack Schema Icons & Documents"
Cohesion: 0.15
Nodes (20): required, Document, SymptomToken, additionalProperties, required, type, required, required (+12 more)

### Community 97 - "speaker cluster"
Cohesion: 0.12
Nodes (18): _available, _detect, dispose, ensureInitialized, isAvailable, _probe, probeTimeout, SilentSpeaker (+10 more)

### Community 98 - "Sync Schedulers"
Cohesion: 0.11
Nodes (17): backoff, ModelSyncPolicy, modelSyncTaskName, requiresBatteryNotLow, requiresUnmetered, shouldAttemptDownload, true, withMeteredOverride (+9 more)

### Community 99 - "sync_retry_state cluster"
Cohesion: 0.11
Nodes (18): backoffDelay, backoffElapsedAt, circuitClosedAt, circuitCooldown, circuitOpenUntil, clean, delay, failures (+10 more)

### Community 100 - "routing_rule cluster"
Cohesion: 0.11
Nodes (18): defaultOutcomeId, groupNo, id, matchedRuleId, maxSeverity, negated, outcomeId, outcomes (+10 more)

### Community 101 - "Triage Engine Prompt & Decoder"
Cohesion: 0.11
Nodes (17): byNormalized, decodeSuggestion, matched, maxDecodedChars, outcome, window, words, buffer (+9 more)

### Community 102 - "Consumer Widgets & Speech Locale"
Cohesion: 0.12
Nodes (19): buildOriginsProvider, localModelPickerProvider, speakerProvider, speechLocaleProvider, _ServicePicker, _VenuePicker, speakContent, LanguageScreen (+11 more)

### Community 103 - "router_provider cluster"
Cohesion: 0.11
Nodes (17): _outlined, blocking, currentTerms, gubsRedirect, languageGatePath, null, refresh, setupGatePath (+9 more)

### Community 104 - "rule-validation cluster"
Cohesion: 0.16
Nodes (16): Simulacao, agrupar(), assinaturaDoGrupo(), ProblemaDeRegra, RegraProposta, TermoProposto, validarRegra(), CorpoDeErro (+8 more)

### Community 105 - "0000_content cluster"
Cohesion: 0.26
Nodes (18): `asset`, `card`, `card_translation`, `document`, `document_translation`, `flow_step`, `flow_step_translation`, `pack_meta` (+10 more)

### Community 106 - "Pack Schema Rule Terms"
Cohesion: 0.11
Nodes (19): RoutingRuleTerm, maximum, minimum, type, maximum, minimum, type, groupNo (+11 more)

### Community 107 - "gubs_llama cluster"
Cohesion: 0.19
Nodes (14): gubs_llama_ctx, load_prompts(), main(), now_us(), peak_rss_mb(), percentile(), gubs_backend_init_once(), gubs_llama_abi_version() (+6 more)

### Community 108 - "inference_bench cluster"
Cohesion: 0.11
Nodes (17): BenchResult, cases, infer, iterations, latencies, latenciesMicros, loadMillis, max (+9 more)

### Community 109 - "more_screen cluster"
Cohesion: 0.11
Nodes (17): _aboutDescription, _aboutLabel, build, entry, _howToDescription, _howToLabel, icon, id (+9 more)

### Community 110 - "privacy_screen cluster"
Cohesion: 0.12
Nodes (17): body, build, _confirming, createState, enabled, label, _Notice, spoken (+9 more)

### Community 111 - "model_url_check cluster"
Cohesion: 0.11
Nodes (17): config, defines, file, huggingFaceExceptionSha256, huggingFaceExceptionUrl, main, mode, model (+9 more)

### Community 112 - "release_permissions cluster"
Cohesion: 0.11
Nodes (17): _androidNamespace, declared, declaredPermissions, defaultReleaseManifestPath, diffPermissions, document, isClean, isStale (+9 more)

### Community 113 - "client cluster"
Cohesion: 0.22
Nodes (15): preCondicao0009(), createDatabaseClient(), DB_DIR, DEFAULT_DATABASE_URL, MIGRATIONS_DIR, migrationStatements(), normalize(), runMigrations() (+7 more)

### Community 114 - "severity cluster"
Cohesion: 0.12
Nodes (16): degraded, GubsSeverity, levels, matchedRuleId, max, mergeVerdict, min, outcomeId (+8 more)

### Community 115 - "token_tile cluster"
Cohesion: 0.12
Nodes (15): iconForRef, iconForToken, _icons, unknownIcon, build, disabled, justRejected, onTap (+7 more)

### Community 116 - "in_memory_pack cluster"
Cohesion: 0.12
Nodes (14): buildInMemoryPack, db, ddlFiles, dir, goldenCasesFile, repoRoot, _sqlFilesIn, _statementBreak (+6 more)

### Community 117 - "triggers cluster"
Cohesion: 0.26
Nodes (15): ROOT, TARGET, VERSION_COLUMN, appendOnly(), approvedRuleImmutable(), buildTriggerSql(), goldenDeactivationFinal(), goldenNoDeactivateRedFlag() (+7 more)

### Community 118 - "campos cluster"
Cohesion: 0.16
Nodes (14): NomeDeEntidade, DERIVADAS_PELO_SERVIDOR, ENTIDADES_SEM_TELA, Campo, CAMPOS, CAMPOS_DE_TRADUCAO, MapaDeCampos, META (+6 more)

### Community 119 - "2026-10-28-issue-31-escritor-unico-parcial cluster"
Cohesion: 0.12
Nodes (17): DestinationLock (trava O_EXCL + batimento + pid), Nome da trava com ponto (.<destino>.trava) escapa dropUnreferenced, Primeiro plano espera, worker desiste, Corrida no pack-<sha>.db.parcial poe pack legítimo na blacklist (FSM-B B10), ResumableDownloader (toma trava antes do disco, solta apos rename), Lista fechada de 8 permissões do release (PermissionDiff), Registro público de atestados AT-NNNN (seed/golden/atestados.yaml), Portão de revisão clínica golden (avaliarRevisao/avaliarAtestado: ausente|invalida|valida) (+9 more)

### Community 120 - "ic_launcher_monochrome cluster"
Cohesion: 0.14
Nodes (16): Adaptive icon foreground (hdpi): pale map pin with green cross and road/hills on transparent layer, Launcher icon (legacy, hdpi): white map pin with green medical cross over green background, winding road and hills below, Adaptive icon monochrome (hdpi): black pin silhouette with knocked-out (DstOut) cross, road and hills for themed icons, Adaptive icon foreground (mdpi): pale map pin with green cross and road/hills on transparent layer, Launcher icon (legacy, mdpi): white map pin with green medical cross over green background, winding road and hills below, Adaptive icon monochrome (mdpi): black pin silhouette with knocked-out (DstOut) cross, road and hills for themed icons, Adaptive icon foreground (xhdpi): pale map pin with green cross and road/hills on transparent layer, Launcher icon (legacy, xhdpi): white map pin with green medical cross over green background, winding road and hills below (+8 more)

### Community 121 - "telemetry_recorder cluster"
Cohesion: 0.12
Nodes (15): bucketDay, _byDay, clear, _dayOf, days, increment, isEmpty, metrics (+7 more)

### Community 122 - "llama_engine cluster"
Cohesion: 0.12
Nodes (15): contextTokens, dispose, id, infer, isAvailable, maxTokens, model, runner (+7 more)

### Community 123 - "legal_document cluster"
Cohesion: 0.12
Nodes (15): code, documents, gemmaAssetsFor, GemmaDocuments, gemmaNoticeAsset, gemmaNoticeLine, legalAssetsFor, loadGemmaDocuments (+7 more)

### Community 124 - "wcag cluster"
Cohesion: 0.12
Nodes (14): gubsTextScaler, maxTextScale, _referenceFontSize, systemTextScaleFactor, textScaleIsCapped, aaLargeTextOrUi, aaNormalText, channel (+6 more)

### Community 125 - "Telemetry & L10n Tests"
Cohesion: 0.12
Nodes (14): main, map, metrics, names, schema, _schemaMetricNames, _arb, es (+6 more)

### Community 126 - "llama_engine_test cluster"
Cohesion: 0.12
Nodes (15): alive, calls, dispose, disposed, generate, isAlive, lastMaxTokens, lastPrompt (+7 more)

### Community 127 - "db cluster"
Cohesion: 0.24
Nodes (11): APPEND_ONLY_TABLES, PII_COLUMNS, VERSIONED_TABLES, atestado(), TERMO(), APPEND_ONLY_ROWS, freshDatabase(), NOW_MS (+3 more)

### Community 128 - "TS Config"
Cohesion: 0.12
Nodes (15): compilerOptions, esModuleInterop, module, moduleResolution, noEmit, noUncheckedIndexedAccess, skipLibCheck, strict (+7 more)

### Community 129 - "Manifest Schema Properties"
Cohesion: 0.12
Nodes (16): type, minLength, type, exclusiveMinimum, maximum, type, properties, assets (+8 more)

### Community 130 - "Pack Schema Routing Rules"
Cohesion: 0.12
Nodes (16): RoutingRule, type, maximum, minimum, type, clinicalSource, outcomeId, priority (+8 more)

### Community 131 - "Contract TypeScript Config"
Cohesion: 0.12
Nodes (15): compilerOptions, esModuleInterop, module, moduleResolution, noEmit, noUncheckedIndexedAccess, skipLibCheck, strict (+7 more)

### Community 132 - "models-policy cluster"
Cohesion: 0.23
Nodes (14): ADR-0004, canonico(), expandirPrefixos(), lerPolitica(), main(), mergeModelsPolicy(), missingPermissions(), modelsStatement() (+6 more)

### Community 133 - "legal_text cluster"
Cohesion: 0.15
Nodes (14): asset, blocks, flushParagraph, kind, LegalBlock, LegalBlockKind, LegalDocument, paragraph (+6 more)

### Community 134 - "manifest_verifier cluster"
Cohesion: 0.15
Nodes (14): _decodeHex, detail, keys, manifest, ManifestAccepted, ManifestOutcome, ManifestRejected, ManifestRejection (+6 more)

### Community 135 - "pack_sync_scheduler_test cluster"
Cohesion: 0.14
Nodes (13): _FixedRandom, main, nextBool, nextDouble, nextInt, _value, appId, main (+5 more)

### Community 136 - "Manifest Schema Artifact Refs"
Cohesion: 0.15
Nodes (15): exclusiveMinimum, maximum, type, properties, properties, bytes, ref, sha256 (+7 more)

### Community 137 - "Pack Schema Venue Flow Steps"
Cohesion: 0.15
Nodes (15): FlowStep, additionalProperties, properties, type, enum, stepOrder, venueId, maximum (+7 more)

### Community 138 - "Packer TypeScript Config"
Cohesion: 0.13
Nodes (14): compilerOptions, esModuleInterop, module, moduleResolution, noEmit, noUncheckedIndexedAccess, skipLibCheck, strict (+6 more)

### Community 139 - "pack_background_sync cluster"
Cohesion: 0.14
Nodes (13): app_build.dart, cancelPackSync, _constraintsFrom, packManifestUri, packManifestUrl, policy, runPackSyncTask, schedulePackSync (+5 more)

### Community 140 - "Triage & Sync FSM Tests"
Cohesion: 0.14
Nodes (12): TriageTransition, _allEvents, main, result, _take, _allEvents, main, result (+4 more)

### Community 141 - "golden-import.test cluster"
Cohesion: 0.15
Nodes (8): AGORA, ATESTADOS_CMS, contagem(), importar(), q(), REG, REV1, REV2

### Community 142 - "CMS Roles & Permissions"
Cohesion: 0.27
Nodes (9): client, env, { values }, can(), isAdminRole(), PERMISSIONS, ROLE_PERMISSIONS, ADMIN_ROLES (+1 more)

### Community 143 - "golden-routes.test cluster"
Cohesion: 0.23
Nodes (10): ATESTADO, ATESTADO_2, CASO, contar(), desativar(), linha(), post(), registrar() (+2 more)

### Community 144 - "Pack Schema Routing Outcomes"
Cohesion: 0.15
Nodes (13): type, RoutingOutcome, cardId, severityLevel, additionalProperties, properties, required, type (+5 more)

### Community 145 - "app_build cluster"
Cohesion: 0.17
Nodes (10): AppBuildProbe, appBuildSatisfies, escreve, prefixo, readAppBuild, main, package:flutter/foundation.dart, package:guia_ubs/sync/app_build.dart (+2 more)

### Community 146 - "legal_pages_test cluster"
Cohesion: 0.17
Nodes (11): ManifestFormatException, LlamaShimException, main, out, parágrafo, LegalPagesException, Exception, Linha um do (+3 more)

### Community 147 - "golden cluster"
Cohesion: 0.26
Nodes (10): comandosDeDesativacao(), comMotivo, goldenRoutes(), motivoValido(), motivoComDadoPessoal(), novaRevisao, novoCaso, semAcento() (+2 more)

### Community 148 - "Manifest Schema Pack Items"
Cohesion: 0.20
Nodes (12): items, additionalProperties, required, type, bytes, ref, sha256, additionalProperties (+4 more)

### Community 149 - "gubs_theme cluster"
Cohesion: 0.18
Nodes (10): base, buildGubsTheme, copyWith, gubsDarkTheme, gubsLightTheme, minimumTarget, scheme, gubs_colors.dart (+2 more)

### Community 150 - "check_release_permissions cluster"
Cohesion: 0.18
Nodes (10): 0, declared, diff, main, merged, path, runCheck, source (+2 more)

### Community 151 - "Pack Schema Asset Fields"
Cohesion: 0.18
Nodes (11): properties, maximum, minimum, type, type, bytes, path, ref (+3 more)

### Community 152 - "Pack Schema Asset Kinds"
Cohesion: 0.18
Nodes (11): enum, audio, body_part, document, icon, image, info, modifier (+3 more)

### Community 153 - "Telemetry Schema Cohort Fields"
Cohesion: 0.18
Nodes (11): minLength, type, properties, minLength, type, maximum, minimum, type (+3 more)

### Community 154 - "Telemetry Schema Metric Keys"
Cohesion: 0.18
Nodes (11): enum, crash_total, inference_ms_p50, inference_ms_p95, session_total, sync_failure_total, sync_success_total, triage_completed_total (+3 more)

### Community 155 - "endpoint_config cluster"
Cohesion: 0.20
Nodes (9): b, _debugBuild, false, h, ip, _isLocalAddress, isLocalOrReservedHost, isUsableEndpoint (+1 more)

### Community 156 - "assistant_lifecycle cluster"
Cohesion: 0.20
Nodes (9): AssistantLifecycle, _load, onAllowed, _start, _starting, _stop, dart:async, Future (+1 more)

### Community 157 - "manifest_signing cluster"
Cohesion: 0.20
Nodes (9): generate, _keyPair, manifestTemplate, publicKeyHex, sign, TestSigner, package:cryptography/cryptography.dart, package:guia_ubs/sync/pack_manifest.dart (+1 more)

### Community 158 - "release_permissions_test cluster"
Cohesion: 0.20
Nodes (9): _herdadas, _herdadasXml, _listaXml, main, manifest, _toolsNs, usesPermission, ../../tool/check_release_permissions.dart (+1 more)

### Community 159 - "schema-conformance.test cluster"
Cohesion: 0.20
Nodes (7): AUTHORING_ONLY_COLUMNS, AUTHORING_TABLES_WITHOUT_PACK_COUNTERPART, PACK_TABLES_WITHOUT_AUTHORING_COUNTERPART, authoringTables, ColumnShape, packTables, contentSchema

### Community 160 - "publishing cluster"
Cohesion: 0.22
Nodes (9): approval, APPROVAL_DECISIONS, emLista(), goldenAttestation, goldenCase, goldenCaseReview, goldenCaseReviewRevocation, goldenRun (+1 more)

### Community 161 - "Manifest Schema Signature Fields"
Cohesion: 0.20
Nodes (10): const, type, minLength, type, alg, keyId, value, properties (+2 more)

### Community 162 - "Pack Schema Service Documents"
Cohesion: 0.20
Nodes (10): ServiceDocument, type, documentId, required, maximum, minimum, type, additionalProperties (+2 more)

### Community 163 - "app_paths cluster"
Cohesion: 0.22
Nodes (8): appSupportDirectory, dir, modelsDirectory, packsDirectory, _subdirectory, support, package:path_provider/path_provider.dart, return

### Community 164 - "UI Metrics Constants"
Cohesion: 0.22
Nodes (8): localeSwitchBudget, maxElementsPerScreen, maxNavigationDepth, minTouchTarget, radiusButton, radiusCard, sessionIdleTimeout, spacing

### Community 165 - "Manifest Schema Required Fields"
Cohesion: 0.22
Nodes (9): municipality, packVersion, schemaVersion, required, assets, minAppBuild, pack, publishedAt (+1 more)

### Community 166 - "imagem-docker.test cluster"
Cohesion: 0.28
Nodes (6): df, Estagio, estagios(), fontesCopiadas(), RAIZ, ultimoEstagio()

### Community 167 - "sqlite_native cluster"
Cohesion: 0.25
Nodes (7): _configured, configureSqliteForHost, failures, _openFirstAvailable, sqliteCandidates, dart:ffi, package:sqlite3/open.dart

### Community 168 - "red_flag_gate cluster"
Cohesion: 0.25
Nodes (7): evaluate, fallback, false, groups, isRedFlag, null, ruleMatches

### Community 169 - "gen_launcher_icon cluster"
Cohesion: 0.29
Nodes (7): CLARO, DENSIDADES, gerar_densidade(), RES, gen_launcher_icon.sh script, SVG, VERDE

### Community 170 - "Telemetry Schema Bucket Fields"
Cohesion: 0.25
Nodes (8): pattern, type, maximum, minimum, type, properties, bucketDay, kCount

### Community 171 - "design cluster"
Cohesion: 0.29
Nodes (8): Prototipo interativo Guia UBS, Telas iconograficas: Onde doi, O que sente, Onde ir, O que levar, Alternancia pt/es via data-i18n, Cartoes de resultado: emergencia, UBS hoje, cuidar em casa, Lilas = procedencia/automacao (nunca em conteudo clinico), Selo de procedencia - tela de resultado, RF-15 Selo de procedencia no resultado, RNF-06 Acessibilidade (64 dp, max 8 elementos, cor fixa)

### Community 172 - "Manifest Schema Signature"
Cohesion: 0.29
Nodes (7): signature, additionalProperties, required, type, alg, keyId, value

### Community 173 - "Telemetry Schema Root"
Cohesion: 0.29
Nodes (6): additionalProperties, description, $id, $schema, title, type

### Community 174 - "Telemetry Schema Metrics"
Cohesion: 0.29
Nodes (7): minimum, type, additionalProperties, propertyNames, type, metrics, type

### Community 175 - "Telemetry Schema Cohort"
Cohesion: 0.29
Nodes (7): additionalProperties, required, type, municipality, packVersion, cohort, appVersion

### Community 176 - "publish-model.test cluster"
Cohesion: 0.29
Nodes (3): POLITICA_DOS_PACKS, RAIZ, SCRIPT

### Community 177 - "SLM Model Catalog"
Cohesion: 0.33
Nodes (5): activeModel, gemma3_1bQ4, modelUrl, ModelArtifact, model_downloader.dart

### Community 178 - "gen_about_logos cluster"
Cohesion: 0.33
Nodes (5): ALTURA, DESTINO, LOGOS, ORIGEM, gen_about_logos.sh script

### Community 179 - "Manifest Schema Root"
Cohesion: 0.33
Nodes (5): additionalProperties, $id, $schema, title, type

### Community 180 - "check-model-endpoint cluster"
Cohesion: 0.47
Nodes (3): nok(), ok(), check-model-endpoint.sh script

### Community 181 - "publish-model cluster"
Cohesion: 0.60
Nodes (5): env_get(), fail(), mc_run(), rollback(), publish-model.sh script

### Community 182 - "generate-placeholders cluster"
Cohesion: 0.33
Nodes (3): rows, SEED_DIR, sql

### Community 183 - "CMS Governance Tables"
Cohesion: 0.40
Nodes (4): auditEntry, consentRecord, LEGAL_DOC_TYPES, legalDocument

### Community 184 - "Telemetry Schema Required Fields"
Cohesion: 0.40
Nodes (5): required, bucketDay, cohort, kCount, metrics

### Community 185 - "SLM Benchmark & ADR-003"
Cohesion: 0.50
Nodes (4): Bench SLM em aparelho de entrada 4 GB (A53/A55), fallback_rate (iteracoes que estouram 5 s), RNF-03 Footprint <= 1,2 GB, ADR-003 download do modelo SLM

### Community 186 - "brainstorm cluster"
Cohesion: 0.50
Nodes (5): Guia UBS Brainstorm, M8 Estudo de Impacto, Marcos de Entrega M1-M8, Definicao do MVP (v1.0), Usuarios-alvo (rurais, imigrantes, baixo letramento)

### Community 187 - "about_logo_prism cluster"
Cohesion: 0.50
Nodes (4): PRISM Sistemas Embarcados logo (teal circuit-tree mark + 'prism' wordmark), About screen, Telessaude UFRR logo (green node-network map of Roraima, TELESSAUDE / UFRR), About screen, PRISM logo source SVG (Inkscape), Telessaude UFRR logo source SVG (traced)

### Community 188 - "metric_key cluster"
Cohesion: 0.50
Nodes (3): kAnonymityMin, MetricKey, wireName

### Community 189 - "Manifest Schema Min App Build"
Cohesion: 0.50
Nodes (4): maximum, minimum, type, minAppBuild

### Community 192 - "README cluster"
Cohesion: 0.67
Nodes (3): Fixtures do sync assinadas pelo packer real, Rotacao de chave sem release (k1/k2, keyId), Chaves de assinatura de pacotes

## Knowledge Gaps
- **2278 isolated node(s):** `TermoProposto`, `CodigoDeProblema`, `Regra`, `Termo`, `MapaDeCampos` (+2273 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **14 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `ADR-009 Release APK / versionCode / applicationId` connect `release_version cluster` to `Institutional Realignment & ADR-005`, `Release Identity & Versioning`?**
  _High betweenness centrality (0.275) - this node is a cross-community bridge._
- **Why does `ADR-005 Enquadramento institucional` connect `Institutional Realignment & ADR-005` to `release_version cluster`, `Spec Architecture & Phases`, `Release Identity & Versioning`, `SLM Benchmark & ADR-003`, `brainstorm cluster`?**
  _High betweenness centrality (0.134) - this node is a cross-community bridge._
- **Why does `Minimum Viable Tech Stack` connect `Release Identity & Versioning` to `Institutional Realignment & ADR-005`, `SLM Benchmark & ADR-003`, `Spec Architecture & Phases`, `release_version cluster`?**
  _High betweenness centrality (0.024) - this node is a cross-community bridge._
- **What connects `TermoProposto`, `CodigoDeProblema`, `Regra` to the rest of the system?**
  _2278 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `App UI Screen Tests` be split into smaller, more focused modules?**
  _Cohesion score 0.03523035230352303 - nodes in this community are weakly interconnected._
- **Should `UI Contrast & Provenance Tests` be split into smaller, more focused modules?**
  _Cohesion score 0.03701923076923077 - nodes in this community are weakly interconnected._
- **Should `CMS Test Support & Approval` be split into smaller, more focused modules?**
  _Cohesion score 0.10909090909090909 - nodes in this community are weakly interconnected._