# report:created

Occurs when a report is created

### Payload
```json
{
    "orderId": string,
    "reportId": string,
    "report": Report,
    "practice": Practice
}
```

`report` includes the report's order under `report.order` and omits `presentedForm` attachments (such as report PDFs). Fetch report attachments via `GET /reports/{reportId}/presentedForm`. Order requisition manifests (`report.order.manifest`) still arrive inline.
