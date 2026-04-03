# AI Feedback Automation

This repository contains a Make.com automation that collects form submissions from Tally, sends the submitted data to Google Gemini for structured analysis, and writes the processed result to Google Sheets.

The project is exported as a Make blueprint in [`AI Feedback Automation.blueprint.json`](/Users/washifurrahman/Desktop/ai-feedback-automation-make/AI%20Feedback%20Automation.blueprint.json), so you can inspect the flow or import it into your own Make workspace.

## Public Demo Links

These links are referenced in the current project setup:

- Tally form: <https://tally.so/r/GxDYxp>
- Google Sheet: <https://docs.google.com/spreadsheets/d/1FnayWLexU76MljtomGyuzH6yJRzUWww7KYiM62bdvkc/edit?gid=0#gid=0>
- Shared Make scenario: <https://eu1.make.com/public/shared-scenario/kWNCbG99mJm/ai-feedback-automation>

## What It Does

The scenario accepts feedback submitted through a public Tally form and turns it into structured records with:

- `name`
- `email`
- `message`
- `category`
- `sentiment`
- `urgency`
- `summary`

The classified output is then appended to a Google Sheet automatically.

## Scenario Flow

The Make blueprint uses this module sequence:

```text
Tally form submission
  -> Custom Webhook
  -> Iterator
  -> Array Aggregator
  -> Gemini AI (simple text prompt)
  -> Parse JSON
  -> Google Sheets: Add a Row
```

## How It Works

1. A user submits feedback through the Tally form.
2. Tally sends the payload to a Make custom webhook.
3. The webhook payload contains form fields as an array.
4. The Iterator loops through that `fields` array.
5. The Array Aggregator rebuilds the values into a cleaner structure for prompting.
6. Gemini analyzes the aggregated field data and returns JSON only.
7. Make parses the JSON response into named fields.
8. A new row is inserted into Google Sheets with the extracted and classified feedback.

## AI Output Schema

The Gemini prompt is configured to return JSON with this shape:

```json
{
  "name": "",
  "email": "",
  "message": "",
  "category": "",
  "sentiment": "",
  "urgency": "",
  "summary": ""
}
```

The prompt also constrains several values:

- `category`: `bug`, `feature_request`, `complaint`, `praise`, `question`, `other`
- `sentiment`: `positive`, `neutral`, `negative`
- `urgency`: `low`, `medium`, `high`
- `summary`: maximum 15 words

## Files In This Repo

- [`README.md`](/Users/washifurrahman/Desktop/ai-feedback-automation-make/README.md): project documentation
- [`AI Feedback Automation.blueprint.json`](/Users/washifurrahman/Desktop/ai-feedback-automation-make/AI%20Feedback%20Automation.blueprint.json): exported Make scenario blueprint

## Connected Services

This automation depends on:

- Make.com
- Tally Forms
- Google Gemini
- Google Sheets

To run it in your own workspace, you will need to reconnect the webhook, Gemini module, and Google Sheets connection after importing the blueprint.

## Import and Setup

1. Open Make.com and import [`AI Feedback Automation.blueprint.json`](/Users/washifurrahman/Desktop/ai-feedback-automation-make/AI%20Feedback%20Automation.blueprint.json).
2. Recreate or reconnect the custom webhook.
3. Connect your Gemini account/module inside Make.
4. Point the Google Sheets module to your target spreadsheet and sheet tab.
5. Update your Tally form to submit to the webhook URL from your Make scenario.
6. Run a test submission and confirm a row is added to Google Sheets.

## Current Output Mapping

The Google Sheets module writes values in this order:

- Column A: Name
- Column B: Email
- Column C: Message
- Column D: Category
- Column E: Sentiment
- Column F: Urgency
- Column G: Summary

## Notes

- The blueprint currently uses the Gemini model value `gemini-3-flash-preview` as stored in the export.
- The scenario assumes the Tally payload includes a `fields` array.
- The Google Sheets module is configured to insert rows rather than update existing ones.

## Use Cases

- customer feedback intake
- bug report triage
- feature request collection
- lightweight support classification
- sentiment tagging for form responses

## Summary

This is a simple no-code AI feedback pipeline: form submission in, structured feedback record out. If you want to rebuild or extend it, the blueprint in this repo is the main project artifact.
