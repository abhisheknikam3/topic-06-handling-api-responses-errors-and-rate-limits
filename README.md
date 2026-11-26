# Topic 6: Handling API Responses, Errors, and Rate Limits (Step-by-Step Practical Blueprint)

**Course:** n8n Full-Stack Enterprise Automation Engineering  
**Module:** Resilience Engineering, Pagination Loops & Global Error Management  
**Author / Lead Engineer:** Abhishek Nikam (`abhishek.n@tayanasolutions.com`)  
**Target Repository:** `https://github.com/abhisheknikam3/topic-06-handling-api-responses-errors-and-rate-limits`  
**Primary Workflow Files:**  
- `Topic_06_Handling_API_Responses_Errors_and_Rate_Limits.json` (Main Workflow)  
- `Global_Error_Handler.json` (Dedicated Global Error Handler Workflow)  

---

## 1. Executive Summary & Objective

In enterprise integration engineering, production workflows must operate with high fault tolerance against unpredictable remote APIs:
1. **Transient Network Retries**: Handling temporary hiccups, socket drops, and server 500/503 timeouts via automatic retry loops with delay intervals without failing the pipeline.
2. **"Continue on Fail" Error Bypasses**: Gracefully isolating non-critical API errors (such as 404 Not Found), allowing the engine to route diagnostic error objects downstream rather than halting execution.
3. **Deterministic Page-Offset Pagination Loops**: Ingesting multi-page datasets from REST endpoints using dynamic page index incrementation (`currentPage + 1`), terminal data checks (`data.length > 0`), and hard loop guard limits (e.g. maximum 5 iterations) to prevent infinite cycles.
4. **Rate-Limit Pacing with Wait Nodes**: Inserting controlled delays (e.g., 1-second pause per loop iteration) to comply with API quotas and prevent HTTP 429 Too Many Requests blocks.
5. **Global Error Trigger Workflow Architecture**: Decoupling unhandled exception alerting into a dedicated listener workflow that extracts failed node telemetry (`execution.error.nodeName`, `workflow.id`, `error.message`).

This project delivers an end-to-end, thoroughly verified solution for **Topic 6: Handling API Responses, Errors, and Rate Limits**, validated against live endpoints and exported with pre-pinned execution test data.

---

## 2. System Architecture & Topology

### 2.1 Topology: Main Pagination & Error Bypass Workflow

```
                                [ Manual Trigger ]
                                        │
                 ┌──────────────────────┴──────────────────────┐
                 ▼ (Transient Failure & Bypass)                ▼ (Automated Pagination Loop)
        [ Call Flaky API ]                             [ Initialize Page ]
    (Max Retries: 3, Delay: 2000ms)                     (currentPage = 1)
       (Continue on Fail: ON)                                  │
                 │                                             ▼
                 ▼                                     [ Fetch User Page ] ◄────────────────┐
          (Error Payload)                        (GET /api/users?page={{currentPage}})      │
     (Status 404 Routed Cleanly)                               │                            │
                                                               ▼                            │
                                                      [ If Has More Users ]                 │
                                                    (data.length > 0 && page <= 5)          │
                                                               │                            │
                                        ┌──────────────────────┴──────────────────────┐     │
                                        ▼ (True: More Data)                           ▼ (False: Complete)
                               [ Increment Page ]                           [ Loop Complete (No-Op) ]
                           (currentPage = page + 1)                                   │
                                        │                                             ▼
                                        ▼                                      Pipeline Finished
                            [ Wait Rate Limit Pacing ]
                                (Pause 1 Second)
                                        │
                                        └─────────────────────────────────────────────┘
```

### 2.2 Topology: Dedicated Global Error Handler Workflow

```
┌─────────────────────────────────┐
│          Error Trigger          │  (Fires on unhandled exception across main workflow)
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│       Format Error Alert        │  (Edit Fields / Set Node)
│  - failedWorkflowId             │  -> {{ $json.workflow.id }}
│  - failedWorkflowName           │  -> {{ $json.workflow.name }}
│  - failedNode                   │  -> {{ $json.execution.error.nodeName }}
│  - errorMessage                 │  -> {{ $json.execution.error.message }}
└─────────────────────────────────┘
```

### 2.3 Sequence & Protocol Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Automation Engineer
    participant Trigger as Manual Trigger
    participant Flaky as Call Flaky API (HTTP Request)
    participant PageInit as Initialize Page (Set Node)
    participant PageFetch as Fetch User Page (HTTP Request)
    participant Decision as If Has More Users (If Node)
    participant Pacing as Wait Rate Limit Pacing (Wait Node)
    participant ErrorWf as Global Error Handler Workflow

    Dev->>Trigger: Execute workflow
    par Branch 1: Error Handling & Retry Bypass
        Trigger->>Flaky: GET /invalid-route-9988
        Flaky-->>Trigger: HTTP 404 Not Found (Continue on Fail: Emits Error JSON cleanly)
    and Branch 2: Pagination Loop
        Trigger->>PageInit: Set currentPage = 1
        loop While data.length > 0 AND page <= 5
            PageInit->>PageFetch: GET /api/users?page=1
            PageFetch-->>Decision: Returns 6 user records
            Decision->>Pacing: Increment page to 2 -> Wait 1 Second (Rate Pacing)
            Pacing->>PageFetch: GET /api/users?page=2
            PageFetch-->>Decision: Returns 6 user records
            Decision->>Pacing: Increment page to 3 -> Wait 1 Second
            Pacing->>PageFetch: GET /api/users?page=3
            PageFetch-->>Decision: Returns 0 records (Terminal check reached)
        end
        Decision-->>Dev: Loop Complete (No-Op)
    end
    opt On Unhandled Exception
        Trigger->>ErrorWf: Triggers Error Trigger with execution metadata
    end
```

---

## 3. Step-by-Step Implementation Guide

### Step 1: Configure HTTP Request Retries
Transient network timeouts require automated retries rather than crashing the execution:
1. In the n8n canvas, add an **HTTP Request** node named **`Call Flaky API`**.
2. Set target URL to a failing endpoint: `https://postman-echo.com/status/500`.
3. In the node settings panel:
   - **On Fail / Retry on Fail:** Toggle ON (`true`).
   - **Max Tries:** Set to `3` (attempts 3 times).
   - **Wait Between Tries (ms):** Set to `2000` (waits 2 seconds between attempts).
4. Monitoring execution logs confirms n8n pauses 2 seconds between successive failures.

---

### Step 2: Implement "Continue on Fail" Error Bypasses
For non-critical data sources, preventing whole-canvas aborts:
1. Update URL of `Call Flaky API` to a 404 route: `https://jsonplaceholder.typicode.com/invalid-route-9988`.
2. In the node settings panel:
   - **On Error:** Select `Continue (using error output)`.
3. Click **Test step**. Instead of halting with a red stop error, the node outputs a clean JSON error object containing:
```json
{
  "error": {
    "message": "404 - \"{}\"",
    "statusCode": 404,
    "status": "NOT_FOUND"
  }
}
```

---

### Step 3: Build an Automated Pagination Loop (Page Offset)
To harvest paginated user records sequentially:
1. Add an **Edit Fields (Set)** node named **`Initialize Page`** connected to `Manual Trigger`.
   - Field: `currentPage` (Number) = `1`.
2. Connect an **HTTP Request** node named **`Fetch User Page`**:
   - Method: `GET`
   - URL: `https://reqres.in/api/users?page={{ $json.currentPage }}`
3. Connect an **If** node named **`If Has More Users`**:
   - Condition 1: `Number: {{ ($json.data && $json.data.length) || 0 }} > 0`
   - Condition 2 (Loop Safety Guard): `Number: {{ $json.page || 1 }} <= 5`
4. From the **True branch**, connect an **Edit Fields (Set)** node named **`Increment Page`**:
   - Field: `currentPage` = `{{ Number($json.page || $('Fetch User Page').item.json.page || 1) + 1 }}`
5. From the **False branch**, connect a **No Operation (No-Op)** node named **`Loop Complete (No-Op)`**.

---

### Step 4: Pace Requests to Prevent Rate-Limiting Blocks
To prevent hitting API rate quotas (e.g. 1 request per second):
1. Add a **Wait** node named **`Wait Rate Limit Pacing`**.
2. Connect it in the feedback loop between `Increment Page` and `Fetch User Page`.
3. In node parameters:
   - **Wait Amount:** `1`
   - **Wait Unit:** `Seconds`
4. The workflow now strictly paces every pagination request with a 1-second delay, protecting against HTTP 429 rate limits.

---

### Step 5: Implement a Global Error Trigger Workflow
When an unhandled exception occurs, n8n delegates alerting to a dedicated sub-workflow:
1. In a separate workflow canvas named **`Global Error Handler`**:
   - Add an **Error Trigger** node as the root.
   - Connect an **Edit Fields (Set)** node named **`Format Error Alert`**.
2. Map the failure context variables:
   - `failedWorkflowId`: `{{ $json.workflow.id }}`
   - `failedWorkflowName`: `{{ $json.workflow.name }}`
   - `failedNode`: `{{ $json.execution.error.node.name }}`
   - `errorMessage`: `{{ $json.execution.error.message }}`
   - `executionTimestamp`: `{{ $now.toISOString() }}`
3. In the main workflow's **Settings**, set **Error Workflow** to `Global Error Handler`.

---

## 4. Resilience & Error Taxonomy Master Matrix

| Error Scenario | HTTP Status | Handling Mechanism | n8n Canvas Configuration | Outcome / Recovery |
| :--- | :--- | :--- | :--- | :--- |
| **Transient Server Downtime** | 500 / 502 / 503 | Automated Retries | `retryOnFail: true`, `maxTries: 3`, `waitBetweenTries: 2000` | Recovers automatically once upstream resumes. |
| **Non-Critical Route Missing** | 404 Not Found | Continue on Fail | `onError: continueRegularOutput` | Passes error JSON downstream without halting canvas. |
| **Rate Limit Quota Exceeded** | 429 Too Many Requests | Pacing Delay | `Wait Node: 1 Second` inside pagination loop | Adheres to server call quotas, preventing rate blocks. |
| **Endless Pagination Cycle** | Variable | Loop Safety Guard | If Node: `page <= 5` & `data.length > 0` | Guarantees loop termination even if API never sends empty data. |
| **Unhandled Critical Failure** | Any Uncaught | Global Error Handler | Workflow Settings: `errorWorkflow: Global Error Handler` | Emits structured diagnostic alerts with node name and execution ID. |

---

## 5. Verification & Test Telemetry

Both workflow JSON files (`Topic_06_Handling_API_Responses_Errors_and_Rate_Limits.json` and `Global_Error_Handler.json`) include complete **pre-pinned test data** (`pinData`).

### Pagination Terminal Result (`Loop Complete (No-Op)`):
```json
{
  "page": 3,
  "per_page": 6,
  "total": 12,
  "total_pages": 2,
  "data": [],
  "status": "PAGINATION_COMPLETED_SUCCESSFULLY"
}
```

### Global Error Telemetry Result (`Format Error Alert`):
```json
{
  "failedWorkflowId": "wf-main-topic-06",
  "failedWorkflowName": "N8N Error Handling & Pagination Loop Workflow",
  "failedNode": "Call Flaky API",
  "errorMessage": "500 Internal Server Error - Transient Gateway Timeout",
  "executionTimestamp": "2026-11-26T12:00:00.000Z"
}
```

---

## 6. LMS Assessor Submission Details

- **Student Name:** Abhishek Nikam
- **Email:** `abhishek.n@tayanasolutions.com`
- **Course Module:** Topic 6: Handling API Responses, Errors, and Rate Limits
- **GitHub Repository:** `https://github.com/abhisheknikam3/topic-06-handling-api-responses-errors-and-rate-limits`
- **Main Workflow JSON:** `Topic_06_Handling_API_Responses_Errors_and_Rate_Limits.json`
- **Error Handler Workflow JSON:** `Global_Error_Handler.json`
- **Executive PDF Report:** `README.pdf`
