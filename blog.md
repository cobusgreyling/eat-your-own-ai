# Eat Your Own AI

**The Dogfooding Test**

![Eat Your Own AI — The Dogfooding Test](images/hero.png)

The strongest signal that an AI product actually works is whether the company building it uses it themselves.

Not in a demo.
Not in a press release.
In daily work.
Across teams. At scale.

Anthropic is doing this more aggressively than any other AI company right now. And the data behind it tells a story worth paying attention to.

## In Short

Anthropic employees use Claude in [59% of their daily work](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic). A year ago that number was 28%. Productivity gains doubled from +20% to +50% in the same period. Code output per developer [jumped 200%](https://www.interviewquery.com/p/anthropic-ai-skill-erosion-report).

This is not a marketing claim. Anthropic published an internal study based on [200,000 Claude Code transcripts and 132 engineer surveys](https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf).

They call it **antfooding**. Their version of dogfooding. (Anthropic employees are affectionately known as ["ants."](https://intuitmachine.medium.com/antfooding-how-anthropic-builds-products-without-prds-738b2fbafcc7))

The model they ship is the model they use. Every day. For real work.

## The Antfooding Numbers

The [internal research paper](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic) is unusually transparent. Here are the key data points.

![Antfooding metrics](images/antfooding-metrics.png)

Two things stand out.

First, employees are not just using Claude more. They are using it for harder work. Task complexity increased from 3.2 to 3.8. Feature implementation nearly tripled. Code design and planning went from 1% to almost 10%.

Second, [27% of Claude-assisted work](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic) consists of tasks that would not have been completed otherwise. The AI is not just accelerating existing work. It is creating new capacity.

## Not Just Engineers

What makes Anthropic's adoption interesting is how far it extends beyond engineering.

Teams actively using Claude Code include data infrastructure, product development, security, inference logic, growth marketing, product design, reinforcement learning, legal and accounting. ([Source](https://cloudnativenow.com/editorial-calendar/best-of-2025/how-anthropic-dogfoods-on-claude-code-2/))

Accounting staff use plain text files to describe data workflows. They issue commands like "query this dashboard, get information, run queries, produce Excel output." Claude Code executes the full process.

When Kubernetes clusters went down and pods stopped scheduling, the team fed dashboard screenshots into Claude Code. It navigated Google Cloud's UI, diagnosed IP address exhaustion and provided exact commands to create a new IP pool. No networking specialist required.

New researchers use Claude Code to navigate massive codebases by reading Claude.md documentation files. It identifies relevant files, explains data pipeline dependencies, and accelerates onboarding.

55% of employees use Claude daily for debugging. 42% for code understanding. 37% for implementing new features.

Non-technical employees report 51.5% usage for debugging and 12.7% for data science.

I wrote about [Claude Code sandbox options](https://cobusgreyling.medium.com/claude-code-sandbox-options-2b5084566033) earlier — the bounded autonomy required for safe deployment. Anthropic is living inside that boundary themselves.

## The PRD Is Dead

Catherine Wu, product lead at Anthropic, describes their approach as ["docs to demos."](https://intuitmachine.medium.com/antfooding-how-anthropic-builds-products-without-prds-738b2fbafcc7)

They skip the PRD. Build a working prototype with Claude Code in hours. Ship it internally. Watch what actually happens. The prototype becomes the spec. Usage becomes the research.

Claude Code itself [started this way](https://fortune.com/2026/01/24/anthropic-boris-cherny-claude-code-non-coders-software-engineers/). It was a side project. Engineers got access. In Catherine Wu's words — "everyone voted with their feet."

No top-down mandate. No transformation programme. People simply preferred working with it.

This is the most reliable adoption signal there is. When usage is voluntary and still spreads across every team in the organisation, the product works.

## Claude Does Its Own Code Review

Here is the detail that caught my attention.

Claude now handles [all of Anthropic's code review](https://cloudnativenow.com/editorial-calendar/best-of-2025/how-anthropic-dogfoods-on-claude-code-2/). A human still approves the final merge. But Claude does the initial review step.

Before the AI review system launched, only 16% of code changes received substantive comments. That number has [risen to 54%](https://www.interviewquery.com/p/anthropic-ai-skill-erosion-report).

The AI is not just reviewing faster. It is reviewing more thoroughly than the previous human-only process.

Code output per developer increased 200% over the past year. Merged pull requests per engineer per day increased 67%.

## Engineers Are Becoming Reviewers

Employees report shifting ["70%+ to being a code reviewer and reviser rather than a net-new code writer."](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)

The role is changing. Engineers spend more time specifying intent, reviewing AI-generated code, and designing constraints. Less time writing code from scratch.

44% of Claude-assisted tasks are work employees would not have enjoyed doing manually. The AI absorbs the tedious parts. Humans focus on judgment.

I covered this shift in my piece on [real-world feedback from creating coding AI Agents](https://cobusgreyling.medium.com/real-world-feedback-from-creating-coding-ai-agents-2cc07cdf21a7) — the workflow layer forming the middle ground between snippets and full autonomy.

## OpenAI Is Doing It Too

OpenAI's Codex team [built a codebase](https://openai.com/index/harness-engineering/) of roughly one million lines of code over five months. Three engineers growing to seven. No manually typed code at all.

They averaged 3.5 pull requests per engineer per day. The humans designed the environment, specified intent, built feedback loops. The AI wrote the code.

They call this [**harness engineering**](https://openai.com/index/harness-engineering/) — building the system that keeps AI Agents productive and on track. I wrote about [the rise of harness engineering](https://cobusgreyling.substack.com/p/the-rise-of-harness-engineering) as the fourth architectural pattern, sitting above SDKs, frameworks, and scaffolding.

Both companies are converging on the same insight. The engineer's job is shifting from writing code to designing the conditions under which AI writes good code.

## Now Compare This With the Broader Market

[97% of enterprises](https://www.ctol.digital/news/wall-street-ai-dogfooding-mass-layoffs/) struggle to demonstrate business value from early generative AI efforts. Wall Street has started enforcing a "dogfooding mandate" — investors want to see internal usage data before funding AI claims. VCs are adding "AI authenticity" due diligence, asking founders to prove they use their own AI internally.

Enterprise procurement teams no longer accept capability claims without evidence of internal adoption.

The gap is widening. Companies that eat their own AI are pulling ahead. Companies that only sell it are losing credibility.

I've written about the [disappearing framework layer](https://cobusgreyling.substack.com/p/when-the-ai-framework-layer-disappears) — models absorbing capabilities that used to require multi-agent frameworks. The companies eating their own AI are the ones discovering this first-hand. The remaining infrastructure needs become the [harness](https://cobusgreyling.substack.com/p/the-rise-of-harness-engineering).

## The Dogfooding Test

![The Dogfooding Test](images/dogfooding-test.png)

This is a useful filter for evaluating any AI product or company.

If the team building the AI reorganises their own work around it, that tells you the product is real.

If they only ship it to customers, that tells you something different.

## Lastly

Anthropic is not just building AI. They are reorganising around it.

Their product development process has changed. Their code review process has changed. Their onboarding process has changed. Non-technical teams are using the same tool as engineers.

The adoption was organic. It spread because it worked.

When an AI company reaches the point where removing the AI from internal workflows would cause operational disruption, you are no longer looking at a product demo. You are looking at a dependency.

That is the strongest form of product-market fit…when the first market is your own company.

---

*Chief Evangelist @ Kore.ai | I'm passionate about exploring the intersection of AI and language. From Language Models, AI Agents to Agentic Applications, Development Frameworks & Data-Centric Productivity Tools, I share insights and ideas on how these technologies are shaping the future.*

![Cobus Greyling](images/author.jpeg)

---

**References**

1. Anthropic — [How AI is Transforming Work at Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)
2. Anthropic — [How Anthropic Teams Use Claude Code (PDF)](https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf)
3. Cloud Native Now — [How Anthropic Dogfoods on Claude Code](https://cloudnativenow.com/editorial-calendar/best-of-2025/how-anthropic-dogfoods-on-claude-code-2/)
4. Fortune — [Claude Code Gives Anthropic Its Viral Moment](https://fortune.com/2026/01/24/anthropic-boris-cherny-claude-code-non-coders-software-engineers/)
5. Carlos E. Perez — [Antfooding: How Anthropic Builds Products Without PRDs](https://intuitmachine.medium.com/antfooding-how-anthropic-builds-products-without-prds-738b2fbafcc7)
6. OpenAI — [Harness Engineering: Leveraging Codex in an Agent-First World](https://openai.com/index/harness-engineering/)
7. Pragmatic Engineer — [How Claude Code is Built](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built)
8. Pragmatic Engineer — [How Codex is Built](https://newsletter.pragmaticengineer.com/p/how-codex-is-built)
9. CTOL Digital Solutions — [Wall Street's AI Dogfooding Mandate](https://www.ctol.digital/news/wall-street-ai-dogfooding-mass-layoffs/)
10. InterviewQuery — [Inside Anthropic: 27% of Work Now Done by AI](https://www.interviewquery.com/p/anthropic-ai-skill-erosion-report)

**Previous writings referenced**

11. Cobus Greyling — [Claude Code Sandbox Options](https://cobusgreyling.medium.com/claude-code-sandbox-options-2b5084566033)
12. Cobus Greyling — [Real-World Feedback From Creating Coding AI Agents](https://cobusgreyling.medium.com/real-world-feedback-from-creating-coding-ai-agents-2cc07cdf21a7)
13. Cobus Greyling — [The Rise of Harness Engineering](https://cobusgreyling.substack.com/p/the-rise-of-harness-engineering)
14. Cobus Greyling — [When The AI Framework Layer Disappears](https://cobusgreyling.substack.com/p/when-the-ai-framework-layer-disappears)
15. Cobus Greyling — [Claude Code Agent Teams](https://cobusgreyling.medium.com/claude-code-agent-teams-ca3ec5f2d26a)
