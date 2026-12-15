# PR descriptions and commit bodies

Don't hard-wrap PR descriptions or commit bodies at a fixed width. GitHub renders Markdown, and the squash-merge dialog pre-fills the commit message from the PR body, so wrapped lines end up in history. Break lines only where the meaning needs one: between paragraphs, list items and headings.

When delegating, put this rule in every brief that writes PR text. Before asking for a merge, check the body: `gh pr view N --json body -q .body | awk '{print length}'` shows lines cut short mid-sentence.
