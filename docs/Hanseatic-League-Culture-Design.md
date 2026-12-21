# ENCReload — Hanseatic League

## Culture design proposal

| Attribute | Proposal |
|---|---|
| Culture name | Hanseatics |
| Historical entity | Hanseatic League (Hansa) |
| Era | Medieval |
| Affinity | Merchant |
| Historical focus | c. 1250–1500 |
| Legacy Trait | Northern Trade Network |
| Emblematic Quarter | Hanseatic Kontor |
| Emblematic Unit | Hanseatic Hulk |
| Design status | Concept — balancing and implementation pending |

## 1. Historical background

The Hanseatic League developed from associations of merchants and towns into a powerful commercial network across the North Sea and Baltic. Led informally by Lübeck, it included cities such as Hamburg, Bremen, Rostock, Danzig and Riga. Its merchants traded grain, timber, wax, fish, salt, cloth and other commodities, connecting northern producers with distant markets.

The League was neither a unified nation nor an empire. Its strength came from negotiated privileges, collective action, commercial institutions and the ability of autonomous cities to cooperate. Overseas trading establishments, known as Kontore, operated in places including London, Bruges, Bergen and Novgorod. The League could also organize armed fleets and embargoes to defend its interests; its conflict with Denmark culminated in the Peace of Stralsund in 1370.

The culture represents this shared urban and commercial identity rather than a single ethnicity. Its medieval placement emphasizes the League's rise and consolidation, even though its institutions survived into later centuries.

## 2. Design pillars

- **Trade rather than conquest:** Reward peaceful access to foreign markets and diverse resources.
- **A network of cities:** Encourage multiple productive coastal cities rather than a single dominant capital.
- **Commercial maritime power:** Protect trade and maintain a credible defensive fleet without becoming the strongest naval combat culture.
- **Northern European identity:** Use brick Gothic architecture, merchant warehouses, timber quays and late medieval cargo vessels.
- **Lasting commercial legacy:** Preserve useful economic benefits after transitioning into a later culture.

## 3. Legacy Trait — Northern Trade Network

> A network of merchant cities and privileged trading establishments connects distant markets, allowing goods and wealth to circulate across borders.

### Proposed effects

- +2 Money per active international trade route benefiting the empire.
- +1 Money per Harbor in the empire.

These are initial tuning values, not verified engine-supported modifiers. Count each eligible trade route only once; do not multiply its bonus by every city it crosses. If route-level effects cannot be implemented reliably, substitute +1 Money per distinct imported resource type at the empire level.

### Design rationale

The trait rewards commercial connectivity rather than territorial size alone. The Harbor bonus provides a modest reliable income when diplomatic conditions prevent international trade. Avoid stacking multiple bonuses on the same route through both the trait and the quarter.

## 4. Emblematic Quarter — Hanseatic Kontor

### Historical concept

A Kontor was an overseas commercial establishment where Hanseatic merchants conducted business under negotiated privileges. It could contain warehouses, offices, communal facilities and accommodations. In game, a domestic quarter represents the infrastructure administering and supporting this wider network, rather than a literal foreign enclave.

### Encyclopedia description

> A fortified commercial establishment where merchants store goods, negotiate contracts and coordinate trade across distant markets. Through shared privileges and established commercial practices, the Hanseatic Kontor strengthens the connections between merchant cities and their overseas trading partners.

### Proposed mechanics

| Property | Initial proposal |
|---|---|
| District role | Money-producing commercial quarter |
| Base yield | +3 Money |
| Adjacency | +2 Money per adjacent Market Quarter; +2 Money per adjacent Harbor |
| Employment | +1 Trader slot |
| Stability | Standard district penalty; no additional exemption initially |
| Placement | One per territory, preferably near a Harbor or commercial district |
| Unlock | Culture adoption, subject to normal emblematic-quarter rules |

Use the existing district cost curve. Harbor adjacency should be optional if inland Hanseatic towns are to remain viable. Verify whether Harbor adjacency and district restrictions are supported by the framework before finalizing.

### Art direction

A compact ensemble of red-brick stepped-gable warehouses, timber-framed merchant offices, loading cranes, stacked barrels and bales. Use restrained medieval heraldry and northern European rooflines. Avoid Renaissance palaces or later Dutch canal-house architecture.

## 5. Emblematic Unit — Hanseatic Hulk

### Historical concept

The Hulk was a major Northern European merchant vessel of the later Middle Ages. Large cargo ships could be armed or requisitioned for military service. The proposed unit represents such a militarized commercial vessel, not a standardized historical warship class. Late Hulks and Carracks overlapped in construction and appearance; exact distinctions remain debated.

### Encyclopedia description

> A substantial Northern European merchant vessel adapted to defend the commercial interests of the Hanseatic cities. Its broad hull accommodates cargo, provisions and armed crew, while elevated fighting platforms provide protection during naval engagements. Built for endurance and commercial service rather than dedicated warfare, the Hanseatic Hulk escorts merchant shipping and protects the maritime routes on which the League depends.

### Unit design

| Property | Proposal |
|---|---|
| Role | Armed merchant vessel / maritime escort |
| Base unit relationship | Regional emblematic alternative to the Light Carrack, if available |
| Unlock technology | Carvel Shipbuilding, provisionally |
| Combat strength | Equal to Light Carrack initially; below War Carrack |
| Movement | Same as Light Carrack initially |
| Production cost | Approximately 90% of Light Carrack |
| Maintenance | Approximately 75% of Light Carrack |
| Attack | Medieval ranged or boarding profile matching ENCReload's contemporary ships |
| Special ability | Merchant Escort |
| Upgrade | Follow the Light Carrack's existing upgrade path |

### Merchant Escort

Preferred implementation: a modest defensive bonus when protecting friendly embarked units, if the combat system can identify that condition. Start at +2 defensive combat strength and prevent stacking from multiple escorts.

Fallback: reduced maintenance alone, with no custom combat trigger. Do not invent cargo capacity, convoy objects or trade-route protection mechanics unless supported by the engine or HAF.

### Visual identity and asset use

Reuse the existing Hulk model that was judged too advanced for the mid-medieval generic transport role. Its imposing hull becomes appropriate alongside Carracks rather than before them. Preserve its distinctive cargo-oriented silhouette and use restrained Hanseatic-inspired banners. Add armed crew or shields only where consistent with the model's period and construction. Avoid giving it the appearance of a later gun-armed galleon.

The unit should not replace the generic Great Cog Transport. That transport remains a frequently rendered, inexpensive visual asset, while the emblematic Hulk can justify a higher geometry budget as a dedicated naval unit.

## 6. Integration with ENCReload

| Technology / stage | Generic transport | Relevant military or emblematic development |
|---|---|---|
| Clinker Boat Building | Cog Transport | Early medieval maritime development |
| Multi-masted ship development | Great Cog Transport (vanilla two-masted Cog) | Existing medieval naval progression |
| Carvel Shipbuilding | Existing transport unchanged | Carrack generation; proposed Hanseatic Hulk unlock |
| Oceanic Sailing | Vanilla three-masted Caravel Transport | Existing oceanic progression |

The multi-masted technology label is descriptive here; retain the actual in-game name unless a separate rename is approved. Carvel Shipbuilding is a provisional unlock based on relative visual and gameplay timing, not a claim that all historical Hulks used carvel construction. Confirm that the technology is accessible during the culture's intended useful lifespan. If it is too late, consider the latest appropriate Medieval maritime technology instead.

## 7. Culture balance and counterplay

**Strengths:** Reliable commercial income, coastal development, economical naval escorts and strong incentives for international trade.

**Weaknesses:** Dependence on trading partners, vulnerable maritime access, limited direct land-combat bonuses and no superiority over dedicated heavy warships.

**Intended play pattern:** Establish coastal commercial centers, negotiate trade access, invest in Kontore, maintain affordable escorts and accumulate wealth for the next era.

**Counterplay:** Diplomatic isolation, loss of trading partners and disruption of maritime access should reduce the culture's relative advantage through existing game mechanics. No new blockade system is assumed.

### Playtest checklist

- Compare income against existing Medieval Merchant cultures at equal population and territory count.
- Test landlocked, coastal and archipelago starts.
- Test zero, moderate and extensive international trade.
- Ensure trade bonuses are not duplicated by route traversal or district stacking.
- Compare Hulk cost, strength and useful lifespan with Light Carrack and War Carrack.
- Confirm the emblematic unit does not replace or inflate the rendering cost of generic transports.
- Verify AI construction priorities, naval recruitment and culture selection behavior.
- Check that the Legacy Trait remains useful but not excessive in later eras.

## 8. Presentation

**Culture introduction:**

> From the harbors of the North Sea to the markets of the Baltic, the Hanseatics build their influence through commerce and cooperation. Their merchant cities form a network of privileged trading establishments, defended by armed ships and sustained by the wealth of distant markets.

**Visual palette:** Brick red, muted cream, dark timber and slate grey. Red-and-white maritime heraldry may provide inspiration, but the League did not have a single universally standardized national flag. Select a documented city or merchant banner, or clearly identify a composite culture emblem as an artistic interpretation.

**Culture naming:** Use Hanseatics in the culture selection interface, Hanseatic League in historical descriptions and Hanseatic as the adjective.

## 9. Implementation priorities and open decisions

1. Confirm culture creation and era assignment support in HAF / Humankind.
2. Verify whether the existing Hulk model can be assigned as an emblematic unit without changing the generic transport chain.
3. Confirm the Carrack technology timing and unit replacement behavior.
4. Implement the simplest supported Money modifiers and district adjacency rules.
5. Add Merchant Escort only if the required conditional modifier is available.
6. Produce culture artwork, emblem, district model and localization.
7. Balance against existing cultures using representative saved games.

Open decisions: exact technology unlock, unit statistics, district cost, culture emblem, supported trade-route modifiers and whether the escort ability is feasible. All numerical values are starting proposals; no game data or framework implementation was inspected for this document.

## 10. Historical reading leads

- European Hansemuseum, Lübeck — history of the Hanseatic League: https://www.hansemuseum.eu/
- THE HANSA — modern association of Hanseatic cities and historical background: https://www.hanse.org/
- Encyclopaedia Britannica — Hanseatic League: https://www.britannica.com/topic/Hanseatic-League

These are suggested starting points for further historical verification, not sources independently consulted during preparation of this concept.
