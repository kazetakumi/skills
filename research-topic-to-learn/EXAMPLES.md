# Example: tokenizer token-count gap

**Topic:** Why does the same text use more tokens in Hindi than in English?

1. **Topic.** Method: bottom-up. Notice that API cost counts tokens, not words. Question: "How does the BPE training corpus cause a token-count gap between languages?" Choice: depth over breadth.
2. **Sources.**
   - Shallow: Karpathy, "Let's build the GPT Tokenizer"; Hugging Face tokenizer summary. Key terms: BPE, byte-level, vocabulary size, merge rule, fertility.
   - Deep (verify each before listing): Sennrich et al. 2016, BPE for NMT; Kudo and Richardson 2018, SentencePiece; Petrov et al. 2023, tokenizer unfairness across languages; Rust et al. 2021, "How Good is Your Tokenizer?".
   - Disagreeing: work that argues the tokenizer is not the main cause of weak multilingual quality.
3. **Habit.** 90 minutes each morning, one desk. Journal: "Read Petrov. Open question: does a larger vocabulary close the gap?"
4. **Notes.** Insight in own words: "BPE merges the most frequent pairs. A language with little data gets few merges, so words split into many tokens." Connection: Devanagari uses three bytes per character in UTF-8, so byte-level BPE gives many byte tokens.
5. **CRAP on Petrov.** Current: 2023, check newer tokenizers. Relevance: does it include Indic languages? Authority: check venue and citations. Accuracy: check the parallel text. Purpose: fairness framing.
6. **Output.** Count tokens for one paragraph in English and Hindi, with two `tiktoken` encodings and one open tokenizer. Publish a short post with the ratio table.
