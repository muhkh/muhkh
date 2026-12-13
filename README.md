# Muhammad Khurram Ali, PhD

**Associate Professor of Industrial Engineering** · [University of Engineering and Technology, Taxila](https://fms.uettaxila.edu.pk/Profile/khurram.ali) · Pakistan

[Research software](https://github.com/muhkh/rl-abm-investment-model) · [Google Scholar](https://scholar.google.com/citations?user=p-OSR98AAAAJ) · [ORCID](https://orcid.org/0000-0001-9578-7034) · [LinkedIn](https://www.linkedin.com/in/muhammad-khurram-ali-ied/)

When several retailers respond to the same shortage, can a sensible order from each of them make the shortage worse? I use **operations research, optimization and agent-based modeling** to study how individual decisions interact and how policies hold up when conditions change.

## A model you can inspect

I initiated a study of how simulated investors learn from experience. Haider Ali, Hafiz Mohammad and I extended an investment model by Railsback and Grimm to incorporate reinforcement learning. Our [NetLogo simulation](https://github.com/muhkh/rl-abm-investment-model/blob/main/ABM-PPO%20for%20Dynamic%20Investments.nlogo) generates data for experiments. The [Python predictor](https://github.com/muhkh/rl-abm-investment-model/blob/main/GUI_Smart_ABM_ANN_Predictor.py) trains a neural network on simulation output to estimate outcomes under different assumptions.

**How much can one run tell us?** The first ten runs in our [public sample](https://github.com/muhkh/rl-abm-investment-model/blob/main/sample_ppo_simulation_data.csv) share six input settings, including 15 investors and 25 simulated years. Their average wealth per investor varies widely across runs, measured in model units.

| Lowest run average · run 6 | Median of ten run averages | Highest run average · run 5 |
| ---: | ---: | ---: |
| 290,376 | 305,669 | 617,660 |

The average in run 5 was more than twice that in run 6. To compare decision rules fairly, I would test each one repeatedly under matched scenarios.

<details>
<summary>Reproduce these three numbers with Python</summary>

Run this from the [model repository](https://github.com/muhkh/rl-abm-investment-model) directory with Python 3.6 or later. It uses only the standard library.

```python
import csv
from itertools import islice
from statistics import median

with open("sample_ppo_simulation_data.csv", encoding="utf-8-sig", newline="") as f:
    rows = csv.reader(f)
    header = next(row for row in rows if "[run number]" in row)
    runs = list(islice(rows, 10))

assert [int(r[0]) for r in runs] == list(range(1, 11))
assert len({tuple(r[1:7]) for r in runs}) == 1  # Same six inputs
wealth = [float(r[header.index("mean [wealth] of turtles")]) for r in runs]
print(f"{min(wealth):,.0f} | {median(wealth):,.0f} | {max(wealth):,.0f}")
```

The calculation summarizes recorded simulation runs. It does not train the predictor or estimate real investment returns.

</details>

[Peer-reviewed model on CoMSES](https://doi.org/10.25937/644j-cv09) · [Companion journal article](https://aeskm.org/index.php/aeskm/article/view/356)

## Questions I am working on

- **Supply chain resilience.** I study multi-agent reinforcement learning for inventory decisions during disruptions. I am interested in the trade-off between holding more inventory and keeping customers supplied when other firms are adapting too.
- **Efficient AI workflows.** A shorter prompt can save tokens and still lead to an impossible shipment if it omits a truck’s capacity. I am exploring which data each step needs, how tokenization affects computational cost and when an extra check is worth the delay.

## From engineering decisions to the classroom

My doctoral work combined multi-criteria decision making with agent-based simulation to compare cement plant locations across four countries. I checked the model’s scores and site choices by hand and in Excel. In a [separate study of sustainable cement production](https://www.sciencedirect.com/science/article/pii/S0038012124000831), our team found that waste heat recovery ranked first even when expert groups weighted the criteria differently.

At UET Taxila, my students use local grain-market data to schedule shipments. I give feedback throughout their semester projects. My updated courses connect optimization with machine learning and reinforcement learning. In an exercise I designed, two retailers share a supplier with limited stock. Students can compare fixed and adaptive ordering rules under the same demand and explain who bears the cost of shortages.

I work with **Python, R and NetLogo** and welcome collaborations with university and industry teams worldwide on simulation, optimization and decision support.
