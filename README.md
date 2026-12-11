# John Pye reverse cost calculator

An unofficial, offline estimator. Open `index.html` in a browser. No installation or account is needed.

- Enter your **maximum final total** to estimate the corresponding hammer bid.
- Enter a **hammer price excluding VAT** to estimate the final total instead.
- Set the **delivery cost excluding VAT** (the initial value is £7.99) and the **hammer VAT percentage** (initially 20%).

The calculator assumes a 25% buyer’s premium on the hammer price, with 20% VAT on the premium (30% of hammer price in total), and 20% VAT on delivery. The hammer VAT input only affects VAT on the hammer price. Under those assumptions, the estimated total is:

`hammer × (1 + hammer VAT rate + 0.30) + delivery excluding VAT × 1.20`

These are calculator assumptions, not a statement of the auctioneer’s current fees. Check the specific lot, its VAT treatment, delivery cost, bid increments and any other charges before bidding. Figures are displayed to two decimal places; do not round a bid up past your budget.

**Known issue:** At the time of writing, entering 0% hammer VAT uses the 20% fallback. Do not rely on it for zero-VAT cases until [the fix](https://github.com/Moohan/John-Pye-reverse-cost-calculator/pull/1) is included in the version you use.
