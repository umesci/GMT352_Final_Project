# GIS-Based Retail Surplus Food Redistribution in Baltimore

GMT 352 — Geographical Information Systems | Week 1 | Umut Mesci

## Background and proposed system

Despite the amount of food produced worldwide, many people still struggle to obtain enough food. The [UNEP Food Waste Index Report 2024](https://wedocs.unep.org/items/dbe2cd4c-8384-4636-8359-5847f42b9711) estimates that 1.05 billion tonnes of food went to waste in 2022, nearly one-fifth of the food available to consumers.

| Source of food waste | Share | Annual quantity (2022) |
| --- | ---: | ---: |
| Households | 60% | 631 million tonnes |
| Food service | 28% | 290 million tonnes |
| Retail | 12% | 131 million tonnes |

*Global estimates, including edible and inedible parts; figures are rounded.*

Although households generate most of this waste, retailers are a more practical starting point for recovery: their surplus is concentrated at known locations, often in larger quantities, and can be tracked through inventory records.

Baltimore, Maryland, offers accessible spatial data and an established food recovery network. A [2019 food rescue assessment](https://www.nrdc.org/sites/default/files/baltimore-food-rescue-assessment-20190814.pdf) recommended better coordination, donor participation and technological support. Baltimore has since pursued initiatives such as MealConnect through its [Food Matters programme](https://www.baltimoresustainability.org/projects/baltimore-food-matters-program/); we do not assume that all the earlier gaps persist.

We propose a GIS-based decision support system for distributing safe retail surplus. The closest recipient may lack storage space, while a more distant one may have greater unmet demand. The system must balance these needs with transportation effort and food safety.

## Research foundation and SDGs

The main academic reference is Phillips, C., Hoenigman, R., Higbee, B., & Reed, T. (2013), [Understanding the Sustainability of Retail Food Recovery](https://doi.org/10.1371/journal.pone.0075530), *PLOS ONE*, 8(10), e75530. Using operational data from Colorado, GIS-derived driving distances and simulations, the study examines food recovery and collection costs. Its findings on variable supply, spoilage and donor geography inform our choice to model batches with varying quantities, availability and safe-use deadlines, and to evaluate recovery against recipient demand and travel effort. We adopt these principles rather than reproduce the original statistical models.

The project relates to two UN Sustainable Development Goals:

- **SDG 12 — Responsible Consumption and Production (primary):** Target 12.3 aims to halve per-capita food waste at retail and consumer levels by 2030. Recording actual discarded food by weight and destination, separately from completed donations, would provide inputs for retail waste measurement under [indicator 12.3.1(b), the Food Waste Index](https://sdgs.unep.org/article/sdg-indicator-1231). Simulated records will not establish an official citywide index or a real reduction in waste.
- **SDG 2 — Zero Hunger (secondary):** Target 2.1 concerns access to safe, sufficient and nutritious food. The system will track the proportion of requested food supplied and the geographical distribution of assistance. These are supporting measures, not direct measurements of indicator 2.1.2, which uses the survey-based [Food Insecurity Experience Scale (FIES)](https://www.fao.org/measuring-hunger/access-to-food/about-the-food-insecurity-experience-scale-%28fies%29/).

## Mini-world and stakeholders

A hypothetical food rescue organization coordinates donations within Baltimore City. Retailers register available food batches, and recipient organizations report demand, capacity and receiving hours. The system identifies feasible recipients and recommends an allocation. A coordinator reviews the recommendation, arranges collection and records the outcome with the recipient.

| Stakeholder | Role in the system |
| --- | --- |
| Supermarkets and grocery stores | Register surplus, record discarded food and retrieve donation documentation. |
| Food pantries and soup kitchens | Report needs and capacity; accept or decline donations. |
| Food rescue coordinator | Review allocations and arrange collection. |
| Collection personnel | Record pickup and delivery. |
| Network administrator / municipality | Examine recovery performance and geographical gaps. |

Residents receiving assistance are indirect beneficiaries, not system users. To keep the model manageable, we limit donations to suitable whole produce and shelf-stable goods not requiring temperature-controlled transport. Each batch goes to one recipient; a request may receive several batches. Household donations, prepared leftovers and full route optimization are excluded. The proof of concept will use PostgreSQL/PostGIS and QGIS.

## Food safety, participation and ethical considerations

Donors must verify food condition and safe-use deadlines in line with [FDA guidance](https://www.fda.gov/food/retail-food-industryregulatory-assistance-training/key-steps-donating-food-retail-food-establishments). Recipients may reject unsuitable deliveries. The federal Good Samaritan Food Donation Act and [Maryland §5-634](https://mgaleg.maryland.gov/mgawebsite/Laws/StatuteText?article=gcj&section=5-634) provide conditional liability protections for qualifying donations.

Retailers may benefit from reduced waste management costs and [tax deductions for qualifying food donations](https://www.irs.gov/publications/p526). Donations can also help qualifying businesses meet [Maryland's food residuals diversion requirements](https://mde.maryland.gov/programs/land/WasteManagement/Pages/WastedFood.aspx). The system supports documentation, not certification of compliance. Collection is centrally coordinated; funding remains to be decided.

To promote equitable distribution, geographical disadvantage will be considered alongside actual demand, with recommendations subject to human review. No individual beneficiary data will be collected. Simulated activity must not be mistaken for actual organizational behaviour.

## Initial system requirements

### Functional requirements

| ID | Requirement |
| --- | --- |
| FR01 | Maintain spatially referenced donor and recipient records. |
| FR02 | Register food batches with type, weight, condition, availability, safe-use deadline and donation value. |
| FR03 | Record recipient demand by food category, capacity, service area and receiving hours. |
| FR04 | Identify feasible recipients using food compatibility, quantity, capacity, time and distance. |
| FR05 | Recommend recipients considering unmet demand, geographical disadvantage and travel effort; allow review and override. |
| FR06 | Prevent duplicate reservations and allocation beyond available capacity; support cancellation and reassignment. |
| FR07 | Record pickup, delivery, accepted quantity, rejection and final disposition. |
| FR08 | Record discarded food by weight and destination, including food never listed for donation. |
| FR09 | Retrieve completed donation records and track recipient eligibility information. |
| FR10 | Report recovery quantities, outstanding demand, waste and geographical distribution. |

### Non-functional requirements

- Restrict changes to authorized users and maintain traceable transaction records.
- Use appropriate spatial reference systems and consistent units for distance, weight and time.
- Maintain valid and consistent records, distinguish synthetic activity from real reference data, and respect dataset licensing and attribution.
- Avoid collecting unnecessary personal information about beneficiaries.

## Spatial data and proposed evaluation

| Planned dataset | Use |
| --- | --- |
| [EPA Excess Food Opportunities Map](https://www.epa.gov/sustainable-management-food/excess-food-opportunities-map) | Potential donor and recipient locations; surplus estimates are not live inventory. |
| [Baltimore Healthy Food Priority Areas (2024)](https://egis.baltimorecity.gov/egis/rest/services/CityView/Healthy_Food_Priority_Area_2024/MapServer/0) | Spatial context for disadvantage in healthy food access, not a direct measure of donation demand. |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) | Supporting road network and mapping data. |

Donation quantities, requests, capacities and deliveries will be simulated. We plan to compare two policies under identical starting conditions: distance-first and need-aware allocation. Recovered weight, fulfilled demand, discarded food and estimated transport distance will reveal the trade-offs. The baseline is illustrative, not a reproduction of an existing platform.

The allocation method and detailed database design will be refined in Week 2. Dataset coverage and compatibility remain to be tested. The selected paper is open access in a [Scopus-indexed journal](https://journals.plos.org/plosone/s/journal-information); its individual Scopus record remains to be checked.
