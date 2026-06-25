# REF_Invoice_Processing_Bot

## Description

A UiPath RPA automation project built on the **Robotic Enterprise Framework (REFramework)** that automates end-to-end invoice processing using a **Dispatcher–Performer** architecture. The **Dispatcher** connects to a Gmail inbox via IMAP, identifies emails matching specific invoice criteria, downloads PDF invoice attachments, and uploads each file path as a queue item to UiPath Orchestrator. The **Performer** (REFramework State Machine) picks each queue item, extracts structured data from the PDF invoice using regex-based text parsing, performs multi-level business rule validations (math totals, date logic, PO number presence, line-item calculations), and writes the results to a structured Excel output report — all with built-in retry logic, exception handling, and comprehensive logging.

---

## Architecture & Framework

This project is built using the **UiPath Robotic Enterprise Framework (REFramework)**.

- Built on top of the *Transactional Business Process* template
- Uses a **State Machine** layout for the phases of the automation project
- Implements a **Dispatcher–Performer** pattern via Orchestrator Queues
- Offers high-level logging, exception handling, and recovery
- Keeps external settings in `Config.xlsx` and Orchestrator assets
- Retrieves email credentials securely from Orchestrator Credential assets
- Takes screenshots in case of system exceptions

---

## High-Level Architecture

```mermaid
flowchart LR
    subgraph Dispatcher ["Dispatcher (Dispatcher.xaml)"]
        A["📧 Fetch Emails\n(Gmail IMAP)"] --> B["🔍 Filter by\nSubject & Attachments"]
        B --> C["💾 Save PDF\nAttachments"]
        C --> D["📤 Add Each File\nto Orchestrator Queue"]
    end

    subgraph Orchestrator ["UiPath Orchestrator"]
        E[("🗄️ Queue\n(Invoice File Paths)")]
    end

    subgraph Performer ["Performer (Main.xaml — REFramework)"]
        F["📥 Get Transaction\nItem from Queue"] --> G["📄 Read PDF Text\n& Extract Data"]
        G --> H["✅ Validate\nInvoice Data"]
        H --> I["📊 Write Results\nto Excel Report"]
        I --> J["✔️ Set Transaction\nStatus"]
    end

    D --> E
    E --> F
```

---

## Detailed Process Flow

### Dispatcher Flow

```mermaid
flowchart TD
    Start([Start Dispatcher]) --> Init["Load Config\n(Config.xlsx)"]
    Init --> SetPath["Set Input Folder Path\n(from Config)"]

    SetPath --> FolderCheck{"Input Folder\nExists?"}
    FolderCheck -- "Yes" --> Cleanup["Delete Old Folder\n& Re-Create Fresh"]
    FolderCheck -- "No" --> CreateFolder["Create Input\nFolder"]
    Cleanup --> GetCreds
    CreateFolder --> GetCreds

    GetCreds["Get SMTP Credentials\n(Orchestrator Asset)"]
    GetCreds --> Delay["Delay 5 Seconds\n(Throttle)"]
    Delay --> FetchEmails["Fetch Emails via IMAP\n(Gmail Inbox)"]

    FetchEmails --> ForEach["For Each Email\nin Inbox"]

    ForEach --> CheckSubject{"Subject Contains\nInvoice Criteria\n& Has Attachments?"}
    CheckSubject -- "Yes" --> SavePDF["Save PDF Attachments\nto Input Folder"]
    CheckSubject -- "No" --> SkipEmail["Skip Email\n(Log Warning)"]
    SavePDF --> ForEach
    SkipEmail --> ForEach

    ForEach -- "Done" --> EmailFound{"Any Matching\nEmails Found?"}
    EmailFound -- "No" --> ThrowBRE["Throw BusinessRuleException\n(No Invoice Email Found)"]
    EmailFound -- "Yes" --> GetFiles["Get PDF Files\nfrom Input Folder"]

    GetFiles --> HasPDFs{"PDF Files\nExist?"}
    HasPDFs -- "Yes" --> DispatchLoop["For Each PDF File"]
    HasPDFs -- "No" --> ThrowFormat["Throw BusinessRuleException\n(No Valid PDF Attachment)"]

    DispatchLoop --> AddQueue["Add Queue Item\n(FilePath → Orchestrator Queue)"]
    AddQueue --> DispatchLoop

    DispatchLoop -- "Done" --> EndDisp([End Dispatcher])

    style Start fill:#4CAF50,color:#fff
    style EndDisp fill:#4CAF50,color:#fff
    style ThrowBRE fill:#f44336,color:#fff
    style ThrowFormat fill:#f44336,color:#fff
```

---

### Performer Flow (REFramework State Machine)

```mermaid
stateDiagram-v2
    [*] --> Initialize

    Initialize: INITIALIZE PROCESS
    note right of Initialize
        Load Config.xlsx
        Initialize applications
        Kill processes on retry
    end note

    GetTransaction: GET TRANSACTION DATA
    note right of GetTransaction
        Get next Queue Item
        from Orchestrator
    end note

    Process: PROCESS TRANSACTION
    note right of Process
        Read PDF text (Read PDF Text activity)
        Extract data via Regex (Invoice No, Date, Vendor, etc.)
        Clean & validate extracted fields
        Perform math validation (Subtotal + Tax - Discount = Total)
        Perform date validation (Due Date > Invoice Date)
        Check PO Number presence
        Extract & validate line items (Qty x Price = Amount)
        Append results to Output Excel (3 sheets)
        Log processing status with timestamp
    end note

    EndProcess: END PROCESS
    note right of EndProcess
        Close all applications
    end note

    Initialize --> GetTransaction: Success
    Initialize --> [*]: InitializationError (Max Retries)

    GetTransaction --> Process: TransactionItem != Nothing
    GetTransaction --> EndProcess: No More Items

    Process --> GetTransaction: Success / Business Exception
    Process --> Initialize: System Exception (Retry)

    EndProcess --> [*]
```

---

## Extracted Invoice Data Fields

The following fields are extracted from each PDF invoice using **regex-based text parsing**:

| Field | Regex Pattern | Validation |
|---|---|---|
| **Invoice No** | `(?<=Invoice No:\s)[A-Za-z]+-\d{4}-\d{3}` | Required |
| **Invoice Date** | `(?<=Invoice Date:\s)[A-Za-z]+\s\d{1,2},\s\d{4}` | Required — parsed to DateTime |
| **Due Date** | `(?<=Due Date:\s)[A-Za-z]+\s\d{1,2},\s\d{4}` | Required — must be after Invoice Date |
| **PO Number** | `(?<=PO Number:\s)[A-Za-z]+-[A-Za-z]+-\d{4}` | Warning if missing |
| **Vendor** | `TechSolve[\s\S]+?Ltd\.?` | Cleaned (remove INVOICE, newlines, extra spaces) |
| **Client** | `(?<=SHIP TO:\s*\r?\n)([^\r\n]+)` | Extracted from SHIP TO block |
| **Subtotal** | `(?<=Subtotal:\s*\$)[\d,]+\.\d{2}` | Converted to Double |
| **Tax** | `(?<=Tax Amount: \s*\$)[\d,]+\.\d{2}` | Converted to Double |
| **Discount** | `(?<=Discount \(\d+(\.\d+)?%\):\s*-\$)[\d,]+\.\d{2}` | Converted to Double |
| **Total Due** | `(?<=TOTAL DUE: \s*\$)[\d,]+\.\d{2}` | Converted to Double |

### Line Item Extraction

Each line item is parsed using:
```
(?m)^\d+\s+(.+?)\s+(\d+)\s+\$([\d,]+\.\d{2})\s+(\d+%)\s+\$([\d,]+\.\d{2})
```

| Group | Field | Description |
|---|---|---|
| 1 | Description | Item description |
| 2 | Quantity | Number of units |
| 3 | Unit Price | Price per unit |
| 4 | Tax % | Tax percentage |
| 5 | Amount | Total line amount |

---

## Business Rule Validations

```mermaid
flowchart TD
    Extract["Extracted Invoice Data"] --> MathCheck{"Math Validation\nSubtotal + Tax - Discount\n= Total?"}

    MathCheck -- "PASS" --> DateCheck{"Date Validation\nDue Date >\nInvoice Date?"}
    MathCheck -- "FAIL" --> MarkFail["Status = FAIL\n(Math Error)"]

    DateCheck -- "PASS" --> POCheck{"PO Number\nPresent?"}
    DateCheck -- "FAIL" --> MarkFail2["Status = FAIL\n(Date Error)"]

    POCheck -- "Yes" --> LineItems["Validate Line Items\n(Qty × Unit Price = Amount)"]
    POCheck -- "No" --> WarnPO["Warning: Missing PO Number"]
    WarnPO --> LineItems

    LineItems --> LineCheck{"Line Item\nCalculation\nCorrect?"}
    LineCheck -- "PASS" --> WriteExcel["✅ Write to\nOutput Excel"]
    LineCheck -- "FAIL" --> WarnLine["Warning: Line Item\nMismatch"]
    WarnLine --> WriteExcel

    MarkFail --> WriteExcel
    MarkFail2 --> WriteExcel

    style WriteExcel fill:#4CAF50,color:#fff
    style MarkFail fill:#f44336,color:#fff
    style MarkFail2 fill:#f44336,color:#fff
    style WarnPO fill:#FF9800,color:#fff
    style WarnLine fill:#FF9800,color:#fff
```

---

## Output Report Structure

The Performer writes results to `Data/Output/Invoice_Processing_Output.xlsx` with three sheets:

### Sheet 1 — Invoice Summary

| Column | Description |
|---|---|
| File Name | Source PDF filename |
| Invoice No | Extracted invoice number |
| Invoice Date | Extracted invoice date |
| Due Date | Extracted due date |
| PO Number | Purchase order number |
| Vendor | Cleaned vendor name |
| Client | Client/ship-to name |
| Subtotal | Invoice subtotal ($) |
| Tax | Tax amount ($) |
| Discount | Discount amount ($) |
| Total | Total due ($) |
| Validation Status | PASS / FAIL - Math Error |

### Sheet 2 — Line Items

| Column | Description |
|---|---|
| Invoice No | Parent invoice number |
| Sr. No | Line item serial number |
| Description | Item description |
| Qty | Quantity |
| Unit Price | Price per unit |
| Tax % | Tax percentage |
| Amount | Line total |
| File Name | Source PDF filename |

### Sheet 3 — Processing Log

| Column | Description |
|---|---|
| Timestamp | Processing date/time |
| File Name | Source PDF filename |
| Invoice No | Extracted invoice number |
| Status | Success / Failed |
| Validation | PASS / FAIL |
| Warning | Warning messages (e.g., Missing PO Number, Line Item Mismatch) |

---

## Project Structure

```
REF_Invoice_Processing_Bot/
├── Main.xaml                          # Entry point — REFramework State Machine (Performer)
├── Dispatcher.xaml                    # Dispatcher — fetches emails, saves PDFs, queues items
├── project.json                       # UiPath project manifest & dependencies
│
├── Data/
│   ├── Config.xlsx                    # Settings, Constants, Assets configuration
│   ├── Input/                         # Downloaded PDF invoices (e.g., INV-2025-001.pdf)
│   ├── Output/                        # Generated Excel report (Invoice_Processing_Output.xlsx)
│   └── Temp/                          # Temporary working files
│
├── Framework/                         # REFramework workflow files
│   ├── InitAllSettings.xaml           # Loads Config.xlsx into dictionary
│   ├── InitAllApplications.xaml       # Opens required applications
│   ├── GetTransactionData.xaml        # Fetches next queue item from Orchestrator
│   ├── Process.xaml                   # Core business logic (PDF extraction & validation)
│   ├── SetTransactionStatus.xaml      # Updates queue item status (Success/Failed)
│   ├── RetryCurrentTransaction.xaml   # Handles retry logic for system exceptions
│   ├── CloseAllApplications.xaml      # Graceful application closure
│   ├── KillAllProcesses.xaml          # Force-kills processes on retry
│   └── TakeScreenshot.xaml            # Captures screenshot on exception
│
├── Tests/                             # Unit test cases
│   ├── MainTestCase.xaml
│   ├── InitAllSettingsTestCase.xaml
│   ├── InitAllApplicationsTestCase.xaml
│   ├── GetTransactionDataTestCase.xaml
│   ├── ProcessTestCase.xaml
│   ├── WorkflowTestCaseTemplate.xaml
│   └── Tests.xlsx                     # Test data
│
├── Documentation/
│   └── REFramework Documentation-EN.pdf
│
├── Exceptions_Screenshots/            # Auto-captured screenshots on exceptions
└── LICENSE
```

---

## Dependencies

| Package | Version |
|---|---|
| `UiPath.Excel.Activities` | 3.4.1 |
| `UiPath.Mail.Activities` | 2.7.11 |
| `UiPath.PDF.Activities` | 4.0.0-preview |
| `UiPath.System.Activities` | 26.2.1 |
| `UiPath.UIAutomation.Activities` | 26.1.0-preview |
| `UiPath.Testing.Activities` | 25.10.1 |

---

## Configuration

All process settings are managed via `Data/Config.xlsx`, which contains the following sheets:

- **Settings** — File/folder paths, sheet names, queue configuration
- **Constants** — Static values (IMAP server, port, email folder, etc.)
- **Assets** — Orchestrator asset names (e.g., `Orchestratorcredential Name`)

### Key Config Parameters

| Parameter | Description |
|---|---|
| `OrchestratorQueueName` | Name of the Orchestrator Queue used for dispatching |
| `OrchestratorQueueFolder` | Orchestrator folder containing the queue |
| `InputFolderPath` | Path where downloaded PDF invoices are stored |
| `OutputFolderPath` | Path to the output Excel report |
| `Gmail_IMAP_Server` | IMAP server address for email retrieval |
| `Gmail_IMAP_Port` | IMAP port number |
| `EmailFolder` | Email folder to scan for invoice emails |
| `Orchestratorcredential Name` | Orchestrator credential asset for email authentication |

---

## How to Run

### Prerequisites

- **UiPath Studio** 26.0+ (Windows target framework)
- **UiPath Orchestrator** with a configured Queue
- IMAP-enabled email account with invoice emails containing PDF attachments
- SMTP/IMAP credentials stored as an Orchestrator Credential asset

### Execution Steps

1. **Configure** — Update `Data/Config.xlsx` with the correct folder paths, queue name, IMAP settings, and asset names.
2. **Prepare Orchestrator** — Create the Orchestrator Queue and Credential asset as specified in Config.
3. **Run Dispatcher** — Execute `Dispatcher.xaml` to fetch invoice emails, download PDF attachments, and upload file paths to the Orchestrator Queue.
4. **Run Performer** — Execute `Main.xaml` (the REFramework entry point) to process each queue item, extract invoice data, validate business rules, and generate the output Excel report.

---

## Exception Handling

```mermaid
flowchart TD
    TX["Process Transaction"] --> BRE{"Business Rule\nException?"}
    BRE -- "Yes" --> Skip["Skip Transaction\n(Mark as Failed)"]
    Skip --> Next["Get Next\nTransaction"]

    BRE -- "No" --> SYS{"System\nException?"}
    SYS -- "Yes" --> Screenshot["📸 Take Screenshot"]
    Screenshot --> RetryCheck{"Max Retries\nReached?"}
    RetryCheck -- "No" --> Retry["Retry Transaction\n(Re-Initialize)"]
    RetryCheck -- "Yes" --> Fail["Mark as Failed\n& Stop"]

    SYS -- "No" --> Success["✅ Mark as\nSuccessful"]
    Success --> Next

    Retry --> Next

    style Success fill:#4CAF50,color:#fff
    style Fail fill:#f44336,color:#fff
    style Skip fill:#FF9800,color:#fff
```

- **Business Rule Exceptions** — Invalid or missing invoice data, email not found, invalid PDF format. The transaction is skipped and marked as failed.
- **System Exceptions** — Unexpected errors (application crashes, file access issues). The bot takes a screenshot, kills all processes, re-initializes, and retries the transaction up to a configurable maximum.

---

## License

This project is licensed under the MIT License — see the [LICENSE](file:///d:/REF_Invoice_Processing_Bot/LICENSE) file for details.
