# Seven field-level mistakes that get Chinese export documents rejected at the border

Most rejected shipments are not rejected for the reason the buyer thinks. The goods are fine. The invoice is fine. What fails is a field.

**1. Gross weight measured at two different points.** The packing list says 1,240 kg. The bill of lading says 1,268 kg. Both are true — one was weighed at the factory, the other at the port. Customs does not care which is correct. It cares that they differ. Pick the port weight and use it everywhere, including the commercial invoice.

**2. HS code with a different number of digits.** China exports ten-digit codes, many destinations import at eight or six. If the invoice shows ten and the declaration eight, some systems flag a classification dispute rather than a formatting difference. Put the destination-level code on the invoice.

**3. Consignee name that differs by a legal suffix.** "Nordwind Handels GmbH" on the invoice, "Nordwind Handels" on the packing list. To a human this is the same company. To a matching engine it is not. Copy the exact registered name from the buyer's registration extract.

**4. Incoterm stated without the named place.** "FOB" alone is incomplete. FOB Shanghai is a different obligation set from FOB Ningbo, and a broker in a strict jurisdiction will hold the entry until the place is named.

**5. Currency on the invoice, different currency on the packing list.** Values are not supposed to appear on a packing list at all. When they do, the mismatch creates a valuation question nobody asked for.

**6. Origin declaration that contradicts the certificate.** If the certificate of origin says Shanghai and the invoice says "Made in China, shipped from Shenzhen", that is not a contradiction in law but it is a question in practice.

**7. A date that runs backwards.** Issue date after shipment date. Customs reads a backwards date as a document created after the fact, which triggers scrutiny of everything else on the page.

None of these are errors of knowledge. They are errors of assembly — seven documents produced by three people in two systems, reconciled by nobody. The fix is a single source of truth: one master data sheet per shipment, from which every document is generated.

Sample sets: https://delivery-studio-site.pages.dev/en/?src=github
