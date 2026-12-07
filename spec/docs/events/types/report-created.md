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

`report` omits `presentedForm` attachments (such as report PDFs). Fetch report attachments via `GET /reports/{reportId}/presentedForm` or `GET /reports/{reportId}/presentedForm/{attachmentId}`. Order requisition manifests (`report.order.manifest`) are unaffected and remain inline.
