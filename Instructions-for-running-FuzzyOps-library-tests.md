# Instructions for running tests

The folder `scr/fuzzyops/tests` contains test scenarios for the library algorithms.
 After installing the library, you can run the tests using the commands below
 

## Tests for fuzzy numbers (fuzzification, defuzzification, fuzzy arithmetic)

### Module `fuzzyops/tests/test_fuzz_defuzz.py`:
 * `python -m unittest fuzzyops.tests.test_fuzz_defuzz.TestFuzzyNumber.test_fuzz` - Testing the creation of fuzzy numbers;
 * `python -m unittest fuzzyops.tests.test_fuzz_defuzz.TestFuzzyNumber.test_defuzz` - Testing of defuzzification methods;
 * `python -m unittest fuzzyops.tests.test_fuzz_defuzz.TestFuzzyNumber.test_operations` - Testing fuzzy arithmetic;
 * `python -m unittest fuzzyops.tests.test_fuzz_defuzz.TestFuzzyNumber.test_str` - Testing the string output of the fuzzy number class;
 * `python -m unittest fuzzyops.tests.test_fuzz_defuzz.TestFuzzyNumber.test_repr` - Testing the output of a fuzzy number class;
 * `python -m unittest fuzzyops.tests.test_fuzz_defuzz.TestFuzzyNumber.test_functions` - Testing the alpha slice and entropy of a fuzzy number;

### Module `fuzzyops/tests/test_speed.py`:
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cpu_minimax_add` - Test for the speed of the minmax addition operation between fuzzy numbers on a regular processor;
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cpu_prob_add` - Test for the speed of an addition operation using the probabilistic method between fuzzy numbers, on a regular processor;
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cpu_minimax_mul` - Test for the speed of the minmax multiplication operation between fuzzy numbers on a regular processor;
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cpu_prob_mul` - Test for the speed of multiplication by the probabilistic method between fuzzy numbers, on a regular processor;
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cuda_minimax_add` - Test for the speed of the minimax method of addition between fuzzy numbers on a GPU;
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cuda_prob_add` - Test for the speed of the addition operation using the probabilistic method between fuzzy numbers on a graphics processor;
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cuda_minimax_mul` - Test for the speed of the minimax method of multiplication between fuzzy numbers on a graphics processor;
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cuda_prob_mul` - Test for the speed of multiplication operations using the probabilistic method between fuzzy numbers on a graphics processor;


## Tests of algorithms on fuzzy graphs

### Module `fuzzyops/tests/test_transport.py`:
 * `python -m unittest fuzzyops.tests.test_transport.TestTransport.test_shortest_path` - Testing the shortest path search in a fuzzy graph.

### Module `fuzzyops/tests/test_factoring.py`:
 * `python -m unittest fuzzyops.tests.test_factoring.TestFactoring.test_mle_clustering` - Testing node clustering in a fuzzy graph using the MLE method.

### Module `fuzzyops/tests/test_dominating.py`:
 * `python -m unittest fuzzyops.tests.test_dominating.TestDominating.test_is_dominating` - Checking whether a given set of vertices is dominant in a fuzzy graph;
 * `python -m unittest fuzzyops.tests.test_dominating.TestDominating.test_dominating_set` - Testing the search for any dominant set in a fuzzy graph;
 * `python -m unittest fuzzyops.tests.test_dominating.TestDominating.test_fuzzy_dominating_set` - Testing the search for a dominant set in a fuzzy graph, where the connection between nodes must be stronger than a specified fuzzy number.


### Module `fuzzyops/tests/test_sasolver.py`:
 * `python -m unittest fuzzyops.tests.test_sasolver.TestSASolver.testCaseFullGraph` - Testing a complete graph (with an equal number of executors and tasks) so that each executor can be assigned to each task;
 * `python -m unittest fuzzyops.tests.test_sasolver.TestSASolver.testCaseSparseGraph` - Testing the case (the number of executors is equal to the number of works) each executor can be assigned to a task (not necessarily all tasks);
 * `python -m unittest fuzzyops.tests.test_sasolver.TestSASolver.testCaseWorkersGTTasks` - Testing where the number of workers can be greater than the number of tasks, and each worker can be assigned to any task;
 * `python -m unittest fuzzyops.tests.test_sasolver.TestSASolver.testCaseTasksGTWorkers` - Testing where the number of executors is less than the number of tasks, and each worker can be assigned to any task;
 * `python -m unittest fuzzyops.tests.test_sasolver.TestSASolver.testCaseNoAssignments` - Testing where workers are not assigned to tasks (no bipartite graph is created).


## Fuzzy Logic Tests

### Module `fuzzyops/tests/test_fuzzy_logic.py`:
 * `python -m unittest fuzzyops.tests.test_fuzzy_logic.TestFuzzyInference.test_fuzzy_inference_methods` - Fuzzy Inference Testing;
 * `python -m unittest fuzzyops.tests.test_fuzzy_logic.TestFuzzyInference.test_fuzzy_inference_defuzz` - Testing fuzzy inference using various defuzzification methods.


## Fuzzy Optimization tests

### Module  `fuzzyops/tests/test_fuzzy_optimization.py`:
 * `python -m unittest fuzzyops.tests.test_fuzzy_optimization.TestFuzzyOptimization.test_check_interactions` - Testing to verify specific interactions for specific fuzzy numbers (coefficients in functions);
 * `python -m unittest fuzzyops.tests.test_fuzzy_optimization.TestFuzzyOptimization.test_check_simple_linear_opt` - Testing linear optimization (a small task);
 * `python -m unittest fuzzyops.tests.test_fuzzy_optimization.TestFuzzyOptimization.test_check_complex_task_cpu` - Testing of multi-criteria optimization with a large number of criteria, variables, and constraints on the CPU;
 * `python -m unittest fuzzyops.tests.test_fuzzy_optimization.TestFuzzyOptimization.test_check_complex_task_gpu` - Test of multi-criteria optimization with a large number of criteria, variables, and constraints on the GPU.


## Tests of fuzzy neural network algorithms

### Module`fuzzyops/tests/test_model.py`:
 * `python -m unittest fuzzyops.tests.test_model.TestFuzzyNN.test_classification` - Testing the classification problem;
 * `python -m unittest fuzzyops.tests.test_model.TesCpuGPU.test_on_cpu` - Testing the classification model on the CPU;
 * `python -m unittest fuzzyops.tests.test_model.TesCpuGPU.test_on_gpu` - Testing the classification model on the GPU.


## Testing classical algorithms for multicriteria analysis with fuzzy variables

### Module`fuzzyops/tests/test_fuzzy_msa.py`:
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzyParetoPrecision` - Testing the Fuzzy Pareto Frontier;
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzyParetoSpeed` - Testing the Fuzzy Pareto Frontier for execution speed;
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzySumSpeedCPU` - Testing the Fuzzy Weighted Sum for speed on CPU;
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzyPairwisePrecision` - Testing of Fuzzy Pair Comparisons;
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzyPairwiseSpeed` - Testing fuzzy pair comparisons for speed;
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzyHierarchyPrecision` - Testing of the Fuzzy Analytical Hierarchy;
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzyHierarchySpeed` - Testing the Fuzzy Analytical Hierarchy for speed.


## Testing fuzzy prediction algorithms

### Module `fuzzyops/tests/test_prediction.py`:
 * `python -m unittest fuzzyops.tests.test_prediction.TestFuzzyLR.testLinearRegression` - Testing fuzzy linear regression to find model parameters;
 * `python -m unittest fuzzyops.tests.test_prediction.TestFuzzyLR.testPrediction` - Test for predicting values from a sample using fuzzy regression;


## Testing fuzzy analytical networks

### Module `fuzzyops/tests/test_fan.py`:
 * `python -m unittest fuzzyops.tests.test_fan.TestFAN.testSimpleGraph` - Testing a simple analytical graph;
 * `python -m unittest fuzzyops.tests.test_fan.TestFAN.testComplexGraph` - Testing a fuzzy analytical network with fuzzy number-based estimation;

