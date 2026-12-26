# Hi, I'm Surya Narayana Adusumilli

I build applied AI products: LLM apps and agents with the checks, limits and human approval they need to be trusted.

**[InsightAnatomy.ai](https://insightanatomy.ai)** · [LinkedIn](https://www.linkedin.com/in/sanjiii) · Atlanta, GA

## Featured work

### [InsightAnatomy AI](https://insightanatomy.ai)

A medical-education app that combines an interactive 3D anatomy explorer, exam practice and LLM tutoring. Private codebase.

- **Question-generation pipeline.** One model rewrites past exam questions as clinical vignettes and a second model call reviews each one. Rule-based checks catch leaked answers, circular questions and duplicates before any money is spent on review. In the last run, 91 of 319 drafts passed. The current mock exam bank holds 343 questions.
- **Cost and rate control.** A rolling token budget, retries that follow the API's own wait hints, and a hard spending cap.
- **Guardrails for health content.** Readings are converted to ranges before they reach the model, and any reply that sounds like a medical verdict is discarded.

`Next.js` `React` `Three.js` `OpenAI API` `Supabase` `Clerk`

### [Browser agent for application forms](https://github.com/shiusurya/browser-agent)

An AI agent that fills in long web forms from your own documents, in a browser you can watch. Its first skill is university applications.

- **Safety rules live in code, not in the prompt.** Passwords, payments, ID numbers and legal declarations always go back to the person.
- **Private by design.** The model sees the names of saved facts, and the values are filled in locally.
- **Tested against prompt injection.** The practice university site includes hidden instructions telling AI assistants to submit early. 68 automated tests cover the rules, the browser and the full application flow.

`Python` `Playwright` `Claude API` `Agent skills`

### AI phone receptionist

A prototype voice agent for small businesses. It answers calls, replies to common questions without using the model, texts booking links and transfers callers to staff. Card, phone and Social Security numbers are removed from the caller's speech before it reaches the model.

`Node.js` `Claude API` `Twilio` `Deepgram`

### CareerOS

A local job-search workspace. It collects postings from public job boards, explains why each one ranks where it does, and tracks applications. It runs without a hosted AI model or paid service, and has 27 automated tests.

`Python` `SQLite`

## More projects

- **[School Parent Portal](https://github.com/shiusurya/school-portal)**: an MVP for parents, teachers and school admins in English, Telugu and Hindi, with database row-level security. `Next.js` `TypeScript` `Supabase`
- **AudiAI**: an Android prototype that reads car diagnostics over Bluetooth and explains them in a chat. `React Native` `TypeScript` `Claude API`

## How I work

I use AI coding tools heavily. I focus on defining the problem, deciding what the model must never do, and testing the result.
