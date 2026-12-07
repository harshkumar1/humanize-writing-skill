# Before and after

All examples are invented. Bracketed items stand in for facts the writer would supply. The point of each is the cause behind the fix, not the particular wording.

## 1. Slack launch announcement

**Before**

> 🚀 Excited to announce that our new service scaffolding tool is now live! This launch marks a pivotal milestone in our journey to streamline developer onboarding, showcasing our commitment to fostering a robust and efficient engineering ecosystem. Key highlights include:
>
> **Faster setup**: Teams can spin up services in minutes
> **Built-in security**: Best practices baked in from day one
> **Seamless integration**: Works with existing pipelines
>
> Let me know if you have any questions!

**After**

> The new service scaffolding tool is live. A new service now takes about [N] minutes to set up, down from [N] days. It ships with [specific security checks] on by default and plugs into the existing CI pipeline, so no pipeline changes are needed. Docs and a 5-minute walkthrough are at [link]. Questions in this thread.

**Why it changed**
- "Pivotal milestone", "commitment to fostering", "robust ecosystem" had no content. The real content was the before-and-after number.
- The inline-header list restated one idea three ways. One sentence carries it.
- "Best practices" and "seamless" were stand-ins for naming the actual checks and the actual integration.
- The emoji and the "let me know" closer are channel reflexes. The ask now says where to reply.

## 2. Executive status summary

**Before**

> Overall, the program continues to make significant progress, highlighting the team's dedication to delivering impactful outcomes. Despite some challenges around resourcing, the team remains well positioned for success, underscoring the importance of continued investment. In summary, the outlook is positive.

**After**

> Two of three milestones are done. The third (integration testing) slipped two weeks because we lost one engineer to another project. At the current pace it lands [date]. One decision needed from you: approve a contractor for [N] weeks to hold the original date, or accept the slip.

**Why it changed**
- The original had zero facts. The "challenge" was a resourcing gap, so the fix names it.
- The "despite challenges, well positioned" formula was covering for an unmade decision. The rewrite states the decision.
- The summary closer was deleted. The ask is the ending.

## 3. Reply to a peer

**Before**

> Thank you so much for reaching out! I truly appreciate you bringing this to my attention. I've carefully reviewed your proposal and I think it's a great approach that aligns well with our goals. That said, there are a few considerations worth noting. First, the timeline may be tight. Second, we'd need buy-in from the platform team. Third, budget implications should be evaluated. I'd be happy to discuss further!

**After**

> I read it. I like the approach, mostly. Two problems: the timeline assumes platform signs off by the 15th, and I doubt they will without a conversation first. And the budget line leaves out [item]. Can you talk to platform this week? I'll fix the budget.

**Why it changed**
- Opening gratitude and "carefully reviewed" are service-desk filler. Reading it is implied.
- "A few considerations" and "worth noting" announced content without giving it. The three-item list was padded. Two real problems remained.
- "Aligns well with our goals" was unsupported. "I like it, mostly" commits to a view with a qualifier, which humans do.
- The closer offered a discussion. The rewrite assigns two actions.

## 4. Opening of a product doc

**Before**

> This document serves as a comprehensive overview of the proposed initiative, which seeks to enhance the developer experience by leveraging cutting-edge tooling, fostering collaboration, and driving measurable impact across the organization. It plays a crucial role in the broader modernization effort.

**After**

> Developers wait a median of [N] hours for a first successful deploy. This proposal cuts that to under [N] by generating the service skeleton and pipeline config from a template. We would pilot with [two teams] in Q[N]. This doc covers the design, the pilot plan, and what we are asking for.

**Why it changed**
- "Serves as", "seeks to", "plays a crucial role" avoided the plain verb. The rewrite uses "wait", "cuts", "would pilot".
- The rule-of-three ("tooling, collaboration, impact") hid that nothing concrete was stated.
- The last sentence of the rewrite is a roadmap, which is fine in a doc. In chat it would be filler.

## 5. Chat answer that was over-structured

**Before**

> Great question! Here's a breakdown:
>
> ## Key Considerations
> - **Cost**: Managed services are not just convenient, they're cost-effective
> - **Control**: Self-hosting offers flexibility and customization
> - **Complexity**: Both options present unique challenges
>
> ## Conclusion
> Ultimately, the right choice depends on your specific needs. I hope this helps! Would you like a deeper dive?

**After**

> Managed is the better default for a team your size. Self-hosting only pays off if you need control over [specific requirement] or you are running at a scale where the managed bill passes roughly [N] a month, and that is the point where one engineer's time to run it is cheaper. Until then you would be paying staff to rebuild what the managed version already does.

**Why it changed**
- The original refused to commit. "Depends on your needs" is the model's way of avoiding a position. The rewrite takes one and gives the condition that would flip it.
- Headers, bold labels and a "Conclusion" section on a four-sentence answer were imposed structure.
- "Not just convenient, they're cost-effective" was negative parallelism with nothing behind it.
- Opener, closer and offer were all deleted.

## Pattern to take from these

1. Find the sentence that carries the real information. It is usually buried in the middle.
2. Lead with it, with its number or name.
3. Delete anything that announces, summarizes, flatters or offers.
4. If you do not know the specific fact, leave a placeholder or ask. Do not generate one.
