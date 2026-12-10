# Berlin MATSim output files

The simulation output files used in this course are available from the
[TU Berlin public MATSim repository](https://svn.vsp.tu-berlin.de/repos/public-svn/matsim/scenarios/countries/de/berlin/berlin-v7.1/calibrated-3pct/output/).
Use the calibrated 3% Berlin v7.1 run linked above.

Download the files below to work through the analyses:

- `berlin-v7.1-3pct.output_config.xml` — simulation configuration
- `berlin-v7.1-3pct.output_network.xml` — transport network
- `berlin-v7.1-3pct.output_events.xml` — events generated during the simulation
- `berlin-v7.1-3pct.output_trips.csv` — trip-level results
- `berlin-v7.1-3pct.output_legs.csv` — leg-level results
- `berlin-v7.1-3pct.output_persons.csv` — person attributes and executed scores
- `berlin-v7.1-3pct.scorestats.csv` — score statistics by iteration
- `berlin-v7.1-3pct.logfile.log` — simulation log

From the repository root, run `python3 scripts/generate_hourly_people_density.py` to
regenerate the hourly people-density map. The script processes the large events file
and writes `images/hourly-people-density.svg`.

