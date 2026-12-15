---
name: inboxplenty
description: How to run email sequences, mailboxes and warm-up with the InboxPlenty tools: finding the company, writing a sequence, adding people, reviewing each email before it sends, reading replies and checking warm-up. Use whenever the user asks for email sequences, outreach emails, replies or mailbox warm-up in InboxPlenty.
---

# Email sequences, mailboxes and warm-up with InboxPlenty

InboxPlenty runs email-only sequences from the user's own sending mailboxes,
keeps each mailbox warmed up and gathers every reply in one inbox. Nothing is
sent until the user has reviewed it.

## Workflow

1. **Find the company.** Call `companies_findCompanies` first. Every other tool
   takes a `companyId`, and a user may have several companies.
2. **Read the guide.** Each sequence tool names a guide in its description.
   Read it with `skills_getSkill` before the first change, and follow it.
3. **Check the mailboxes.** `inbox_listInboxes` lists the sending mailboxes;
   `inbox_listWarmupInboxes` and `inbox_getWarmupAnalytics` show warm-up.
   Turn warm-up on with `inbox_enableWarmup`. New mailboxes and domains are
   bought in the InboxPlenty app, not in chat.
4. **Write the sequence.** Create it with `sequences_saveSequence` and add
   email steps with `sequences_addSequenceStep`.
5. **Add people.** `sequences_addSequenceMembers` for a few people, or
   `sequences_importFromSmartList` for a whole list (`lists_getLists`).
6. **Review.** `sequences_getSequenceExecutions` lists the queued emails and
   `sequences_previewSequenceExecution` shows one as it will be sent. Show the
   user the emails. `sequences_sendTestEmail` sends a test to the user.
7. **Send only after approval.** When the user says yes, approve with
   `sequences_approveSequenceExecutions`, then send with
   `sequences_executeSequenceExecutions`.
8. **Replies.** `inbox_listUniboxThreads` shows replies across mailboxes.
   Draft an answer with `inbox_generateReply`, show it, and send it with
   `inbox_sendReply` once the user approves. A person who replies leaves the
   sequence.

## Rules

- Never send, approve or schedule email without the user's clear go-ahead.
- Email to people who opted out is never sent: check `sequences_getUnsubscribes`
  and add opt-outs with `sequences_addUnsubscribe`.
- Don't invent facts, numbers, quotes or testimonials about the user's business.
