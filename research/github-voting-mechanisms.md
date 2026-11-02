# GitHub Mechanisms for Public, Auditable Votes

_Research for issue [#10](https://github.com/we-the-repo/constitution/issues/10), part of the launch map [#7](https://github.com/we-the-repo/constitution/issues/7). It compares ways to run citizen votes on GitHub or next to it. It does not pick one. A human makes that call on a later ticket._

_[AI-drafted] Compiled by Claude (Opus 5.5) at a founder's direction. Facts checked against current docs and source code on 2026-11-01._

---

## What we need

Our rules are in [`process/00-how-this-works.md`][2]. A vote has to do these things:

- **Public.** Show every vote with the account, the time, and an optional reason (§5).
- **One account, one voice.** Anyone with a GitHub account can vote (§2, §5).
- **Flag new accounts.** Accounts under 30 days old when the vote opens get flagged. Their votes still count (§5).
- **Pick one.** Citizens choose one of several competing PRs. It is not a yes/no vote on each one ([#7](https://github.com/we-the-repo/constitution/issues/7)).
- **Hard to tamper with.** No one should be able to quietly change a vote after the fact.
- **Ranked or approval ballots.** We don't use these yet. We checked them anyway, in case a later rule asks for them.

---

## TL;DR

- **Nothing built into GitHub does all of this alone.** Each built-in tool misses at least one need.
- **Reactions** (👍 etc.) show who reacted and when. But people can remove them later and leave no trace. There's also no history of changes. Reactions are one click, with no place for a reason.
- **Discussions polls** are anonymous. The API gives only totals, not who voted. That breaks our "every vote is public" rule.
- **Comments in a fixed format** (like `VOTE: B`) are the best fit among built-in tools. Each one shows the account and the time, and has room for a reason. Edits leave a public trail, and so do deletions. They can carry pick-one, ranked, or approval ballots. A person or a script has to count them.
- **A GitHub Action that counts** can add what's missing. It can check account age, flag new accounts, and apply the rules. It can save a snapshot of every vote as a git commit. Actions are free on public repos with standard runners.
- **GitVote** (a ready-made CNCF bot) runs yes/no votes using reactions. It only counts a fixed list of voters. It has no pick-one ballot across competing PRs.
- **Outside tools** (Elekto, Helios, CIVS, OpaVote) do ranked or secret ballots well. Most of them keep votes **secret**, though. That clashes with our rule that votes are public.
- **Nothing stops an admin.** On GitHub, a repo admin can delete a whole issue for good. Any copy we control can also be changed. The defense is to keep copies in more than one place.

---

## Comparison table

| Option | Every vote public with account + time? | Can flag accounts < 30 days? | Pick one of many? | Ranked / approval? | Resists changes after the fact? | Cost | Setup |
|---|---|---|---|---|---|---|---|
| **Issue / PR reactions** | Yes, while the vote is open. API returns user + time. ([1]) | Not by itself. A script can look up each account's age. ([5]) | Only yes/no per item. Pick-one needs one item per option, and people can react to several. | No | **Weak.** Reactions can be removed. We found no event that logs it. ([1], [3]) Locking freezes them. ([4]) | Free | None |
| **Fixed-format comments** | Yes. Account + time on each comment. Room for a reason. | Not by itself. A script can check. ([5]) | Yes (`VOTE: B`) | Yes, if the format allows it (`RANK: B > A > C`) | **Medium.** Edits show a public history. ([6]) Deletions leave a public timeline entry. ([7]) Admins can delete the whole issue. ([8]) | Free | Low. Needs a written format and a counter. |
| **Discussions poll** | **No.** Only totals. No list of voters. ([9]) | No | Yes (2–8 options) ([10]) | No | **Weak.** Editing the poll resets all votes. ([10]) | Free | None |
| **GitHub Action that counts** (on top of comments or reactions) | Yes. It can publish a full vote list. | **Yes.** Reads `created_at` for each account. ([5]) | Yes | Yes. Any counting rule we write. | **Stronger.** It can commit snapshots to git. Rulesets can block force-pushes and deletions. ([11]) | Free on public repos ([12]) | Medium. Someone has to write and maintain it. |
| **GitVote** (CNCF GitHub App) | Yes. Reactions on the bot's comment. Optional public audit page. ([13], [14]) | No | No. Only in favor / against / abstain. ([13]) | No | Medium. Results are posted as a comment and a PR check. ([13]) | No price listed. Can self-host. ([13]) | Low to install. Only a listed set of people get a binding vote. ([14]) |
| **Elekto** | **No.** Secret ballot. ([15]) | Not built in | Yes | Ranked (Condorcet) ([15], [16]) | Strong for secrecy. Voter list kept in git. ([16]) | Free software. We'd host it. | High. Server, database, GitHub OAuth app. ([16]) |
| **Helios** | **No.** Encrypted, secret ballot. Voters get a tracker. ([17]) | No | Yes | Approval-style. Not ranked. ([18]) | Strong. Anyone can check the count. ([17]) | Free | Low (hosted) to high (self-host). GitHub login supported. ([19]) |
| **CIVS** | No. Email-based, not tied to GitHub accounts. ([20]) | No | Yes | Ranked (Condorcet) ([20]) | Unknown | Free ([20]) | Low |
| **OpaVote** | Not documented | No | Yes | Ranked, STV, Condorcet, and more ([21]) | Unknown | Free up to 25 voters. Then $10 per 125 voters. ([21]) | Low |
| **Snapshot** | Yes, but by crypto wallet, not GitHub account. ([22]) | No | Yes | Approval, ranked, and more ([23]) | Unknown | Not checked | Medium. Voters need a wallet. |

---

## Notes on each option

### 1. Reactions on an issue or PR

- **What you see.** The reactions API lists each reaction with the `user` and `created_at`. ([1]) GitHub treats every PR as an issue, so this works on PRs too. ([24])
- **Choices.** There are eight reactions: 👍 👎 😄 😕 ❤️ 🎉 🚀 👀. ([1])
- **No reason.** A reaction is one click. It has no text. A reason would need a separate comment.
- **Tampering.** There's an API call to delete a reaction. ([1]) The issue timeline has no event for adding or removing one. ([3]) We also found no Actions trigger for reactions in the list of workflow events. ([25]) So a vote can disappear and leave no trace. A tally is only as good as the last snapshot.
- **Locking.** Locking an issue turns off reactions for everyone. ([4]) That freezes the count at close.
- **Pick-one.** One PR per option means people can 👍 more than one. Making it pick-one needs a script that throws out double votes.
- **Note.** Our own process doc already says reactions are "signals, not votes" (§3.4).

### 2. Comments in a fixed format

- **What you see.** Each comment shows the account and the time. The reason fits in the same comment.
- **Ballot types.** Any format we write down works. Pick-one (`VOTE: B`), approval (`APPROVE: A, C`), or ranked (`RANK: B > A > C`).
- **Edits leave a trail.** Anyone who can read the repo can see a comment's edit history. It shows who edited and when. ([6])
- **But the trail can be thinned.** The author, or anyone with write access, can delete the text of an old revision. The name and time of that edit stay. ([6])
- **Deletions leave a trail too.** Anyone with write access can delete comments. Deleting a comment adds a timeline event anyone can see. Only people with write access see who did it. ([7])
- **Moderators can edit.** Anyone with write access can edit other people's comments. ([7]) Those edits show up in the edit history. ([6])
- **The big risk.** Admins can delete a whole issue for good. ([8])
- **Late votes.** Locking a conversation stops new comments from people without write access. ([4])

### 3. Discussions polls

- **Anonymous.** The API has only `totalVoteCount` and "did *I* vote?" fields. There's no list of voters. ([9]) That fails our §5 rule.
- **Limits.** 2 to 8 options. Each option is up to 128 characters. Voters can't change their vote. Editing the poll wipes all votes. ([10]) _Note: the current docs page no longer states these limits. Our source is the text GitHub added when polls launched. ([10]) The current page only says "at least two options." ([26])_
- **Who can vote.** Anyone with read access. ([26])

### 4. A GitHub Action that counts (custom)

- **What it adds.** It reads comments or reactions through the API. It looks up each voter's account and reads `created_at`, so it can flag accounts under 30 days old. ([5]) It applies our rules: one vote per account, the 25-vote minimum, majority or two-thirds.
- **When it runs.** It can run on each comment. The `issue_comment` trigger fires on create, edit, and delete. ([25]) It can also run on a schedule, every 5 minutes at most. Schedules can lag when GitHub is busy. ([25])
- **A gotcha.** In a public repo, scheduled workflows turn off after 60 days with no repo activity. ([25])
- **Snapshots.** It can commit the full vote list to the repo as a file. Rulesets can block force-pushes and branch deletion, and can require signed commits. ([11]) That makes quiet rewrites harder. It doesn't stop an admin who can bypass rules.
- **Cost.** Standard GitHub-hosted runners are free on public repos. ([12])
- **Effort.** Someone writes it, tests it, and keeps it working. The rules it follows should be public too.

### 5. GitVote (CNCF)

- **How it works.** A collaborator types `/vote` on an issue or PR. The bot posts a comment. People vote with 👍 (for), 👎 (against), or 👀 (abstain). Picking more than one doesn't count. When time is up, results post as a new comment. On PRs it adds a pass/fail check. ([13])
- **Who counts.** Only "binding" voters count. You list them as GitHub users or teams. If you list no one, only repo collaborators count. ([14]) To let any GitHub account vote, we would have to change it or work around it.
- **Audit page.** There's an optional public page that lists every vote recorded for the repo. ([14])
- **Rules.** You set the length, the pass threshold, and how abstentions count. ([14])
- **Gaps for us.** No pick-one across competing PRs. No account-age flag.
- **Hosting.** Install the GitHub App, or run your own copy with Helm. ([13])

### 6. Elekto

- **What it is.** An election app built for Kubernetes and hosted by CNCF. It uses ranked (Condorcet) ballots. Ballots are secret. ([15])
- **Setup.** Elections and voter lists live in a "meta" git repo and change by PR. It logs in with a GitHub OAuth app. It needs a server and a MySQL database. ([16])
- **Fit.** Good for ranked votes tied to GitHub accounts. Its secret ballot is the opposite of our public-vote rule.

### 7. Helios

- **What it is.** An open-audit voting system. Votes are encrypted in the browser. Each voter gets a tracker to check that their vote was counted. ([17])
- **Login.** The open-source server includes a GitHub login option. ([19])
- **Ballots.** Approval-style questions with a min and max number of picks. No ranked ballots. ([18])
- **Fit.** Very strong against tampering. But votes are secret by design.

### 8. CIVS, OpaVote, Snapshot

- **CIVS.** Free. Ranked (Condorcet). Voters get an email link. Public polls limit voting to one vote per IP address. ([20]) Not tied to GitHub accounts.
- **OpaVote.** Ranked choice, STV, Condorcet, and more. Free up to 25 voters and 10 candidates. Then $10 per 125 voters. ([21])
- **Snapshot.** Supports many ballot types, ranked choice too. ([23]) Voting power comes from crypto wallet addresses and token holdings. ([22]) That doesn't match "one GitHub account = one voice."

### A related GitHub setting

- **Interaction limits.** A repo can block accounts under **24 hours** old from commenting for a while. The block can last up to 6 months. ([27]) That's much shorter than our 30-day flag. It also blocks people. It doesn't flag them.

---

## Open questions

These are for a human to decide on a later ticket ([#11](https://github.com/we-the-repo/constitution/issues/11) is blocked on this one).

1. **Public vs. secret.** Our rules say votes are public. The strongest tamper-proof tools keep votes secret. Do we keep "public" as the top rule?
2. **What counts as "the record"?** GitHub's live thread, a snapshot committed to git, or both? Who can change each one?
3. **Who holds admin rights?** Admins can delete issues for good. Should an outside copy (a mirror or an archive) exist so no one can do that quietly?
4. **Where does a pick-one vote live?** On one of the competing PRs? On a separate issue that links them all? On a Discussion?
5. **Changing your vote.** Can a citizen change their vote before close? If yes, does the last vote count?
6. **Who builds and runs the counter?** A custom Action means someone maintains it. GitVote would need changes for open voting.
7. **Ranked or approval later?** Not needed now. But the ballot format we pick should leave room for it.

---

## Sources

1. [GitHub REST API: Reactions](https://docs.github.com/en/rest/reactions/reactions)
2. [we-the-repo: How this works (process doc)](https://github.com/we-the-repo/constitution/blob/main/process/00-how-this-works.md)
3. [GitHub REST API: Issue event types](https://docs.github.com/en/rest/using-the-rest-api/issue-event-types)
4. [GitHub Docs: Locking conversations](https://docs.github.com/en/communities/moderating-comments-and-conversations/locking-conversations)
5. [GitHub REST API: Get a user (`created_at`)](https://docs.github.com/en/rest/users/users#get-a-user)
6. [GitHub Docs: Tracking changes in a comment](https://docs.github.com/en/communities/moderating-comments-and-conversations/tracking-changes-in-a-comment)
7. [GitHub Docs: Managing disruptive comments](https://docs.github.com/en/communities/moderating-comments-and-conversations/managing-disruptive-comments)
8. [GitHub Docs: Deleting an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/administering-issues/deleting-an-issue)
9. [GitHub GraphQL API: Discussions (`DiscussionPoll`, `DiscussionPollOption`)](https://docs.github.com/en/graphql/reference/discussions)
10. [github/docs PR #17029: poll limits text](https://github.com/github/docs/pull/17029/files)
11. [GitHub Docs: Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)
12. [GitHub Docs: GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
13. [cncf/gitvote README](https://github.com/cncf/gitvote)
14. [cncf/gitvote config reference (`.gitvote.yml`)](https://github.com/cncf/gitvote/blob/main/docs/config/.gitvote.yml)
15. [Elekto home page](https://elekto.dev/)
16. [elekto-io/elekto README](https://github.com/elekto-io/elekto)
17. [Helios FAQ](https://vote.heliosvoting.org/faq)
18. [Helios v4 spec (question format)](https://sites.google.com/site/heliosvoting/verification-specs/helios-v4)
19. [helios-server auth systems (includes `github.py`)](https://github.com/benadida/helios-server/tree/master/helios_auth/auth_systems)
20. [CIVS home page](https://civs1.civs.us/)
21. [OpaVote pricing](https://www.opavote.com/pricing)
22. [Snapshot docs: Voting strategies](https://docs.snapshot.box/user-guides/voting-strategies)
23. [Snapshot docs: Voting types](https://docs.snapshot.box/proposals/voting-types)
24. [GitHub REST API: Issues ("every pull request is an issue")](https://docs.github.com/en/rest/issues/issues)
25. [GitHub Docs: Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
26. [GitHub Docs: Participating in a discussion](https://docs.github.com/en/discussions/collaborating-with-your-community-using-discussions/participating-in-a-discussion)
27. [GitHub Docs: Limiting interactions in your repository](https://docs.github.com/en/communities/moderating-comments-and-conversations/limiting-interactions-in-your-repository)

[1]: https://docs.github.com/en/rest/reactions/reactions
[2]: https://github.com/we-the-repo/constitution/blob/main/process/00-how-this-works.md
[3]: https://docs.github.com/en/rest/using-the-rest-api/issue-event-types
[4]: https://docs.github.com/en/communities/moderating-comments-and-conversations/locking-conversations
[5]: https://docs.github.com/en/rest/users/users#get-a-user
[6]: https://docs.github.com/en/communities/moderating-comments-and-conversations/tracking-changes-in-a-comment
[7]: https://docs.github.com/en/communities/moderating-comments-and-conversations/managing-disruptive-comments
[8]: https://docs.github.com/en/issues/tracking-your-work-with-issues/administering-issues/deleting-an-issue
[9]: https://docs.github.com/en/graphql/reference/discussions
[10]: https://github.com/github/docs/pull/17029/files
[11]: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets
[12]: https://docs.github.com/en/billing/concepts/product-billing/github-actions
[13]: https://github.com/cncf/gitvote
[14]: https://github.com/cncf/gitvote/blob/main/docs/config/.gitvote.yml
[15]: https://elekto.dev/
[16]: https://github.com/elekto-io/elekto
[17]: https://vote.heliosvoting.org/faq
[18]: https://sites.google.com/site/heliosvoting/verification-specs/helios-v4
[19]: https://github.com/benadida/helios-server/tree/master/helios_auth/auth_systems
[20]: https://civs1.civs.us/
[21]: https://www.opavote.com/pricing
[22]: https://docs.snapshot.box/user-guides/voting-strategies
[23]: https://docs.snapshot.box/proposals/voting-types
[24]: https://docs.github.com/en/rest/issues/issues
[25]: https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows
[26]: https://docs.github.com/en/discussions/collaborating-with-your-community-using-discussions/participating-in-a-discussion
[27]: https://docs.github.com/en/communities/moderating-comments-and-conversations/limiting-interactions-in-your-repository
