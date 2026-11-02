# Prior Art: Public Lawmaking on GitHub and Similar Platforms

_Research for issue [#15](https://github.com/we-the-repo/constitution/issues/15), under the launch map [#7](https://github.com/we-the-repo/constitution/issues/7)._
_Question: what happened to earlier tries at public lawmaking online? Why did they take off or stall? What should we learn before a launch built on votes between competing amendments?_

This file is about **platforms and projects**. The theory side (deliberation, sortition, liquid democracy) is on the branch `research/amendment-30-prior-art`. We do not repeat it here.

This file does not make launch decisions. It lists facts and lessons. Humans decide.

---

## TL;DR

- **Tools are not the hard part.** Almost every project here had working software. Most stalled because nobody with power had to act on the result.
- **Binding power wins.** When a government promised to act (Taiwan on Uber, Barcelona's city plan, Finland's 50,000-signature rule), people showed up and things changed. When it did not, people drifted off.
- **Politics can switch a platform off.** Iceland's draft died after an election. Madrid cut its platform after a new mayor. The U.S. "We the People" petition site went dark on Inauguration Day 2021.
- **Thresholds cut both ways.** Madrid's bar was so high that 2 of about 20,000 proposals reached a vote. The White House raised its bar from 5,000 to 100,000 because too many petitions cleared it.
- **A few people do most of the work.** In Barcelona, about 1,500 people wrote the proposals that tens of thousands voted on.
- **Git for law already exists, but only as a record.** D.C. and the German "Bundes-Git" put law on GitHub. Pull requests are only merged after a legislature passes the law. Nobody has used pull requests and votes as the real decision step for a constitution.
- **Design that finds common ground helps.** Pol.is (vTaiwan, Bowling Green) shows which ideas win across camps. Plain up/down votes on rival drafts do not.
- **Money runs out.** Madison ran seven years on less than $1 million in grants, then shut down.

---

## Summary table

| Project | Years | What it was | Size | Outcome | Why it took off or stalled |
|---|---|---|---|---|---|
| **vTaiwan + Pol.is** (Taiwan) | 2015– | Online talks on tech laws, using Pol.is to find agreement | About 200,000 people over 26 cases ([MIT Tech Review](https://www.technologyreview.com/2018/08/21/240284/the-simple-but-ingenious-system-taiwan-uses-to-crowdsource-its-laws/)) | Uber rules adopted. 80% of cases led to "decisive government action" ([vTaiwan](https://info.vtaiwan.tw/)) | Ministers took part. But the government was never bound. Not used for major decisions since 2018 ([Living Library](https://thelivinglib.org/?p=57365)) |
| **Iceland constitution** | 2010–2013 | 25 citizens drafted a constitution and posted drafts online for comment | About 3,600 comments, 360 suggestions ([Slate](https://www.slate.com/articles/technology/future_tense/2014/07/five_lessons_from_iceland_s_failed_crowdsourced_constitution_experiment.single.html)) | 67% yes in a 2012 vote. Parliament never passed it ([Wikipedia](https://en.wikipedia.org/wiki/2012_Icelandic_constitutional_referendum)) | Too many approval steps. Fought existing institutions. Stalled before an election, then shelved |
| **Decidim** (Barcelona, now global) | 2016– | Open-source platform for proposals, debate, votes, budgets | 39,049 people, 10,860 proposals for the 2016–2019 city plan ([Barcelona report](https://bcnroc.ajuntament.barcelona.cat/jspui/bitstream/11703/108616/1/MG_Sarri%C3%A0-Sant%20Gervasi_2016-2019.pdf)) | Proposals fed the city's official plan. Now 574 sites in 36 countries ([Decidim](https://decidim.org/usedby)) | City leaders committed in advance. Open code let others reuse it |
| **Decide Madrid / Consul** | 2015– | Citizen proposals; 1% support sends one to a city vote | ~20,000 proposals; 2 reached a vote ([GovLab](https://blog.thegovlab.org/post/beyond-protest-examining-the-decide-madrid-platform-for-public-engagement)) | Both passed. Platform cut back after 2019 ([Democracy Technologies](https://democracy-technologies.org/?p=3431)) | Bar too high. Then a new government cut the budget |
| **Better Reykjavik** | 2010– | Ideas with "for" and "against" points; top ideas go to the city council | 70,000+ of 120,000 people have taken part ([Citizens Foundation](https://citizens.is/impact/better_reykjavik/)) | About 450 ideas sent to council; ~700 built through the budget | Council promised to review top ideas monthly. Simple, local, real money |
| **Madison** (OpenGov Foundation, U.S.) | 2011–2019 | Comment on bill text line by line | "Thousands" of users, 75+ governments ([OpenGov Foundation](https://medium.com/@OpenGovFdn/say-goodbye-to-madison-84629ce013a0)) | Used for the OPEN Act. Shut down Feb 2019 | Ran on under $1 million in grants. Funding, not tech, ended it |
| **D.C. Code on GitHub** | 2013– | D.C.'s official law text kept in a public GitHub repo | 181 pull requests, mostly from a few regular accounts ([GitHub](https://github.com/DCCouncil/law-xml/pulls?q=is%3Apr)) | A citizen's typo fix was merged in 2018 ([DCist](https://dcist.com/story/18/11/28/github-is-a-programming-website-so-what-is-d-c-s-legal-code-doing-on-there)) | Works well as a record. Not a place to change what the law says |
| **Bundes-Git** (Germany) | 2012–2022 | All federal laws as Markdown in git | 1,900+ stars; last update 2022 ([GitHub](https://github.com/bundestag/gesetze)) | Only laws passed by the Bundestag get merged ([netzpolitik](https://netzpolitik.org/2012/open-government-deutsche-bundesgesetze-und-verordnungen-jetzt-auch-als-git-repository/)) | Volunteer-run mirror. Went quiet |
| **We the People** (White House petitions) | 2011–2021 | Petitions; a set number of signatures got an official reply | 321 of 323 petitions over the bar got a reply by 2016 ([Wikipedia](https://en.wikipedia.org/wiki/We_the_People_(petitioning_system))) | Shut off Jan 20, 2021 | Bar raised twice. Replies, not action. Ended with a new president |
| **Finland citizens' initiative** | 2012– | 50,000 signatures in 6 months sends a bill to parliament | Same-sex marriage bill passed ([OII](https://www.oii.ox.ac.uk/finnish-decision-to-allow-same-sex-marriage-shows-the-power-of-citizen-initiatives/)) | First citizen bill to become law | Real legal path. But most citizen bills are rejected |
| **Marco Civil** (Brazil) | 2009–2014 | Internet rights law drafted in open online rounds | 2,000+ contributions ([Wikipedia](https://en.wikipedia.org/wiki/Brazilian_Civil_Rights_Framework_for_the_Internet)) | Passed in 2014 | Government sponsor carried it into Congress |
| **Bowling Green, KY** | 2018, 2025 | City-wide Pol.is talk, with AI summary in 2025 | ~8,000 people, ~10% of residents, 1M+ votes ([Gizmodo](https://gizmodo.com/a-kentucky-town-experimented-with-ai-the-results-were-stunning-2000641233)) | 2,370 ideas with 80%+ agreement | County ran it. Clear local question |
| **Law as code** (Catala, OpenFisca, OECD) | 2013– | Write rules as computer code next to the text | Catala used by France's tax agency ([EU catalogue](https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/catala)) | Narrow, technical wins | Works for tax and benefits math. Not for values questions |

---

## Per-project notes

### vTaiwan and Pol.is (Taiwan, 2015–)

**What it was.** vTaiwan is a four-step process: proposal, opinion, reflection, law ([vTaiwan](https://info.vtaiwan.tw/)). The key tool is Pol.is. People post short statements and vote agree or disagree. There is no reply button. The site groups people by how they vote. It shows where groups split and where they agree ([MIT Tech Review](https://www.technologyreview.com/2018/08/21/240284/the-simple-but-ingenious-system-taiwan-uses-to-crowdsource-its-laws/)).

**Numbers.** About 200,000 people took part across 26 cases by 2018 ([MIT Tech Review](https://www.technologyreview.com/2018/08/21/240284/the-simple-but-ingenious-system-taiwan-uses-to-crowdsource-its-laws/)). The Uber case had more than 4,000 people in a four-week Pol.is round ([vTaiwan](https://info.vtaiwan.tw/)).

**Outcome.** The site says 80% of cases led to "decisive government action" ([vTaiwan](https://info.vtaiwan.tw/)). Uber rules were adopted. In the Uber case, a pro side and an anti side formed. Together they produced seven statements that nearly everyone approved ([MIT Tech Review](https://www.technologyreview.com/2018/08/21/240284/the-simple-but-ingenious-system-taiwan-uses-to-crowdsource-its-laws/)). But an alcohol-sales bill built on vTaiwan never became law ([same](https://www.technologyreview.com/2018/08/21/240284/the-simple-but-ingenious-system-taiwan-uses-to-crowdsource-its-laws/)).

**Why it stalled.** The government never had to follow the results. A co-founder called it "a tiger without teeth." It stayed limited to digital-economy topics ([MIT Tech Review](https://www.technologyreview.com/2018/08/21/240284/the-simple-but-ingenious-system-taiwan-uses-to-crowdsource-its-laws/)). The same co-founder later said it "hasn't been used for any major decisions since 2018" and that "legislators don't take it seriously" ([Living Library, quoting The Daily Beast](https://thelivinglib.org/?p=57365)).

**Pol.is lives on.** Its code is open source and still active ([GitHub](https://github.com/compdemocracy/polis)). Bowling Green used it in 2025 (see below).

### Iceland's crowdsourced constitution (2010–2013)

**What it was.** After the 2008 crash, Iceland chose 25 citizens to draft a new constitution. The Supreme Court voided their election over ballot problems. Parliament then appointed most of them to a council anyway, by a vote of 30 to 21 ([Wikipedia](https://en.wikipedia.org/wiki/2010%E2%80%9313_Icelandic_constitutional_reform)). The council posted 12 drafts online. The public sent about 3,600 comments, which led to about 360 suggestions ([Slate, by Hélène Landemore](https://www.slate.com/articles/technology/future_tense/2014/07/five_lessons_from_iceland_s_failed_crowdsourced_constitution_experiment.single.html)). Other counts differ. A 2011 news story said the site got more than 1,600 comments ([Phys.org/AFP](https://phys.org/news/2011-07-icelanders-world-web-constitution.html)).

**Outcome.** In an October 2012 advisory vote, 66.9% said yes to using the draft. Turnout was 48.9% ([Wikipedia](https://en.wikipedia.org/wiki/2012_Icelandic_constitutional_referendum)). The bill had majority support in Parliament. But a filibuster kept it from a vote before the 2013 election. The winners of that election opposed it. It has been "on ice" since ([Wikipedia](https://en.wikipedia.org/wiki/2010%E2%80%9313_Icelandic_constitutional_reform)).

**Why it stalled.** Landemore lists five lessons ([Slate](https://www.slate.com/articles/technology/future_tense/2014/07/five_lessons_from_iceland_s_failed_crowdsourced_constitution_experiment.single.html)):
1. Plan the steps after the vote. Nobody knew what came next.
2. Explain your design choices in public.
3. Count the hurdles. Three approvals were too many. A smaller goal might have passed.
4. Don't fight existing institutions. The drafters ended up against the court, a party, scholars, and the press.
5. Use experts carefully. Lawyers' edits sometimes changed what the drafters meant.

### Decidim (Barcelona, 2016–)

**What it was.** Barcelona built Decidim, an open-source platform for proposals, debates, votes, and budgets. Its first big use was the city's 2016–2019 action plan.

**Numbers.** 39,049 people took part. They sent 10,860 proposals: 9,560 from the public and 1,300 from the city. About 24,000 took part online and 15,000 in person, at more than 540 meetings ([Barcelona district report](https://bcnroc.ajuntament.barcelona.cat/jspui/bitstream/11703/108616/1/MG_Sarri%C3%A0-Sant%20Gervasi_2016-2019.pdf)). But only 1,555 unique users wrote proposals ([Metadecidim slides](https://meta.decidim.barcelona/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBZ2tDIiwiZXhwIjpudWxsLCJwdXIiOiJibG9iX2lkIn19--bc4649cb9b5e0b22a2498450bf9ef30db34ccaf1/Una_mirada_al_proc%C3%A9s_PAM_2016_S%C3%ADlvia_Luque.pdf)).

**Outcome.** Proposals went into the city's official plan. Today Decidim runs on 574 sites in 36 countries. Users include the European Commission, New York City, Helsinki, and the French National Assembly ([Decidim](https://decidim.org/usedby)).

**What we learned.** Each comment is tagged as for, against, or neutral. A study found that "against" comments drew more discussion. The authors saw that as healthy debate ([Aragón et al., 2017](https://arxiv.org/abs/1707.06526)). Researchers who studied Decidim in other Catalan towns found little real back-and-forth ([Borge et al. slides](https://meta.decidim.org/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBdDBDIiwiZXhwIjpudWxsLCJwdXIiOiJibG9iX2lkIn19--22a4b02653af543d4f8a29b3bf5339b246c26135/9-RosaBorge_DecidimFest.pdf)).

### Decide Madrid / Consul (2015–)

**What it was.** Anyone in Madrid could post a proposal. If 1% of residents over 16 backed it (about 27,000 people), it went to a city-wide vote ([GovLab](https://blog.thegovlab.org/post/beyond-protest-examining-the-decide-madrid-platform-for-public-engagement)). The software, Consul, is open source.

**Numbers.** Almost 20,000 proposals by 2017. Only two reached the vote ([GovLab](https://blog.thegovlab.org/post/beyond-protest-examining-the-decide-madrid-platform-for-public-engagement)). A later count said 28,000 proposals, with one becoming policy ([Living Library](https://thelivinglib.org/?p=57365)). The February 2017 vote was open to about 2.7 million residents ([esmartcity](https://www.esmartcity.es/2017/02/14/propuestas-madrid-sostenible-someten-votacion-ciudadana)).

**Outcome.** Both winners passed: a single transit ticket and a "100% sustainable Madrid" plan ([GovLab](https://blog.thegovlab.org/post/beyond-protest-examining-the-decide-madrid-platform-for-public-engagement)). In 2019 a conservative government took over. It cut the budget, dropped 182 approved budget projects, and halved budget funds. Proposals "fell considerably" ([Democracy Technologies](https://democracy-technologies.org/?p=3431)). Former staff set up a foundation to keep Consul going ([same](https://democracy-technologies.org/?p=3431)).

**Why it stalled.** GovLab called the hurdles "a serious flaw in the system and a possible deterrent for future participation" ([GovLab](https://blog.thegovlab.org/post/beyond-protest-examining-the-decide-madrid-platform-for-public-engagement)). Then politics pulled support.

### Better Reykjavik (2010–)

**What it was.** Launched a week before Reykjavik's 2010 city election. People post ideas. Instead of comments, they add points for and against. Everyone votes on both ideas and points ([Citizens Foundation](https://citizens.is/impact/better_reykjavik/)).

**Numbers.** More than 70,000 people have taken part, in a city of 120,000. That is 30,000 users, 10,000 ideas, and 21,000 for-and-against points ([Citizens Foundation](https://citizens.is/impact/better_reykjavik/)).

**Outcome.** About 450 ideas have gone to the city council. Close to 700 ideas have been built through the yearly budget vote ([Citizens Foundation](https://citizens.is/impact/better_reykjavik/)). Note: these are the operator's own numbers, and the page has small gaps between figures.

**Why it lasted.** The council made a standing promise to take up top ideas. Topics are local and concrete. There is real money attached.

### Madison (OpenGov Foundation, U.S., 2011–2019)

**What it was.** A site where people could highlight any line of a bill and comment on it. It began in Rep. Darrell Issa's office during the SOPA/PIPA fight ([Wikipedia](https://en.wikipedia.org/wiki/OpenGov_Foundation)).

**Numbers.** "Thousands of citizen-users" and more than 75 governments over seven years ([OpenGov Foundation](https://medium.com/@OpenGovFdn/say-goodbye-to-madison-84629ce013a0)).

**Outcome.** It was used for the OPEN Act, called the first citizen-drafted bill in Congress, plus city rules in Syracuse and Chicago ([OpenGov Foundation](https://medium.com/@OpenGovFdn/say-goodbye-to-madison-84629ce013a0)). It shut down on February 10, 2019. The code is still on [GitHub](https://github.com/opengovfoundation/madison).

**Why it stalled.** The shutdown post gives no single reason. It says the whole thing ran on "significantly less than $1 million, cobbled together from grants" ([OpenGov Foundation](https://medium.com/@OpenGovFdn/say-goodbye-to-madison-84629ce013a0)). POPVOX, which revived parts of it, put it this way: civic tech "is something everyone agrees should exist and no one knows how to pay for" ([POPVOX](https://medium.com/popvox/bringing-back-madison-839b47f1e1eb)).

### D.C. Code on GitHub (2013–)

**What it was.** Before about 2013, D.C.'s digital law code sat with private publishers. Their copyright made it hard to share. Advocates pushed. Council lawyers released a free copy ([DCist](https://dcist.com/story/18/11/28/github-is-a-programming-website-so-what-is-d-c-s-legal-code-doing-on-there)). The release came with a CC0 (public domain) license ([Sunlight Foundation](https://sunlightfoundation.com/2013/04/15/what-happens-when-you-open-the-dc-code/)). Today the Council keeps its enacted laws in a public GitHub repo. That repo feeds the official D.C. Code website ([DCist](https://dcist.com/story/18/11/28/github-is-a-programming-website-so-what-is-d-c-s-legal-code-doing-on-there)).

**Numbers.** The repo has had 181 pull requests. About 150 of them came from six regular accounts. One was from outside advocate Joshua Tauberer ([GitHub PR list](https://github.com/DCCouncil/law-xml/pulls?q=is%3Apr)).

**Outcome.** In 2018, Joshua Tauberer found a wrong cross-reference. He fixed it with a pull request. A Council lawyer merged it a few days later. The official site updated ([DCist](https://dcist.com/story/18/11/28/github-is-a-programming-website-so-what-is-d-c-s-legal-code-doing-on-there); [the PR](https://github.com/DCCouncil/law-xml/pull/134)).

**Limits.** This is a record of law already passed. Pull requests fix errors. They do not change what the law says. That still happens in the Council.

### Bundes-Git (Germany, 2012–2022)

**What it was.** Activist Stefan Wehrmeyer put all German federal laws on GitHub in Markdown ([netzpolitik](https://netzpolitik.org/2012/open-government-deutsche-bundesgesetze-und-verordnungen-jetzt-auch-als-git-repository/)). The goal: make changes to law easy to trace. The README hoped for the full history of German law one day ([GitHub](https://github.com/bundestag/gesetze)).

**Rules.** Anyone could open a pull request. But only laws actually passed by the Bundestag would be merged. Proposals from groups were welcome for debate. One group sent a draft change to a Wi-Fi liability law as a pull request ([netzpolitik](https://netzpolitik.org/2012/open-government-deutsche-bundesgesetze-und-verordnungen-jetzt-auch-als-git-repository/)).

**Outcome.** The repo has more than 1,900 stars. It was last updated in November 2022 ([GitHub API, repo metadata](https://github.com/bundestag/gesetze)). Despite the "bundestag" name, it was a volunteer project, not run by parliament.

### We the People (White House petitions, 2011–2021)

**What it was.** Anyone could start a petition. Enough signatures in 30 days earned an official reply.

**Thresholds.** The bar started at 5,000. It rose to 25,000 within a month. It rose to 100,000 in January 2013 ([Wikipedia](https://en.wikipedia.org/wiki/We_the_People_(petitioning_system))). The White House said petition activity had grown sharply ([Nextgov](https://www.nextgov.com/emerging-tech/2013/01/white-house-raises-we-people-response-threshold-100000-signatures/60700)).

**Outcome.** By October 2016, 321 of 323 qualifying petitions got a reply, on average after 117 days. One petition, on cell phone unlocking, led to a law in 2014. Under the next administration, replies stopped for over a year. The site was shut off on January 20, 2021 and never came back ([Wikipedia](https://en.wikipedia.org/wiki/We_the_People_(petitioning_system))).

**Why it stalled.** A reply is not a decision. Many replies said no, some as jokes (the "Death Star" petition). And the site depended on one office's goodwill.

### Finland citizens' initiative and Open Ministry (2012–)

**What it was.** Since 2012, 50,000 signatures in six months sends a citizen bill to parliament. Open Ministry, a citizen group, hosted a site to help draft bills ([OII](https://www.oii.ox.ac.uk/finnish-decision-to-allow-same-sex-marriage-shows-the-power-of-citizen-initiatives/)).

**Outcome.** A same-sex marriage bill passed parliament 105 to 92. It was the first citizen bill to become law ([OII](https://www.oii.ox.ac.uk/finnish-decision-to-allow-same-sex-marriage-shows-the-power-of-citizen-initiatives/)).

**Why most fail.** Parties vote as blocs. Citizen bills belong to neither the government nor the opposition. Researchers say they "have fallen into a no-man's land." The marriage bill got through partly because lawmakers voted their conscience ([OII](https://www.oii.ox.ac.uk/finnish-decision-to-allow-same-sex-marriage-shows-the-power-of-citizen-initiatives/)).

### Marco Civil da Internet (Brazil, 2009–2014)

**What it was.** Brazil's Justice Ministry drafted an internet rights law in open online rounds, starting in October 2009 ([Wikipedia](https://en.wikipedia.org/wiki/Brazilian_Civil_Rights_Framework_for_the_Internet)).

**Numbers.** More than 2,000 contributions over two rounds ([Wikipedia](https://en.wikipedia.org/wiki/Brazilian_Civil_Rights_Framework_for_the_Internet)). The second round alone drew 1,141 ([Participedia](https://participedia.net/case/8363)).

**Outcome.** Congress passed it in 2014 ([Wikipedia](https://en.wikipedia.org/wiki/Brazilian_Civil_Rights_Framework_for_the_Internet)). It took five years. A government sponsor carried it the whole way.

### Bowling Green, Kentucky (2018 and 2025)

**What it was.** Warren County ran a county-wide Pol.is talk on the area's future. Google's Jigsaw supplied an AI tool to sum up the results ([Gizmodo](https://gizmodo.com/a-kentucky-town-experimented-with-ai-the-results-were-stunning-2000641233)).

**Numbers.** Nearly 8,000 residents took part over 33 days. That is about 10% of residents. They cast more than a million votes on about 4,000 ideas ([Gizmodo](https://gizmodo.com/a-kentucky-town-experimented-with-ai-the-results-were-stunning-2000641233)). An earlier 2018 round drew more than 2,000 people ([Bowling Green Civic Assembly](https://piano-tuatara-5xkr.squarespace.com/publications-blog/tag/2018)).

**Outcome.** 2,370 ideas had at least 80% agreement ([Gizmodo](https://gizmodo.com/a-kentucky-town-experimented-with-ai-the-results-were-stunning-2000641233)). In November 2025, Jigsaw and the Napolitan Institute launched a national follow-up. It is also called **"We the People."** It invited all 435 House districts ([WNKY](https://www.wnky.com/?p=2520226)). Note the name overlap with this repo.

### Law as code (Catala, OpenFisca, OECD "Rules as Code")

**What it is.** Write a rule as computer code next to the legal text, so the two match. Catala is a programming language for this. Its authors found a bug in France's official family-benefits code ([Merigoux et al.](https://arxiv.org/pdf/2103.03198v1.pdf)). France's public finance agency uses it ([EU catalogue](https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/catala)). OpenFisca does the same for tax and benefit math ([GitHub](https://github.com/openfisca/openfisca-core)). The OECD wrote a guide for governments ([OECD OPSI](https://oecd-opsi.org/wp-content/uploads/2020/10/Rules-as-Code_Highlights_Final_HighRes.pdf)).

**Fit for us.** Catala's authors say it suits law "where entities are well defined and judgement plays little role" ([Merigoux et al.](https://arxiv.org/pdf/2103.03198v1.pdf)). Constitutions are the opposite. So law-as-code is useful for checking the math in a spending or tax amendment. It is not a way to decide values.

---

## Lessons for a launch built on votes between competing amendments

These are patterns, not decisions. Each one points to a choice a human will make on a later ticket.

1. **Say up front what a winning vote does.** vTaiwan, We the People, and Iceland all faded when results had no teeth. Barcelona, Reykjavik, and Finland lasted because someone promised to act. We have no government power. So the promise has to be something we control. Example: "the winner merges to `main`" or "we take the winner to a named lawmaker." Whatever it is, write it down before launch. (Iceland lesson 1: plan the next steps.)

2. **Pick thresholds with care, and expect to change them.** Madrid's 1% bar let 2 of ~20,000 proposals through. The White House raised its bar twice in 16 months. Both show a bar set at launch will probably be wrong. Decide in advance who can change it, and how.

3. **Plan for a small core of writers.** In Barcelona, ~1,500 people wrote proposals for ~39,000 participants. In D.C., a few accounts made most pull requests. Expect most people to vote and read, not write. Make reading and voting easy for people who will never open a pull request.

4. **Help people find common ground, not just pick a side.** Pol.is worked in Taiwan and Bowling Green because it shows which statements win across groups. A head-to-head vote between Draft A and Draft B shows only who won. Consider pairing votes with a way to surface what both sides accept.

5. **Make arguments for and against easy to see.** Better Reykjavik replaced comments with "for" and "against" points. Decidim tagged comments the same way, and "against" comments drew real debate. A pull-request thread is a flat list. A summary of the best case for each side may help voters.

6. **Don't pick a fight with institutions you will later need.** Iceland's drafters ended up opposed by the court, a party, scholars, and the press. That cost them. If the long goal is real-world adoption, early allies matter.

7. **Survive a change in leaders.** Madrid's platform shrank after one election. We the People ended on Inauguration Day. Decidim and Consul survived because the code was open and a foundation took over. Open code and a clear succession plan protect the project from one person leaving.

8. **Budget for the boring years.** Madison did real work for seven years and then ran out of grant money. Plan who pays for hosting, moderation, and staff time after launch buzz fades.

9. **Git is proven as a record, not yet as a decision tool.** D.C. and Bundes-Git use git to store law that others pass. Bundes-Git explicitly refused to merge anything not passed by parliament. No project we found used pull requests plus citizen votes as the decision step itself. That is our open space. It also means there is no playbook to copy.

10. **Count turnout honestly.** Iceland's 67% yes came on 49% turnout. In Barcelona, 39,049 people took part, but only 1,555 wrote proposals. Report who took part, not just who won.

11. **Start with concrete, local-feeling questions.** vTaiwan worked best on narrow tech rules. Reykjavik and Bowling Green worked on local, practical questions. Critics said vTaiwan needed harder issues to matter ([MIT Tech Review](https://www.technologyreview.com/2018/08/21/240284/the-simple-but-ingenious-system-taiwan-uses-to-crowdsource-its-laws/)). A first amendment fight that is too abstract or too polarizing may stall early.

12. **Watch the name.** A well-funded national "We the People" project from Jigsaw and the Napolitan Institute launched in late 2025 ([WNKY](https://www.wnky.com/?p=2520226)). The White House petition site used the same name ([Wikipedia](https://en.wikipedia.org/wiki/We_the_People_(petitioning_system))). People may mix them up with this repo.

---

## Open questions this research did not settle

- How many vTaiwan participants came back for a second case? We found no data on repeat use.
- What share of Decidim users ever wrote a proposal, across cities? We have only Barcelona's 2016 number.
- Did any GitHub-based project use pull-request votes as a binding decision for public rules? We found none. A wider search may turn one up.

---

## Full source list

### vTaiwan / Pol.is
- MIT Technology Review, "The simple but ingenious system Taiwan uses to crowdsource its laws" (2018): https://www.technologyreview.com/2018/08/21/240284/the-simple-but-ingenious-system-taiwan-uses-to-crowdsource-its-laws/
- vTaiwan info site: https://info.vtaiwan.tw/
- The Living Library (Beth Noveck), "Was vTaiwan such a big flop, after all?": https://thelivinglib.org/?p=57365
- The Daily Beast article quoted there: https://www.thedailybeast.com/taiwan-tried-to-digitize-democracy-with-vtaiwan-it-was-a-huge-flop
- Pol.is source code: https://github.com/compdemocracy/polis

### Iceland
- Wikipedia, 2010–13 Icelandic constitutional reform: https://en.wikipedia.org/wiki/2010%E2%80%9313_Icelandic_constitutional_reform
- Wikipedia, 2012 Icelandic constitutional referendum: https://en.wikipedia.org/wiki/2012_Icelandic_constitutional_referendum
- Hélène Landemore, "Five lessons from Iceland's failed crowdsourced constitution experiment," Slate (2014): https://www.slate.com/articles/technology/future_tense/2014/07/five_lessons_from_iceland_s_failed_crowdsourced_constitution_experiment.single.html
- Phys.org / AFP, "Icelanders hand in draft of world's first 'web' constitution" (2011): https://phys.org/news/2011-07-icelanders-world-web-constitution.html

### Decidim / Barcelona
- Decidim, "Used by": https://decidim.org/usedby
- Barcelona, Sarrià-Sant Gervasi district report on PAM 2016–2019: https://bcnroc.ajuntament.barcelona.cat/jspui/bitstream/11703/108616/1/MG_Sarri%C3%A0-Sant%20Gervasi_2016-2019.pdf
- Metadecidim slides, "Una mirada al procés PAM 2016" (Sílvia Luque): https://meta.decidim.barcelona/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBZ2tDIiwiZXhwIjpudWxsLCJwdXIiOiJibG9iX2lkIn19--bc4649cb9b5e0b22a2498450bf9ef30db34ccaf1/Una_mirada_al_proc%C3%A9s_PAM_2016_S%C3%ADlvia_Luque.pdf
- Aragón et al., "Deliberative Platform Design: The case study of the online discussions in Decidim Barcelona" (2017): https://arxiv.org/abs/1707.06526
- Borge et al., DecidimFest slides: https://meta.decidim.org/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBdDBDIiwiZXhwIjpudWxsLCJwdXIiOiJibG9iX2lkIn19--22a4b02653af543d4f8a29b3bf5339b246c26135/9-RosaBorge_DecidimFest.pdf
- Decidim source code: https://github.com/decidim/decidim

### Decide Madrid / Consul
- The GovLab, "Beyond Protest: Examining the Decide Madrid Platform for Public Engagement": https://blog.thegovlab.org/post/beyond-protest-examining-the-decide-madrid-platform-for-public-engagement
- Democracy Technologies, "Decide Madrid and Consul Democracy: When the Export Surpasses the Original" (2023): https://democracy-technologies.org/?p=3431
- esmartcity, 2017 Madrid citizen vote: https://www.esmartcity.es/2017/02/14/propuestas-madrid-sostenible-someten-votacion-ciudadana

### Better Reykjavik
- Citizens Foundation impact page: https://citizens.is/impact/better_reykjavik/

### Madison / OpenGov Foundation
- OpenGov Foundation, "Say Goodbye to Madison" (2019): https://medium.com/@OpenGovFdn/say-goodbye-to-madison-84629ce013a0
- POPVOX, "Bringing back Madison" (2019): https://medium.com/popvox/bringing-back-madison-839b47f1e1eb
- Wikipedia, OpenGov Foundation: https://en.wikipedia.org/wiki/OpenGov_Foundation
- Madison source code: https://github.com/opengovfoundation/madison

### D.C. Code on GitHub
- DCist, "GitHub is a programming website. So what is D.C.'s legal code doing on there?" (2018): https://dcist.com/story/18/11/28/github-is-a-programming-website-so-what-is-d-c-s-legal-code-doing-on-there
- Sunlight Foundation, "What happens when you open the DC Code" (2013): https://sunlightfoundation.com/2013/04/15/what-happens-when-you-open-the-dc-code/
- DC Council law repo and pull requests: https://github.com/DCCouncil/law-xml/pulls?q=is%3Apr
- Tauberer's merged pull request: https://github.com/DCCouncil/law-xml/pull/134

### Bundes-Git
- netzpolitik.org (2012): https://netzpolitik.org/2012/open-government-deutsche-bundesgesetze-und-verordnungen-jetzt-auch-als-git-repository/
- Repository: https://github.com/bundestag/gesetze

### We the People (White House)
- Wikipedia: https://en.wikipedia.org/wiki/We_the_People_(petitioning_system)
- Nextgov, threshold raised to 100,000 (2013): https://www.nextgov.com/emerging-tech/2013/01/white-house-raises-we-people-response-threshold-100000-signatures/60700

### Finland
- Oxford Internet Institute, "Finnish decision to allow same-sex marriage shows the power of citizen initiatives": https://www.oii.ox.ac.uk/finnish-decision-to-allow-same-sex-marriage-shows-the-power-of-citizen-initiatives/

### Brazil
- Wikipedia, Brazilian Civil Rights Framework for the Internet: https://en.wikipedia.org/wiki/Brazilian_Civil_Rights_Framework_for_the_Internet
- Participedia case: https://participedia.net/case/8363

### Bowling Green / Jigsaw "We the People"
- Gizmodo, "A Kentucky town experimented with AI. The results were stunning": https://gizmodo.com/a-kentucky-town-experimented-with-ai-the-results-were-stunning-2000641233
- Bowling Green Civic Assembly report (2018): https://piano-tuatara-5xkr.squarespace.com/publications-blog/tag/2018
- WNKY, national "We the People" project (Nov 2025): https://www.wnky.com/?p=2520226

### Law as code
- Merigoux, Chataing, Protzenko, "Catala: A Programming Language for the Law" (2021): https://arxiv.org/pdf/2103.03198v1.pdf
- EU open-source catalogue, Catala: https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/catala
- OpenFisca: https://github.com/openfisca/openfisca-core
- OECD OPSI, "Cracking the Code: Rulemaking for humans and machines" highlights (2020): https://oecd-opsi.org/wp-content/uploads/2020/10/Rules-as-Code_Highlights_Final_HighRes.pdf

---

_[AI-drafted] Researched and drafted by Claude (Opus 5.5) at a founder's direction, November 2026. Some sources give different numbers for the same thing; where that happens, the text says so. Pull requests with corrections are welcome._
