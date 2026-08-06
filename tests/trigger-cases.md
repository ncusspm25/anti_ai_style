# Trigger cases

Each case should invoke the skill and select the stated mode.

| Request | Expected mode | Key expectation |
| --- | --- | --- |
| 幫我把這篇文案去 AI 味，數字不要動 | writing | Revise prose and verify numeric parity |
| 這份簡報看起來很像 AI 做的，請直接改善 | document | Read the deck before editing and change content structure where needed |
| 改善這個網頁的 AI slop | interface | Inspect the existing project and preserve working behavior |
| 幫我把這張 IG 圖卡做得更像設計師作品 | visual | Inspect the image and optimize message, hierarchy, and platform crop |
| 改寫圖片生成 Prompt，避免塑膠感 | image-prompt | Return production prompt, negatives, and acceptance criteria |
| 保留內容但讓文章更自然 | writing | Preserve every claim and the author's supported voice |
| Use anti_ai_style on this PDF and its cover image | mixed | Run content, writing, document/visual, and final checks in sequence |
| Build an anti-AI visual standard for our brand; no artifact yet | visual guidance | Provide rules and label them as guidance, not a completed review |
