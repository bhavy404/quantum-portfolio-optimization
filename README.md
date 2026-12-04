# QPortal: Hybrid QAOA–QUBO Portfolio Selection with a Simulated BB84 Login

**Capstone project, group CPG 2026-184 · Computer Science and Engineering Department, Thapar Institute of Engineering and Technology, Patiala**

QPortal is a working website that helps a person choose **exactly k stocks** from a shortlist of NSE-listed companies. It writes the choice as a QUBO, solves it with **QAOA** (on a simulator or on real **IBM Quantum** hardware), and always shows the **exact classical answer** next to it, so the comparison is fair. Sign-in uses a **simulated BB84 key exchange**, and saved results are encrypted with **AES-256-GCM**.

> **Honest scope.** We do **not** claim quantum advantage. At the sizes tested, ordinary methods matched or beat QAOA. The BB84 qubits are simulated on the server, so there is no real quantum channel to the browser. QPortal is an educational and research tool, not investment advice.

| | |
|---|---|
| **Mentors** | Dr. G. V. Eswara Rao, Dr. Raghav B. Venkataramaiyer |
| **Report / paper** | [`QPortal_Technical_Report.pdf`](QPortal_Technical_Report.pdf), journal paper and conference abstract (submitted separately) |
| **Run it** | [Quick start](#quick-start) |

## Screenshots

| Market overview | Result with fair comparison |
|---|---|
| ![Market overview](docs/img/market-overview.jpg) | ![Result and fair comparison](docs/img/result-fair-comparison.jpg) |
| **Eavesdropper detected (error above the 11% limit, key discarded)** | **Secure channel established (clean exchange)** |
| ![Eve detected](docs/img/eve-detected.jpg) | ![Secure channel](docs/img/secure-channel.jpg) |

## What it does

1. **Sign in.** A BB84-style key exchange runs while the login page opens. A visible **Eve is on the line** switch shows an eavesdropper being caught.
2. **Choose stocks.** Search the NSE list and shortlist 3 to 12 stocks.
3. **Set your comfort.** A slider from *Safety first* to *Growth first* (the risk–return weight `q`), and how many stocks to hold (`k`). Optional sector quotas.
4. **Get a basket.** QAOA proposes the basket. The result page shows it next to exact search, greedy search, simulated annealing and random search on the **same objective and budget**.
5. **Save safely.** Every result is stored encrypted, readable only by the account that made it.

Extra pages: market overview (NIFTY 50, SENSEX), fundamentals, mutual funds and a sector-mix tool.

## How it works

```mermaid
flowchart LR
  A[Yahoo Finance prices<br/>NSE stock list] --> B[Returns and covariance<br/>first 70% for learning]
  B --> C[QUBO<br/>score + penalty for exactly k]
  C --> D[QAOA p=2, 2,048 shots<br/>X or XY mixer]
  D -->|simulator or IBM hardware| E[Basket]
  C --> F[Exact, greedy, annealing, random]
  F --> E
  E --> G[Fair-comparison panel]
  H[BB84 login simulated] --> I[HKDF-SHA256 key] --> J[AES-256-GCM] --> K[(SQLite: encrypted results)]
  G --> J
```

* **Score:** `(1 − q) · risk − q · return` (lower is better) with a penalty `A · (Σx − k)²` that forces exactly `k` stocks. Together this is a QUBO, which maps to an Ising model for the circuit.
* **Mixers:** the plain **X mixer** can drift to baskets with the wrong number of stocks. The **XY mixer** (Dicke start state) only swaps stocks, so every basket stays valid, at the price of deeper circuits.
* **Login security:** 1,600 simulated qubits, a random 30% sample is compared, and the key is accepted only if the 95% Clopper–Pearson upper bound on the error is below 11%. The key then goes through HKDF-SHA256, and a one-time HMAC proves the browser holds it. Details: [`docs/LOGIN_BB84.md`](docs/LOGIN_BB84.md).

## Key results

| Finding | Result |
|---|---|
| Valid baskets, X mixer (6, 8, 10, 12 stocks) | 78%, 60%, 48%, 42% |
| Valid baskets, XY mixer | 100% at every size |
| XY mixer vs blind guessing (best basket) | 6.4 to 9.0 times likelier, with 5 to 7 times deeper circuits |
| QAOA vs ordinary methods (16 and 18 stocks) | Annealing matched QAOA's best-of-shots; greedy and annealing needed far fewer evaluations; QAOA's most frequent basket was the exact best 0% of the time |
| IBM `ibm_fez`, 2 of 8 NSE stocks | 835 of 2,048 shots (40.77%) were valid baskets; the exact best basket was measured in 26 shots (1.27%) |
| IBM `ibm_marrakesh`, 5 stocks, pick 2 | 496 of 1,024 shots (48.4%) were valid |
| Login, 5 real accounts | 38 of 38 clean logins accepted; 30 of 30 simulated eavesdroppers caught; mean error 4.7% vs 26.8% |
| False rejects (4,000-exchange scripted test) | 1.25% |

The two IBM runs are small feasibility checks, not performance claims. Full tables, setup and limits are in the report.

## Quick start

Requires **Python 3.12**.

```bash
git clone https://github.com/bhavy404/quantum-portfolio-optimization.git
cd quantum-portfolio-optimization
python3 -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r portal/requirements.txt
uvicorn portal.main:app --port 8000
```

Open <http://127.0.0.1:8000>, create an account, then log in on the same screen. The first start downloads about three years of daily prices, so give it a moment.

**macOS shortcut:** `./RUN_QPORTAL_MAC.command` creates a clean environment and starts the app (see [`MAC_SETUP_README.txt`](MAC_SETUP_README.txt)).

### Live BB84 login and IBM hardware (optional)

```bash
cp .env.template .env      # then edit .env, never commit it
```

| Variable | Purpose |
|---|---|
| `QPORTAL_LOGIN_MODE=live` | Browser/server BB84 login with the Eve switch (default is `classic`) |
| `IBM_QUANTUM_TOKEN`, `IBM_QUANTUM_INSTANCE`, `IBM_BACKEND_NAME` | Enable the **IBM quantum processor** engine |
| `IBM_WAIT_SECONDS` | Queue wait limit before falling back to the simulator |

IBM hardware is used **only** when you choose that engine, and live login never uses it. Step-by-step setup: [`docs/IBM_SETUP.md`](docs/IBM_SETUP.md). Without IBM credentials everything runs on the built-in simulator. Do not use LTIM.NS in demos (its price feed no longer works).

Run one server worker only, because login sessions are kept in server memory.

## Tests and benchmarks

```bash
python -m unittest discover -s tests -v        # 45 tests: BB84 login, hardening, sign-up, fair comparison, sector tools
python -m benchmarks.qaoa_mixer_benchmark      # X vs XY mixer, seeded instances
python -m benchmarks.compare_methods_benchmark out.json   # QAOA vs ordinary methods (about 4 minutes)
python check_ibm.py                            # one-off IBM connection check
```

The unit tests never submit IBM hardware jobs. Saved benchmark output: [`benchmarks/compare_methods_results.txt`](benchmarks/compare_methods_results.txt).

## Repository layout

```
portal/            The web app (FastAPI back end + static front end)
  main.py            routes and static site
  solver.py          QUBO, QAOA (X and XY mixers), exact check
  combo.py           exact, greedy, annealing and random baselines
  sector.py          sector-wise quantum pick
  qkd_live.py        live BB84 login exchange
  keybank.py         key bank and AES-256-GCM result encryption
  loginkey.py        login key and HMAC proof
  ibm.py, jobs.py    IBM Quantum jobs and the recommendation job
  prices.py, universe.py, analytics.py   data and statistics
  static/            index.html, app.js, bb84_live.js, style.css
benchmarks/        Seeded mixer and method-comparison experiments
quantum/           Standalone QAOA scripts for IBM hardware
tests/             Automated tests
docs/              IBM setup guide and login BB84 guide
scripts/           Test-account loader
```

More detail: [`portal/README.md`](portal/README.md) and [`PROJECT_TECHNICAL_GUIDE.md`](PROJECT_TECHNICAL_GUIDE.md).

## Technology

Python 3.12 · FastAPI · uvicorn · SQLite · Qiskit, Qiskit Aer, qiskit-ibm-runtime, qiskit-optimization · SciPy (COBYLA) · NumPy, pandas, yfinance · `cryptography` · JavaScript, Chart.js, Web Crypto API · IBM Quantum (`ibm_fez`, `ibm_marrakesh`).

## Limits

* Sizes are small: up to 18 stocks in experiments and 12 in the portal, because simulator cost doubles with each qubit.
* Hardware evidence is two small runs, and the raw counts of the five-stock run are not available.
* BB84 qubits are simulated on the server. The highest clean error bound we saw was 10.6% against an 11% limit, so the margin is small.
* Prices come from Yahoo Finance through an unofficial interface and may be delayed.
* Past returns do not predict future returns. This is **not investment advice**.

## Team

| Member | Roll No. | Role |
|---|---|---|
| Aditya Sinha | 102483008 | Quantum algorithms lead: QAOA circuits, X and XY mixers, Dicke-state preparation, COBYLA tuning |
| Arsh Sharma | 102483015 | Classical baselines and experiments: exact, greedy, annealing and random search, the 80 seeded simulations, results tables |
| Bhavya Raj Singh | 102497003 | Finance and data lead: NSE price loading, returns and covariance, QUBO and Ising formulation, sector rules |
| Priyanshu Parashar | 102497011 | Security, backend and IBM hardware lead: IBM runs, BB84 login, HKDF, AES-256-GCM storage, auth and database |
| Rajat Kalia | 102483050 | Web interface, testing and report lead: portal front end, test cases, final report |

Mentors: Dr. G. V. Eswara Rao and Dr. Raghav B. Venkataramaiyer.

## References

1. H. Markowitz, "Portfolio selection," *The Journal of Finance*, 1952.
2. E. Farhi, J. Goldstone and S. Gutmann, "A quantum approximate optimization algorithm," arXiv:1411.4028, 2014.
3. S. Hadfield et al., "From the quantum approximate optimization algorithm to a quantum alternating operator ansatz," *Algorithms*, 2019.
4. C. H. Bennett and G. Brassard, "Quantum cryptography: public key distribution and coin tossing," 1984.
5. M. Dworkin, "Recommendation for block cipher modes of operation: Galois/Counter Mode," NIST SP 800-38D, 2007.
