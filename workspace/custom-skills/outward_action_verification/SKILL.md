# Verify before an outward action

## Check dedup state before acting

- Read the full dedup record and confirm the target identifier is absent before you act.

- Compare by platform identifier, not by title or text alone.

- Use a quoted identifier search when a full read truncates, and treat a hit as proof of an earlier action.

- Stop when the search fails, and record the failed search and the skipped action.

- After a verified action, append through a backup and a temporary file and a verified rename.

- Before messaging a person, confirm the recipient by a distinguishing platform identifier, such as the profile link or the friend list entry, and do not send when it is unproven.

- Never send to the first row of a search result when more than one same-name account appears.

- When candidates share a name, stop and disambiguate from the record or ask the user, and record the identifier you used.

- Check the thread header names the intended recipient before you type.

- When a message lands in the wrong thread, report the wrong recipient and the message identifiers at once, and keep it visible until a live check proves it is gone.

## Check self-cite ownership and the banned list

- Search your post record for the exact identifier and confirm the author is your own account.

- Treat a missing record as unproven ownership and do not cite it as your own.

- Search the banned cite list for the identifier first, and skip the link when it appears there.

- Add the identifier to the banned list at once when a later check proves a cite was wrong.

- Record the cited identifier, the author, and the banned list result before you act.

## Check same-author frequency before commenting

- Check the dedup record for earlier comments on the same author today, and skip when one already exists.

- Run the check before you post, never after it, and stop when the check errors.

- Treat any ledger note that says do not comment again as a skip.

## Stop when the record cannot be proven complete

- Stop when the record cannot be proven complete and a targeted lookup cannot prove the target is absent.

- Fetch every page before you report a count change or a missing item.

## Verify a deletion before reporting it gone

- Check the live thread after a deletion attempt and confirm absence before you report it removed.

- Escalate to a manual browser check in the same round when repeated deletion attempts fail.

## Available connectors

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Alternatives for better results

- Write the comment without a self-cite link when no own post is verified.

- Write the dedup entry immediately after a verified outward action.

- Keep a single dedup record per channel and action type.
