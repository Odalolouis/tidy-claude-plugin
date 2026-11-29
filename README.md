# Tidy Bid Management for Claude

Tidy is a bid management platform for construction subcontractors. This plugin connects
Claude to your Tidy account so you can work your bid pipeline in plain language: find and
create bids, upload invitation-to-bid packages, ask questions about drawings and specs, run
floor and ceiling takeoffs, and draft proposals from a bid's budget.

## What you need

- A Tidy account at [tidy.automatedconstruction.io](https://tidy.automatedconstruction.io).
  You can sign up there; a new account creates a new organization.
- Claude Code, Cowork or Claude on the web or desktop.

## Install

In Claude Code:

```
/plugin marketplace add odalolouis/tidy-claude-plugin
/plugin install tidy-bid-management@tidy
```

In Claude on the web, desktop or Cowork, add it from the plugin directory.

## What is included

- **The `tidy` connector**, a remote MCP server at
  `https://services.automatedconstruction.io/mcp`. The first time Claude uses it you sign in
  to Tidy and click Allow on Tidy's own consent page. Every tool then runs as you, inside
  your organization only, with your organization's Agent Settings applied.
- **Three skills**:
  - `upload-itb-package`: find or create the bid, link the client, upload the files and
    make them searchable. Where Claude can run shell commands (Claude Code, or Cowork running
    locally), large files skip the connector: the connector hands out a one-time signed upload
    link to Tidy's own file storage, and Claude runs one `curl` `PUT` of the local file to that
    link. Elsewhere, files up to 8 MB go through the connector and larger ones are dragged onto
    the bid in Tidy.
  - `run-floor-takeoff`: set up the discipline's workspace, read a sheet, confirm its scale
    and trace rooms and areas as proposals for review.
  - `draft-proposal-from-budget`: turn a priced budget into proposal line items, left as a
    draft for the estimator.

## How actions are controlled

- Read tools are marked read-only. Tools that change something are not, so Claude asks before
  running them, and tools that archive, delete, clear or overwrite are marked destructive.
- Tools run on Tidy's servers, so no Tidy tab needs to be open, and changes show live in any
  Tidy tab you do have open. An admin can choose to run some actions in the user's own Tidy tab
  instead; those tools' descriptions then start `[Runs in your open Tidy tab]`.
- Tools that email people outside your company (sending a proposal, an RFQ, an RFI, a follow-up)
  can show you the exact emails first, and send only after you approve.
- Agent takeoff shapes land as dashed proposals. They count as measured work only after a person
  accepts them, in Tidy or by asking Claude to accept the ones they reviewed.
- An organization admin can set any action to Block, Ask or Allow under Settings, Agent
  permissions in Tidy. Block always wins.

## Where your data goes

Tidy stores your organization's data in its own Supabase database and file storage. The one
call that goes anywhere other than the connector is that signed upload, and it goes to the
same Tidy file storage. The
connector runs on Tidy's servers operated by automatedconstruction.io. When a tool reads or
summarizes a document, its text is sent to an AI model provider through OpenRouter. Email
automations (follow-ups, reports, notifications) run on Tidy's n8n automation server and
send from Tidy's mailbox. Tool calls may be traced in LangSmith for debugging when Tidy has
tracing turned on, and error reports are scrubbed of personal data before they go to Tidy's
own error tracker. Tidy receives the arguments of the tool calls Claude makes, not the rest
of your conversation. Full details: [Privacy Policy](https://tidytakeoff.com/privacy).

## Removing it

Uninstall the plugin or remove the connector in Claude to end access. You can also sign the
connection out in Tidy under Settings, Signed-in devices.

## Support

Email [odalo@automatedconstruction.io](mailto:odalo@automatedconstruction.io) or visit
[tidytakeoff.com/docs](https://tidytakeoff.com/docs).
