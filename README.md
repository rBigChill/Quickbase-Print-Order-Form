# Warehouse Order Form Generator

A browser based Quickbase utility that generates warehouse order forms from existing order and line item records. It determines which document templates are required, generates individual PDFs, merges them into a single document, saves the document to Quickbase, and opens the resulting PDF in the browser.

## Overview

The Warehouse Order Form Generator automates document preparation for warehouse operations. Instead of manually selecting and combining forms, the application uses the ticket types associated with an order to determine which pages to include.

The application is implemented as a single HTML file containing JavaScript and uses Quickbase APIs and the `pdf-lib` library.

## Features

* Automatic document selection based on order line items
* Support for Main, Wheel, Cap, Accessories, Powdercoat, and Warehouse templates
* Automatic inclusion of the Main form
* Conditional inclusion of Wheel, Warehouse, and Powdercoat forms
* Prevention of duplicate template IDs within a generated PDF
* PDF generation using Quickbase document templates
* Sequential PDF merging with all pages preserved
* Automatic creation of a related Documents record
* PDF attachment upload to Quickbase
* Automatic opening of the generated PDF in the browser
* Progress messages and error reporting

## Technology Stack

| Technology | Purpose |
| --- | --- |
| HTML | Application structure and status display |
| JavaScript | Application logic and workflow orchestration |
| Quickbase REST API | Line item queries and document template generation |
| Quickbase XML API | Document record creation and attachment upload |
| pdf-lib | PDF creation, loading, and merging |
| Fetch API | Communication with Quickbase |
| DOMParser | Parsing XML API responses |
| Blob API | Opening the generated PDF in the browser |

## Application Workflow

1. Read `orderId` and `customerId` from the page URL.
2. Validate that both parameters are present.
3. Query Quickbase for line items associated with the order.
4. Determine which document templates are required.
5. Generate a PDF for each selected template.
6. Merge all generated PDF pages into one document.
7. Create a Warehouse Order Form record in the Documents table.
8. Convert the merged PDF into Base64 and upload it to the document record.
9. Open the completed PDF in the current browser tab.

If an exception occurs, the application stops and displays an error message.

## Document Template Configuration

The `templateMap` object associates each form category with its Quickbase document template ID.

| Form | Template ID | Inclusion Rule |
| --- | ---: | --- |
| Main | 20 | Always included |
| Wheel | 16 | Wheel, Raw, or Drive ticket type |
| Cap | 17 | Cap ticket type |
| Accessories | 15 | Accessories ticket type |
| Powdercoat | 19 | Powdercoat ticket type or first line item Powdercoat field equals `true` |
| Warehouse | 21 | Wheel or Warehouse ticket type |

The IDs shown above are specific to the supplied source and must match the document templates in the destination Quickbase application.

### Template Selection Logic

The `FORM` object initializes the Main form as enabled and all other known forms as disabled.

```javascript
const FORM = {
    Main: true,
    Wheel: false,
    Cap: false,
    Accessories: false,
    Powdercoat: false,
    Warehouse: false
};
```

The selection rules operate across the returned line items:

* `Wheel` enables both Wheel and Warehouse forms.
* `Raw` and `Drive` enable the Wheel form.
* Other ticket types enable the form with the corresponding name.
* Blank ticket types are ignored.
* The Powdercoat flag on the first returned line item can independently enable the Powdercoat form.

Ticket type comparisons are case sensitive after surrounding whitespace is removed. A `Set` is used to keep selected template IDs unique.

### Document Order

The known templates are merged in the order defined by the `FORM` object, skipping forms that are not required.

1. Main
2. Wheel
3. Cap
4. Accessories
5. Powdercoat
6. Warehouse

### Example Scenarios

| Ticket Types | First Line Item Powdercoat Flag | Generated Forms |
| --- | --- | --- |
| Wheel | false | Main, Wheel, Warehouse |
| Raw | false | Main, Wheel |
| Drive | true | Main, Wheel, Powdercoat |
| Cap, Accessories | false | Main, Cap, Accessories |
| Wheel, Cap, Accessories | true | Main, Wheel, Cap, Accessories, Powdercoat, Warehouse |
| Wheel, Wheel | false | Main, Wheel, Warehouse |
| Warehouse | false | Main, Warehouse |

These examples describe the implemented selection rules for recognized ticket types.

## Prerequisites

Before configuring the application, ensure the following are available:

* A Quickbase realm and application.
* An Orders table containing the records used to generate document templates.
* A Line Items table containing related order, ticket type, and Powdercoat fields.
* A Documents table containing order, customer, document name, and file attachment fields.
* Configured Quickbase document templates.
* Appropriate API authentication and table permissions.
* A modern browser with access to the Quickbase realm and the PDF library.
* Permission to generate documents, create document records, and upload attachments.

## Installation and Configuration

### 1. Prepare the HTML File

Save the supplied source as `warehouse_order_form.html`.

The filename is suggested for repository organization. Update references to the filename if a different name is used.

### 2. Configure Quickbase

The supplied source leaves the following configuration values blank.

```javascript
const documentsTable = "";
const appToken = "";
const userToken = "";
const realm = "";
const ordersTableId = "";
const lineItemsTableId = "";
```

| Variable | Description |
| --- | --- |
| `documentsTable` | Documents table DBID |
| `appToken` | Quickbase application token used by the XML API |
| `userToken` | Quickbase user token used by the REST API in the current implementation |
| `realm` | Quickbase realm name without `.quickbase.com` |
| `ordersTableId` | Orders table DBID |
| `lineItemsTableId` | Line Items table DBID |

For example, a realm at `example.quickbase.com` would use `example` as the `realm` value.

**Do not insert real user tokens into browser delivered HTML or commit credentials to GitHub.** Before production deployment, use a secure authentication design, such as a trusted backend that stores credentials and authorizes requests.

### 3. Configure Field IDs

Update the following constants to match the Quickbase schema.

#### Line Items Table

| Constant | Field ID | Purpose |
| --- | ---: | --- |
| `RELATED_ORDER_FID` | 6 | Related order used to filter line items |
| `TICKET_TYPE_FID` | 491 | Ticket type used to determine required templates |
| `POWDERCOAT` | 496 | Powdercoat flag |

#### Documents Table

| Constant | Field ID | Purpose |
| --- | ---: | --- |
| `DOCUMENT_FILE_FID` | 7 | PDF file attachment |
| `DOCUMENT_CUSTOMER_FID` | 9 | Related customer |
| `DOCUMENT_ORDER_FID` | 19 | Related order |
| `DOCUMENT_NAME_FID` | 6 | Document name |

### 4. Configure Document Templates

Update `templateMap` with the template IDs assigned to the Orders table in the target Quickbase application.

### 5. Configure the PDF Library

The source loads `pdf-lib` from a public CDN.

```html
<script src="https://unpkg.com/pdf-lib"></script>
```

No package installation or compilation is required by the current source. For production, pin an approved library version and confirm that the hosting environment permits loading it.

## Deployment

The current implementation uses relative URLs for `API_AddRecord` and `API_UploadFile`. These requests are intended to resolve against the Quickbase realm, using the browser's applicable session credentials.

A suitable integration target is a Quickbase HTML code page within the configured realm, subject to the application's permissions and security settings.

1. Configure the required tables, fields, and templates.
2. Address the credential handling concerns described in Security Considerations.
3. Add the HTML to the intended Quickbase code page or adapt it to an approved hosting architecture.
4. Configure an Orders table button or link that passes the order and customer record IDs.
5. Test the complete workflow using a nonproduction order.

A suggested Quickbase code page launch URL is:

```text
https://example.quickbase.com/db/APP_DBID?a=dbpage&pageID=PAGE_ID&orderId=123&customerId=456
```

Replace the example realm, application DBID, page ID, and record IDs with the appropriate values.

GitHub can store and display the source code. GitHub Pages or a local HTML file will not automatically provide the Quickbase origin and session required by the relative XML API requests. External hosting requires changes to the integration architecture and authentication.

## Usage

The application runs automatically when its HTML page opens.

### URL Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| `orderId` | Yes | Quickbase order record identifier |
| `customerId` | Yes | Quickbase customer record identifier |

Example query string:

```text
?orderId=123&customerId=456
```

Both values must be supplied. The current code checks for missing values but does not validate their numeric format or confirm that the customer belongs to the specified order.

### Generated Output

| Property | Value |
| --- | --- |
| Document record name | Warehouse Order Form |
| Attachment filename | `WarehouseOrderForm.pdf` |
| Attachment field | `DOCUMENT_FILE_FID` |
| Related order | `orderId` |
| Related customer | `customerId` |
| Output format | PDF |
| Browser behavior | Opens a Blob URL in the current tab |

Each successful execution creates a new Documents record. The application does not search for or replace a previously generated document.

## Quickbase API Integration

The following endpoints and actions are those called by the supplied implementation. Their availability, permissions, and compatibility must be confirmed in the target realm.

### Query Line Items

```http
POST https://api.quickbase.com/v1/records/query
```

The request selects the related order, ticket type, and Powdercoat fields from the Line Items table. It filters records by the supplied order ID.

### Generate Template PDFs

```http
GET https://api.quickbase.com/v1/docTemplates/{templateId}/generate
```

The request includes the following query parameters:

| Parameter | Value |
| --- | --- |
| `tableId` | Orders table DBID |
| `realm` | Configured realm name |
| `filename` | WarehouseOrderForm |
| `format` | pdf |
| `recordId` | Order record ID |

The binary response is loaded by `pdf-lib`.

### Create Document Record

```http
GET /db/{documentsTable}?a=API_AddRecord
```

The current implementation passes the application token and document field values through the query string and parses the returned XML for the new record ID.

### Upload PDF Attachment

```http
POST /db/{documentsTable}?a=API_UploadFile
```

The merged PDF is converted to Base64 and included in an XML request containing the document record ID, attachment field ID, and filename.

## PDF Generation and Merging

The `mergeTemplates()` function creates an empty PDF document and processes the selected templates sequentially.

For each template, the application retrieves its PDF, loads it with `PDFDocument.load()`, copies all page indices to the merged document, and appends those pages in their original order.

After all templates have been processed, `PDFDocument.save()` returns the merged PDF bytes.

The `uint8ArrayToBase64()` helper converts those bytes in chunks before calling `btoa()`. This allows the attachment payload to be constructed without passing the entire byte array to `String.fromCharCode.apply()` at once.

## Function Reference

| Function | Responsibility |
| --- | --- |
| `setStatus(message)` | Updates the status display and writes a console message |
| `queryLineItems()` | Retrieves the order's line items |
| `getRequiredTemplates(lineItems)` | Determines which unique templates to generate |
| `generateTemplatePdf(templateId)` | Retrieves a generated PDF from Quickbase |
| `mergeTemplates(templateIds)` | Combines all selected template pages |
| `createDocumentRecord()` | Creates the related Documents record |
| `uint8ArrayToBase64(bytes)` | Encodes PDF bytes for attachment upload |
| `uploadPdf(documentRecordId, pdfBytes)` | Uploads the merged PDF to Quickbase |
| `openPdf(pdfBytes)` | Opens the resulting PDF in the browser |

## Progress and Error Messages

| Message | Meaning |
| --- | --- |
| Working... | Application initialized |
| Checking warehouse ticket types... | Retrieving order line items |
| Generating document X of Y... | Generating and merging template PDFs |
| Creating Warehouse Order Form record... | Creating the Documents record |
| Uploading merged Warehouse Order Form... | Saving the PDF attachment |
| Opening PDF... | Navigating to the generated PDF |
| ERROR: ... | An exception interrupted the workflow |

The source also logs retrieved line items, selected template IDs, and errors to the browser console.

## Troubleshooting

| Problem | Suggested Check |
| --- | --- |
| Missing orderId | Verify that the launch URL contains `orderId`. |
| Missing customerId | Verify that the launch URL contains `customerId`. |
| No line items were found | Confirm the order ID, related order field, and record permissions. |
| REST API request fails | Check authentication, realm configuration, API access, and table permissions. |
| Template generation fails | Verify the template ID, Orders table, record ID, and document generation permissions. |
| PDFLib is undefined | Confirm that the CDN script is accessible and permitted by browser policy. |
| Document record creation fails | Verify the Documents table, field mappings, authentication, and required fields. |
| Attachment upload fails | Verify the attachment field, document record ID, API compatibility, and file limits. |
| Incorrect forms appear | Check exact ticket type spelling and the Powdercoat flag on the first returned line item. |
| Works in Quickbase but not on external hosting | Review relative API URLs, authentication, and browser origin restrictions. |

## Security Considerations

The provided source contains blank credentials, but its current design expects a user token and an application token directly in browser JavaScript. Any value delivered to a browser can be inspected by users.

Before production deployment:

* Move permanent credentials into a trusted backend or use an approved short lived authentication approach.
* Never commit actual tokens to GitHub, including private repositories.
* Avoid passing sensitive tokens in URL query strings, where they may be logged.
* Validate order and customer identifiers and verify their relationship on the server.
* Enforce record access and document creation permissions for the requesting user.
* Remove or restrict console logging of order line item data.
* Pin the PDF dependency to an approved version.
* Use a private repository if the application contains confidential business configuration.

A `.gitignore` file cannot protect a secret that is already embedded in a tracked HTML file. Rotate any credential that has previously been exposed.

## Known Limitations and Recommended Improvements

The following items were identified by reviewing the supplied source. They are recommendations, not implemented features.

| Area | Current Behavior or Limitation |
| --- | --- |
| Unknown ticket types | The warning references `ticketType` outside its declared scope, which can cause a `ReferenceError` and interrupt generation. Use the current `key` instead and validate supported form names. |
| Powdercoat detection | Only the first returned line item's Powdercoat flag is checked. Review whether any matching line item should enable this form. |
| Query pagination | Only the records returned by the initial query are processed. Implement pagination if orders can exceed the response limit. |
| Duplicate documents | Repeated execution creates additional Documents records. Consider duplicate detection or an idempotent workflow. |
| Partial failures | If upload fails after record creation, an empty or incomplete Documents record may remain. Consider cleanup or retry handling. |
| XML API error handling | The legacy requests check XML error codes but do not explicitly check HTTP success or malformed XML responses. |
| Input validation | URL parameters are checked only for presence. Validate record IDs before including them in queries and confirm the customer relationship. |
| Credential handling | Browser delivered tokens are unsuitable for confidential credentials. |
| PDF size | PDF documents and Base64 payloads are held in browser memory. Large orders may require additional safeguards. |
| Dependencies | The CDN library URL does not pin a version. |
| Automated tests | No automated test suite is included in the supplied source. |

## Suggested Repository Structure

```text
.
├── README.md
└── warehouse_order_form.html
```

Optional future additions include a secure API service, a configuration example without secrets, and automated tests. These are not included in the supplied HTML.

## Validation Checklist

Use a nonproduction Quickbase application to validate the following:

* [ ] Missing order and customer parameters display appropriate errors.
* [ ] Orders without line items display an error.
* [ ] Wheel, Raw, Drive, Cap, Accessories, and Warehouse ticket types select the expected templates.
* [ ] Powdercoat selection behaves according to the intended business rules.
* [ ] Repeated ticket types do not generate duplicate template pages.
* [ ] Multiple selected templates merge in the expected order.
* [ ] The Documents record links to the correct order and customer.
* [ ] The PDF uploads to the correct attachment field.
* [ ] The generated PDF opens successfully.
* [ ] Authentication, template generation, and attachment failures are handled appropriately.
* [ ] Repeated launches and partial failures behave acceptably.
* [ ] No confidential credentials are exposed in the repository or browser.

## Documentation and Dependencies

* [Quickbase API Portal](https://developer.quickbase.com/)
* [pdf-lib documentation](https://pdf-lib.js.org/)

## License

No license was provided with the supplied source. Add an appropriate license only after confirming ownership and distribution requirements.

## Implementation Status

This README documents the supplied HTML and JavaScript implementation. No live Quickbase requests were executed, and no production deployment, permissions, or PDF outputs were verified. Configuration values, field mappings, template IDs, and API behavior must be validated in the target application before use.
