# Content Publishing Preflight

Check a post before it goes live. This n8n workflow tests the final asset link and optional call-to-action link, looks for a requested disclosure in the caption, and records two manual checks in the on-screen report.

A sponsored reel can have a working video link and still be missing the agreed disclosure. The report shows which item needs fixing without sending the post to a social platform.

## Workflow screenshot

![Content Publishing Preflight Workflow](1.png)

> **Note:** The screenshot shows the original Arabic workflow. The downloadable workflow is fully translated into English.

## How to run it

1. Import [workflow.json](workflow.json) into an n8n instance with Form Trigger, Form, Code and HTTP Request nodes.
2. Keep the workflow unpublished while testing. Sign in as an n8n user who can execute it. No social media credentials or AI services are required.
3. Open **Content Review Form** and start a test. Use public HTTPS links you control and a fictional caption.
4. Review the report and open the actual asset and destination in a browser. Correct any problems and submit again.

## Example submission

| Field | Example |
| --- | --- |
| Platform | Instagram |
| Format | Reel / Short |
| Final asset | https://example.org/reel.mp4 |
| Caption | Paid partnership with Example Studio. Get the free guide. |
| Destination | https://example.org/guide |
| Required disclosure | Paid partnership |
| Visual asset review | Yes |
| Caption and call-to-action review | Yes |

Replace the example URLs with working test links. Select **Yes** only after performing each review. The caption is required and accepts up to 5,000 characters. The optional disclosure phrase accepts up to 300 characters. Leave the destination blank when the post has no external link.

## Interpreting the report

| State | Example | Next step |
| --- | --- | --- |
| ready_for_final_review | Both links respond directly, the phrase matches and both checks are confirmed | Preview the post on the target platform. |
| needs_human_review | A link redirects, blocks HEAD requests or a manual check is pending | Open the link and complete outstanding checks. |
| needs_correction | The file returns 404 or a required phrase is missing | Fix the link or caption and rerun the check. |

A correction takes priority over a pending manual check. Invalid form entries stop before network requests. A connection failure can produce a separate error page.

## Scope

- The workflow sends HTTP HEAD requests with a 12-second timeout and does not follow redirects. A successful response cannot establish that the file is the right version.
- Disclosure matching looks for a normalized substring. It ignores case and repeated whitespace. It cannot determine whether the wording or placement meets a particular requirement.
- Platform and format identify the post. The workflow does not inspect media dimensions, publish content or schedule posts.

## Verification

Local checks use simulated HTTP responses. Test the imported form and network access in your own n8n instance before relying on the report.

[Project summary](PROJECT_SUMMARY.md) · [Security policy](SECURITY.md) · [MIT license](LICENSE)
