# LegalQuants for Google Antigravity

LegalQuants is a community of lawyers and engineers who build with AI. This plugin connects
Antigravity to the LegalQuants knowledge server, so your agent can search what members have
discussed and learned, and help you keep your member profile up to date.

## Before you install

- This plugin is for LegalQuants members with an approved profile. Every tool needs one,
  including the profile tools. Creating an account on the website does not make you a member.
- The LegalQuants community is invitation-only. The main route in is the
  [LegalQuants Residency](https://residency.legalquants.com).
- If your profile is not approved yet, finish it and submit it for review in the Member Portal
  at <https://www.legalquants.com/portal>. Connect the plugin after it is approved.

## Sign in

The plugin connects to `https://www.legalquants.com/mcp`. The first time your agent uses it,
Antigravity opens a browser window. Sign in with the email LegalQuants has on file for
you. There is no API key to copy.

If you sign in and the connection is still refused, that account is not linked to an approved
member profile. Check that you used the right email, or see "Before you install".

## What is included

One MCP server, `legalquants`, with two groups of tools.

**Community knowledge**

- `list`, `read`, `grep`: browse, read and search community discussions and curated notes.
- `scan_thread`: read a discussion thread in full.
- `traverse_graph`: follow links between related notes.
- `read_attachment`: read a file that was shared in a discussion.

Results keep their source, path and line, so your agent can cite them. Members appear only
under pseudonyms.

**Your account and profile**

- `get_my_lq_status`: check your membership and what you can access.
- `get_my_profile`, `update_my_profile`, `publish_my_profile` and related tools: view and edit
  your own profile, works, media and links. Nothing is published without your approval.
- `get_shared_calendar`, `set_my_event_attendance`: see community events and reply to them.

## Example workflows

- "What have LegalQuants members learned about using AI for contract review?"
- "Find LegalQuants community discussions on evaluating legal AI tools, with citations."
- "Draft an update to my LegalQuants profile from my latest project, and show me before saving."

## Support

Questions or problems: <https://www.legalquants.com> or j.tso@legalquants.com.

## License

MIT
