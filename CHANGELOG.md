# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.16.0, 2026-12-22

- Changed `ServiceTogglesConfig.SpanUserDefinedMetricPythonEnabled` and `ServiceTogglesConfig.TraceThreadPythonEvaluatorEnabled` from `bool` to `*bool`. Both are now optional and omitted from JSON when nil. Callers that read or set them must change their code.
- Added `OpikConnectEnabled` and `OptimizationStudioRunsEnabled` (`bool`) to `ServiceTogglesConfig`.

## v0.15.1, 2026-12-19

- Updated the doc comments on `CustomModelPriceResolution.UnitLines`, `CustomModelPriceUnitLine` and `CustomModelPriceUnitLine.Amount`. A custom rate now "billed" an amount, not "added" it. A rate on a built-in token slice (`audio_input_tokens`, `audio_output_tokens`, `reasoning_tokens`) bills tokens the input or output already count, so its cost is part of the token cost. Every other rate bills on top of it. No code or signature changes.

## v0.15.0, 2026-12-18

- Added evaluation starter methods on `Client` and `ClientWithResponses`: `GetEvaluationStarters` (`GET /v1/private/evaluation-starters`), `StartEvaluationStarterBuild` and `StartEvaluationStarterBuildWithBody` (`POST /v1/private/evaluation-starters/builds`), `GetEvaluationStarterBuild` (`GET /v1/private/evaluation-starters/builds/{id}`), `CreateFromEvaluationStarterProposal` and `CreateFromEvaluationStarterProposalWithBody` (`POST /v1/private/evaluation-starters/proposals`), `DismissEvaluationStarters` (`PUT .../dismissal`) and `UndoEvaluationStartersDismissal` (`DELETE .../dismissal`). Each has a `WithResponse` form.
- Added `ReportEvaluationStarterBuild`, `ReportEvaluationStarterBuildWithBody` and their `WithResponse` forms. They call `POST /v1/internal/evaluation-starters/builds/{id}/report`.
- Added the matching request and response types, `New...Request` builders and `Parse...Response` functions, for example `GetEvaluationStartersParams`, `StartEvaluationStarterBuildJSONRequestBody`, `GetEvaluationStarterBuildResponse` and `ParseGetEvaluationStartersResponse`.
- Added the model types `EvaluationStarterOffer`, `EvaluationStarterOption`, `EvaluationStarterBuild`, `EvaluationStarterBuildRequest`, `EvaluationStarterBuildReport`, `EvaluationStarterProposal`, `EvaluationStarterCase` and `EvaluationStarterCheck`, with their enums and constants such as `EvaluationStarterOfferStateStarters` and `EvaluationStarterBuildStatusReady`.
- Added `EvaluationStartersEnabled` to `ServiceTogglesConfig`.
- Added `StripAttachments` (`*bool`, key `strip_attachments`) to `SpanSearchStreamRequestPublic`.
- Added `Type` (`*CustomModelPriceMatchType`) to `CustomModelPriceMatch`, with the constants `CustomModelPriceMatchTypeAlias`, `CustomModelPriceMatchTypeCustom`, `CustomModelPriceMatchTypeDefault` and `CustomModelPriceMatchTypeOverride`.
- Breaking for mocks: the new methods are also on `ClientInterface` and `ClientWithResponsesInterface`. Code that implements either interface itself must add them.

## v0.14.1, 2026-12-16

- Added `ProblemCodeFarFromSaved` (`far_from_saved`) to the `ProblemCode` values. `ProblemCode.Valid` accepts it.
- Added `CostVersion` and `RowProviders` fields to `CustomModelPriceResolution`. `CostVersion` is the `total_estimated_cost_version` a span priced this way gets. `RowProviders` lists the providers of the organization's rows for a model that has no provider and no price.
- Added `ListVersion` to `CustomModelPriceResolveRequest`. It prices a span with the organization's rows as they were at that list version.
- Added `JSON429` and `GetJSON429` to `TestWebhookResponse`. `ParseTestWebhookResponse` now decodes a 429 JSON body into it.

## v0.14.0, 2026-12-15

- Added `SaveDashboardQuery`, `SaveDashboardQueryWithBody` and their `WithResponse` forms. They call `POST /v1/private/dashboard-saved-queries` to save a chart query. Added `SaveDashboardQueryJSONRequestBody`, `SaveDashboardQueryResponse`, `SaveDashboardQueryResponse201Headers`, `NewSaveDashboardQueryRequest`, `NewSaveDashboardQueryRequestWithBody` and `ParseSaveDashboardQueryResponse`.
- Added `GetDashboardQuery` and `GetDashboardQueryWithResponse`. They call `GET /v1/private/dashboard-saved-queries/{id}`. Added `GetDashboardQueryResponse`, `NewGetDashboardQueryRequest` and `ParseGetDashboardQueryResponse`.
- Added `ResolveModelPrices`, `ResolveModelPricesWithBody` and their `WithResponse` forms. They call `POST /v1/private/model-prices/resolve/batch`. Added `ResolveModelPricesJSONRequestBody`, `ResolveModelPricesResponse`, `CustomModelPriceResolveBatch`, `CustomModelPriceResolutions`, `NewResolveModelPricesRequest`, `NewResolveModelPricesRequestWithBody` and `ParseResolveModelPricesResponse`.
- Added custom price fields: `CustomModelPriceField`, `CustomModelPriceFieldChange`, `CustomModelPriceRate`, `CustomModelPriceUnitLine`, and the enums `CustomModelPriceFieldCategory` and `CustomModelPriceFieldUnit` with their constants.
- Added `Fields`, `BuiltInFields` and `CustomRatesEnabled` to `CustomModelPriceCatalog` and `CustomModelPriceList`. Added `Fields` to `CustomModelPriceReplace`, `FieldsCreated`, `FieldsUpdated` and `FieldsDeleted` to `CustomModelPriceReplaceResult`, `CustomRates` to `CustomModelPriceRow` and `UnitLines` to `CustomModelPriceResolution`.
- Added `Entity`, `BeforeField` and `AfterField` to `CustomModelPriceHistoryEntry`, with `CustomModelPriceHistoryEntryEntity` (`Field`, `Price`).
- Added 17 `ProblemCode` constants for field and rate validation, for example `ProblemCodeCustomRatesDisabled`, `ProblemCodeDuplicateField`, `ProblemCodeRateNeverBills` and `ProblemCodeUnknownUnit`.
- Added `CustomRatesEnabled` and `CustomRatesOrganizations` to `ServiceTogglesConfig`.
- Added `JSON400`, `JSON429`, `JSON503` and their getters to `CreateDashboardSavedQueryResponse`.
- Breaking for mocks: the new methods are also on `ClientInterface` and `ClientWithResponsesInterface`. Code that implements either interface itself must add them.

## v0.13.0, 2026-12-11

- Added `FindModelPriceCatalog` and `FindModelPriceCatalogWithResponse`. They call `GET /v1/private/model-prices/catalog` to list the models the organization can price with. Added `FindModelPriceCatalogResponse`, `NewFindModelPriceCatalogRequest` and `ParseFindModelPriceCatalogResponse`.
- Added `CustomModelPriceCatalog` (`Entries`, `Version`), `CustomModelPriceCatalogEntry`, `CustomModelPriceRates` and `CustomModelPriceRowRef` for the catalog response. Added `CustomModelPriceCatalogEntryType` with the constants `CustomModelPriceCatalogEntryTypeAlias`, `CustomModelPriceCatalogEntryTypeCustom`, `CustomModelPriceCatalogEntryTypeDefault` and `CustomModelPriceCatalogEntryTypeOverride`.
- Added `FindPinnedInsightsViews` and `FindPinnedInsightsViewsWithResponse`. They call `GET /v1/private/insights-views/pinned`. Added `FindPinnedInsightsViewsParams` (`ProjectId`, `InsightsViewIds`), `FindPinnedInsightsViewsResponse`, `PinnedInsightsView`, `PinnedInsightsViews`, `NewFindPinnedInsightsViewsRequest` and `ParseFindPinnedInsightsViewsResponse`.
- Breaking for mocks: the new methods are also on `ClientInterface` and `ClientWithResponsesInterface`. Code that implements either interface itself must add them.
- Raised the `go` directive in `go.mod` to 1.26.12. Go 1.26.12 fixes three standard library `net/http` vulnerabilities, including GO-2026-7049, that `govulncheck` reported. The development image `Dockerfile.dev` and the setup guide use the same version.

## v0.12.1, 2026-12-10

- Added `DashboardIds` (`*string`, query key `dashboard_ids`) to `FindDashboardsParams`. `FindDashboards` sends it when set.
- Added `InsightsViewIds` (`*string`, query key `insights_view_ids`) to `FindInsightsViewsParams`. `FindInsightsViews` sends it when set.
- Added `JSON400` (`*ErrorMessagePublic`) and `GetJSON400` to `FindDashboardsResponse` and `FindInsightsViewsResponse`. Their parse functions now decode a 400 JSON response into it.
- Marked the `Type` field and the `DashboardPublicType`, `DashboardWriteType` and `DashboardUpdatePublicType` types as deprecated on `DashboardPublic`, `DashboardWrite` and `DashboardUpdatePublic`. Upstream says dashboard type will be removed and dashboards will accept any widget type. Nothing is removed yet.
- Updated the `File` doc comment on `CreateGuardrailModelMultipartBody`: the default row limit is now 20 to 5,000, not 20 to 50,000.

## v0.12.0, 2026-12-09

- Breaking: `ServiceTogglesConfig.GuardrailsTrainingEnabled` is removed. It is replaced by `GuardrailsFineTuningEnabled`, with JSON key `guardrailsFineTuningEnabled`. Callers must rename the field.
- Added `DeleteGuardrailModels`, `DeleteGuardrailModelsWithBody` and their `WithResponse` forms. They call `POST /v1/private/guardrails/models/delete` to delete several guardrail models and their runs by id. Added `DeleteGuardrailModelsJSONRequestBody`, `DeleteGuardrailModelsResponse`, `NewDeleteGuardrailModelsRequest`, `NewDeleteGuardrailModelsRequestWithBody` and `ParseDeleteGuardrailModelsResponse`.
- Added `DeleteGuardrailPolicies`, `DeleteGuardrailPoliciesWithBody` and their `WithResponse` forms. They call `POST /v1/private/guardrails/policies/delete` to delete several guardrail policies and their rules by id. Added `DeleteGuardrailPoliciesJSONRequestBody`, `DeleteGuardrailPoliciesResponse`, `NewDeleteGuardrailPoliciesRequest`, `NewDeleteGuardrailPoliciesRequestWithBody` and `ParseDeleteGuardrailPoliciesResponse`.
- Added `DownloadGuardrailTrainingRunDataset` and `DownloadGuardrailTrainingRunDatasetWithResponse`. They call `GET /v1/private/guardrails/models/{id}/runs/{runId}/dataset` to download the training rows as JSON Lines. Added `DownloadGuardrailTrainingRunDatasetResponse`, `NewDownloadGuardrailTrainingRunDatasetRequest` and `ParseDownloadGuardrailTrainingRunDatasetResponse`.
- Added `Metadata` (`*JsonNode`) to `GuardrailTrainingRun`.
- Breaking for mocks: the new methods are also on `ClientInterface` and `ClientWithResponsesInterface`. Code that implements either interface itself must add them.

## v0.11.1, 2026-12-05

- Updated the doc comments on `GuardrailsValidationRequest.Validations` and `ValidationDescriptor`. They now say a custom classifier counts as one question toward the 64 question limit, like prompt injection. No code or signature changes.

## v0.11.0, 2026-12-04

- Added `FindModelPrices` and `FindModelPricesWithResponse`. They call `GET /v1/private/model-prices` to list custom model prices. Added `FindModelPricesResponse`, `CustomModelPriceList`, `NewFindModelPricesRequest` and `ParseFindModelPricesResponse`.
- Added `ReplaceModelPrices`, `ReplaceModelPricesWithBody` and their `WithResponse` forms. They call `PUT /v1/private/model-prices`. `ReplaceModelPricesParams` has a `DryRun` field. Added `CustomModelPriceReplace`, `CustomModelPriceReplaceResult`, `CustomModelPriceProblems`, `Problem`, `ReplaceModelPricesJSONRequestBody`, `ReplaceModelPricesResponse` and the matching `New` and `Parse` helpers.
- Added `ProblemCode` and its constants, such as `ProblemCodeNoPrice` and `ProblemCodeDuplicateRow`, for validation problems in a price replacement.
- Added `FindModelPriceHistory` and `FindModelPriceHistoryWithResponse`. They call `GET /v1/private/model-prices/history`. Added `FindModelPriceHistoryParams` with `Page` and `Size`, `CustomModelPriceHistoryPage`, `CustomModelPriceHistoryEntry`, `CustomModelPriceHistoryEntryAction` and `CustomModelPriceChange`.
- Added `ResolveModelPrice`, `ResolveModelPriceWithBody` and their `WithResponse` forms. They call `POST /v1/private/model-prices/resolve`. Added `CustomModelPriceResolveRequest`, `CustomModelPriceResolution`, `CustomModelPriceResolutionCostSource`, `CustomModelPriceLine`, `CustomModelPriceLineSource`, `CustomModelPriceMatch` and `ResolveModelPriceJSONRequestBody`.
- Added `CustomModelPriceRow`, `CustomModelPriceRowKind` (`alias` or `fixed`) and `CustomModelPriceAliasOf`.
- Breaking for mocks: the new methods are also on `ClientInterface` and `ClientWithResponsesInterface`. Code that implements either interface itself must add them.
- Some generated code moved between files, with no other exported changes.

## v0.10.0, 2026-12-03

- Breaking: `Description` is now a `*string` instead of a `string` on `GuardrailModel`, `GuardrailModelUpdate`, `CreateGuardrailModelMultipartBody` and `CreateGuardrailModelMultipartRequestBody`. It is optional, and callers must pass and read a pointer.
- Added `GuardrailModelConfig` with `Prompt` and `Version` fields. It holds the yes/no prompt a guardrail model judges text with.
- Added `Config` to `GuardrailModel`, `GuardrailModelUpdate`, `CreateGuardrailModelMultipartBody` and `CreateGuardrailModelMultipartRequestBody`. It is required on create. On update, `Config` replaces the current config whole and applies from the next check with no retrain. A blank `Description` on update removes the note.
- Added `Input` and `Version` to `DashboardWidgetQueryRequest`, to run the saved query of a view widget input at a pinned view version.
- Updated doc comments on `UpdateGuardrailModelWithResponse` and `RunInsightsViewWidgetQueryWithResponse`. Some generated code moved between files, with no other exported changes.

## v0.9.0, 2026-12-01

- Added `GetOnlineScoringStatuses` and `GetOnlineScoringStatusesWithResponse` to `Client` and `ClientWithResponses`. They call `GET /v1/private/automations/evaluators/traces/{trace_id}/scoring-statuses` to show why rules have not scored a trace. Added `GetOnlineScoringStatusesResponse`, `OnlineScoringStatus`, `OnlineScoringStatusList`, `OnlineScoringStatusState`, `OnlineScoringStatusReason`, `NewGetOnlineScoringStatusesRequest` and `ParseGetOnlineScoringStatusesResponse`.
- Added `GetOpenRouterRegion` and `GetOpenRouterRegionWithResponse`. They call `GET /v1/private/llm-provider-key/openrouter/region`. Added `OpenRouterRegionResponse`, `OpenRouterRegionResponseRegion`, `GetOpenRouterRegionResponse`, `NewGetOpenRouterRegionRequest` and `ParseGetOpenRouterRegionResponse`.
- Added `UnavailableDecisionModel` and its `UnavailableDecisionModelRegion` enum, and the `TraceId` field on `GetEvaluatorLogsByIdParams`.
- Breaking: annotation queue automations now use filters. Added `FilterGroups` to `AnnotationQueueAutomation`, `AnnotationQueueAutomationPublic` and `AnnotationQueueAutomationWrite`, with the new types `AutomationFilter`, `AutomationFilterPublic`, `AutomationFilterWrite` and their operator enums.
- Breaking: removed the `Conditions` field from the three `AnnotationQueueAutomation` types. Removed `ConditionGroup`, `Conditions`, `ScoreCondition` and their `Public` and `Write` variants, including the `ScoreConditionOperator` enums.
- Breaking for mocks: the new methods are also on `ClientInterface` and `ClientWithResponsesInterface`. Code that implements either interface itself must add them.
- Rewrote `TestEqualityOperator` to use `SpanFilterPublic`, because `ScoreCondition` no longer exists. It still checks that a bare `=` operator decodes as a string.

## v0.8.1, 2026-11-30

- Added `ResetWorkspaceTopics` and `ResetWorkspaceTopicsWithResponse` to `Client` and `ClientWithResponses`. They call `POST /v1/internal/topics/reset` to forget the topic lists of every project in a workspace. A project with a run in flight keeps its list and is listed in the answer.
- Added `ResetWorkspaceTopicsParams` (required `WorkspaceId`), `ResetWorkspaceTopicsResponse`, `NewResetWorkspaceTopicsRequest` and `ParseResetWorkspaceTopicsResponse`.
- Migration: `ResetWorkspaceTopics` is also on `ClientInterface`, and `ResetWorkspaceTopicsWithResponse` is on `ClientWithResponsesInterface`. Code that implements either interface itself, for example a mock, must add them.
- Some generated code moved between `client_001.gen.go` to `client_005.gen.go`. No other exported names changed.

## v0.8.0, 2026-11-27

- Added `RunProjectTopicsNight` and `RunProjectTopicsNightWithResponse` to `Client` and `ClientWithResponses`. They call `POST /v1/internal/topics/projects/{projectId}/night` to queue a project's nightly topics update now and return its run id.
- Added `RunProjectTopicsNightParams`, `RunProjectTopicsNightResponse`, `NewRunProjectTopicsNightRequest` and `ParseRunProjectTopicsNightResponse`.
- Migration: `RunProjectTopicsNight` is also on `ClientInterface`, and `RunProjectTopicsNightWithResponse` is on `ClientWithResponsesInterface`. Code that implements either interface itself, for example a mock, must add them.
- Generated code moved between `client_001.gen.go` to `client_005.gen.go`, with a new `client_005.gen.go`. No other exported names changed.

## v0.7.2, 2026-11-26

- Added `RunAnalyticsQuery` and `RunAnalyticsQueryWithBody` to `Client` and `ClientWithResponses`, with `RunAnalyticsQueryWithResponse` and `RunAnalyticsQueryWithBodyWithResponse`. They call `POST /v1/private/analytics-queries` to run read-only analytics SQL scoped to the workspace. Added `RunAnalyticsQueryJSONRequestBody`, `RunAnalyticsQueryResponse`, `NewRunAnalyticsQueryRequest`, `NewRunAnalyticsQueryRequestWithBody` and `ParseRunAnalyticsQueryResponse`.
- Added `RunProjectTopics` and `ResetProjectTopics`, with their `WithResponse` methods, to run a project's topic discovery now or forget its topic list. Added `RunProjectTopicsParams`, `ResetProjectTopicsParams`, `RunProjectTopicsResponse`, `ResetProjectTopicsResponse`, the `New...Request` builders and the `Parse...Response` functions.
- Migration: the new methods are also on `ClientInterface` and `ClientWithResponsesInterface`. Code that implements either interface itself, for example a mock, must add them.

## v0.7.1, 2026-11-25

- Added guardrail model methods `FindGuardrailModels`, `CreateGuardrailModelWithBody`, `GetGuardrailModelById`, `UpdateGuardrailModel`, `UpdateGuardrailModelWithBody`, `DeleteGuardrailModel` and `RetrainGuardrailModelWithBody` to `Client` and `ClientWithResponses`, with the matching `...WithResponse` methods, `New...Request` builders and `Parse...Response` functions.
- Added guardrail training run methods `FindGuardrailTrainingRuns`, `GetGuardrailTrainingRunById` and `CancelGuardrailTrainingRun`, with their `WithResponse` methods, request builders and parsers.
- Added `GetProjectTopics`, `GetProjectTopicsWithResponse`, `GetProjectTopicsParams`, `ProjectTopics`, `TopicStats`, `OtherStats` and `DayCount`, plus the status enum `ProjectTopicsStatus` (`collecting`, `disabled`, `ready`, `too_large`).
- Added the types `GuardrailModel`, `GuardrailModelPage`, `GuardrailModelUpdate`, `GuardrailTrainingRun`, `GuardrailTrainingRunPage`, `Attempt`, and the enums `GuardrailTrainingRunStatus`, `AttemptStatus` and `FindGuardrailModelsParamsLatestRunStatus`.
- Added the optional fields `GuardrailsTrainingEnabled` and `TopicsEnabled` to `ServiceTogglesConfig`, and `DatasetItemData` to `ExperimentItem` and `ExperimentItemCompare`.
- Migration: the new methods are also on `ClientInterface` and `ClientWithResponsesInterface`. Code that implements either interface itself, for example a mock, must add them.

## v0.7.0, 2026-11-24

- Added view endpoints to `ClientInterface`, `Client`, `ClientWithResponsesInterface` and `ClientWithResponses`: `CreateView`, `GetViewById`, `UpdateView`, `DeleteView`, `GetViewVersions`, `GetViewVersion`, `CreateViewVersion`, `DeleteViewVersion` and `SetViewCurrentVersion`, each with a `WithBody` variant where it takes a body and a `WithResponse` form. Matching `New...Request` builders and `Parse...Response` functions are included.
- Added the view types `View`, `ViewCreate`, `ViewUpdate`, `ViewInput`, `ViewCurrentVersion`, `ViewVersion`, `ViewVersionCreate`, `ViewVersionSummary` and `ViewVersionPage`, with their enum types and constants. Added `GetViewVersionsParams` for the version list query.
- Added `StreamDatasetExperimentItems`, `StreamDatasetExperimentItemsWithBody` and their `WithResponse` forms. They call `POST /v1/private/datasets/items/experiments/items/stream`. Added `DatasetExperimentItemStreamRequest`, `StreamDatasetExperimentItemsJSONRequestBody`, `StreamDatasetExperimentItemsResponse`, `NewStreamDatasetExperimentItemsRequest` and `ParseStreamDatasetExperimentItemsResponse`.
- Added the field `ModelPricesEnabled` (`bool`) to `ServiceTogglesConfig`.
- Removed the field `DatasetVersion` (`*string`) from `FindDatasetItemsWithExperimentItemsParams`. The `dataset_version` query parameter is gone from the upstream spec. `DatasetVersions` replaces it in the new stream request. Code that sets the field must drop it.
- Added methods to the `ClientInterface` and `ClientWithResponsesInterface` interfaces. Custom implementations or mocks of these interfaces must add them.
- Migration: delete uses of `FindDatasetItemsWithExperimentItemsParams.DatasetVersion` and implement the new interface methods in any custom client or mock.

## v0.6.1, 2026-11-23

- Added the field `JSON409` (`*ErrorMessage`) and the method `GetJSON409` to `UpdateAutomationRuleEvaluatorResponse`. `ParseUpdateAutomationRuleEvaluatorResponse` now decodes an HTTP 409 `application/json` reply into `JSON409`.
- Updated the doc comments of `DatasetWrite.ProjectName` and `PromptWrite.ProjectName`. Without a project, the item is now created in the Default Project instead of at workspace level.

## v0.6.0, 2026-11-18

- Added guardrail policy endpoints to `ClientInterface`, `Client`, `ClientWithResponsesInterface` and `ClientWithResponses`: `CreateGuardrailPolicy`, `FindGuardrailPolicies`, `GetGuardrailPolicyById`, `UpdateGuardrailPolicy`, `DeleteGuardrailPolicy` and `ValidateGuardrails`, each with a `WithBody` variant and a `WithResponse` form. Matching `New...Request` builders and `Parse...Response` functions are included.
- Added the guardrail types `GuardrailPolicyPublic`, `GuardrailPolicyPagePublic`, `GuardrailPolicyWrite`, `GuardrailPolicyRulePublic`, `GuardrailPolicyRuleWrite`, `GuardrailsValidationRequest`, `GuardrailsValidationResponse`, `ValidationDescriptor` and `ValidationResult`, with their enum types and constants. Added `FindGuardrailPoliciesParams` for the list query.
- Added the field `GuardrailsValidationsEnabled` to `ServiceTogglesConfig`.
- Removed the field `Slug` (`*string`) from `DashboardPublic`. The upstream spec no longer has it. Code that reads the field must drop it.
- Added methods to the `ClientInterface` and `ClientWithResponsesInterface` interfaces. Custom implementations or mocks of these interfaces must add the new methods.
- Raised the minimum Go version to 1.26.11 in `go.mod` and the development image, to pick up the `net/http` fix for GO-2026-6859.
- Migration: delete uses of `DashboardPublic.Slug` and implement the new interface methods in any custom client or mock.

## v0.5.0, 2026-11-07

- Removed the field `OnlineScoringTracingEnabled` (`bool`) from `ServiceTogglesConfig`. The upstream spec no longer has `onlineScoringTracingEnabled`. Code that reads or sets the field must drop it.
- Updated the doc comments of `ProviderAuthConfig.SendAs`, `ProviderAuthConfigPublic.SendAs`, `ProviderAuthConfigWrite.SendAs` and their `SendAs` types. Basic auth now documents `client_id`/`client_secret` or `username`/`password` in the HTTP Basic header.
- Updated the doc comments of `TokenField` on `ProviderAuthConfig`, `ProviderAuthConfigPublic` and `ProviderAuthConfigWrite`. A reply that is the bare token is used as-is and needs `fallback_ttl_seconds`.
- Migration: delete uses of `ServiceTogglesConfig.OnlineScoringTracingEnabled`.

## v0.4.0, 2026-11-05

- Changed `FindDatasetItemsWithExperimentItemsParams.ExperimentIds` from `string` to `*string`. The `experiment_ids` query parameter is now optional, and `NewFindDatasetItemsWithExperimentItemsRequest` omits it when the pointer is nil. Callers must pass a pointer.
- Added the optional field `DatasetVersion` (`*string`) to `FindDatasetItemsWithExperimentItemsParams`. It sets the `dataset_version` query parameter.
- Added the optional field `OnlyRoute` (`*string`) to `ModelParams`.
- Updated the doc comments of `BreakdownConfig.Field`, `BreakdownConfigField`, `BreakdownConfigPublic.Field` and `BreakdownConfigPublicField`. They now say that tags are overlapping groups and that adding tag groups can exceed actual cost.
- Migration: change `ExperimentIds: "a,b"` to `ExperimentIds: &ids` in `FindDatasetItemsWithExperimentItemsParams`.

## v0.3.0, 2026-10-29

- Added `GetLlmModelProfiles` to `Client` and `GetLlmModelProfilesWithResponse` to `ClientWithResponses`. They call `GET /v1/private/llm/models/profiles`.
- Added `GetLlmModelProfilesResponse`, `NewGetLlmModelProfilesRequest` and `ParseGetLlmModelProfilesResponse`. The response type exposes a `map[string]ModelParams` in `JSON200`.
- Added the types `ModelParams`, `EffortParam`, `FlagParam`, `NumberParam`, `ToolsParam` and `ToolsParamChatCompletions`, with the values `ToolsParamChatCompletionsEffortNoneOnly` and `ToolsParamChatCompletionsRefused`.
- Migration: the two new methods are also on `ClientInterface` and `ClientWithResponsesInterface`. Code that implements either interface itself, for example a mock, must add them.

## v0.2.0, 2026-10-28

- Added `CancelExperiments`, `CancelExperimentsWithBody`, `CancelExperimentsWithResponse` and `CancelExperimentsWithBodyWithResponse` to `Client` and `ClientWithResponses`. They call `PUT /v1/private/experiments/cancel`.
- Added `CancelExperimentsResponse` (with `JSON403` and `JSON429` fields), `CancelExperimentsJSONRequestBody`, `IdsHolder`, `NewCancelExperimentsRequest`, `NewCancelExperimentsRequestWithBody` and `ParseCancelExperimentsResponse`.
- Migration: the four new methods are also on `ClientInterface` and `ClientWithResponsesInterface`. Code that implements either interface itself, for example a mock, must add them.
- Added `JSON403`, `JSON429`, `GetJSON403` and `GetJSON429` to `ExecuteExperimentResponse`.
- Added the optional fields `Filters`, `ProjectId` and `SelectedRuleIds` to `ExperimentExecutionRequest`, `TotalItems` to `ExperimentInfo` and `FinishedAt` to `ExperimentPublic`.
- Added the status value `failed`: `ExperimentPublicStatusFailed`, `ExperimentUpdateStatusFailed` and `ExperimentWriteStatusFailed`.
- Added the types `AnnotationQueueAnnotatorView`, `AnnotationQueueAnnotatorViewPublic` and `AnnotationQueueAnnotatorViewWrite`, and the optional field `AnnotatorView` on `AnnotationQueuePublic`, `AnnotationQueueUpdate` and `AnnotationQueueWrite`.

## v0.1.7, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.6, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.

## v0.1.5, 2026-10-23

- Added the field `JSON400` (`*ErrorMessage`) and the method `GetJSON400` to `ExecuteExperimentResponse`. `ParseExecuteExperimentResponse` now decodes an HTTP 400 JSON body into `JSON400`.

## v0.1.4, 2026-10-22

- Added the optional field `CustomFields` (`*map[string]string`) to `AlertPublic` and `AlertWrite`. It holds user-defined key/value pairs added as top-level keys of the alert's EventBridge event detail.
- Updated the doc comments of `FindEnvironments` and `FindEnvironmentsWithResponse` on the client and interface types: the workspace limit default is now documented as 100, not 20.
- The development image `Dockerfile.dev` uses Go 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 reported by `make sec`, and `ca-certificates` 20261020-r0.

## v0.1.3, 2026-10-20

- Added `GetDatasetVersionByHash` and `GetDatasetVersionByHashWithResponse` to `Client` and `ClientWithResponses`, and to `ClientInterface` and `ClientWithResponsesInterface`. They call `GET /v1/private/datasets/{id}/versions/hash/{versionHash}`.
- Added `GetDatasetVersionByHashResponse`, `NewGetDatasetVersionByHashRequest` and `ParseGetDatasetVersionByHashResponse`. The response type exposes `DatasetVersionPublic` on 200 and `ErrorMessagePublic` on 404.
- Added the optional field `ResetProjectIds` to `Response`, a list of project IDs whose automatic run never finished.
- Code that implements `ClientInterface` or `ClientWithResponsesInterface` itself, for example a mock, must add the new methods.

## v0.1.2, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.1, 2026-10-17

- Generated doc comments keep the API's own description text. The spec patch no longer rewrites dashes or wording in descriptions.
- `make sec` uses Semgrep 1.181.0. Its pinned requirements now hash every published file, so the development image also builds on arm64.

## v0.1.0, 2026-10-17

- Added `opik`, a REST client generated with oapi-codegen from Comet's Opik REST API specification, version 1.0.0, OpenAPI 3.1.0. It covers all 256 paths and 318 operations, including projects, traces, spans, datasets, experiments and prompts.
- Number fields without a format use `float64` instead of oapi-codegen's default `float32`.
- `make generate` downloads the specification from `https://raw.githubusercontent.com/comet-ml/opik/main/sdks/code_generation/fern/openapi/openapi.yaml`, normalizes YAML `=` enum values for strict loaders and description punctuation for generated comments, then regenerates the client. The specification is not committed.
- Added the `go-opik` agent skill and plugin manifests.
