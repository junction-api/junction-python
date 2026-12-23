## 4.0.0 - 2026-12-23
### Breaking Changes
* **`CheckoutClient.create_addendum()`**, **`update_addendum()`**, **`submit_addendum()`**, and **`archive_addendum()`** — all four addendum methods have been removed from both sync and async clients; remove all invocations of these methods from your code.
### Added
* **`LabTestsClient.get_orders()`** — new optional `sample_id` parameter enables exact, case-insensitive sample ID filtering on both sync and async clients.
* **`CheckoutSession.line_items`** — ordered list of `CheckoutQuoteLineItem` objects representing the quote's display lines that sum to the pre-tax amount.
* **`CheckoutSession.tax_amount_minor`** — sales tax in cents charged on top of `line_items`.
* **`ClientFacingAppointment.requires_booked_address`** — optional boolean indicating whether a booked address is required for the appointment.
### Changed
* **`ClientFacingUnassignedOrderChangedData`** — now inherits from `ClientFacingOrder` directly instead of re-declaring order fields inline; the public field surface is unchanged, but `isinstance(obj, ClientFacingOrder)` will now return `True`.

## 3.0.0 - 2026-12-18

### Added

* **Test-kit fulfillment** — added sync and async clients for creating, retrieving, listing, and cancelling fulfillments and listing their orders, with models and webhook events for unregistered test kits.
* **Unassigned order lifecycle** — added assigned and unassigned order webhook variants so orders created before registration can be represented without user identifiers.
* **Lab operations** — added methods for clinical reports, collection instructions, ABNs, labels, requisitions, result files, order communications, promotions, test version history, phlebotomy cancellation reasons, unmatched-result activity and physicians, and organization-template resolution.
* **Typed service errors** — added `ConflictError`, `InternalServerError`, and `ServiceUnavailableError`.
* **Historical-pull progress** — added in-progress webhook models for supported timeseries resources.

### Changed

* **Orders awaiting registration** — `ClientFacingOrder.user_id` is now optional and is `None` until an unregistered test-kit order is assigned to a user.
* **Order webhook typing** — `ClientFacingOrderChanged` is now a union of `ClientFacingAssignedOrderChanged` and `ClientFacingUnassignedOrderChanged`. Assigned-order webhook payloads retain their existing fields; handle the event variant before reading user identifiers.
* **Unmatched results** — `get_unmatched_result()` now returns `UnmatchedResult` directly; the model adds physician, lab-account, critical-review, activity, accession-number, and collection-date details.
* **Returned lab data** — lab-test, communication-settings, lab-account, and team lab-account responses include newly required metadata fields.
* **Enum visitors** — exhaustive visitors must handle the new provider, lab, appointment, connection-error, and match-review values.

### Removed

* **Unmatched-result staleness flag** — removed `UnmatchedResult.is_stale`; use the result's current review and activity state.

### Beta

* **Checkout payments** — replaced payment `method` with `flow` and moved hosted-checkout URLs and PaymentIntent secrets into a discriminated `payment` handoff. Added patient-experience and shared-payment-token controls, receipt URLs, and appointment and payee details.
* **Checkout quotes** — replaced quote-level collection and pricing fields with condition-keyed `variants`, added `lab_account_id`, and narrowed `order_set` to a discriminated single-lab-test order set.


## 2.0.0 - 2026-09-24

### Added

* **Order tracking** — added sync and async `get_order_tracking()` methods, marker and ETA models, and an order-tracking webhook model.
* **Test-kit idempotency** — added optional idempotency controls when creating a test-kit order.
* **Result and status details** — added stale-result indicators and expanded order-status values.
* **Horizon AI device reliability** — added reliability columns for query selection, grouping, and aggregate expressions.

### Changed

* **Enum visitors** — exhaustive `visit()` calls now need handlers for the new match-review and order-status values and Horizon AI reliability indexes.

### Removed

* **Legacy timeseries methods** — removed the non-grouped `vitals` methods (including `steps()` and `heartrate()`) from sync, async, and raw clients. Use the corresponding `*_grouped()` methods and handle their paginated grouped responses.
* **Hypnogram timeseries** — removed `hypnogram()`, `hypnogram_grouped()`, their models, and the sleep-stream hypnogram field. Use sleep-cycle summaries and events.
* **Deprecated event fields** — removed `ClientFacingSource.name`, `logo`, and `slug`; `ProviderConnectionCreated.source`; and `HistoricalPullCompleted.is_final`. Use source context, `ProviderConnectionCreated.provider`, and the completed event itself.

### Beta

* **Checkout** — added sync and async clients for creating and refining quotes, creating checkout sessions, retrieving session state, and confirming payment, with checkout webhook models and the `upfront_payment` billing value; `Billing.visit()` now requires an `upfront_payment` handler.
* **Order-set pricing estimates** — added sync and async `estimate_order_set_pricing()` methods and pricing models.

## 1.4.0 - 2026-08-14

### Added

* **Orderable-test search** — added sync and async `CompendiumClient.search_orderable_tests()` methods and the related request and response models.
* **Unmatched lab-result management** — added sync and async methods for listing, testing, reviewing, accepting, and resolving unmatched results, together with match-review webhook models.
* **Lab-test pricing** — added pricing models and optional `include_pricing` and `lab_account_id` request fields.
* **Provider and lab coverage** — added Google Health provider and OAuth values and the MTL lab value.
* **Lab metadata** — added optional source interpretation, lab logo URL, and lab-location website fields.

### Changed

* **SSE reliability** — resumable event streams now reconnect transparently, with client- and request-level controls for enabling reconnection and limiting attempts.

### Beta

* **Aggregate and lab-report states** — added the result-table resource and processing-error parsing state without affecting the stable-surface SemVer calculation.

## 1.3.0 - 2026-06-05
### Added
* **`AlignExpr`** — new public symbol
* **`AlignExprCarry`** — new public symbol
* **`CarryBackwardExpr`** — new public symbol
* **`CarryForwardExpr`** — new public symbol
* **`CarryNearestExpr`** — new public symbol
### Changed
* **`Query`** — new optional field(s): align
### Beta
* **`LabReportResult`** — field(s) removed: is_sensitive
* **`LabReportResultIsSensitive`** — public symbol removed
* **`LabReportResultSensitivity`** — new public symbol
* **`ParsingJobFailureReason.visit()`** — new required parameter(s): too_many_pages

## 1.2.0 - 2026-05-27
### Added
* **`LabTestsClient.update_order()`** and **`AsyncLabTestsClient.update_order()`** — new methods to update a modifiable order's scheduled activation date (`activate_by`) via `PATCH v3/order/{order_id}`; supports rescheduling to a future date or clearing the schedule for immediate dispatch.
* **`GetOrderCommunicationSettingsResponse`**, **`PatchOrderCommunicationSettingsBody`**, and **`PatchOrderCommunicationSettingsResponse`** — new model types supporting order-level SMS communication settings management.
* **`LabReportResultIsSensitive`** and **`LabReportResultLoincMatchStatus`** — new non-exhaustive enums for classifying lab result sensitivity and LOINC match status, respectively.
* **`LabReportResult.is_sensitive`** and **`LabReportResult.loinc_match_status`** — new optional fields on `LabReportResult` using the new enum types above.

## 1.1.0 - 2026-05-07
### Added
* **`max_retries`** — new optional constructor parameter on `Junction` and `AsyncJunction` that sets the client-level default retry count (defaults to `2`); per-request `max_retries` in `request_options` still takes precedence.
### Changed
* **`pydantic-core`** dependency upper bound widened from `<2.44.0` to `<3.0.0`, allowing compatibility with newer pydantic-core releases.
* **SSE streaming** (`iter_sse` / `aiter_sse`) now uses incremental codec decoding and normalizes `\r\n` and bare `\r` line endings per the SSE specification, improving reliability with chunked streams.

## 1.0.0 - 2026-05-06
* Initial SDK generation
* 🌿 Generated with Fern
