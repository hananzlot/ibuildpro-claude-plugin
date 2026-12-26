# iBuildPro for Claude

iBuildPro is a CRM and job-management platform for home-improvement and construction contractors. This plugin connects Claude to your iBuildPro workspace, so you can ask about your business and get everyday work done in conversation.

## What you can do

- **Ask about your business.** Which jobs have not been contacted in two weeks, what your open invoice balance is, who is on the calendar tomorrow, how the sales team did this month.
- **Get work done.** Create a lead or a job, book an appointment, build and send an estimate, create and send an invoice or a statement, record a payment or a vendor bill, add tasks and notes, text or email a customer, and file a document to a job.

## What you need

An iBuildPro account. Any role works. There is nothing to install besides this plugin.

## Signing in

The first time Claude uses the plugin, a sign-in window opens. Sign in with your own iBuildPro login and approve the connection. Claude can then see and do only what your role allows in the app: admins see the whole company, sales reps see their own leads and jobs, and field staff see their schedule. Data is never shared between companies.

You can disconnect at any time, from Claude or from Settings in iBuildPro.

## What this plugin contains and where data goes

This plugin contains no code. It holds one setting: the address of iBuildPro's own server, `https://mcp.ibuildpro.ai/mcp`. Every tool runs on that server, which iBuildPro operates.

- The server receives only what Claude sends to a tool (for example a customer name or an invoice amount) and returns the matching iBuildPro data. It does not read your conversation or Claude's memory.
- The plugin sends nothing to any other service, runs nothing on your computer, and stores nothing on your computer.
- Sign-in uses OAuth 2.0. Your password is entered on iBuildPro's own sign-in page and is never shown to Claude.

## What it can do in your name

Claude can only do what your iBuildPro role allows. Within that, the server's tools can:

- **Send.** Text and email customers, vendors and teammates; send estimates, contracts, change orders, invoices, statements, review requests and bid invitations; send the confirmations and cancellations that go with booking or cancelling an appointment; switch a holiday greeting on so it goes out on its day.
- **Publish.** Post a bid request as an open job that confirmed trade professionals can see, change what the company's public booking page shows, and (for a trade professional) post a public reply to a review on their own listing.
- **Cancel, void and delete.** Cancel an appointment or a team meeting, void an invoice or a vendor bill, write off a bill, decline a proposal, close a bid request. Most of these keep a record. Some actions cannot be undone, including merging two jobs (the merged job is deleted), deleting one of the company's own holiday greetings, removing numbers from the holiday greeting phone list, removing a time-off entry, and marking a subcontract as signed.
- **Buy.** Place a real order with a connected supplier for a saved purchase order, on the company's own supplier account, only after you confirm it.
- **Change access.** A company admin can add a team member (which creates their login and emails their sign-in details), change their roles, and suspend or restore their account.

Tools that send something or change existing information are labelled as such, so Claude can ask you first.

## What it does not do

- It does not charge a card and it does not send or transfer money. A payment is recorded after it has happened; a customer pays through the contractor's own invoice page; a vendor bill can be given a planned pay date, which pays no one.
- It does not rank or score your employees.

## Privacy and support

- Privacy policy: https://app.ibuildpro.ai/privacy.html
- Setup guide: https://app.ibuildpro.ai/connect-your-ai.html
- Support: support@ibuildpro.ai

## Licence

The text files in this folder (the manifest, the server address file and this README) are released under the MIT licence; see `LICENSE`. The iBuildPro name and logo are trademarks of iBuildPro Inc. and are not licensed. The iBuildPro service itself is provided under the iBuildPro terms of service.
