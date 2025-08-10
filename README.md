# TRIM-RPL — Trust + Residual-energy + Link (Contiki-NG/COOJA)

This repository provides a reproducible research codebase for a paper-grade study on energy-security co-optimization in RPL-based WSNs. It instantiates:
- Application-layer dual-prediction / Send-on-Delta (SoD) traffic shaping using Intel Lab dataset
- A new RPL Objective Function (TRIM-OF) combining trust, residual energy and link quality
- Energest-driven energy estimation and lifetime metrics (FND/HND/NDL)
- Attack scenarios (rank/blackhole/selective-forward) for robustness evaluation

See `datasets/README.md` and `gpt5_wsn.md` in your upstream folder for background. Follow the quickstart below.

## Quickstart

```bash
# fetch upstream (place outside or as submodules)
git clone https://github.com/contiki-ng/contiki-ng.git
( cd contiki-ng && git submodule update --init --recursive || true )

git clone https://github.com/contiki-ng/cooja.git
( cd cooja && ./gradlew build )

# datasets
mkdir -p datasets/intel-lab
# Put original CSV from MIT or OpenDataLab into datasets/intel-lab

# generate per-node time-series headers (optional, to embed real traces)
python3 scripts/series_to_header.py --csv datasets/intel-lab/merged.csv --field temperature --outdir apps/rpl-udp-sod/generated

# generate a Cooja topology from Intel coordinates
python3 scripts/gen_cooja_topology.py --intel datasets/intel-lab --out cooja-sims/ours-trim-rpl.csc

# build and run simulations from Cooja GUI using the .csc files
make -C apps/rpl-udp-sod TARGET=cooja CFLAGS+=-DHAVE_INTEL_SERIES
```

## Layout

```
wsn-trim-rpl/
├── datasets/
│   └── intel-lab/
├── contiki-ng/
├── cooja/
├── apps/
│   ├── rpl-udp-sod/
│   └── trim-of/
├── scripts/
│   ├── gen_cooja_topology.py
│   ├── analyze_energest.py
│   ├── attack_scenarios.sh
│   └── grid_search.sh
├── cooja-sims/
│   ├── baseline-mrhof.csc
│   ├── baseline-trust.csc
│   ├── ours-trim-rpl.csc
│   └── attacks/
└── README.md
```

## Repro checklist
- Enable Energest in the application: add `MODULES += os/services/simple-energest`
- Use Intel Lab time-series to drive SoD; configure `alpha`, `k`, `W`
- Compare MRHOF, Trust baseline, and TRIM-OF; run attacks; export CSV metrics
- Parse logs and compute metrics:
  ```bash
  python3 scripts/parse_cooja_log.py result.log events.csv
  python3 scripts/calc_metrics.py events.csv metrics.txt
  ```

## License
This repository contains only glue code and scripts; follow upstream licenses for Contiki-NG/Cooja.
# wsn-trim-rpl
