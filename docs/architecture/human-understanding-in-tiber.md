# Preserving human understanding in TIBER

*December 14, 2026 · Architecture note · No change to policy or permissions*

A reviewer can reproduce a forecast exactly and still misunderstand how it scores a quarterback. What would help that reviewer catch the mistake, explain its consequences and decide whether to use the result?

In [Preserving human understanding in the age of superintelligence](https://openai.com/index/preserving-human-understanding/) ([announcement on X](https://x.com/openai/status/2132612939320553826)), OpenAI argues that AI should help people develop the concepts they need to evaluate increasingly capable systems. It asks who can explain the evidence, what would change their judgment and who decides which advances to adopt.

TIBER faces a smaller version of that question in football research. As agents do more of the work, can someone still trace a claim, challenge its assumptions and decide where it belongs?

## Three decisions a reviewer can reconstruct

### Which scoring rule produced this forecast?

[Merged Forecast PR #192](https://github.com/Prometheus-Frameworks/TIBER-Forecast/pull/192) preserved the Week 11 sandbox inputs, outputs and replay instructions. The [run report](https://github.com/Prometheus-Frameworks/TIBER-Forecast/blob/ec3a5f48fe637348cad8e9f063a6d581bfb2b0e7/sandbox/week11/README.md) records 470 valid player cards. It also flags a difference behind the full-PPR label. The baseline deducted two points per interception and the native card calculation deducted one.

For a quarterback with two interceptions, that rule alone changes the score by two points. Replay establishes what ran. Comparing the rules lets a reviewer explain the difference and decide whether the outputs are comparable. Preserving the run left production model selection open.

### Which observation supports the claim?

The [Week 11 Wallace study](https://github.com/Prometheus-Frameworks/TIBER-Research/blob/4f5dec4e14d43d1f4afb61d62013833d5cb6690e/docs/studies/harrison-wallace-2026w11/README.md) in [Research PR #163](https://github.com/Prometheus-Frameworks/TIBER-Research/pull/163) was open at the time of this note. It lays out a disagreement over six versus seven targets. A reader can follow the gamebook reconstruction to seven of Arizona’s 31 credited targets and calculate 22.6% independently.

The study also identifies a limit. A published percentage can suggest a denominator, but only the provider can confirm its counting method. A reviewer can accept the gamebook calculation while leaving the provider’s method unresolved.

### Who decides whether work advances?

The [Ops merge checklist](../../runbooks/merge-checklist.md) separates technical readiness from authority to change the default branch. [Fantasy PR #450](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/450) carried forward the historical audit correction from [Fantasy PR #358](https://github.com/Prometheus-Frameworks/TIBER-Fantasy/pull/358). The earlier PR closed without merging. The record lets a reviewer see which change survived and which proposal stopped.

## How context stays useful

A public archive can be copied. **What gives TIBER’s research lasting value is the practice of continuously creating meaningful context.** That takes judgment about which questions to pursue, which explanations still fit the evidence and when to change our minds.

Take Wallace’s seven targets. Once the count is settled, a harder question remains. Did those targets reflect a regular role in Arizona’s passing game, or did they come mostly on plays designed specifically for him? Those explanations can coexist. Before the next game, we could write down what would help distinguish them, then check how often he runs routes on ordinary dropbacks and whether the quarterback looks his way after moving off the first read.

Recording that expectation before kickoff gives the next reviewer something a season-end stat line cannot recover. They can see what we thought at the time, where the next game surprised us and why we kept or revised the explanation. That is how one week’s work gives the next researcher a better question to ask.

## What should the next agent inherit?

Grok Build’s December 14 guide, [Reinventing the SDLC around superintelligence](https://grok.com/news/reinvent-the-sdlc-around-superintelligence), asks how a correction can survive the reviewer who made it. Its inverted pyramid puts architecture first, followed by automated checks, verification, written guidance and individual review. The connection to OpenAI’s question is practical. If a recurring mistake becomes easy to catch, the reviewer can spend more time deciding what the evidence means.

Consider two claims about Wallace. The gamebook supports seven credited targets. The provider’s counting method remains unresolved. If a later summary calls both confirmed, a reader needs to know exactly where the evidence ran out.

A research review tool could keep the claims separate, link each to its own evidence and flag a confirmed claim whose cited evidence is still unresolved. A useful test would change only the provider claim from open to confirmed and check that the tool flags that claim alone. Even a clean result would leave a football question for the reviewer. What did those seven targets tell us about Wallace’s role?

That distinction is worth carrying forward with the count. It tells the next researcher which question to reopen when new evidence arrives. This example proposes no change to review authority or publication rules.

## What TIBER can claim

The [product boundary](tiber-product-boundary-v1.md) assigns TIBER responsibility for stable ways to inspect evidence and exercise control. The [proposed operating charter, section 4](tiber-operating-charter-v0.md#4-what-tiber-owes-the-operator) goes further. It asks agents to present the strongest objection, alternatives, downstream effects and consequences of doing nothing before asking for a consequential decision. The charter remains inactive.

These records show how someone **could** exercise judgment. They cannot establish whether anyone understood the work or whether delegation improves independent judgment over time. A useful question for any explanation is **could a reviewer predict what would change if one assumption were wrong?** The interception example gives that question a concrete, checkable answer.
