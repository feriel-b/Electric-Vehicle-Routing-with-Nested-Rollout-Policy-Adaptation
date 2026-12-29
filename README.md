# Electric Vehicle Routing with Nested Rollout Policy Adaptation

**Ameni Fathallah & Feriel Bouguecha**  
Master AIDA — Université Paris Dauphine–PSL  
Monte Carlo Search — Professor Tristan Cazenave

## Project overview

We studied the Electric Vehicle Routing Problem with Time Windows (E-VRPTW). The goal was to serve all customers using as few electric vehicles as possible, then minimise the total distance travelled.

Each route must respect customer time windows, vehicle load limits and battery capacity. Vehicles can stop at charging stations before returning to the depot.

We compared three methods:

- **Greedy:** selects the nearest legal customer when possible.
- **Nested Rollout Policy Adaptation (NRPA):** learns which moves to choose through repeated random searches.
- **Generalized NRPA (GNRPA):** guides the search using distance, customer deadlines and battery level.

We also tested restarts to understand why the search can get stuck.

## Demo video

https://github.com/user-attachments/assets/85f48cd7-33ea-4d77-9131-a945e8455008
<!-- Replace DEMO_VIDEO_URL with the link to your uploaded demo video. -->

## Main results

On 33 small test problems with 5, 10 or 15 customers, using 10,000 rollouts per level-2 run:

| Metric | NRPA | GNRPA |
| --- | ---: | ---: |
| Best known result reached | 14.1% | **28.3%** |
| Average extra vehicles | 0.48 | **0.44** |
| Average distance gap with the best known fleet size | 11.43% | **2.44%** |

A run reached the best known result if it matched the reference fleet size and its distance was at most 0.01% above the reference.

GNRPA reached the best known result about twice as often as NRPA. Among runs that matched the reference fleet size, its average distance gap was lower. The improvement in fleet size was small.

On the small problems, 100 restarts reduced the average number of vehicles for GNRPA but increased it for NRPA with 10 and 15 customers. On three separate problems with 100 customers, GNRPA used fewer vehicles than NRPA and Greedy, but still used roughly twice as many as the best known solutions.

## How to run

1. Install the Python packages:

   ```bash
   pip install numpy matplotlib jupyter ipywidgets
   ```

2. Open the notebook:

   ```bash
   jupyter notebook mctsfinalcbon.ipynb
   ```

3. Run the cells in order. The notebook downloads the benchmark data if needed and saves experiment outputs in `runs/`.

4. In Section 15, use the interactive explorer to select an instance, algorithm, search level, seed and restart setting. Run it to display the routes on a map and the battery profile of the longest route.

The full set of experiments may take time to run. An internet connection is needed for the first data download if the benchmark files are not already in `data/`.

## Project files

- [Notebook](mctsfinalcbon.ipynb): implementation, experiments, tests and interactive explorer.
- [Report](EVRPTW-NRPA-GNRPA-Report.pdf): method, pseudocode, results and discussion.

## References

- Schneider, M., Stenger, A., & Goeke, D. (2014). [The Electric Vehicle-Routing Problem with Time Windows and Recharging Stations](https://doi.org/10.1287/trsc.2013.0490).
- Goeke, D. (2019). [E-VRPTW instances — Mendeley Data](https://doi.org/10.17632/h3mrm5dhxw.1).
- Cazenave, T. (2020). [Generalized Nested Rollout Policy Adaptation](https://arxiv.org/abs/2003.10024).
- Cazenave, T. (2024). [Generalized Nested Rollout Policy Adaptation with Limited Repetitions](https://arxiv.org/abs/2401.10420).
