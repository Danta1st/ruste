# Design rationale

Dan North describes a story as an agreement about a business outcome and the behaviour people will accept as evidence of delivery. This skill uses two forms to help people reach that agreement. The narrative explains why the work is worth doing. The scenarios show how to recognise the promised behaviour in specific circumstances. [What’s in a Story?](https://dannorth.net/blog/whats-in-a-story/)

## What “As a … I want … so that …” makes explicit

“As a library member, I want to renew my loan so that I can finish the book.” The role identifies whose judgement matters. The capability gives the story its activity title, *Renew a loan*. The benefit explains why the member cares. A team can change the phrasing and still preserve all three meanings.

The connection between capability and benefit is a claim worth testing in conversation. Suppose the request had been for a due-date reminder. A reminder helps the member return a book on time. If they need another week to finish it, someone still has to extend the loan. That distinction gives the team a concrete question about scope before it estimates the reminder.

## What “Given … When … Then …” makes explicit

**Given** identifies the facts that matter before the event. **When** isolates the event whose effect is in question. **Then** describes evidence a stakeholder could observe. For a renewal, a later due date is observable. Finishing the book remains the member’s reason for asking. This distinction keeps the acceptance criteria within what the team can deliver. [Gherkin reference](https://cucumber.io/docs/gherkin/reference/)

Suppose two librarians agree that a loan can be renewed. Would they give the same answer if another member were waiting? One expects refusal, the other a shorter renewal. Holding the request steady and varying one condition has exposed an undecided rule. The skill keeps this question open until the library settles it.

## What deserves its own scenario

Suppose the library decides to refuse renewal when another member is waiting. The team can now demonstrate two cases side by side. In one, the member receives a new due date. In the other, the member learns why renewal was refused and sees that the original due date still applies. Those last two observations belong together because they describe the same refusal.

The skill gives each distinct business example its own scenario so the team can discuss and accept it independently. Trying the same renewal in several browsers may be useful during testing. Unless the library expects different behaviour, those checks add no new example to the story.

## Why the identifier sits outside the Gherkin

During refinement, “What happens in AC02?” gives everyone a quick way to find the same example. A separate Markdown heading keeps that reference visible. Keeping the number stable within the story means an earlier comment still points to the right example after the team reorders the scenarios or revises their wording.

Each Gherkin block stands on its own. A developer can copy *Another member is waiting* into a feature file without carrying along the heading. The scenario name still tells a reader which lending rule to inspect long after the team has forgotten what AC02 meant.

## How meaning survives refinement and delivery

Behaviour-driven development (BDD) brings the member’s purpose, the librarian’s rules, the tester’s examples, and the developer’s estimate into the same conversation. If the story is too large, those perspectives help identify a smaller outcome worth demonstrating. Renewing a loan at the desk could be a useful first slice if members can visit the desk and staff can apply the waiting-list rule there. Those assumptions let the team judge the slice on its merits.

Domain-driven design (DDD) contributes a shared vocabulary where a distinction changes behaviour. Does “waiting” mean a hold on this *title* or on this *copy*? With two copies on loan, the answer could change whose renewal is refused. Once the librarian settles the meaning, use the agreed term in the story, scenarios, tests, and implementation. [Ubiquitous Language](https://martinfowler.com/bliki/UbiquitousLanguage.html)

Test-driven development (TDD) can reveal gaps in an agreed example. If a developer writing a failing test has to guess the new due date, the team has uncovered a question for the librarian. The answer sharpens the scenario and gives the team something it can demonstrate at acceptance. Whether members get enough time to finish their books is a question for members after delivery. [Test Driven Development](https://martinfowler.com/bliki/TestDrivenDevelopment.html)

## Why publishing is separate from writing the story

The librarian can review the same renewal examples in a draft, a repository issue or a backlog item. The agreed behaviour remains the same wherever the team records it.

Some platforms provide a dedicated field for acceptance criteria. Others use a section in a Markdown document. Separating publishing from story writing lets the skill accommodate both without changing how the team discovers, expresses or refines behaviour.

Separate tool references let publishing instructions evolve independently of the story format.
