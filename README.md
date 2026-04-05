# Epstein Network Analysis — Part 4: The Profiler

Categorical analysis of Jeffrey Epstein's social network using flight logs and the Black Book address list.

---

## Research Question

> *"What is the discrepancy between the 'aspirational' network (names in the Black Book) and the 'actual' network (people who flew on the plane), and which categories of people remained loyal the longest?"*

---

## Datasets

| File | Rows | Description |
|------|------|-------------|
| `epstein-persons-2026-03-16__1_.csv` | 1,498 | Individuals with category, biography, nationality, Black Book flag |
| `epstein-flights-2026-03-16__1_.csv` | 3,615 | Flights (1991–2019) with passenger lists, origin, destination |

**Key columns used:**

- `persons` — `Name`, `Category`, `In Black Book`, `Nationality`, `Flights`
- `flights` — `Date`, `Origin`, `Destination`, `Passengers`

---

## Setup

### Google Colab (recommended)

1. Open a new Colab notebook
2. Upload both CSV files manually into `/content/` via the file panel on the left
3. Run the first cell to install the missing dependency:

```python
!pip install matplotlib_venn
```

4. Run all cells in order

### Local

```bash
pip install pandas numpy matplotlib seaborn matplotlib_venn networkx
jupyter notebook epstein_profiler_v2.ipynb
```

---

## Notebook Structure

```
0. Setup & Imports          — libraries, color palette, global constants
1. Load & Clean Data        — parse dates, explode passenger lists, normalize categories
2. Build Venn Sets          — compute Black Book / Flight Logs / Intersection sets
3. Venn Diagram             — aspirational vs. actual network
4. Stacked Bar Chart        — top 30 passengers, pre vs. post 2008 breakdown
5. Loyalty Timeline         — stacked area chart + loyalty index per category
6. Heatmap                  — category vs. destination frequency
7. Loyalty Network          — co-traveler graph post-conviction (NetworkX)
8. Summary Statistics       — printed findings answering the research question
9. Dashboard Export         — single figure combining all 5 panels
```

---

## Visualizations

### Venn Diagram
Compares the two networks side by side. The left circle is the Black Book (aspirational), the right circle is the flight logs (actual). The yellow intersection shows the verified inner circle. A bar chart on the right breaks down the intersection by category.

### Stacked Bar Chart
Top 30 passengers ranked by total flights. Solid fill = pre-2008 flights, hatched fill = post-2008 flights. Color encodes category. `[BB]` tag marks people also present in the Black Book.

### Loyalty Timeline
Stacked area chart showing passenger appearances per year per category from 1995 to 2019. Two vertical markers indicate the 2008 conviction and the 2019 arrest. The bottom panel shows a loyalty index: what percentage of each category's total flights happened *after* the conviction.

### Heatmap
Cross-tabulation of the top 12 destinations against each category. Highlights which types of people traveled to which locations most frequently.

### Loyalty Network
Graph of the top 25 most frequent post-2008 passengers. Node size is proportional to flight frequency. An edge is drawn between two people if they shared 2 or more flights together after the conviction.

---

## Findings

**The Black Book was a facade.** Of 335 names in the address book, only 81 actually flew on Epstein's planes — roughly 24%. Three out of four people in the Black Book left no trace in the flight logs. The aspirational network was built for social leverage, not physical access.

**The actual network was smaller, denser, and category-specific.** The 81 confirmed individuals are overwhelmingly associates and staff — people whose proximity to Epstein was professional or operational, not incidental. High-profile categories like politicians and celebrities appear in the Black Book but barely show up in the intersection, meaning their relationship with Epstein was likely surface-level or one-directional.

**Conviction separated two types of contacts.** After 2008, the network didn't collapse — it filtered. Politicians and celebrities disappeared almost entirely from the flight logs post-conviction, consistent with reputational self-protection. Associates and staff continued flying at the same rate, with over 50% of their total documented flights occurring after the conviction. These are people whose connection to Epstein was not contingent on his social status.

**The loyalty network confirms a stable operational core.** Even after the conviction, a tight cluster of recurring co-travelers remained active around Epstein, concentrated on a small set of destinations — primarily Palm Beach, New York, and the Virgin Islands. The network shrank but did not restructure. The same people, the same routes.

---

## Project Context

This notebook covers **Part 4** of a four-part group project on the Epstein network.

| Part | Role | Focus |
|------|------|-------|
| 1 | Network Analyst | Social network analysis — emails + co-travelers |
| 2 | Geospatial Analyst | Flight route mapping — spatiotemporal patterns |
| 3 | Content Analyst | Text mining — documents + email bodies |
| **4** | **Profiler** | **Categorical analysis — Black Book vs. Flight Logs** |
