# Export document field notes

What actually gets a shipment held at the border is almost never the goods. It is a *field* — one cell in one document that does not agree with the cell next to it in another document.

Customs systems match documents against each other. When two disagree, the broker stops and the container waits. Demurrage is charged by the day.

These notes are written for the person who has to assemble the set: commercial invoice, packing list, bill of lading, certificate of origin, and the spec sheet the buyer's engineer will read before the order is even placed.

---

## The seven mismatches, in the order they cost the most money

| # | Mismatch | What to do |
|---|---|---|
| 1 | **Gross weight measured at two points.** Packing list 1,240 kg, B/L 1,268 kg — both true, weighed at different places. | Customs does not care which is right, only that they differ. Pick the port weight, use it on every document. |
| 2 | **HS code with a different number of digits.** China exports at 10 digits, many destinations import at 8 or 6. | Put the destination-level code on the invoice. Otherwise it reads as a classification dispute. |
| 3 | **Consignee name differing by a legal suffix.** "Nordwind Handels GmbH" vs "Nordwind Handels". | Copy the exact registered name from the buyer's registration extract, not from their email signature. |
| 4 | **Incoterm without the named place.** "FOB" alone is incomplete. | FOB Shanghai ≠ FOB Ningbo. Write the term and the place on every document. |
| 5 | **Currency on the invoice, different currency on the packing list.** | Values should not be on a packing list at all. Currency mismatch creates a valuation question nobody asked for. |
| 6 | **Origin declaration contradicting the certificate.** | Keep place of manufacture consistent; put port of loading in the field that means port of loading. |
| 7 | **A date that runs backwards.** Invoice issued after shipment. | Customs reads a backwards date as a document created after the fact, and starts scrutinising everything else on the page. |

None of these are errors of knowledge. They are errors of **assembly** — seven documents produced by three people in two systems, reconciled by nobody.

The fix is not more care. It is a single source of truth: one master data sheet per shipment, from which every document is generated, so a field can only exist once. If a field exists twice, it will eventually disagree with itself.

---

## Notes in this repo

- [Seven field-level mistakes that get Chinese export documents rejected](notes/01-seven-field-mistakes.md)
- [A catalog page an engineer will actually approve](notes/02-spec-page.md)
- [A 1-second company brain on a zero budget](notes/03-company-brain.md)
- [RAG fails at chunking, not at the model](notes/04-chunking.md)

## Sample sets

Document sets in English, Spanish, Portuguese, German, French and Arabic, plus a real one-page sample from your own datasheet:

- Sample document sets — https://delivery-studio-site.pages.dev/en/?src=github
- One page from your data, in 24 hours — https://delivery-studio-site.pages.dev/samples/?src=github

Written by an operator who builds these sets for exporters. Corrections and edge cases from your own broker are welcome as issues — they make the checklist better.
