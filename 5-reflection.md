# Reflection

## What AI did well

- **Wording tasks:** The Groq model wrote short, polite document-request emails and 2-line summaries of claim descriptions, which is the work AI is suited to in this project.
- **Date questions:** It could read a description such as "yesterday" or "on 12 March" and raise a question when it didn't fit the recorded incident and filed dates. This gives the claims clerk a useful second look.
- **Speed of building:** AI helped me build the full project quickly: the rules engine, the Streamlit UI, the sample dataset with edge cases, and the test suite.
- **Safe design:** Because the AI only writes and summarises, the important parts stay rule-based. Missing documents, status and all counts come from the rules table and pandas, so they are the same every time and easy to check.
- **[Fill in after running tests/llm_eval.py]:** e.g. "On 10 sample claims, the model returned valid JSON in X/10 cases."

## Where AI failed

- **A real bug in generated code:** The first version of the date parser used `dayfirst=True`, which read ISO dates like `2026-01-05` as 1 May. This wrongly flagged claims as "filed 120 days late". My tests caught it, not the AI. It shows that AI-written code needs tests.
- **Unreliable output format:** Small models sometimes return invalid JSON, 3 summary lines instead of 2, or a "question" that isn't phrased as a question. I had to add output validation and a retry.
- **Risk of wrong wording:** A model can add a document that isn't missing, leave one out, or use words like "approve", "reject" or "fraud". Because of this I could not trust it to decide which documents are missing.
- **Privacy is not guaranteed:** My redaction of names, policy numbers and phone numbers uses regex, so it can miss unusual formats. It is a safety net, not a guarantee.
- **Not fully tested with the real model:** The AI code was tested offline with a fake client. [Fill in: results from the live Groq test, including whether prompt v2 (added examples) helped or not. With only 10 inputs, a small difference may be noise.]

## What I will do differently

- Keep AI away from decisions. It will only summarise, flag items as questions and draft wording, and a human will make every decision about a claim.
- Write tests before trusting any AI-generated code, especially for dates and edge cases such as a claim filed before the incident, or a claim with every document present.
- Always validate AI output (format, forbidden words, and the document list) and keep a fallback template for when it fails.
- Run live tests earlier and change only one prompt at a time, so I can say honestly whether a change helped.
- Use stronger privacy steps for real data, such as a proper PII-detection tool, and keep using only synthetic data until then.
- Show reviewers exactly what was sent to the AI, so the process is transparent.