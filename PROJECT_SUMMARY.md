# Content Publishing Preflight

**Goal** — Give a creator a single checklist for the asset, caption, disclosure and destination before publishing.

~~~text
Authenticated review form
  → Validate fields
  → Check final asset URL
  → Check destination URL if supplied
  → Compare disclosure and review confirmations
  → Display the readiness report
~~~

**Example** — A campaign page redirects after a site migration. The report asks the creator to verify the final destination before publishing the call to action.

**Tools** — n8n Forms, JavaScript and HTTP HEAD requests.

**Decision** — The creator checks the final preview and publishes separately.
