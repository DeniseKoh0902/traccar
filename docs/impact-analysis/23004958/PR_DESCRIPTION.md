# CR: Fix pagination for reports and positions when limit and offset are ignored (#5871)

**Student:** Tan Wei Qi (23004958)

**Analysis baseline:** [`8f3d57528`](https://github.com/DeniseKoh0902/traccar/commit/8f3d575283943e17b488f4a2696af4fbc3d164cd)

This PR documents the impact analysis only. No production code has been changed.

# Part A: Impact Analysis in the Maintenance Process

## A1. Describe and classify the CR

**CR:** At the baseline, the historical positions, trips and stops endpoints do not declare `limit` or `offset`. This CR adds pagination for historical positions and fast trip and stop reports.

**Issue:** [Traccar Issue #5871](https://github.com/traccar/traccar/issues/5871).

**Current behaviour (evidence):**

- `PositionResource.getJson()` applies `report.maxPositions` to historical position queries instead of accepting client pagination parameters (`PositionResource.java:73–106`).
- `ReportResource.getTrips()` and `getStops()` do not declare `limit` or `offset` (`ReportResource.java:276–286, 316–326`).

**Proposed scope:**

- `/api/positions` — Historical positions.
- `/api/reports/trips` — Fast trip reports.
- `/api/reports/stops` — Fast stop reports.
  
Pagination is limited to fast reports based on the [maintainer's discussion in Issue #5871](https://github.com/traccar/traccar/issues/5871#issuecomment-6908025295). Slow reports, latest-position retrieval, retrieval by position IDs and existing exports will retain their current behaviour.

**Classification: Corrective Maintenance (ISO/IEC 14764).**

The CR addresses the reported behaviour where clients receive results without the requested pagination. As these parameters were not documented at the baseline, the fix also extends the supported API behaviour.

## A2. Position impact analysis in the maintenance process

**Process model:** ISO/IEC 14764.

**Phase:** Problem and Modification Analysis, before Modification Implementation.

**Input:**

- The classified CR (Issue #5871).
- Source code, API documentation (`openapi.yaml`), configuration and Git history.
- Current retrieval and pagination behaviour of the affected endpoints.

**Decision supported:**

- Whether to approve the CR based on effort, impact and risk.
- Which components require modification or regression testing.
- How to reuse storage pagination for positions and add event-based fast report pagination.

## A3. Define the impact sets

| Impact Set                           | Definition                                                                  | For this CR                                                                                                                      |
| ------------------------------------ | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **SIS – Starting Impact Set**        | Components initially identified as affected by the CR.                      | PositionResource, PositionUtil, ReportResource, TripsReportProvider, StopsReportProvider, ReportUtils and openapi.yaml (see B1). |
| **CIS – Candidate Impact Set**       | Components predicted to be affected, including the SIS.                     | All entries in B3, including report/export providers, storage and CacheManager.                                                  |
| **AIS – Actual Impact Set**          | Components actually changed during CR implementation.                       | Not yet confirmed; expected to include the SIS and affected dependencies.                                                        |
| **FPIS – False Positive Impact Set** | Components predicted to be impacted but not actually impacted by the CR.    | Likely: AsyncSocket and DevicesReportProvider, which use an unaffected PositionUtil method.                                      |
| **DIS – Discovered Impact Set**      | Components outside the CIS discovered to be impacted during implementation. | Possible database indexing or migration changes (see B4).                                                                        |

AIS, FPIS and DIS remain unconfirmed until implementation.

## A4. Traceability vs dependency analysis

**Traceability analysis** examines links between software artefacts across the life cycle.

- **Horizontal traceability:** Links different artefacts, such as Issue #5871, `openapi.yaml`, source code and tests.
- **Vertical traceability:** Links artefacts within the same model, such as API resources, report providers and storage components.

**Dependency analysis** examines method calls, shared data, inheritance and configuration. For example, `PositionResource.getJson()` calls `PositionUtil.getPositionsStream()`, which uses `Order` to specify the query limit.

**Selected approach: Dependency analysis.**

I mainly rely on dependency analysis because the repository has limited formal requirements and design documentation, with no identified traceability matrix for pagination. Although Issue #5871 and openapi.yaml help identify the affected API endpoints, they do not fully describe the underlying dependencies.
Therefore, analysing the source code, method calls, data dependencies and Git history provides more direct evidence for identifying the components affected by the pagination change.

# Part B: Performing the Impact Analysis

## B1. Identify the Starting Impact Set (SIS)

The SIS was identified from Issue #5871, API endpoint searches and source-code tracing.

All file paths are relative to the repository root. Line numbers refer to commit `8f3d57528`.

| ID  | Component                                                 | File path                                                                     | Expected change                                                                                   | How found                                             |
| --- | --------------------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| S1  | PositionResource.getJson()                                | `src/main/java/org/traccar/api/resource/PositionResource.java:73–106`         | Validate limit and offset for historical positions; preserve report.maxPositions and permissions. | Keyword search for @Path("positions").                |
| S2  | PositionUtil.getPositionsStream()                         | `src/main/java/org/traccar/helper/model/PositionUtil.java:63–71`              | Add offset and pass both pagination values to Order.                                              | Traced the method call from S1.                       |
| S3  | ReportResource.getTrips() and getStops()                  | `src/main/java/org/traccar/api/resource/ReportResource.java:276–286, 316–326` | Validate and pass pagination parameters to the report providers.                                  | Keyword search for @Path("trips") and @Path("stops"). |
| S4  | TripsReportProvider.getObjects()                          | `src/main/java/org/traccar/reports/TripsReportProvider.java:58–68`            | Paginate combined fast trip records across accessible devices.                                    | Traced the method call from getTrips().               |
| S5  | StopsReportProvider.getObjects()                          | `src/main/java/org/traccar/reports/StopsReportProvider.java:58–68`            | Paginate combined fast stop records across accessible devices.                                    | Traced the method call from getStops().               |
| S6  | ReportUtils.detectTripsAndStops() and fastTripsAndStops() | `src/main/java/org/traccar/reports/common/ReportUtils.java:345–354, 473–527`  | Paginate fast reports without breaking movement-event pairing or slow report behaviour.           | Traced calls from S4 and S5 and reviewed Issue #5871. |
| S7  | API documentation                                         | `openapi.yaml:1137, 2799, 2916`                                               | Document parameters, defaults, validation and supported paths.                                    | Reviewed the API specification.                       |

**API specification:** [openapi.yaml at 8f3d57528](https://github.com/DeniseKoh0902/traccar/blob/8f3d57528/openapi.yaml).

`Order` and `DatabaseStorage` already support pagination under the positive-limit assumption in B3, so they are included in the CIS for retesting rather than the SIS. No schema changes are currently expected.

## B2. Dependency analysis with tools

Four tools were used to identify and cross-check potential dependencies.

### Tool 1: VS Code Find All References and Call Hierarchy (Static Analysis)

**Figure 1 — References to getPositionsStream()**

![Figure 1 — References to getPositionsStream()](./01-getPositionsStream.png)

The search found 12 references in nine files (one declaration and 11 calls). Historical positions, reports and exports share this method, so its callers must be updated if the signature changes.

**Figure 2 — References to detectTripsAndStops()**

![Figure 2 — References to detectTripsAndStops()](./02-detectTripsAndStops.png)

The search found six references in four files (one declaration and five calls), covering the trip/stop providers and `ExcelExportTest`. These callers must be considered to preserve Excel export behaviour.

**Figure 3 — References to PositionUtil**

![Figure 3 — References to PositionUtil](./03-PositionUtil.png)

The class-level search found 35 references in 13 files. `AsyncSocket` (C19) and `DevicesReportProvider` (C20) use `getLatestPositions()`, not the affected method, making them likely false positives.

**Figure 4 — Call Hierarchy of getPositionsStream()**

![Figure 4 — Call Hierarchy](./04-getPositionsStream-call-hierarchy.png)

The Call Hierarchy shows 10 direct calling methods. Expanding `getPositionsStreamWithExtra()` reveals `CacheManager.addDevice()` as an indirect dependency.

**Impact path:** `getPositionsStream()` (S2) → `getPositionsStreamWithExtra()` (C1) → `CacheManager.addDevice()` (C15).

This Level 2 dependency requires cache initialisation tests. _(Annotations match the CIS; the original IDE output is unchanged.)_

### Tool 2: VS Code Text Search (Data and Configuration Dependency)

**Figure 5 — Search for Pagination Query Parameters**

![Figure 5 — Pagination Query Parameters](./05-queryparam-search.png)

The search `QueryParam\("(limit|offset)"\)` found eight matches in four Java files. Neither `PositionResource` nor `ReportResource` appears. Source inspection confirms that the affected endpoints lack these parameters.

Source inspection also identified these dependencies:

| Component                              | Finding                                                                                                          |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| REPORT_MAX_POSITIONS (C22)             | Controls the existing position retrieval limit; defaults to 50,000, with zero disabling the limit.               |
| REPORT_FAST_THRESHOLD (C22)            | Selects fast processing when the requested duration exceeds the threshold; defaults to 86,400 seconds (one day). |
| PositionUtil.getPositionsStream() (S2) | Passes a limit to Order without an explicit offset.                                                              |
| Order (C12)                            | Already supports both limit and offset.                                                                          |
| DatabaseStorage.formatOrder() (C13)    | Applies the offset only when the limit is greater than zero.                                                     |
| MemoryStorage.getObjectsStream() (C14) | Applies positive offsets and limits independently.                                                               |
| openapi.yaml (S7)                      | Does not document pagination parameters for the three affected endpoints.                                        |

Existing pagination support can be reused, but storage and configuration behaviour must be retested.

### Tool 3: Git History (Co-change Analysis)

**Figure 6 — Previous Position Limit Implementation**

![Figure 6 — Previous Position Limit Implementation](./06-git-show-db5bb1ce1.png)

**Command:** `git --no-pager show --stat db5bb1ce1`

Commit [`db5bb1ce1`](https://github.com/DeniseKoh0902/traccar/commit/db5bb1ce1277717b53849710cfd82d16f51520cf), titled "Limit number of positions in reports", modified 12 files with 52 insertions and 20 deletions. The affected files include position utilities, report providers, export providers, configuration and tests.

This shows which areas may be affected when extending pagination.

**Figure 7 — Git History of PositionUtil**

![Figure 7 — Git History of PositionUtil](./07-git-log-PositionUtil.png)

**Command:** `git --no-pager log --oneline 8f3d57528 -- src/main/java/org/traccar/helper/model/PositionUtil.java`

Commit `db5bb1ce1` introduced the position limit and provides a reference for adding offset support.

**Figure 8 — Git History of ReportUtils**

![Figure 8 — Git History of ReportUtils](./08-git-log-ReportUtils.png)

**Command:** `git --no-pager log --oneline 8f3d57528 -- src/main/java/org/traccar/reports/common/ReportUtils.java`

Commit [`81b3df465`](https://github.com/DeniseKoh0902/traccar/commit/81b3df465cefa6a6aa25334d79c7a2509dfb26d0), titled "Add fast trips and stops", introduced fast report processing.

Co-change findings were checked against static analysis and source code. History alone does not confirm current dependencies.

### Tool 4: AI Coding Assistant (ChatGPT)

ChatGPT helped clarify findings, check dependencies and generate the ripple graph.

**Figure 9 — AI-Assisted Impact Analysis Prompt**

![Figure 9 — AI-Assisted Impact Analysis Prompt](./09-ai-prompt.png)

**Purpose:**

- Clarify existing pagination behaviour.
- Cross-check dependencies and ripple levels.
- Identify potential false positives and missing impacts.
- Generate the ripple effect graph.

AI findings were checked against the source code and other tool outputs. AI-identified components are marked **(AI)** in the CIS.

**Verified AI findings:**

- `DatabaseStorage` applies the offset only when the limit is greater than zero (`DatabaseStorage.java:370–395`).
- `MemoryStorage` applies positive offsets and limits independently (`MemoryStorage.java:70–74`).
- Fast trip and stop processing retrieves movement events from `tc_events` and constructs report records using movement-event pairing and boundary positions (`ReportUtils.java:473–527`).

## B3. Candidate Impact Set (CIS) with ripple levels

The CIS combines findings from the four tools, checked against the source code.

**Ripple levels:**

- **Level 0:** Components in the SIS.
- **Level 1:** Direct dependencies or supporting call, data and configuration relationships with the SIS.
- **Level 2:** Indirect dependencies through Level 1 components.

Supporting data and configuration components are included for regression testing, even without direct method calls.

| ID    | Component                                                                      | Dependency type              | Level | How found                               | Required action                                                                            |
| ----- | ------------------------------------------------------------------------------ | ---------------------------- | ----- | --------------------------------------- | ------------------------------------------------------------------------------------------ |
| S1–S7 | All SIS components (B1)                                                        | Starting set                 | 0     | CR and source inspection                | **Modify:** Implement and document pagination.                                             |
| C1    | PositionUtil.getPositionsStreamWithExtra()                                     | Call                         | 1     | Find All References, Call Hierarchy     | **Modify:** Pass offset 0 to preserve existing behaviour.                                  |
| C2    | RouteReportProvider.getObjects() and getExcel()                                | Call, co-change              | 1     | Find All References, Git History        | **Modify:** Keep the limit and pass offset 0.                                              |
| C3    | CsvExportProvider                                                              | Call, co-change              | 1     | Find All References, Git History        | **Modify:** Keep the limit and pass offset 0 for CSV exports.                              |
| C4    | GpxExportProvider                                                              | Call, co-change              | 1     | Find All References, Git History        | **Modify:** Keep the limit and pass offset 0 for GPX exports.                              |
| C5    | KmlExportProvider                                                              | Call, co-change              | 1     | Find All References, Git History        | **Modify:** Keep the limit and pass offset 0 for KML exports.                              |
| C6    | SummaryReportProvider                                                          | Call, co-change              | 1     | Find All References, Git History        | **Modify:** Keep the limit and pass offset 0.                                              |
| C7    | CombinedReportProvider                                                         | Call, co-change              | 1     | Find All References, Git History        | **Modify:** Keep the limit and pass offset 0.                                              |
| C8    | ReportUtils.slowTripsAndStops()                                                | Call, co-change              | 1     | Find All References, Git History        | **Modify:** Pass offset 0 and preserve slow report behaviour.                              |
| C9    | TripsReportProvider.getExcel() and StopsReportProvider.getExcel()              | Call                         | 1     | Find All References                     | **Modify:** Update calls; keep Excel exports unpaginated.                                  |
| C10   | ExcelExportTest                                                                | Call                         | 1     | Find All References                     | **Modify:** Update the affected detectTripsAndStops() test stub.                           |
| C11   | ReportUtilsTest                                                                | Call                         | 2     | Source inspection                       | **Modify:** Retain existing slow report tests and add fast report pagination tests.        |
| C12   | Order                                                                          | Data                         | 1     | Text Search, source inspection          | **Retest only:** Verify existing limit and offset handling.                                |
| C13   | DatabaseStorage                                                                | Data                         | 2     | Text Search, source inspection          | **Retest only:** Verify SQL pagination under the positive-limit assumption.                |
| C14   | MemoryStorage                                                                  | Data                         | 2     | Text Search, source inspection          | **Retest only:** Check pagination consistency with DatabaseStorage for supported requests. |
| C15   | CacheManager.addDevice()                                                       | Call                         | 2     | Call Hierarchy                          | **Retest only:** Verify cache initialisation through getPositionsStreamWithExtra().        |
| C16   | ReportResource (existing route, summary, combined and trip/stop Excel methods) | Call                         | 2     | Source inspection                       | **Retest only:** Verify existing report and Excel endpoint behaviour.                      |
| C17   | PositionResource (CSV, GPX and KML export methods)                             | Call                         | 2     | Source inspection                       | **Retest only:** Verify existing export endpoint behaviour.                                |
| C18   | GpxExportProviderTest, KmlExportProviderTest                                   | Call, co-change              | 2     | Git History, source inspection          | **Retest only:** Verify existing GPX and KML export results.                               |
| C19   | AsyncSocket                                                                    | Call (class-level reference) | 1\*   | Find All References                     | **Retest only (likely FPIS):** Calls an unaffected method.                                 |
| C20   | DevicesReportProvider                                                          | Call (class-level reference) | 1\*   | Find All References                     | **Retest only (likely FPIS):** Calls an unaffected method.                                 |
| C21   | tc_events (AI)                                                                 | Data                         | 1     | AI-assisted analysis, source inspection | **Retest only:** Verify movement-event retrieval and pairing.                              |
| C22   | Keys.REPORT_MAX_POSITIONS; Keys.REPORT_FAST_THRESHOLD                          | Configuration                | 1     | Text Search, Git History                | **Retest only:** Check position limits and report configuration.                           |

**Analysis notes:**

- Level 1\* indicates class-level screening, not a confirmed affected-method dependency.
- C11 is Level 2 through C8 (`ReportUtilsTest.java:195, 226, 267, 300`). Fast pagination tests are proposed, not existing dependencies.
- C12–C14 are supporting data dependencies through `Order` and the storage implementations.
- C21 and C22 are supporting data and configuration dependencies.
- The design extends existing method signatures. Unaffected callers keep their limits and use offset 0.
- Historical position queries with a nonzero offset need a positive effective limit because `DatabaseStorage` ignores offset when limit is zero. Respect `report.maxPositions` when enabled and preserve requests without pagination. Unrestricted offset-only queries may require changes to C13.
- Fast report pagination should operate on complete trip or stop records across accessible devices, rather than individual movement events.
- Define stable ordering (including timestamp ties) and geofence filtering before implementation. Currently, positions are ordered by `fixTime` and filtered by geofence after the storage query. A secondary sort key or filtering before pagination may require storage changes.

The CIS contains 29 entries (S1–S7 and C1–C22), with some related methods or classes grouped together. Ripple levels for supporting data and configuration dependencies indicate their distance from the SIS during impact investigation, rather than confirmed downstream change propagation.

### Ripple effect graph

**Figure 10 — Ripple Effect Graph of the Pagination CR**

![Figure 10 — Ripple Effect Graph](./10-ripple-graph.png)

The AI-assisted graph shows impacts from Level 0 to Levels 1 and 2. Colours distinguish modifications, retests and likely false positives. Arrows show the direction of impact analysis, not method calls. Data/configuration arrows show supporting dependencies; dashed grey arrows indicate class-level screening.

## B4. Check the estimate

### Manual dependency trace

**Impact path:** S2 → C1 → C15 (Level 0 → Level 1 → Level 2).

| Level   | Component                                  | Verified dependency and action                                                                                                                                                                                    |
| ------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0 (S2)  | PositionUtil.getPositionsStream()          | Constructs the position query using Order (PositionUtil.java:63–71). **Modify:** Add offset support.                                                                                                              |
| 1 (C1)  | PositionUtil.getPositionsStreamWithExtra() | Calls getPositionsStream() with limit 0 to retrieve positions within the specified time range (PositionUtil.java:59). **Modify:** Pass offset 0 while retaining the existing limit to preserve current behaviour. |
| 2 (C15) | CacheManager.addDevice()                   | Calls getPositionsStreamWithExtra() during cache initialisation when REPORT_TRIP_NEW_LOGIC is enabled (CacheManager.java:150–156). **Retest only:** Verify cache initialisation and existing position retrieval.  |

The trace confirms the indirect dependency on `CacheManager.addDevice()`. It needs regression testing, not direct modification, under the proposed design.

### Likely false positives (FPIS)

| ID  | Component             | Justification                                                                                    |
| --- | --------------------- | ------------------------------------------------------------------------------------------------ |
| C19 | AsyncSocket           | Calls getLatestPositions() when a WebSocket connection opens (AsyncSocket.java:69).              |
| C20 | DevicesReportProvider | Calls getLatestPositions() to retrieve current device positions (DevicesReportProvider.java:57). |

Both were found through class-level references to `PositionUtil`, but neither calls `getPositionsStream()`. Since `getLatestPositions()` is outside the scope, only precautionary testing is proposed.

### Possible discovered impact (DIS)

**Database indexing and schema migrations** (`schema/changelog-6.8.0.xml:10–44`).

For PostgreSQL with TimescaleDB available, this migration converts `tc_positions` and `tc_events` into hypertables and creates indexes.

Large offsets or changes to fast report processing may increase query costs. If performance testing reveals inefficiencies, additional indexes or a migration may be needed. These changes are outside the CIS and may not be identified through Java reference searches, making them a possible DIS.

`DatabaseStorage.formatOrder()` uses different pagination syntax for SQL Server and other databases (`DatabaseStorage.java:370–395`). C13 already covers cross-database testing, so DatabaseStorage is not a DIS.

The FPIS and DIS remain unconfirmed until implementation and testing are completed.

## B5. Effort, risk and tool reflection

### Impact estimation

| Measure                                  | Estimate                      |
| ---------------------------------------- | ----------------------------- |
| SIS                                      | 7 entries (S1–S7)             |
| Entries to modify                        | 18 entries (S1–S7, C1–C11)    |
| Retest-only entries                      | 11 entries (C12–C22)          |
| Retest candidates excluding likely FPIS  | 9 entries (C12–C18, C21–C22)  |
| Likely false positives within retest set | 2 entries (C19–C20)           |
| Total CIS                                | 29 entries, including the SIS |
| Existing files to modify                 | 15 files (estimated)          |
| Maximum identified ripple level          | Level 2                       |

Counts refer to analysis IDs, not unique classes or files. Several IDs share a file or group related components. Retest-only excludes testing of modified components. Estimates follow the design assumptions in B3.

### Effort estimation

| Activity                                     | Estimated effort                  |
| -------------------------------------------- | --------------------------------- |
| Implement historical position pagination     | 3–4 hours                         |
| Update dependent methods                     | 2–3 hours                         |
| Implement fast trip and stop pagination      | 5–8 hours                         |
| Develop tests and perform regression testing | 5–7 hours                         |
| Update API documentation and verify changes  | 1–2 hours                         |
| **Total**                                    | **16–24 hours (2–3 person-days)** |

One person-day equals eight working hours. Storage ordering, filtering or performance changes may increase the estimate.

### Risk assessment

**Risk level: Medium.**

Existing storage support reduces implementation effort under the positive-limit assumption. Shared methods and fast report accuracy remain the main concerns.

| Risk                   | Description                                                                                               |
| ---------------------- | --------------------------------------------------------------------------------------------------------- |
| Shared dependencies    | Changes to position retrieval may affect reports, exports and cache initialisation.                       |
| Report accuracy        | Incorrect pagination may disrupt movement-event pairing, boundary positions and report calculations.      |
| Storage consistency    | DatabaseStorage and MemoryStorage handle nonzero offsets differently when the limit is zero.              |
| Backward compatibility | Requests without pagination must retain existing behaviour.                                               |
| Pagination consistency | Unstable ordering or incorrect per-device pagination may cause missing or duplicate records across pages. |
| Access control         | Existing permissions and accessible-device restrictions must be preserved.                                |
| Performance            | Large offsets and repeated report calculations may increase processing costs.                             |

**Proposed regression testing:**

- Validate pagination defaults, invalid values, boundaries and empty results.
- Verify successive pages, records with identical timestamps and multiple accessible devices or groups.
- Verify report.maxPositions, report.fastThreshold and geofence filtering behaviour.
- Verify movement-event pairing, boundary positions and fast report calculations.
- Verify supported SQL dialects and storage pagination behaviour.
- Verify slow reports, latest-position retrieval, position-ID retrieval and existing exports.
- Verify cache initialisation and existing permission checks.

### Tool reflection

| Tool                                           | Strength                                                                                       | Limitation                                                                   |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| VS Code Find All References and Call Hierarchy | Identifies direct and indirect method dependencies.                                            | May miss runtime dependencies or include unrelated class-level references.   |
| VS Code Text Search                            | Identifies pagination parameters, configuration settings and storage-related code.             | Text matches do not necessarily indicate actual dependencies.                |
| Git History                                    | Identifies historical co-changes related to position limits and report generation.             | Previous co-changes do not guarantee current impacts.                        |
| AI Coding Assistant (ChatGPT)                  | Clarifies technical findings, cross-checks dependencies and generates the ripple effect graph. | Findings may be inaccurate and require independent source-code verification. |

Actual effort and impacts can only be confirmed during implementation and testing.
