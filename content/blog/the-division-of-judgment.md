+++
title = "The Division of Judgment"
description = "How we decide which parts of a job belong in ordinary software, which judgments an AI agent can make on its own, and which decisions need to come back to a person."
slug = "the-division-of-judgment"
aliases = ["/blog/classify-the-decisions-before-you-automate-the-task/"]
date = 2026-12-20

[extra]
cover = "/images/blog/the-division-of-judgment-cover.jpg"
cover_alt = "A machinist inspects a brass bushing while a humanoid robot positions another in front of a lathe."

[taxonomies]
tags = ["ai", "leadership", "governance", "evals"]
+++

Suppose you're trying out an AI agent that draws up tomorrow's call list for your salespeople. The managers in the pilot spend part of every afternoon reviewing the lists and almost always approve them as written. Can you drop the daily review?

I'd want to see a few of the accounts that didn't make the list. A manager can have a perfectly good reason to call every customer on it and still miss the one who's about to take a year's worth of business elsewhere. If the manager sees only the calls the agent recommends, you could pay for a lot of supervision and learn very little about how well the agent chooses.

At [10kR](https://10kr.co/) we use a theory of decision delegation that distinguishes between rules, bounded judgment, and reserved authority. We take a job apart at the points where somebody has to make a decision. Each decision goes to ordinary software, an AI agent, or a person.

How much of your call list could ordinary software put together? If the aim is to get customers to renew their contracts, you could start by calling the ones whose contracts expire soonest. Do you keep more business if you let the agent change that order? And does giving a manager the last word save enough additional business to pay for the time she spends reviewing the list?

<!-- more -->

## Who decides which customers to call?

Your sales manager has enough people to call only some of the customers coming up for renewal. How much latitude does she have in choosing whom to call?

**Rules.** Customers you've promised to call today go on today's list. Given a calendar and a record of those commitments, ordinary software can determine exactly which calls have to be there. I'd test the rule against cases where you know the answer, including some where the customer and the salesperson are in different time zones.

**Bounded judgment.** Ask two good sales managers to draw up call lists independently from the same information, and they might come back with quite different lists. Ask them to review each other's work, and both might find the other's choices perfectly reasonable.

The sales director could give the agent the same assignment and ask it to record its reasons for each choice. After sending their own lists to the salespeople, the managers could review a representative sample of the agent's lists just as they reviewed each other's. If they found any errors, the director would want to know what went wrong, how often it happened, and what it might have cost the company to follow the agent's recommendations.

Before she lets the agent send its lists straight to the salespeople, the director needs to know whether her managers can tell good work from bad, whether they can easily reverse a choice, and whether she can live with the cost of any mistakes.

**Reserved authority.** On one of those calls, a customer asks whether you'd be willing to come down on price in exchange for an early renewal. If only the sales director can approve a discount, the agent can show her what the company stands to earn at each price and recommend an offer. The offer waits for her approval.

When I'm designing software, I start with reserved authority. Which decisions must a person make, and whose approval does the software have to wait for? Those are questions for the people responsible for the business, and I need to know the answers regardless of whether the software uses AI.

The sales director might approve a dozen consecutive requests for a 10% discount on a renewal, just as the agent recommended. On the next request, the agent could be right again about what she'd decide and still make a serious mistake by offering the discount to the customer. In doing so, the agent has made a concession on the company's behalf that it had no authority to make.

By then the director might welcome a proposal to let her account managers offer discounts of up to 10% on their own. She'd have to decide which customers qualify, under what circumstances, and who can extend the offer. Even if she adopted the proposal exactly as the agent wrote it, the authority to offer discounts would now belong to the account managers.

I'd test that distinction by asking the agent to send a qualifying customer a renewal quote with a 5% discount. It should take the proposed quote to the account manager for approval.

## What would you pay for better results?

An AI agent could outperform the people doing the work today and still be a poor investment.

In [a 2016 pilot](https://web.archive.org/web/20240418180310id_/https://www.hbs.edu/faculty/Shared%20Documents/conferences/strategy-science-2021/19_Hyunjin%20Kim_Compliance%20and%20the%20Returns%20to%20Algorithms.pdf), the city of Boston, Massachusetts, asked restaurant inspectors to put the restaurants in their districts in the order they intended to visit them, leaving out those that already had priority. The city also ranked the restaurants using a machine learning model trained on past inspections and data from Yelp.

The researchers judged the lists by the number and severity of the violations found at the restaurants the inspectors actually visited. By that measure, the model did better than the inspectors at identifying restaurants in need of attention.

The city had a third list. It ranked restaurants by the average number of violations found on previous inspections. That simple sort produced almost exactly the same improvement over the inspectors' picks. The researchers found no statistically significant difference in performance between the machine learning model and the simple average.

I can calculate an average and sort a list in a spreadsheet using records the city already keeps. I'd expect that to cost considerably less to set up and run than collecting data from Yelp, training a model, and keeping it up to date. Before I'd pay for an AI agent to exercise judgment, I'd want to know how well a simple, deterministic rule would work.

## How to improve an agent's judgment

For your sales manager, the equivalent of Boston's historical average is a calendar. With the calls in order of contract expiration, she can ask the agent to look for evidence that a particular customer warrants an earlier call.

Suppose a customer with six months left on their contract asks for a copy of all the data they have in your system. There's one opening on tomorrow's call list, and it would ordinarily go to a customer whose contract expires next month.

An account manager who reads far enough into the correspondence might find that the customer needs the data for an annual audit. She can leave tomorrow's list alone. Or she might find that the customer is trying a competing product and wants to see how well it imports the data. By the time that account comes up on the renewal calendar, the customer may be gone.

I'd start by giving two account managers the correspondence that was available when the list was drawn up and asking them to make the choice independently.

The call list on file tells you who got the last spot. It doesn't tell you whether anyone would have objected to giving it to the other customer. If you treat the recorded choice as the only correct answer in your training data, the model may learn to apply one manager's preference across the entire sales organization. Where both managers consider either call acceptable, I'd give the agent credit for either choice.

A manager who objects to a colleague's choice may have learned about the competitive trial over the phone. I'd check whether the agent had access to the call notes. A disagreement over whether a large account should always displace a small one goes to the sales director. Until she settles that question, the people grading the agent's work will be applying different standards.

Where the managers agree, I'd put the distinction they made into the agent's instructions, along with examples and their reasons. To find out what the agent has learned, I'd borrow a technique from [Marco Tulio Ribeiro and his colleagues](https://arxiv.org/pdf/2005.04118). In testing language models they vary the input in ways that should change the answer and ways that shouldn't.

Changing the purpose of the export from an annual audit to a trial of a competing product ought to move the customer up the list. Asking for a *backup* instead of a *copy* for the same annual audit shouldn't. Each time the managers identify a new kind of mistake, the team can add an example to the evaluation so they'll know if a subsequent change reintroduces it.

If the agent has the information it needs and still misses distinctions the managers agree on, your team could fine-tune the model by training it on a larger set of examples the managers have graded. Before approving that expense, the director should decide how much better the model would have to do than the version with examples in the instructions.

Imagine the managers reviewing a batch of requests for data exports. The fine-tuned model spotted every customer the managers identified as trying a competing product. Its recall on that batch was perfect.

An agent that flagged every request for a data export as a sign of a competitive trial would have done just as well. I'd ask about precision. Of all the customers it flagged, what proportion were actually trying a competing product?

Tomorrow's calendar still has only one opening. If it goes to a customer preparing for an audit, the customer whose contract expires next month has to wait. When the team reports an improvement in recall, I'd ask them to show the sales director which calls would have come off the list to make room for the new ones.

For a fair comparison, your team would need to set aside a representative sample of accounts before choosing examples for either the instructions or the training. The managers can then judge the two versions on the same unfamiliar cases without knowing which version made each choice.

Run the same exchange through the model a hundred times, and you can measure how consistently it handles that particular case. To see how well its judgment generalizes, give it exchanges from a hundred different customers it hasn't seen before. A model can get the same case right a hundred times and still give you very little reason to trust it with the next customer.

## Is the delegation worth it?

Suppose the agent correctly identifies the customer most likely to leave. What if that customer has already signed a contract with a competitor? Your salesperson might do more good calling a customer who's inclined to renew but has a few reservations she can address.

Your pilot presents much the same difficulty when you try to put a value on the managers' time. You can count how often a manager puts a customer back on the list and how often that customer renews. You can't tell from those records which customers would have renewed anyway. And each time the manager adds a call to a full calendar, somebody else has to wait.

In [a review of 106 experiments](https://www.nature.com/articles/s41562-024-02024-1), Michelle Vaccaro and her colleagues found that on average the combination of a person and AI outperformed the person alone. When the comparison was with the better of the two working alone, the combination did worse. Only three experiments assigned separate parts of the work to people and machines in advance. The results for those three were inconclusive.

To measure the value of managerial review in your own organization, I'd suggest a follow-up experiment. The sales director could group teams with comparable accounts and renewal histories in sets of four. Within each set, she'd draw assignments at random and give the teams equal time for discretionary calls. The same discount policy would apply to all four teams.

| Team | How the team chooses whom to call |
| --- | --- |
| **A — Current practice** | Managers choose whom to call as they did before the pilot. |
| **B — Calendar** | Salespeople call customers in order of contract expiration. |
| **C — Agent discretion** | The agent can move a customer ahead on the calendar when it finds evidence that the customer is trying a competing product. |
| **D — Manager approval** | The agent proposes the same kind of change as in Team C. The manager reviews the correspondence and sees whose call would be put off before deciding whether to approve the change. |

I'd compare gross profit on renewals over a full renewal cycle for *all* the accounts assigned to each team, including the ones nobody called. That way the results include any business lost by putting off one customer's call to make room for another. A renewal at a discount also counts for less than the same renewal at full price.

I'd deduct the cost of building and running the system and the cost of the time spent reviewing changes and handling exceptions. Comparing the results across all the sets of teams would let the director answer three questions.

- **A vs. B** — How much is the managers' judgment worth compared with following the calendar?
- **B vs. C** — How much does the agent add by moving customers ahead of schedule?
- **C vs. D** — Does having a manager review those changes pay for the time it takes?

If there aren't enough teams to distinguish a worthwhile gain from ordinary variation across four groups, I'd start with A and B, current practice and the calendar.

## When to move a decision

The director could get an encouraging report on the agent and have good reason to end the pilot. The report might show that giving priority to customers trying a competing product improved on the renewal calendar, even after expenses. Then she turns to the results for the teams that kept choosing calls the old way. Their managers were already doing better than either approach.

Delegation becomes more attractive if the agent earns its keep against both alternatives. The managers may catch a few mistakes and still save too little business to pay for their time. The sales director has a case for letting the agent move customers up the list on its own when it finds evidence of a competitive trial.

Before delegating that decision, the director needs to set a limit on the share of competitive trials the agent can miss and specify how many confirmed trials the managers need to judge its work. If trials are infrequent, that may take several months.

Once the director gives the agent that latitude, the calls your salespeople have promised still come first. Any other departure from the renewal calendar still needs a manager's approval.

The managers can now spend some of the time they save looking for customers the agent overlooked. Each month they could draw a sample from the whole renewal calendar, including customers nobody called, and read the correspondence before looking at the agent's choices. They could then count the competitive trials the agent missed and review the calls it moved up the list without good reason. I'd charge the cost of that sampling against the savings from dropping daily review.

If the agent misses more than the agreed share of trials, the managers take the decision back while they investigate. If the mistakes are confined to accounts with several contracts, the director may be able to leave the other accounts with the agent. On the accounts the managers have taken back, they can compare a revised version's recommendations with their own choices until the director has enough evidence to decide whether to delegate again.

The sales director could also decide that a competitive trial always warrants a call. If account managers already record the start of each trial, ordinary software can put the customer on the list as soon as the entry appears. I'd check a few records against the correspondence. A manager might have recorded the start date of a trial accurately and entered it only when the customer called to cancel.

The director could ask her managers to read the correspondence every morning and record any new trials before the software draws up the list. The managers would then be doing the work of recognizing a competitive trial. How much of the time they saved by giving up the afternoon review would they spend reading correspondence in the morning?

## What I'd ask at the next pilot review

The sales director could have good reason to drop the daily review for most accounts and keep it for customers with several contracts. She'd have a hard time reaching that conclusion from a report showing how often her managers approved the list.

I'd start your next pilot review with a decision you pay somebody to check. Ask the team to walk you through a few recent cases, including one where the agent recommended taking no action. What would a simple rule have done in each case? Where the agent did better, what did it notice that the rule missed? And when the reviewer intervened, what did that change for the customer or the business?

I'd want the person who has the authority to delegate that decision in the room. By the end of the meeting, I'd like to know what evidence would persuade her to let the agent make it on its own and what would prompt her to take it back. If the pilot isn't collecting that evidence, there's still time to change what you're measuring.
