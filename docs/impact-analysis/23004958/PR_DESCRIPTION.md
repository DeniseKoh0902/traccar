# CR: Fix pagination for reports and positions when limit and offset are ignored (#5871)

**Student:** Tan Wei Qi (23004958)

**Issue:** [traccar/traccar#5871](https://github.com/traccar/traccar/issues/5871)

**Repository:** [DeniseKoh0902/traccar](https://github.com/DeniseKoh0902/traccar)

**Analysis baseline:** [`8f3d57528`](https://github.com/DeniseKoh0902/traccar/commit/8f3d575283943e17b488f4a2696af4fbc3d164cd)

This pull request presents the impact analysis of the proposed pagination CR. No production code has been modified.

# Part A: Impact Analysis in the Maintenance Process

## A1. Describe and classify the CR

**CR:** At the analysis baseline, the historical positions, trips and stops API endpoints do not declare `limit` and `offset` query parameters. This CR introduces pagination support for historical positions and fast trip and stop reports.

**Issue:** [Traccar Issue #5871](https://github.com/traccar/traccar/issues/5871).

**Current behaviour (evidence):**

- `PositionResource.getJson()` applies `report.maxPositions` to historical position queries instead of accepting client pagination parameters (`PositionResource.java:73–106`).
- `ReportResource.getTrips()` and `getStops()` do not declare `limit` or `offset` (`ReportResource.java:276–286, 316–326`).

**Proposed scope:**

- `/api/positions` — Historical positions.
- `/api/reports/trips` — Fast trip reports.
- `/api/reports/stops` — Fast stop reports.

For this CR, pagination support is limited to the specified retrieval paths. Slow reports, retrieval by position IDs, latest-position retrieval and existing exports will retain their current behaviour. The [maintainer’s discussion in Issue #5871](https://github.com/traccar/traccar/issues/5871#issuecomment-6908025295) supports limiting report pagination to the fast path. Although upstream PR #6126 subsequently addressed position pagination, this analysis concerns the earlier baseline `8f3d57528`.

**Classification: Corrective Maintenance (ISO/IEC 14764).**

Clients supplying `limit` and `offset` to the affected endpoints receive results without the requested pagination. This CR is classified as corrective because it addresses the reported unexpected behaviour. Since these parameters were not documented for the affected endpoints at the baseline, the proposed fix also extends the API’s supported behaviour.

## A2. Position impact analysis in the maintenance process

**Process model:** ISO/IEC 14764.

**Phase:** Problem and Modification Analysis, before Modification Implementation.

**Input:**

- The identified and classified CR (Issue #5871).
- Existing source code, API documentation (`openapi.yaml`), configuration settings and Git history.
- Existing retrieval and pagination behaviour of the positions, trips and stops endpoints.

**Decision supported:**

- Whether to approve the CR based on its estimated effort, impact and risk.
- Which components require modification or regression testing.
- How to reuse existing storage pagination support for historical positions and introduce pagination for event-based fast trip and stop reports.

## A3. Define the impact sets

| Impact Set                           | Definition                                                                      | For this CR                                                                                                                      |
| ------------------------------------ | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **SIS – Starting Impact Set**        | Components initially expected to be impacted by the CR.                         | PositionResource, PositionUtil, ReportResource, TripsReportProvider, StopsReportProvider, ReportUtils and openapi.yaml (see B1). |
| **CIS – Candidate Impact Set**       | Components estimated to be impacted through impact analysis, including the SIS. | All components identified in B3, including report providers, export providers, storage components and CacheManager.              |
| **AIS – Actual Impact Set**          | Components actually changed during CR implementation.                           | Not yet confirmed. Expected to include the SIS and dependent components requiring modification.                                  |
| **FPIS – False Positive Impact Set** | Components predicted to be impacted but not actually impacted by the CR.        | Likely examples are AsyncSocket and DevicesReportProvider, which use an unaffected method in PositionUtil.                       |
| **DIS – Discovered Impact Set**      | Components outside the CIS discovered to be impacted during implementation.     | Possible additional database indexing or schema migration changes required for pagination performance (see B4).                  |

The AIS, FPIS and DIS remain unconfirmed because the CR has not been implemented.

## A4. Traceability vs dependency analysis

**Traceability analysis** examines relationships between software artefacts throughout the software life cycle.

- **Horizontal traceability:** Links different types of artefacts, such as Issue #5871, API documentation (`openapi.yaml`), source code and test cases.
- **Vertical traceability:** Links artefacts within the same model, such as API resources, report providers and storage components within the source code.

**Dependency analysis** examines how software components depend on one another through method calls, shared data, inheritance and configuration. For example, `PositionResource.getJson()` calls `PositionUtil.getPositionsStream()`, which uses `Order` to specify the query limit.

**Selected approach: Dependency analysis.**

No formal traceability matrix for pagination was identified in the analysed repository. Although Issue #5871 and `openapi.yaml` help identify the affected API endpoints, they do not fully describe the underlying implementation dependencies.

Therefore, dependency analysis is the main approach for identifying components affected by the pagination CR.

# Part B: Performing the Impact Analysis

## B1. Identify the Starting Impact Set (SIS)

The SIS was identified by reviewing Issue #5871, searching for the affected API endpoints and tracing their implementation in the source code.

All file paths are relative to the repository root. Line numbers refer to commit `8f3d57528`.

| ID  | Component                                                 | File path                                                                     | Expected change                                                                                                                    | How found                                             |
| --- | --------------------------------------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| S1  | PositionResource.getJson()                                | `src/main/java/org/traccar/api/resource/PositionResource.java:73–106`         | Accept and validate limit and offset for historical positions while preserving report.maxPositions and existing permission checks. | Keyword search for @Path("positions").                |
| S2  | PositionUtil.getPositionsStream()                         | `src/main/java/org/traccar/helper/model/PositionUtil.java:63–71`              | Add an offset parameter and pass both pagination values to Order.                                                                  | Traced the method call from S1.                       |
| S3  | ReportResource.getTrips() and getStops()                  | `src/main/java/org/traccar/api/resource/ReportResource.java:276–286, 316–326` | Accept, validate and pass pagination parameters to the respective report providers.                                                | Keyword search for @Path("trips") and @Path("stops"). |
| S4  | TripsReportProvider.getObjects()                          | `src/main/java/org/traccar/reports/TripsReportProvider.java:58–68`            | Support pagination of combined fast trip records across selected accessible devices.                                               | Traced the method call from getTrips().               |
| S5  | StopsReportProvider.getObjects()                          | `src/main/java/org/traccar/reports/StopsReportProvider.java:58–68`            | Support pagination of combined fast stop records across selected accessible devices.                                               | Traced the method call from getStops().               |
| S6  | ReportUtils.detectTripsAndStops() and fastTripsAndStops() | `src/main/java/org/traccar/reports/common/ReportUtils.java:345–354, 473–527`  | Support fast report pagination while preserving complete movement-event pairing and existing slow report behaviour.                | Traced calls from S4 and S5 and reviewed Issue #5871. |
| S7  | API documentation                                         | `openapi.yaml:1137, 2799, 2916`                                               | Document pagination parameters, defaults, validation rules and supported retrieval paths.                                          | Reviewed the API specification.                       |

**API specification:** [openapi.yaml at 8f3d57528](https://github.com/DeniseKoh0902/traccar/blob/8f3d57528/openapi.yaml).

The proposed design extends existing method signatures to support pagination. For fast reports, page boundaries must correspond to valid trip or stop records, not arbitrary movement-event boundaries. The proposed pagination contract applies across combined results from accessible devices, rather than independently to each device. The implementation must preserve event pairing, boundary positions and report calculations; it should not assume that slicing a fully calculated collection improves server-side performance.

`Order` and `DatabaseStorage` are excluded from the SIS because their existing pagination support can be reused under the positive-limit assumption stated in B3. Both are included in the CIS for regression testing.

## B2. Dependency analysis with tools

Static analysis, text search, Git history and AI-assisted analysis were used to identify potential dependencies and ripple effects of the pagination CR.

### Tool 1: VS Code Find All References and Call Hierarchy (Static Analysis)

**Figure 1 — References to getPositionsStream()**

![Figure 1 — References to getPositionsStream()](./01-getPositionsStream.png)
Find All References identifies 12 results across nine files, including one declaration and 11 calls. The method is shared by historical position retrieval, report generation and export providers. Extending its signature requires updating the existing callers.

**Figure 2 — References to detectTripsAndStops()**

![Figure 2 — References to detectTripsAndStops()](./02-detectTripsAndStops.png)

The search identifies six results across four files, including one declaration and five call sites in the trips and stops report providers and ExcelExportTest. These dependencies must be considered when introducing fast report pagination while preserving existing Excel export behaviour.

**Figure 3 — References to PositionUtil**

![Figure 3 — References to PositionUtil](./03-PositionUtil.png)

The class-level search identifies 35 results across 13 files. However, not all references indicate dependencies on the affected method. AsyncSocket (C19) and DevicesReportProvider (C20) call `getLatestPositions()` rather than `getPositionsStream()`. Therefore, they are likely false positives.

**Figure 4 — Call Hierarchy of getPositionsStream()**
![Figure 4 — Call Hierarchy](./04-getPositionsStream-call-hierarchy.png)

The Call Hierarchy identifies 10 direct calling methods. Expanding `getPositionsStreamWithExtra()` reveals an indirect dependency on `CacheManager.addDevice()`.

**Impact path:** getPositionsStream() (S2) → getPositionsStreamWithExtra() (C1) → CacheManager.addDevice() (C15).

This identifies a Level 2 impact that requires regression testing of cache initialisation.

Find All References counts individual call sites, whereas Call Hierarchy groups calls by their calling methods. A single method may contain multiple calls to the same method.

Figure 4 annotations were updated to match the final CIS numbering. The original IDE output remains unchanged.

### Tool 2: VS Code Text Search (Data and Configuration Dependency)

**Figure 5 — Search for Pagination Query Parameters**

![Figure 5 — Pagination Query Parameters](./05-queryparam-search.png)
The regular expression `QueryParam\("(limit|offset)"\)` identifies eight results across four Java files. Neither PositionResource nor ReportResource appears in the results. Source inspection confirms that the affected endpoints do not declare these pagination parameters.

Further source code inspection identifies the following dependencies:

| Component                              | Finding                                                                                                          |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| REPORT_MAX_POSITIONS (C22)             | Controls the existing position retrieval limit; defaults to 50,000, with zero disabling the limit.               |
| REPORT_FAST_THRESHOLD (C22)            | Selects fast processing when the requested duration exceeds the threshold; defaults to 86,400 seconds (one day). |
| PositionUtil.getPositionsStream() (S2) | Passes a limit to Order without an explicit offset.                                                              |
| Order (C12)                            | Already supports both limit and offset.                                                                          |
| DatabaseStorage.formatOrder() (C13)    | Applies the offset only when the limit is greater than zero.                                                     |
| MemoryStorage.getObjectsStream() (C14) | Applies positive offsets and limits independently.                                                               |
| openapi.yaml (S7)                      | Does not document pagination parameters for the three affected endpoints.                                        |

These findings identify existing pagination support that can be reused and storage and configuration behaviour that requires regression testing.

### Tool 3: Git History (Co-change Analysis)

**Figure 6 — Previous Position Limit Implementation**

![Figure 6 — Previous Position Limit Implementation](./06-git-show-db5bb1ce1.png)

**Command:** `git --no-pager show --stat db5bb1ce1`

Commit [`db5bb1ce1`](https://github.com/DeniseKoh0902/traccar/commit/db5bb1ce1277717b53849710cfd82d16f51520cf), titled "Limit number of positions in reports", modified 12 files with 52 insertions and 20 deletions. The affected files include position utilities, report providers, export providers, configuration and tests.

This provides historical evidence of potential ripple effects when extending position pagination.

**Figure 7 — Git History of PositionUtil**

![Figure 7 — Git History of PositionUtil](./07-git-log-PositionUtil.png)

**Command:** `git --no-pager log --oneline 8f3d57528 -- src/main/java/org/traccar/helper/model/PositionUtil.java`

The history identifies commit `db5bb1ce1`, which introduced the position limit functionality. This provides a relevant precedent for introducing offset support.

**Figure 8 — Git History of ReportUtils**

![Figure 8 — Git History of ReportUtils](./08-git-log-ReportUtils.png)

**Command:** `git --no-pager log --oneline 8f3d57528 -- src/main/java/org/traccar/reports/common/ReportUtils.java`

The history identifies commit [`81b3df465`](https://github.com/DeniseKoh0902/traccar/commit/81b3df465cefa6a6aa25334d79c7a2509dfb26d0), titled "Add fast trips and stops", which introduced fast report functionality.

Historical co-change findings were cross-checked against static analysis and the source code. Historical co-changes alone do not confirm current dependencies.

### Tool 4: AI Coding Assistant (ChatGPT)

ChatGPT was used to clarify technical findings, cross-check dependencies and generate the ripple effect graph.

**Figure 9 — AI-Assisted Impact Analysis Prompt**

![Figure 9 — AI-Assisted Impact Analysis Prompt](./09-ai-prompt.png)

**Prompt used:**

I am performing impact analysis for Traccar Issue #5871: Fix pagination for reports and positions when limit and offset are ignored.

Based on the source code and my existing dependency analysis:

1. Clarify how limit and offset are currently handled in position retrieval and fast trip and stop reports.
2. Verify the identified SIS, CIS, dependency relationships and ripple levels.
3. Confirm which components require modification or regression testing.
4. Identify likely false positives and possible missing impacts.
5. Generate a ripple effect graph based on the verified SIS and CIS, with clearly labelled dependency relationships and ripple levels.

Ensure the findings are supported by the repository source code and existing analysis evidence.

Repository: https://github.com/DeniseKoh0902/traccar.git

Analysis baseline: 8f3d57528.

**Purpose:**

- Clarify existing pagination behaviour.
- Cross-check dependencies and ripple levels.
- Identify potential false positives and missing impacts.
- Generate the ripple effect graph.

AI findings were cross-checked against the source code and other tool outputs. Components identified through AI-assisted analysis are marked **(AI)** in the CIS table.

**Verified AI findings:**

- `DatabaseStorage` applies the offset only when the limit is greater than zero (`DatabaseStorage.java:370–395`).
- `MemoryStorage` applies positive offsets and limits independently (`MemoryStorage.java:70–74`).
- Fast trip and stop processing retrieves movement events from `tc_events` and constructs report records using movement-event pairing and boundary positions (`ReportUtils.java:473–527`).

These findings were verified against the source code before being included in the analysis.

## B3. Candidate Impact Set (CIS) with ripple levels

The CIS was derived from the SIS using static analysis, text search, Git history and AI-assisted analysis. Identified dependencies were cross-checked against the source code.

**Ripple levels:**

- **Level 0:** Components in the SIS.
- **Level 1:** Components directly dependent on or directly associated with the SIS through relevant call, data or configuration relationships.
- **Level 2:** Components indirectly associated with the SIS through Level 1 components.

Supporting data and configuration dependencies are included for regression testing, even when they do not directly call the affected methods.

| ID    | Component                                                                      | Dependency type              | Level | How found                               | Required action                                                                                                |
| ----- | ------------------------------------------------------------------------------ | ---------------------------- | ----- | --------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| S1–S7 | All SIS components (B1)                                                        | Starting set                 | 0     | CR and source inspection                | **Modify:** Implement and document pagination.                                                                 |
| C1    | PositionUtil.getPositionsStreamWithExtra()                                     | Call                         | 1     | Find All References, Call Hierarchy     | **Modify:** Pass offset 0 to preserve existing behaviour.                                                      |
| C2    | RouteReportProvider.getObjects() and getExcel()                                | Call, co-change              | 1     | Find All References, Git History        | **Modify:** Retain the existing limit and pass offset 0.                                                       |
| C3    | CsvExportProvider                                                              | Call, co-change              | 1     | Find All References, Git History        | **Modify:** Retain the existing limit and pass offset 0 to preserve CSV export behaviour.                      |
| C4    | GpxExportProvider                                                              | Call, co-change              | 1     | Find All References, Git History        | **Modify:** Retain the existing limit and pass offset 0 to preserve GPX export behaviour.                      |
| C5    | KmlExportProvider                                                              | Call, co-change              | 1     | Find All References, Git History        | **Modify:** Retain the existing limit and pass offset 0 to preserve KML export behaviour.                      |
| C6    | SummaryReportProvider                                                          | Call, co-change              | 1     | Find All References, Git History        | **Modify:** Retain the existing limit and pass offset 0.                                                       |
| C7    | CombinedReportProvider                                                         | Call, co-change              | 1     | Find All References, Git History        | **Modify:** Retain the existing limit and pass offset 0.                                                       |
| C8    | ReportUtils.slowTripsAndStops()                                                | Call, co-change              | 1     | Find All References, Git History        | **Modify:** Pass offset 0 and preserve slow report behaviour.                                                  |
| C9    | TripsReportProvider.getExcel() and StopsReportProvider.getExcel()              | Call                         | 1     | Find All References                     | **Modify:** Update calls to preserve existing unpaginated Excel exports.                                       |
| C10   | ExcelExportTest                                                                | Call                         | 1     | Find All References                     | **Modify:** Update the affected detectTripsAndStops() test stub.                                               |
| C11   | ReportUtilsTest                                                                | Call                         | 2     | Source inspection                       | **Modify:** Retain existing slow report tests and add fast report pagination tests.                            |
| C12   | Order                                                                          | Data                         | 1     | Text Search, source inspection          | **Retest only:** Verify existing limit and offset handling.                                                    |
| C13   | DatabaseStorage                                                                | Data                         | 2     | Text Search, source inspection          | **Retest only:** Verify SQL pagination under the positive-limit assumption.                                    |
| C14   | MemoryStorage                                                                  | Data                         | 2     | Text Search, source inspection          | **Retest only:** Verify offset and limit handling and consistency with DatabaseStorage for supported requests. |
| C15   | CacheManager.addDevice()                                                       | Call                         | 2     | Call Hierarchy                          | **Retest only:** Verify cache initialisation through getPositionsStreamWithExtra().                            |
| C16   | ReportResource (existing route, summary, combined and trip/stop Excel methods) | Call                         | 2     | Source inspection                       | **Retest only:** Verify existing report and Excel endpoint behaviour.                                          |
| C17   | PositionResource (CSV, GPX and KML export methods)                             | Call                         | 2     | Source inspection                       | **Retest only:** Verify existing export endpoint behaviour.                                                    |
| C18   | GpxExportProviderTest, KmlExportProviderTest                                   | Call, co-change              | 2     | Git History, source inspection          | **Retest only:** Verify existing GPX and KML export results.                                                   |
| C19   | AsyncSocket                                                                    | Call (class-level reference) | 1\*   | Find All References                     | **Retest only (likely FPIS):** Calls an unaffected method.                                                     |
| C20   | DevicesReportProvider                                                          | Call (class-level reference) | 1\*   | Find All References                     | **Retest only (likely FPIS):** Calls an unaffected method.                                                     |
| C21   | tc_events (AI)                                                                 | Data                         | 1     | AI-assisted analysis, source inspection | **Retest only:** Verify movement-event retrieval and pairing.                                                  |
| C22   | Keys.REPORT_MAX_POSITIONS; Keys.REPORT_FAST_THRESHOLD                          | Configuration                | 1     | Text Search, Git History                | **Retest only:** Verify existing position limit and report processing configuration.                           |

**Analysis notes:**

- Level 1\* represents class-level screening rather than a confirmed dependency on the affected method.
- C11 is classified as Level 2 through existing calls to C8, `slowTripsAndStops()` (`ReportUtilsTest.java:195, 226, 267, 300`). New fast pagination tests are proposed changes, not existing dependencies.
- C12–C14 represent supporting data dependencies through the Order object and its consumption by the storage implementations.
- C21 and C22 represent supporting data and configuration dependencies, respectively.
- The proposed actions assume existing method signatures are extended. Unaffected callers retain their existing limit values and use offset 0.
- For database-backed historical position retrieval, a nonzero offset must be accompanied by a positive effective limit because DatabaseStorage ignores the offset when the limit is zero. The effective limit must respect report.maxPositions when enabled; requests without pagination must preserve existing behaviour. If unrestricted offset-only queries are required, C13 may also require modification.
- Report pagination must preserve complete movement-event pairing, device access restrictions and existing report calculations.
- Define deterministic ordering, including how records with identical timestamps are ordered, and the position of geofence filtering relative to pagination before implementation. At the baseline, historical positions are ordered by fixTime and geofence filtering occurs after the storage query. Additional storage changes may be needed if the chosen contract requires a secondary ordering key or filtering before pagination.

The CIS contains 29 analysis entries, including S1–S7 and C1–C22. Some entries group related methods or classes.

### Ripple effect graph

**Figure 10 — Ripple Effect Graph of the Pagination CR**

![Figure 10 — Ripple Effect Graph](./10-ripple-graph.png)

The graph illustrates potential impact propagation from the SIS (Level 0) to direct (Level 1) and indirect (Level 2) components. Colours distinguish components requiring modification, regression testing and likely false positives.

The graph was generated with AI assistance based on the verified CIS.

Arrows represent the direction of impact investigation rather than the actual direction of method invocation. Data and configuration arrows identify supporting dependencies. Dashed grey arrows represent class-level screening rather than confirmed method dependencies.

## B4. Check the estimate

### Manual dependency trace

**Impact path:** S2 → C1 → C15 (Level 0 → Level 1 → Level 2).

| Level   | Component                                  | Verified dependency and action                                                                                                                                                                                    |
| ------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0 (S2)  | PositionUtil.getPositionsStream()          | Constructs the position query using Order (PositionUtil.java:63–71). **Modify:** Add offset support.                                                                                                              |
| 1 (C1)  | PositionUtil.getPositionsStreamWithExtra() | Calls getPositionsStream() with limit 0 to retrieve positions within the specified time range (PositionUtil.java:59). **Modify:** Pass offset 0 while retaining the existing limit to preserve current behaviour. |
| 2 (C15) | CacheManager.addDevice()                   | Calls getPositionsStreamWithExtra() during cache initialisation when REPORT_TRIP_NEW_LOGIC is enabled (CacheManager.java:150–156). **Retest only:** Verify cache initialisation and existing position retrieval.  |

This trace confirms an indirect dependency between `PositionUtil.getPositionsStream()` and `CacheManager.addDevice()`. Although CacheManager does not require direct modification under the proposed design, regression testing is necessary to ensure cache initialisation remains unaffected.

### Likely false positives (FPIS)

| ID  | Component             | Justification                                                                                    |
| --- | --------------------- | ------------------------------------------------------------------------------------------------ |
| C19 | AsyncSocket           | Calls getLatestPositions() when a WebSocket connection opens (AsyncSocket.java:69).              |
| C20 | DevicesReportProvider | Calls getLatestPositions() to retrieve current device positions (DevicesReportProvider.java:57). |

Both components were identified through class-level references to PositionUtil. Neither calls the affected `getPositionsStream()` method.

As `getLatestPositions()` is outside the proposed change scope, both components are considered likely false positives. Precautionary regression testing is proposed, but no modification is expected.

### Possible discovered impact (DIS)

**Database indexing and schema migrations** (`schema/changelog-6.8.0.xml:10–44`).

The existing migration conditionally converts `tc_positions` and `tc_events` into TimescaleDB hypertables when PostgreSQL and the TimescaleDB extension are available. It also creates additional indexes.

Large offsets may increase the cost of historical position queries. Changes to fast report processing may also affect event query performance.

Additional indexing or a new schema migration may be required if performance testing identifies inefficiencies.

This is a possible DIS because the additional indexing or migration changes are not included in the current CIS. Static Java reference searches do not directly identify all database performance dependencies.

`DatabaseStorage.formatOrder()` generates different pagination SQL syntax for Microsoft SQL Server and other databases (`DatabaseStorage.java:370–395`). Cross-database regression testing is included under C13. Therefore, DatabaseStorage is already in the CIS and is not a DIS.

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

The counts refer to analysis IDs, not unique classes or files. Some entries group related methods or components, and several entries refer to the same source file. The retest-only count excludes testing of modified components. The estimates assume the signature changes and storage support described in B3.

### Effort estimation

| Activity                                     | Estimated effort                  |
| -------------------------------------------- | --------------------------------- |
| Implement historical position pagination     | 3–4 hours                         |
| Update dependent methods                     | 2–3 hours                         |
| Implement fast trip and stop pagination      | 5–8 hours                         |
| Develop tests and perform regression testing | 5–7 hours                         |
| Update API documentation and verify changes  | 1–2 hours                         |
| **Total**                                    | **16–24 hours (2–3 person-days)** |

The estimate assumes eight working hours per person-day. Additional effort may be required if the selected pagination contract requires changes to storage ordering, filtering or database performance.

### Risk assessment

**Risk level: Medium.**

Existing storage pagination support reduces implementation complexity under the positive-limit assumption. However, the affected methods are shared by several components and fast report pagination must preserve report accuracy.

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

The estimates are based on the proposed implementation and verified dependencies. Actual effort and impacts can only be confirmed during implementation and testing.
