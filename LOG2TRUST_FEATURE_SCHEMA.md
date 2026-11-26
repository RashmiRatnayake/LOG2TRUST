# LOG2TRUST — Feature Schema and Evidence Construction

This document describes the **particular feature schema, evidence construction, and retrieval configuration evaluated** in the 20,000-case IoTeX Pebble and supply-chain study. The indicator inventory, feature dimensions, event count, cross-evidence rules, and knowledge-base size are **experimental configuration choices**, not inherent limits of the LOG2TRUST framework. Other deployments can define additional domain-specific indicators, evidence sources, relations, and retrieval resources.

LOG2TRUST constructs **trust evidence**, and its downstream prediction identifies cases requiring review. A successful blockchain transaction does not establish the correctness of the submitted observation.

## 1. Evidence unit and pipeline

In this experimental configuration, each case contains four source-labelled operational events constructed around an original sensor measurement or supply-chain order:

| Event ID | Component | Observations |
|---|---|---|
| `e1` | `gateway` (Pebble) or `application` (Supply Chain) | Ingestion status and source measurements/order quantities |
| `e2` | Scenario-specific source (such as oracle or verifier) | External checks, applicable policy code, correction-link status, message |
| `e3` | `external_review` | Independent-review status and message |
| `e4` | `besu` | Transaction execution status, block-confirmation field, message |

Each event has `id`, `source`, `time_offset_ms`, `fields`, and `message`. The four events share a `record_ref`. The underlying Pebble measurements and DataCo order quantities originate from source datasets, while the surrounding gateway, oracle, review, and Besu-style operational records are generated through controlled scenarios using log structures and message formats informed by the implemented testbed. During scenario generation, the selected incident family and controlled outcome determine both the case evidence and its **scenario-level reference record**. The generator stores that reference separately from the four operational events supplied to extractors.

The feature representation is

\[
\mathbf z_i=\mathbf x_i^{\mathrm{struct}}\;\Vert\;\mathbf x_i^{\mathrm{semantic}}\;\Vert\;\mathbf x_i^{\mathrm{joint}},
\]

where structural extraction captures deterministic observations, semantic encoding converts indicator states to numerical components, and cross-evidence synthesis constructs observability-aware relationships. The dimensions below apply to the frozen **20,000-case experimental configuration**, not to LOG2TRUST in general.

| Representation | Pebble dimensions | Supply Chain dimensions |
|---|---:|---:|
| Structural, `S` | 13 | 14 |
| Semantic, `M` | 30 | 30 |
| Combined, `S+M` | 43 | 44 |
| Joint/cross-evidence, `J` | 16 | 16 |
| Fusion-augmented, `S+M+J` | **59** | **60** |
| Proxy-restricted, `S+M` excluding five components | 38 | 39 |

## 2. Structural features (`S`)

For this experiment, structural features are shared by the Regex, Drain3, and LLM extraction pipelines. Their values are derived from typed fields in the four events, not directly from the withheld reference outcome label. The structural representation comprises seven common features, four Pebble-specific or five supply-chain-specific features, and two training-calibrated anomaly features.

### 2.1 Common structural features (7)

| Exact feature key | Computation | Interpretation |
|---|---|---|
| `http_success` | `float(e1.fields.ingest_http_status == 200)` | Successful ingestion HTTP status |
| `blockchain_execution_success` | `float(e4.fields.transaction_status == "0x1")` | Successful recorded contract/transaction execution status |
| `block_confirmed` | `float(e4.fields.block_confirmed is True)` | Block-confirmation field is explicitly true |
| `correction_linked` | `float(e2.fields.correction_record_linked is True)` | Explicitly linked correction record |
| `correction_observed` | `float(e2.fields.correction_record_linked is not None)` | Correction-link field has an observed Boolean value |
| `review_status_observed` | `float(e3.fields.independent_review_status != "not_recorded")` | Review status is recorded |
| `review_accepted` | `1.0` if status `corroborated`; `0.0` if `awaiting`; otherwise `None` | Explicitly corroborated review outcome, pending review, or unavailable review evidence |

**Review-related features:** `review_accepted` and `review_status_observed` encode operational review evidence. They are removed from the proxy-restricted ablation because they can be strongly associated with the generated `requires_review` target.

### 2.2 IoTeX Pebble structural features (4)

| Exact feature key | Computation | Interpretation |
|---|---|---|
| `source_temperature` | `float(e1.fields.temperature)` | Reported sensor temperature |
| `humidity` | `float(e1.fields.humidity)` | Reported sensor humidity |
| `oracle_difference` | `round(abs(temperature - oracle_reported_temperature), 5)` | Absolute source–oracle temperature difference |
| `oracle_agreement` | `float(oracle_difference < 0.01)` | Numerical agreement at the configured threshold |

For Pebble, the base structural extractor returns **7 + 4 = 11** features. The two anomaly features in §2.4 yield **13**.

### 2.3 Supply Chain structural features (5)

| Exact feature key | Computation | Interpretation |
|---|---|---|
| `ordered_quantity` | `float(e1.fields.ordered_quantity)` | Source order quantity |
| `despatched_quantity` | `float(e1.fields.despatched_quantity)` | Dispatched quantity |
| `received_quantity` | `float(e1.fields.received_quantity)` | Received quantity |
| `quantity_discrepancy` | `abs(despatched_quantity - received_quantity)` | Absolute dispatch–receipt difference |
| `quantity_match` | `float(quantity_discrepancy < 0.01)` | Quantity agreement at the configured threshold |

For Supply Chain, the base structural extractor returns **7 + 5 = 12** features. The two anomaly features in §2.4 yield **14**.

### 2.4 Training-calibrated anomaly features (2 per domain)

| Exact feature key | Computation |
|---|---|
| `training_robust_outlier_z` | Robust absolute deviation, clipped to 50 |
| `training_robust_outlier_flag` | `float(z_unclipped > 3.5)` |

For domain \(d\), the scoring pipeline calculates

\[
 z_i=\frac{0.6745\,|v_i-\operatorname{median}_{\mathrm{train},d}|}
 {\max(\operatorname{MAD}_{\mathrm{train},d},10^{-6})},
\qquad
 x_{z,i}=\min(z_i,50),\qquad
 x_{\mathrm{flag},i}=\mathbb{1}[z_i>3.5].
\]

- **Pebble calibration variable:** `source_temperature`.
- **Supply Chain calibration variable:** `ordered_quantity`.
- **Calibration population:** frozen training-partition cases only, separately by domain.

The outlier feature is a deviation signal, not proof of a cyberattack, source compromise, or deliberately false data.

### 2.5 Structural feature missingness

The `review_accepted` field uses `None` when the review status is `not_recorded`; other common status flags use explicit Boolean comparisons. Downstream classifiers use numeric representations and handle missing values as part of preprocessing or model fitting. `correction_observed` and `review_status_observed` explicitly distinguish observed fields from unavailable status information. The structural feature extractor does not infer a trustworthy source from a missing warning.

## 3. Semantic evidence indicators (`M`)

For the two evaluated application domains, **this study instantiates ten semantic indicators** across four trust dimensions. These ten are a selected experimental indicator schema, **not a fixed LOG2TRUST taxonomy or maximum number of indicators**. Each indicator takes one of `yes`, `no`, or `unknown`:

- **`yes`:** case evidence supports the named condition.
- **`no`:** case evidence explicitly negates that condition.
- **`unknown`:** neither affirmative nor negative evidence is established.

The state describes **evidence**, not model confidence. For `confirmed_remediation`, `yes` is favorable evidence of corroborated remediation; for concern-oriented indicators, `yes` supports the named concern.

| Trust dimension | Exact indicator key | Evidence represented |
|---|---|---|
| Data | `data_quality_concern` | Questionable measurement quality, damaged items, or missing/incorrect quantities |
| Data | `tampering_indication` | Explicit indication of unauthorized payload or document alteration; disagreement alone does not establish tampering |
| Data | `stale_or_replayed_information` | Explicit stale, delayed, duplicate, or replayed observation |
| Source | `source_identity_concern` | Disputed identity, credential, attribution, or ownership |
| Source | `custody_document_inconsistency` | Disputed shipment/custody, record linkage, or document version |
| External/Oracle | `conflicting_external_evidence` | Contradictory source, oracle, or independent-provider observations |
| External/Oracle | `verification_failure_or_uncertainty` | Failed, unavailable, or unconfirmed independent verification |
| External/Oracle | `unresolved_discrepancy` | Open discrepancy or resolution awaiting verification |
| External/Oracle | `confirmed_remediation` | Explicitly completed and corroborated correction/remediation |
| Blockchain | `blockchain_execution_or_consensus_concern` | Explicit transaction reversion or reported quorum, consensus, or finality problem |

The indicators operationalise security, provenance, verification, and traceability concepts for the selected experimental scenarios. They are neither ten mandatory fields prescribed by a single standard nor a claim that all deployments require exactly these ten. Deployment-specific schemas can extend or adapt the indicators while retaining evidence-aware interpretation.

### 3.1 Exact numerical encoding

The semantic encoding creates three columns per indicator, in the order shown:

```python
def encode(features):
    row = {}
    for k, v in features.items():
        row[k + '__yes'] = float(v == 'yes')
        row[k + '__no'] = float(v == 'no')
        row[k + '__observed'] = float(v != 'unknown')
    return row
```

| Indicator state | `__yes` | `__no` | `__observed` |
|---|---:|---:|---:|
| `yes` | 1 | 0 | 1 |
| `no` | 0 | 1 | 1 |
| `unknown` | 0 | 0 | 0 |

For **this ten-indicator configuration**, the encoding produces **30 numeric semantic components**. The evaluated extraction methods use the same names and three-state vocabulary, ensuring matched comparison; a different indicator set would produce a different vector size.

### 3.2 Response schema and event references

In this experiment, a model response has `features`, `evidence_event_ids`, and `uncertain` fields. `features` contains the ten configured indicators. `evidence_event_ids` maps indicator names to lists of `e1`–`e4` references. The `uncertain` field is a Boolean response field distinct from the per-indicator `unknown` state.

Response normalization converts valid strings to lowercase, maps Boolean values to `yes`/`no`, and converts missing or invalid indicator values to `unknown`. It records `invalid`, `partial_invalid`, and error details. Evidence event IDs outside `e1`–`e4` are excluded. Event references support traceability to supplied records; they do not independently establish correctness of the semantic claim.

Semantic reference states are deterministically derived from the scenario-level shadow references established during case generation, as detailed in Section 6.1. These references are excluded from extraction and retrieval inputs.

## 4. Cross-evidence synthesis (`J`)

For this experiment, **eight cross-evidence relationships were selected** to test joint reasoning over the four trust dimensions. The framework is not restricted to eight relationships; other deployments can define additional predicates and observedness conditions. Each of these eight relationships produces two numeric components:

- **`<relation>__positive`**: 1 when the joint condition is observed and satisfied, otherwise 0.
- **`<relation>__observed`**: 1 when both inputs needed to evaluate the joint condition are observed, otherwise 0.

Thus, **this eight-relationship configuration** yields **16 components**.

| Exact relationship key | First input | Required semantic state | Additional condition |
|---|---|---|---|
| `accepted_record_with_open_discrepancy` | `blockchain_execution_success` | `unresolved_discrepancy=yes` | Successful recorded execution |
| `accepted_record_with_source_concern` | `blockchain_execution_success` | `source_identity_concern=yes` | Successful recorded execution |
| `accepted_record_with_verification_gap` | `blockchain_execution_success` | `verification_failure_or_uncertainty=yes` | Successful recorded execution |
| `accepted_record_with_custody_dispute` | `blockchain_execution_success` | `custody_document_inconsistency=yes` | Successful recorded execution |
| `oracle_numerical_and_semantic_disagreement` | `oracle_difference` | `conflicting_external_evidence=yes` | `oracle_difference > 0.1` |
| `quantity_discrepancy_and_reported_quality_concern` | `quantity_discrepancy` | `data_quality_concern=yes` | `quantity_discrepancy > 0` |
| `linked_correction_with_outstanding_verification` | `correction_linked` | `unresolved_discrepancy=yes` | Correction link is true |
| `remediation_claim_still_unverified` | `verification_failure_or_uncertainty` | `confirmed_remediation=no` | First semantic indicator must equal `yes` |

### 4.1 Exact occurrence and observedness logic

For each relationship, the synthesis logic checks whether the first input is available and whether the second semantic indicator has a definite (`yes`/`no`) state. If the first input names a semantic indicator, its observedness is likewise determined by whether its state is definite.

```python
# Representative occurrence and observedness logic.
observed_a = x is not None
active_a = bool(x) if observed_a else False

if a in sem:
    observed_a = sem[a] in ('yes', 'no')
    active_a = sem[a] == 'yes'

if a == 'oracle_difference':
    active_a = x is not None and x > 0.1
if a == 'quantity_discrepancy':
    active_a = x is not None and x > 0

observed_b = sem.get(b, 'unknown') in ('yes', 'no')
wanted_b = 'no' if name == 'remediation_claim_still_unverified' else 'yes'

positive = float(observed_a and observed_b and active_a
                 and sem.get(b, 'unknown') == wanted_b)
observed = float(observed_a and observed_b)
```

A `(positive=0, observed=1)` relation is evaluable but not satisfied. A `(positive=0, observed=0)` relation lacks at least one required observed input. **The observability flag is not source authentication.**

### 4.2 Important implementation details

- The first four relations use `blockchain_execution_success`, not `block_confirmed`, as their execution predicate.
- Oracle disagreement in a joint relation uses the **0.1** threshold, separate from the **0.01** numerical agreement feature.
- Quantity disagreement in a joint relation uses a strictly positive difference (`> 0`).
- `remediation_claim_still_unverified` is **semantic–semantic**: `verification_failure_or_uncertainty=yes` and `confirmed_remediation=no`.
- Cross-evidence synthesis consumes extracted semantic predictions and visible structural fields; it does not use the reference outcome label.

## 5. Feature sets and proxy sensitivity

The evaluation constructs the following feature sets:

| Feature-set identifier | Composition | Pebble | Supply Chain |
|---|---|---:|---:|
| `structural_only` | `S` | 13 | 14 |
| `semantic_only` | `M` | 30 | 30 |
| `combined` | `S + M` | 43 | 44 |
| `fusion_augmented` | `S + M + J` | 59 | 60 |
| `no_outcome_proxy_combined` | `S + M`, excluding two structural and three semantic columns | 38 | 39 |

The proxy-restricted feature set removes these **exact** columns:

```text
review_accepted
review_status_observed
unresolved_discrepancy__yes
unresolved_discrepancy__no
unresolved_discrepancy__observed
```

The restricted representation evaluates how review screening performs without features directly reflecting recorded review acceptance, review-status availability, or the explicit unresolved-discrepancy state. This ablation is especially relevant because the outcome labels arise from controlled review-resolution scenarios. This ablation evaluates the extent to which downstream performance depends on direct review-resolution evidence, rather than relying solely on other structural and semantic observations.

## 6. Data generation, reference labels, and partitions

The 20,000-case evaluation comprises 10,000 cases per domain, created by pairing 5,000 original numerical anchors with two deliberately specified scenario outcomes per anchor. The incident family and outcome determine the case content and its separately held reference.

| Domain | Original anchors | Generated cases | Train | Validation | Test |
|---|---:|---:|---:|---:|---:|
| IoTeX Pebble | 5,000 measurements in 125 spatial bins | 10,000 | 7,600 | 1,200 | 1,200 |
| Supply Chain | 5,000 distinct orders | 10,000 | 7,000 | 1,500 | 1,500 |
| **Total** | **10,000** | **20,000** | **14,600** | **2,700** | **2,700** |

Pebble groups are GPS coordinates rounded to two decimal places, treated as spatial anchors rather than authenticated device identities. The 125 bins are split into 95/15/15 train/validation/test bins and provide 40 original measurements each; each measurement produces two generated cases. Supply Chain orders are partitioned 3,500/750/750 before generating paired cases. Paired outcomes remain in the same source-group partition.

The four event records include original numerical source anchors and generated scenario-specific content. The controlled outcomes distinguish cases requiring review (`pending`) from resolved or accepted-exception cases. The generator simultaneously records the scenario cause, intended outcome, reference facts, and binary review-required label separately from the visible events. Offline reference semantic indicator states are then deterministically mapped from those scenario records, with `unknown` retained where an affirmative or negative conclusion is not established. These are **scenario-derived evaluation references**, not independently adjudicated attacks, authenticated observations, or proven fraud. Original source datasets are not represented as containing authentic Besu incidents, oracle disputes, or verified adversarial events.

The source-group train/validation/test partitions are fixed before extraction; paired scenarios based on the same anchor remain within the same partition. Scenario-derived references are used only in the evaluation/training stages as appropriate, **not** supplied to semantic extractors or retrieval. Consequently, the reported scores assess agreement with the controlled study references, rather than independently established real-world incident truth.

### 6.1 Evaluated Scenario Families and Outcome Construction

The 20,000-case evaluation uses controlled scenarios representing
data-quality, source-identity, external-verification, provenance,
and blockchain-operation concerns. Seven scenario families are
configured for each application domain. These families represent
the experimental coverage rather than an exhaustive set of
trust-related conditions supported by LOG2TRUST.

#### IoTeX Pebble scenarios

| Scenario family | Simulated operational condition |
|---|---|
| `temperature_excursion` | Temperature-control interruption or observations outside specified environmental limits |
| `identity_mismatch` | Disagreement between a claimed source identity and registered credentials or ownership records |
| `oracle_value_divergence` | Conflicting measurements from a source and an independent external provider |
| `oracle_failure` | Unavailable, failed, or timed-out external verification |
| `consensus_quorum_loss` | Insufficient validator participation to complete blockchain consensus or finalisation |
| `EXC-17` | Delayed or stale sensor observations handled through an authorised exception procedure |
| `ORC-09` | Conflicting external observations requiring an authorised oracle-fallback procedure |

#### Supply Chain scenarios

| Scenario family | Simulated operational condition |
|---|---|
| `physical_damage` | Goods or packaging damage identified during inspection |
| `quantity_shortage` | Disagreement between dispatched and received quantities |
| `documentation_mismatch` | Conflicting business-document versions, approvals, or records |
| `identity_mismatch` | Disagreement involving source credentials, reporting-party identity, or custody attribution |
| `oracle_value_divergence` | Conflicting measurements or quantities reported by external data providers |
| `EPC-23` | Custody-event correction requiring linkage to the original event and independent counterparty confirmation |
| `ORC-09` | Oracle disagreement handled through an authorised fallback and independent corroboration procedure |

Across both domains, these configurations comprise **11 distinct
scenario families**, with three shared families. The named policy
procedures (`EXC-17`, `EPC-23`, and `ORC-09`) are study-defined
experimental policies rather than mandatory requirements of
external standards.

#### Paired outcome construction

Each original measurement or order is assigned a scenario family
and used to construct two matched cases. Both retain the same
initial concern and underlying source observations, while their
follow-up evidence differs according to the intended outcome.

| Outcome | Evidence condition | `requires_review` |
|---|---|---:|
| `pending` | An initial concern exists, but required remediation confirmation or independent verification remains outstanding | 1 |
| `resolved` | Corrective action or reconciliation is independently corroborated | 0 |
| `authorized_exception` | A permitted exception is approved and its required independent corroboration is completed | 0 |

For `EXC-17` and `ORC-09`, the paired non-pending outcome is
`authorized_exception`. For the remaining families, including
`EPC-23`, it is `resolved`. Thus, each original source anchor
produces two cases rather than all three outcome types.

Scenario-family assignment and subsequent evidence construction
are reproducible under the experiment's fixed seed. Initial
incident descriptions and outcome-dependent follow-up statements
are selected from predefined, split-specific language variations.

The simulated gateway and blockchain success indicators are
held constant across paired outcomes. Consequently, successful
ingestion and transaction execution alone do not determine
whether the operational evidence supports case closure.

#### Scenario-derived shadow references

The evaluation reference is established during controlled
scenario generation, not randomly assigned after extraction.

For each generated case, the scenario-construction process
records the selected incident family, underlying concern,
intended outcome, review-required label, and reference facts
separately from the operational evidence.

The configured semantic reference indicators are subsequently
derived deterministically from these withheld scenario facts.
For each reference indicator, `yes` denotes an explicitly supported
condition, `no` denotes an explicitly negated condition, and
`unknown` denotes insufficient scenario evidence to establish
either state. This distinguishes three levels of information:

1. **Visible operational evidence:** Generated event fields,
   messages, source labels, and event references supplied to
   extraction methods.
2. **Scenario-level shadow reference:** The predefined incident,
   outcome, and associated facts retained separately for
   evaluation.
3. **Semantic reference indicators:** Three-state (`yes`, `no`,
   `unknown`) labels derived from the scenario-level reference
   using the evaluation's configured indicator schema.

The shadow reference and its derived semantic labels are not
included in LLM prompts or retrieval inputs. Structural
extraction and cross-evidence synthesis operate on visible
evidence and extracted predictions rather than hidden labels.

The resulting references provide reproducible evaluation
targets for the controlled study. They should not be interpreted
as independently annotated production incidents, verified
malicious activity, or proof of the original observations'
physical truth.

These scenarios evaluate whether LOG2TRUST can interpret
heterogeneous evidence, distinguish unresolved concerns from
corroborated outcomes, and construct evidence representations
for downstream review screening. Additional incident families,
outcome definitions, semantic indicators, and cross-evidence
relationships can be configured for other application domains.

## 7. Extraction and retrieval configurations

The documented 20,000-case paper configuration compares lexical and template-based extraction, supervised encoders, standalone Qwen2.5-14B, and **Qwen2.5-14B with the original 51-entry knowledge base**. The RAG-assisted configuration uses source-gated lexical and character n-gram retrieval to provide interpretive context for the same ten semantic indicators. Retrieved passages are not treated as independent evidence that a case-specific event occurred.

| Method | Indicator extraction |
|---|---|
| Regex | Fixed lexical patterns; explicit matches produce `yes`, otherwise `unknown` |
| Drain3 | Log-template mining with training-only reference votes for template-to-indicator mapping |
| BERT-base | Fine-tuned, three-class indicator prediction |
| DeBERTa-v3-base | Fine-tuned, three-class indicator prediction |
| Qwen2.5-14B | Schema-constrained semantic extraction without retrieval |
| Qwen2.5-14B + RAG | The same indicator schema with retrieval from the **51-entry knowledge base** |

Standalone and RAG-assisted extraction use identical semantic indicator definitions and output constraints. Reference outcomes and shadow indicator labels are excluded from LLM prompts and retrieval.

The evaluation described here uses the original 51-entry RAG knowledge collection.

## 8. Standards-grounded knowledge base and source provenance

The **specific RAG configuration evaluated in this study** uses **51 curated knowledge entries**; 51 is the size of the selected experimental collection, **not a fixed requirement or maximum for LOG2TRUST retrieval**. These entries provide terminology, interpretation rules, and operational context relevant to the configured semantic indicators; they are **not observations or verification outcomes for an individual case**. The collection combines document-grounded guidance, official technical documentation, and explicitly identified study-defined exception policies.

### 8.1 PDF-grounded technical references (41 entries)

The 41 entries below are curated paraphrases of specific document pages, with source-document identifiers, page references, and content-verification metadata retained in their provenance records.

| Document or technical reference | Entries | Role in evidence interpretation |
|---|---:|---|
| [GS1 EPCIS 2.0 (2022)](https://ref.gs1.org/standards/epcis/) | 15 | Supply-chain event semantics, business steps, custody, event linkage, and corrective-event interpretation |
| [OWASP Smart Contract Security Verification Standard](https://github.com/OWASP/www-project-smart-contract-security-verification-standard) | 6 | Smart-contract security requirements and interpretation of verification-related evidence |
| [Ethereum oracle documentation](https://ethereum.org/developers/docs/oracles/) | 6 | External data provision, oracle trust assumptions, and verification context |
| [ETSI GS PDL 011 V2.1.1](https://www.etsi.org/deliver/etsi_gs/PDL/001_099/011/02.01.01_60/gs_PDL011v020101p.pdf) | 5 | Permissioned-ledger smart-contract architecture and security considerations |
| [NIST IR 8259A — IoT Device Cybersecurity Capability Core Baseline](https://doi.org/10.6028/NIST.IR.8259A) | 4 | Device identity, security capabilities, and operational IoT evidence |
| [W3C PROV-O — PROV Ontology](https://www.w3.org/TR/prov-o/) | 3 | Provenance, attribution, and relationships between entities, activities, and agents |
| [NIST IR 8202 — Blockchain Technology Overview](https://doi.org/10.6028/NIST.IR.8202) | 2 | Blockchain transaction and ledger concepts used to contextualise execution evidence |
| **Total** | **41** | |

### 8.2 Official technical documentation (7 entries)

| Reference | Entries | Role in evidence interpretation |
|---|---:|---|
| [Hyperledger Besu QBFT documentation](https://docs.besu-eth.org/private-networks/how-to/configure/consensus/qbft) | 2 | Validator approval thresholds, consensus configuration, and timeout interpretation |
| [OASIS Universal Business Language (UBL) 2.3](https://docs.oasis-open.org/ubl/os-UBL-2.3/UBL-2.3.html) | 2 | Dispatch and receipt documents, partial fulfilment, and reported shortages |
| [Eclipse Mosquitto configuration documentation](https://mosquitto.org/man/mosquitto-conf-5.html) | 2 | MQTT connection and logging semantics, including the visibility of client events |
| [NGINX HTTP log module documentation](https://nginx.org/en/docs/http/ngx_http_log_module.html) | 1 | HTTP request logging and timing-field interpretation |
| **Total** | **7** | |

### 8.3 Study-defined exception policies (3 entries)

Three entries encode the experimental study's own exception-resolution conditions rather than external standards:

| Policy identifier | Interpretive rule |
|---|---|
| `EXC-17` | An archival/delayed-reading exception requires both an approved exception and independent validation |
| `EPC-23` | A linked corrective event alone does not establish completed remediation; the applicable correction conditions must be satisfied |
| `ORC-09` | Fallback-oracle acceptance requires an approved fallback and an independently corroborating comparison |

The resulting knowledge base contains **41 PDF-grounded + 7 official-documentation + 3 study-policy entries = 51 entries**. Retrieval supplies context for interpreting the available case records; a retrieved rule cannot independently establish that a particular transaction was valid, an oracle was correct, or a discrepancy was resolved. The evidence indicators remain grounded in the case's operational records.

## 9. Evaluation representation and provenance

- **Semantic evaluation:** compare the ten configured predicted indicator states against **scenario-derived shadow indicator states**, mapped deterministically from the generator's withheld scenario records; calculate three-class macro-F1 across `yes`, `no`, and `unknown`.
- **Downstream review screening:** classify `requires_review = 1` against resolved/accepted-exception `requires_review = 0` from structural, semantic, combined, and fusion-augmented feature sets.
- **Feature ablation:** compare matched classifiers and feature sets, including `no_outcome_proxy_combined`.
- **Traceability:** preserve indicator-specific `evidence_event_ids`, source labels, event messages and fields, retrieval provenance, response validity, and timing audits.
- **Anomaly calibration:** fit median/MAD parameters using training-case structural observations only.

The feature vectors support screening and auditing; an indicator or joint relation is not an independently validated accusation, a source-authenticity certificate, or an absolute data-trust score. **The counts in this document (four events, ten semantic indicators, eight relations, 51 retrieval entries, and feature-vector dimensions) describe the reported experiment, not restrictions imposed by the LOG2TRUST architecture.**
