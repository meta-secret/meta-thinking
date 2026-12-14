# One Idea, One Token

![A proof becomes a single gold token, which joins other tokens to form a higher-level proof.](assets/one-idea-one-token.png)

When a mathematician says “by the Pythagorean theorem,” they skip an entire proof. The other person already knows what to do next.

I think compression lies at the heart of intelligence. When you find a single rule that explains a thousand observations and predicts the next one, you’ve understood something.

3Blue1Brown explores the link between prediction and compression in two videos on [entropy](https://www.youtube.com/watch?v=l6DKRf-fAAM) and [cross-entropy](https://www.youtube.com/watch?v=GlYgs6v2YfU).

During training, a [BPE tokenizer](https://huggingface.co/learn/llm-course/chapter6/5) merges frequent pairs of tokens into a single token. What if AI agents learned to do the same with entire chains of reasoning?

You can already see the principle at work in [Lean](https://lean-lang.org/theorem_proving_in_lean4/Tactics/). Prove a lemma once, give it a name, and you can invoke it by name in every proof that follows. If two agents share a library of 16 million lemmas, three bytes are enough to identify any one of them.

Now imagine agents spotting patterns in their own reasoning, generalizing them, and adding them to a shared vocabulary. Yesterday’s proof took a million steps. Today, it’s one step in the next proof.

**I’m betting that within two to five years, AI agents will develop languages of their own. How fast they advance will depend on how quickly they can turn an entire idea into a single token.**
