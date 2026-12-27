# A 1-second company brain on a zero budget

The problem: a folder of 2,838 real documents — quotations, spec sheets, shipped paperwork — and no way to ask it anything without opening files one at a time.

What worked, on a small machine, with no GPU:

**Embed once, offline.** A small multilingual embedding model (E5-small, int8) over the whole corpus, one pass, cached to disk. The cost is one evening, and it never repeats.

**Hybrid retrieval, not pure vectors.** BM25 catches part numbers, HS codes and model names that embeddings blur; vectors catch paraphrases that BM25 misses. Merge the two lists before ranking.

**One reranker at the end.** A cross-encoder over the top 30 candidates moved the answer into the right document far more often than any embedding upgrade did.

**Answer with citations to file and page.** If the answer cannot point at a page, it is not an answer, it is a guess — and in export paperwork a guess costs a container.

**Measure on real questions.** Twenty questions asked by the people who actually use the folder beat any benchmark. The first version scored well on a public set and failed on "what did we quote this customer last year".

The whole stack runs in about a second per query on a laptop. No API bill, no per-seat licence.

Sample sets: https://delivery-studio-site.pages.dev/en/?src=github
