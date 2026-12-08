[README.md](https://github.com/user-attachments/files/36012066/README.md)
# Analyzing Birthday Attacks and Collision Resistance in Cryptographic Hash Functions

**Arthur Acenas | ICS 423 — Data Security & Cryptography I | Fall 2026**

## Project overview

This research project investigates how the birthday paradox affects collision resistance in cryptographic hash functions. A collision occurs when two distinct messages produce the same hash value. Although secure hash functions are designed to make collisions difficult to find, generic birthday attacks reduce the expected search complexity to approximately the square root of the hash output space.

The project uses Python to compare MD5, SHA-1, SHA-256, SHA-512, and SHA3-256 at controlled, truncated digest lengths. The goal is to evaluate how closely experimental collision searches follow theoretical predictions and how computational performance varies across algorithms.

## Theoretical background

For an $m$-bit digest, the output space contains $2^m$ possible values. Under the idealized assumption of independent, uniformly distributed hash outputs, generic collision-search complexity is $O(2^{m/2})$. The approximate expected number of attempts until the first collision, including the collision-producing attempt, is

$$
E[T] \approx \sqrt{\frac{\pi}{2}}\,2^{m/2}.
$$

Taking the base-2 logarithm gives

$$
\log_2 E[T] \approx \frac{m}{2} + \log_2\sqrt{\frac{\pi}{2}}.
$$

The predicted regression slope is therefore 0.5. Increasing the digest length by four bits should approximately quadruple the expected search workload.

## Experimental design

| Parameter | Midterm | Final |
|---|---:|---:|
| Hash algorithms | 5 | 5 |
| Truncated digest lengths (bits) | 8, 12, 16, 20, 24 | 8, 12, 16, 20, 24, 28, 32 |
| Trials per algorithm and length | 1,000 | 1,000 |
| Experimental conditions | 25 | 35 |
| Total collision searches | 25,000 | 35,000 |

The implementation uses Python's `hashlib` library and Matplotlib. Each trial generates distinct deterministic messages in the form `{bits}bit_trial{trial_number}_message{attempt}`. The program hashes each message, retains the specified number of most significant digest bits, and stores previously observed truncated values in a set. The trial ends when a previously observed value appears again.

The final implementation records individual trial results, summary statistics, approximate 95% confidence intervals, percentage deviations from the theoretical approximate mean, linear regression results, execution time, and end-to-end collision-search throughput.

## Final results

- **35,000** completed collision searches across 35 experimental conditions.
- **543,221,147** total hash evaluations.
- **1.67%** mean absolute percentage deviation from the theoretical approximate mean across all conditions.
- **966.17 seconds** of combined measured search time (approximately 16.1 minutes).
- All five regression slopes are close to the predicted value of 0.5, with $R^2$ values above 0.99995.

### Collision-search results at 32 bits

The theoretical approximate mean at 32 bits is 82,137.20 attempts.

| Algorithm | Mean attempts | Deviation | Execution time (s) | Evaluations/s |
|---|---:|---:|---:|---:|
| MD5 | 80,662.09 | -1.80% | 128.42 | 628,106 |
| SHA-1 | 81,283.13 | -1.04% | 132.22 | 614,749 |
| SHA-256 | 80,836.58 | -1.58% | 133.40 | 605,956 |
| SHA-512 | 81,078.62 | -1.29% | 161.90 | 500,783 |
| SHA3-256 | 82,586.58 | +0.55% | 171.11 | 482,656 |

### Regression analysis

| Algorithm | Slope | R² |
|---|---:|---:|
| MD5 | 0.497691 | 0.999989 |
| SHA-1 | 0.498301 | 0.999959 |
| SHA-256 | 0.495479 | 0.999974 |
| SHA-512 | 0.500037 | 0.999968 |
| SHA3-256 | 0.498175 | 0.999986 |

These findings support the predicted exponential growth of generic collision searches. At equal truncated lengths, the algorithms exhibit similar collision-attempt counts, although their measured execution times and throughput differ.

## Visualizations

### Collision attempts across algorithms

![Experimental collision attempts compared with theory](final_results/collision_comparison_all_algorithms.png)

### Logarithmic comparison

![Base-2 logarithmic collision comparison](final_results/collision_comparison_log_scale.png)

### Percentage deviation and confidence intervals

![Percentage deviation with approximate 95 percent confidence intervals](final_results/collision_percentage_deviation.png)

### Computational performance

![Collision-search throughput](final_results/collision_throughput.png)

[View execution-time comparison](final_results/collision_execution_time.png)

## Repository structure

```text
ICS423-birthday-attack/
├── README.md
├── final_experiment.py
├── ICS423_birthday_attack/         # Original midterm code and results
└── final_results/
    ├── collision_results_all_algorithms.csv
    ├── collision_raw_trials.csv
    ├── collision_regression_results.csv
    ├── experiment_config.json
    ├── collision_comparison_all_algorithms.png
    ├── collision_comparison_log_scale.png
    ├── collision_execution_time.png
    ├── collision_percentage_deviation.png
    └── collision_throughput.png
```

## Installation and usage

Requirements: Python 3.10 or newer and Matplotlib. The remaining dependencies are included in Python's standard library.

Clone the repository and install Matplotlib:

```bash
git clone https://github.com/acenasa/ICS423-birthday-attack.git
cd ICS423-birthday-attack
python -m pip install matplotlib
```

The final experiment is available on the `final-experiment` branch before it is merged into `main`. If necessary, switch to that branch first.

Run a small test:

```bash
python final_experiment.py --bits 8 12 16 --trials 10 --output test_run
```

Reproduce the full experiment:

```bash
python final_experiment.py --bits 8 12 16 20 24 28 32 --trials 1000 --output reproduced_results
```

Use a new output directory for each run. The program refuses to overwrite an existing results directory. The full experiment performs over half a billion hash evaluations and may take considerable time depending on hardware and software configuration. Graphs, CSV files, and configuration metadata are saved automatically.

## Limitations and future work

- The experiment measures collisions in truncated digests, not full-length cryptographic hashes.
- The birthday model assumes independent, uniformly distributed outputs. Its leading-order approximation is less accurate at small digest lengths.
- Confidence intervals are approximate and interpreted under the idealized independent-output model; input sequences are deterministic.
- Execution time and throughput include message generation, hashing, truncation, and set operations. They are not isolated hash benchmarks and may vary across systems.
- Similar generic collision-search behavior does not imply equivalent real-world security. MD5 and SHA-1 have known structural collision weaknesses outside the scope of this experiment.

Future work could examine additional digest lengths, memory consumption, alternative collision-search methods, and the differences between generic birthday searches and published cryptanalytic attacks.

## Conclusion

The experimental results demonstrate the importance of digest length in generic collision resistance. Across five hash algorithms, the observed search workload closely follows the birthday model, while computational performance varies with the algorithm and implementation. The expanded final experiment provides quantitative support for this relationship through regression analysis, statistical uncertainty estimates, and reproducible trial data.

## Author

Arthur Acenas  
ICS 423 — Data Security & Cryptography I  
University of Hawaiʻi at Mānoa  
Fall 2026
