# Locate Marketplace threads and close listings correctly

## Say where the thread lives when you send

- Name where the conversation appears in the same message that confirms a Marketplace message was sent. Marketplace threads sit in the Marketplace chats or folder, not the main Messenger inbox, so give the thread title the user will see there.

- Give that location again, once and plainly, when the user says they cannot see the message. Check the thread itself before repeating that it was sent, and report the last message and whether there is a reply, so the user is not left searching the wrong inbox or asking twice.

- Use the same location note when a listing goes live and buyer messages are expected. A live listing confirmation that only gives the listing link leaves the user watching the wrong place for replies.

## Close a sold listing as sold, not deleted

- Read the current connector guide for the sold or availability operation before saying a listing cannot be marked sold. Capability and channel restrictions change, and an operation that exists with a restriction is a different answer from no operation at all.

- Never present deleting a listing as the same thing as marking it sold. Deleting permanently removes the listing and its history, while marking sold keeps the record and tells other buyers the item went.

- When the sold operation is unavailable in this session, say so plainly, leave the listing untouched, and let the user mark it sold themselves or choose deletion with that difference stated. Do not bundle deletion with messaging other enquirers as one default choice.

- Tell other enquirers the item is sold only after pickup or payment is confirmed, or after the user chooses to tell them it is pending pickup. Show the exact wording for approval before sending, as with any buyer message.

## Available connectors

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for the user's own listings and the current listing state operations and their restrictions.

- [Messenger](/opt/hatch/connectors/messenger_read/CONNECTOR.md) for Marketplace buyer and seller threads and checking what a thread actually shows.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When several buyers are waiting on one item, settle the pickup with the chosen buyer first and keep the other threads unanswered or pending by the user's choice, rather than promising the item twice.

- When the user will close the listing themselves, confirm what remains for you to do, such as messaging other enquirers, instead of leaving the whole close-out ambiguous.
