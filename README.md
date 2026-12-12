# Student Information Access Questionnaire

A small, multi-step browser questionnaire about how students find academic
information, which channels they use, and what improvements they would value.
It is built with plain HTML, CSS, and JavaScript.

## Preview

Open `index.html` in a browser. No build step or package installation is
required.

## Submission and offline behavior

The form submits responses to the Google Apps Script endpoint configured in
`script.js`. When the browser is offline or a network request throws,
responses are queued in that browser's `localStorage` and can be synced after
connectivity returns. Online submissions use `no-cors`, so the page cannot
confirm the endpoint's response.

```mermaid
flowchart LR
    Student["Student"]
    Form["Browser questionnaire"]
    Queue["Browser localStorage outbox"]
    Endpoint["Configured Apps Script endpoint"]
    Student --> Form
    Form -->|"Offline or failed request"| Queue
    Queue -->|"Manual or online sync"| Endpoint
    Form -->|"Online submission"| Endpoint
```

Before sharing the questionnaire, confirm the endpoint, destination, consent
notice, and data-retention arrangements. Responses stored in `localStorage`
remain on that browser until they are successfully synced or manually cleared.
Do not collect sensitive personal information unless the project has approved
appropriate safeguards.

## Files

```text
index.html   Survey questions and form structure
styles.css   Page styling
script.js    Step navigation, validation, and response submission
```
