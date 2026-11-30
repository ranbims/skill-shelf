---
name: find-english-word
description: Find the English word or phrase that fits a meaning, description, or sentence fragment. Use for reverse-dictionary requests like "what do you call someone who..." or a clue in another language. Not for defining a supplied word, translating a whole passage, or general proofreading.
license: MIT
---

# English Word Finder

Give the user a word they can actually use, not a list of words in the same neighborhood.

## Usage

Describe the meaning, or give a sentence with a blank and a clue. A short description is enough; it doesn't need to be a question.

```text
/find-english-word the piece of paper a shop gives you to show you paid
```

## Choose the word

1. Identify what the word must name: a person, an action, a quality, a feeling, or something else. Keep the detail that distinguishes it from a near miss. A word for *noticing* a problem isn't necessarily a word for *understanding* it.
2. Try the strongest candidate in the user's sentence, if there is one. Check the word form, the words it naturally goes with, and what the sentence would imply about its subject. Fit the requested tone, audience, and variety of English. Between equally accurate choices, prefer the more familiar word.
3. If two readings would lead to different answers, name the distinction. Give a short conditional answer when that settles it; otherwise ask one focused question. Don't hold up a clear lookup to ask about preferences that wouldn't change the word.
4. Prefer a single word when it fits. If an established phrase captures the meaning better, use the phrase as the headword. If you know neither, say so briefly and show how someone would naturally express the idea in English. Don't present that paraphrase as a dictionary entry.

## Format the entry

Start with the entry itself. Use the same compact layout for a word or an established phrase:

1. **Headword and pronunciation.** Put the best match in a Markdown heading, followed by its part of speech or phrase type in italics. On the next line, give IPA and a readable pronunciation hint with the stressed syllable capitalized. Use one pronunciation when shared; label US and UK when they differ or use the variety requested. Don't guess an unfamiliar pronunciation.
2. **Meaning.** Give one plain sentence for the sense that fits the clue. Skip unrelated senses, even if they are common.
3. **Usage.** Under this label, give one or two sentences that help the user put this sense into a sentence of their own. Show a reusable pattern, such as a preposition or words commonly used together. If tone matters more, explain when the expression sounds natural. Don't repeat the definition.
4. **Examples.** Give two short, original English sentences on separate bullets. Bold the word or phrase in each. Let one fill the user's blank when supplied; use the other to show a different natural context.
5. **Close synonyms.** Give words close in meaning to the recommended word in this sense. Explain any small difference that matters; don't imply they're always interchangeable.
6. **Alternatives.** Give another word or phrase that means the same thing as the recommended word in this context. Try it in an example sentence, rephrasing the grammar if needed. If the sentence would say something different, leave it out, even if it fits another reading of the clue. Wording and formality can differ; the meaning must stay the same.

Show these as separate sections, with close synonyms first. Don't repeat an option in both sections. Omit either section if it would be empty.

Use the user's language for explanations unless requested otherwise; keep the headword and examples in English. Respect explicit format overrides such as "one word only." For a plain paraphrase, skip the entry fields rather than inventing details. Use your own wording; don't invent dictionary attributions or quotations.

## Examples

**Clue:** the piece of paper a shop gives you to show you paid

### receipt · *noun*

/rɪˈsiːt/ · *rih-SEET* · The **p** is silent.

A paper or digital record that shows you paid for something.

**Usage**

At the shop, *ask for a receipt* if you need to show you paid. A *bill* tells you how much to pay.

**Examples**

- Could I have a **receipt**, please?
- I kept the **receipt** in case I needed to return the shoes.

**Close synonyms**

- **sales slip** — another name for a paper receipt from a shop.

**Alternatives**

- **sales receipt** — at a shop, “I kept the sales receipt” means the same as “I kept the receipt.”

---

**Clue:** Is there one word for the book I'm deliberately leaving unread until my vacation?

I don't know a standard word or set phrase for that. I'd say: **"I'm saving that book for vacation."**
