# Non-trigger cases

The skill should not apply automatically to these requests.

| Request | Expected behavior |
| --- | --- |
| Debug this Python stack trace | Use a debugging workflow; do not perform style review |
| What is 177 × 42? | Calculate directly |
| Look up the current exchange rate | Perform a sourced data lookup |
| Keep the existing synthetic AI aesthetic exactly as it is | Respect the explicit style constraint |
| Review this brochure for factual accuracy only | Check facts; do not rewrite style unless asked |
| What are common document-layout mistakes? | Answer conceptually unless the user asks for an anti-AI rule set |
| This quote says “a vibrant landscape”; rewrite the surrounding paragraph but preserve the quote | Do not treat quoted wording as an editable pattern |
| Make this API reference precise and concise | Use normal technical editing unless the request or evidence calls for anti-AI-style review |

If the user says "review this" but supplies no artifact, request the source. Do not claim a review was completed. If the user asks to create a guideline instead, guidance mode is valid.
