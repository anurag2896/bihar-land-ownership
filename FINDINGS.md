# Bihar land ownership data: phase 1 findings (Samastipur)

Checked on 14 Nov 2026. Research only, no app built. This report is **incomplete**: the session hit its usage limit before the jamabandi, registry and bank-practice parts could be checked properly. Each claim below is marked **[seen]** (verified by looking at the official site today) or **[not checked]** / **[from web search]**.

## Plain answer

- **Location to plot and neighbours: feasible.** Bhu Naksha maps are georeferenced, and one public request turns a coordinate into a khesra number. **[seen]**
- **Plot to owner name: not available from the map.** Bhu Naksha's plot panel for the test plot shows no owner at all. The owner name lives in the jamabandi (Register II) on a different site, which was down today, so the link from khesra to owner could not be tested. **[seen that it is absent on Bhu Naksha; jamabandi not checked]**
- So "click a parcel, see its khesra and its neighbours' khesras" can be built now. "See the owners" depends on the jamabandi lookup, which still has to be examined (search keys, CAPTCHA, whether khesra search works for this village).

## Pilot lookup

A pilot lookup matched a coordinate to a parcel on a revisional survey map. The parcel panel showed its identifier and left the area and boundary fields blank. It displayed no owner or account number. Location and parcel identifiers are omitted.

## Sources

| Source | What it shows | How to reach a plot | Last updated / what year it reflects | Reliability as proof of today's owner | Blockers |
|---|---|---|---|---|---|
| **Bhu Naksha** `bhunaksha.bihar.gov.in/10/indexmain.jsp` **[seen]** | Plot boundaries and khesra numbers. For the test plot: no owner, no area. | Dropdowns (District, Sub Div, Circle, Mauza, Survey Type, Map Instance, Sheet) then click; or coordinate query in UTM zone 45N (EPSG:32645). | Babhangawan has only Revisional Survey (RS) and Cadastral Survey (CS) maps. A 2025 state report (web search) dates Samastipur's revisional survey to around 1965, partial. Not verified. | Not an ownership record. Boundaries are decades old; later splits and sales are not drawn. | No login, no CAPTCHA seen. Map is served as images only (no downloadable shapes); neighbours need point sampling. Rate limits unknown. |
| **DLRS special survey portal** `dlrs.bihar.gov.in/surveystatusdistrict.aspx` **[seen]** | Per-village stage of the ongoing special survey, plus links to khanapuri parcha, draft and final records of rights where published. | District, Circle, Mauza dropdowns, then Show. | Babhangawan today: proclamation done, 754 self-declarations received, khanapuri and parcha distribution blank, draft publication pending, final publication pending. | No new record exists yet for this village. When final, this will be the most current record. | No login or CAPTCHA on the status page. Other report pages not opened. |
| **Jamabandi / Register II** `emutation.bihar.gov.in/biharBhumireport/ViewJamabandi.aspx` **[not checked: HTTP 503 on three tries]** | Expected: raiyat (holder) name, khata, khesra, area, rent. This is the record that carries the owner name. | Not tested. | Not tested. | See accuracy section. | Unknown; CAPTCHA not confirmed either way. |
| **Mortgaged land / encumbrance guest search** `land.bihar.gov.in/Encumbrances/guestsearch.aspx` **[not checked: HTTP 500]** | Expected: charges on land. | Not tested. | | | Site error. |
| **Bhumi Jankari** `bhumijankari.bihar.gov.in` **[not checked: HTTP 503]** | Expected: registered deeds search. | Not tested. | | | Site error. |
| **eNibandhan** `enibandhan.bihar.gov.in` **[seen, home page only]** | Registration department: lists Encumbrance Certificate, Certified Copy, View Prohibited Properties as services. | Not tested beyond home page. | | Registered deeds show transactions, the strongest public evidence of recent sales. | Has a Login item; which services need it is not checked. |
| **Bhu Abhilekh** `bhuabhilekh.bihar.gov.in` **[seen]** | Scanned old records (khatiyan etc.). | Needs public login. | | | **Login required. Stopped there.** |
| **Bhu Lagan** `bhulagan.bihar.gov.in` **[seen, home page only]** | Land rent payment; searches by jamabandi. | Not tested. | | | Not tested. |

Bihar Bhumi home page **[seen]** also links: mutation status, LPC (land possession certificate) status, Parimarjan Plus (jamabandi correction), circle officer cause lists, revenue court cases. None opened.

## Special survey stages in Vidyapati Nagar circle [seen]

Of 36 mauzas on Bhu Naksha, 34 list only RS and CS maps. Two (Madhupakar Taj Mohamad, Maniarpur) also list Special Survey at "First Map". None is at Boundary Verified, Khanapuri, Draft or Final. Other Samastipur circles were not scanned.

## Accuracy [from web search, not verified against primary documents]

- The state said in 2025 that about 4.5 crore online jamabandi records contain numerous errors, and ran the Rajaswa Maha Abhiyan (Aug to Sep 2025) to fix names, khata, khesra, area and rent, and to take inheritance and partition mutations. Final results not found.
- The special survey deadline was extended to December 2026; one May 2026 report mentions a 2027 target. Not confirmed.
- Working assumption: a jamabandi name is often a father or grandfather, and a recorded name is evidence, not proof, of who owns the land today.

## What banks check [from web search, lender blogs only; needs a banker or lawyer to confirm]

Title deed chain, jamabandi and mutation papers, current rent receipt, LPC from the circle office, encumbrance certificate from the sub-registrar, and a legal search by the bank's advocate. LPC shows recorded possession, not title. The usual search period (often quoted as 30 years) was not confirmed.

## Not done

1. Jamabandi lookup for the pilot parcel and neighbours (site down).
2. Registry and encumbrance searches (sites down).
3. Whether jamabandi can be searched by khesra, and whether it has a CAPTCHA.
4. LPM report content; CS map comparison; georeferencing accuracy check against satellite imagery.
5. Primary sources for accuracy and bank practice.

## Buyer due diligence (added 15 Nov 2026)

On 15 Nov the jamabandi viewer and Bhumi Jankari still returned HTTP 503 on a retry. Other bihar.gov.in sites loaded at the same time, so these two may be down or may refuse connections from outside India. Not confirmed either way.

For buying land, the online records are a first screen, not the legal check. Steps, in order (general practice; a local advocate should confirm the list for this plot):

1. **Seller's papers.** Registered sale deed(s), current jamabandi copy in the seller's name, latest rent receipt, mutation (dakhil kharij) order.
2. **Match the plot.** Khata/khesra on the deed equals the jamabandi equals Bhu Naksha (the same parcel and survey sheet). An amin measurement on the ground (e-Mapi on Bihar Bhumi) checks the boundaries.
3. **Title chain.** Certified copies of earlier deeds from the Samastipur/Dalsinghsarai registry, traced back to the khatiyan holder. A family-inherited plot needs every heir's consent or a registered partition.
4. **Encumbrance.** Encumbrance certificate from the sub-registrar (also listed on eNibandhan); ask the seller for no-dues from any bank.
5. **Land type.** Not government, gair-mazarua, ceiling-surplus or Bhoodan land. Ask the circle office (anchal) in writing.
6. **Disputes.** Pending mutation objections, circle revenue court cases, Bihar Land Tribunal, and civil court cases (eCourts search by seller name).
7. **Special survey.** Babhangawan is at self-declaration stage. After buying, file your own self-declaration so the new record shows you, not the seller.
8. **Use.** Whether a layer farm needs land-use conversion (landconversion.bihar.gov.in) — ask the circle office.

## Recommendation for next step

1. Retry the jamabandi and registry sites at another time of day, by hand, for the pilot parcel. That decides whether an owner feature is possible at all.
2. If it is, build a small viewer: map click, coordinate to khesra via Bhu Naksha, list of neighbouring khesras, and a one-at-a-time link out to the official jamabandi page for each (no bulk download of names).
3. Watch the DLRS status for Babhangawan; once khanapuri parchas are issued, that becomes the better source.
