# Log Analyzer & Anomaly Finder

### A C++17 Project Focused on Data Structures, Algorithms, and Performance



**Developer:** Ayesha Asghar  

**Language:** C++17  

**Repository:** [GitHub - Log Analyzer & Anomaly Finder](https://github.com/ayeshaasghar-ai/log-analyzer)  

**Project Status:** Completed Weeks 1-5



---



## 1. Project Overview



Log Analyzer & Anomaly Finder is a C++17 application designed to process server log files, analyze error patterns, detect unusual activity, and answer time-range queries.



The main goal was to build a practical application while implementing important data structures from scratch rather than relying entirely on standard-library containers.



The project combines log parsing, input validation, frequency analysis, Top-K selection, sliding-window processing, incident detection, and range queries.



## 2. Problem Statement



Server log files can contain thousands or millions of records. Manually identifying frequent errors, busy periods, and unusual bursts of activity becomes difficult as the data grows.



A useful log analysis tool should:



- Process large log files efficiently.

- Identify INFO, WARN, and ERROR entries.

- Find frequently occurring error codes.

- Identify the busiest time slots.

- Detect sudden bursts of errors.

- Merge nearby alerts into larger incidents.

- Answer range-based error queries.



This project addresses these requirements through custom data structures and algorithmic techniques.



## 3. Technical Architecture



The application follows a processing pipeline:



1. **Input:** Reads a server log file.

2. **Parsing:** Processes individual lines and validates dates, times, and log levels.

3. **Analysis:** Maintains statistics using custom data structures.

4. **Detection:** Identifies error spikes and merges nearby alerts.

5. **Queries:** Answers range sum and range maximum queries.

6. **Output:** Displays statistics, frequent error codes, busiest hours, alerts, and query results.



The architecture diagram is available in the main repository README.



## 4. Data Structures and Engineering Decisions



One of the main learning objectives was understanding how different data structures solve different computational problems.



### A. Custom Hash Map



**Purpose:** Store and update error-code frequencies and other statistics.



**Implementation:** A custom hash map using chaining and rehashing.



**Why it was selected:** Frequency counting requires repeated key lookups and updates. A hash map provides average O(1) lookup and insertion.



**Learning:** Hash functions, collisions, chaining, load factor, and rehashing.



### B. Custom Min-Heap



**Purpose:** Identify the Top-K busiest time slots.



**Implementation:** A custom min-heap that maintains the most relevant candidates.



**Why it was selected:** Sorting every item is not always necessary when only the Top-K results are required.



**Learning:** Heap operations, heap properties, priority-based selection, and efficient Top-K algorithms.



### C. Custom RingDeque



**Purpose:** Maintain a sliding time window for spike detection.



**Implementation:** A ring-buffer-based deque.



**Why it was selected:** The application needs to add recent timestamps and remove expired timestamps efficiently.



**Learning:** Circular buffers, front and rear indices, capacity management, and sliding-window algorithms.



### D. Segment Tree



**Purpose:** Answer range sum and range maximum queries on per-minute error counts.



**Why it was selected:** Repeated range queries can be handled efficiently without scanning every element each time.



**Learning:** Tree construction, recursive query operations, and range aggregation.



### E. Time Utilities



**Purpose:** Convert and validate timestamps for time-based analysis.



**Learning:** Date and time validation, timestamp conversion, and chronological event processing.



## 5. Performance Evaluation



The project includes benchmarks comparing custom implementations with alternative approaches.



The following are observed measurements from the local benchmark runs. Actual timings can vary depending on hardware, compiler, and system load.



### A. Hash Map Benchmark



| Approach | Observed time |

|---|---:|

| Vector-based lookup | 5.6571 s |

| std::unordered_map | 0.0643 s |

| Custom StringIntMap | 0.0594 s |



**Observation:** The custom hash map performed competitively with `std::unordered_map` in this particular benchmark and was substantially faster than vector-based lookup.



### B. Top-K Benchmark



| Approach | Observed time |

|---|---:|

| Full sorting | 28.5969 ms |

| partial_sort | 2.9816 ms |

| std::priority_queue | 12.5636 ms |

| Custom ItemHeap | 11.4774 ms |

| Custom heap with early skipping | 0.3548 ms |



**Observation:** The early-skipping approach performed particularly well for this workload. The result demonstrates the importance of algorithm selection, not just data structure selection.



### C. Sliding Window Benchmark



Benchmark workload: 1,000,000 log lines.



**300-second window:**



| Approach | Observed time |

|---|---:|

| Naive recount | 36.3885 ms |

| std::deque | 17.4417 ms |

| Custom RingDeque | 13.0339 ms |



**3600-second window:**



| Approach | Observed time |

|---|---:|

| Naive recount | 122.134 ms |

| std::deque | 12.2366 ms |

| Custom RingDeque | 12.0962 ms |



**14400-second window:**



| Approach | Observed time |

|---|---:|

| Naive recount | 422.308 ms |

| std::deque | 12.2558 ms |

| Custom RingDeque | 12.1835 ms |



**Observation:** Both deque implementations substantially reduced processing time compared with repeatedly recounting the window. The custom RingDeque was competitive with `std::deque` in these measurements.



### D. Range Query Benchmark



The range-query benchmark compares:



- Brute-force range scanning.

- Prefix-sum queries.

- Segment Tree queries.



The benchmark verifies that the approaches return matching results for range sums and maximum values.



The implementation also includes repeated-query testing to evaluate the trade-offs between preprocessing and query performance.



## 6. Testing and Reliability



Testing was an important part of the development process.



The project includes:



- Unit tests for custom data structures.

- Input validation tests.

- Edge-case tests.

- Spike detection tests.

- Range query tests.

- Automated Python-based test execution.



**Final fresh-clone verification: 81/81 checks passed.**



The public GitHub repository was cloned into a separate directory, and the automated test suite was executed successfully. This helped verify that the project could be built and tested independently of the original development folder.



## 7. Continuous Integration



GitHub Actions was integrated to automate the build and test process.



The CI workflow:



1. Checks out the repository.

2. Installs the required C++ compiler and Python.

3. Checks tool versions.

4. Executes the automated test suite.



**CI status:** Successful.



This provides automated verification whenever changes are pushed to the main branch or submitted through a pull request.



## 8. Challenges and Learning Outcomes



During development, I worked through several important engineering challenges:



- Implementing custom data structures instead of depending entirely on standard-library containers.

- Handling hash collisions and rehashing.

- Maintaining heap properties during insertion and removal.

- Managing circular-buffer indices.

- Processing timestamps and chronological events.

- Designing efficient range queries.

- Comparing multiple approaches through benchmarks.

- Building repeatable automated tests.

- Integrating GitHub Actions for continuous integration.



The project strengthened my understanding of how algorithmic decisions affect real application performance.



## 9. Future Improvements



Possible future enhancements include:



- Support for additional log formats.

- More configurable anomaly detection.

- Improved memory usage for very large datasets.

- Additional benchmark workloads.

- More comprehensive error reporting.

- A graphical interface for visualizing log statistics.



## 10. Conclusion



Log Analyzer & Anomaly Finder demonstrates how fundamental data structures and algorithms can be applied to a practical software engineering problem.



Through five weeks of development, I implemented custom data structures, built a complete log-processing workflow, evaluated performance, created automated tests, and integrated continuous testing through GitHub Actions.



More importantly, this project helped me move beyond simply learning data structures theoretically and understand how to select, implement, test, and evaluate them in a working application.



**GitHub Repository:** https://github.com/ayeshaasghar-ai/log-analyzer





