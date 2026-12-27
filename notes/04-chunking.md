# RAG fails at chunking, not at the model

Five fixes that came out of 2,838 real documents, not a synthetic benchmark.

**1. Chunk on structure, not on character count.** A spec table split at 512 tokens loses its header row and becomes a list of orphan numbers. Split on headings and table boundaries, then pack to a budget.

**2. Carry the heading into every chunk.** A chunk that begins "…rated 400 A at 690 V" is useless without knowing it is about the 400 A frame. Prepend the section path.

**3. Never split a table from its caption.** The caption usually holds the unit and the standard. Treat table + caption as one atomic unit.

**4. Keep numbers with their units in one token window.** Retrieval that returns "400" without "A" or "V" is worse than returning nothing.

**5. Store the source coordinates.** File, page, section. Without them you cannot cite, and an uncited answer in trade documentation is a liability.

What did not matter as much as expected: chunk size between 300 and 800 tokens, embedding model family, and the number of retrieved documents beyond the top 20.

Sample sets: https://delivery-studio-site.pages.dev/en/?src=github
