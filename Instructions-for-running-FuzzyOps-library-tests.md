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


## Тесты нечеткой оптимизации

### Module  `fuzzyops/tests/test_fuzzy_optimization.py`:
 * `python -m unittest fuzzyops.tests.test_fuzzy_optimization.TestFuzzyOptimization.test_check_interactions` - Тестирование на проверку конкретного взаимодействия для конкретных нечетких чисел (коэффициентах при функиях);
 * `python -m unittest fuzzyops.tests.test_fuzzy_optimization.TestFuzzyOptimization.test_check_simple_linear_opt` - Тестирование линейной оптимизации (небольшая задача);
 * `python -m unittest fuzzyops.tests.test_fuzzy_optimization.TestFuzzyOptimization.test_check_complex_task_cpu` - Тестирование многокритериальной оптимизации при большом числе критериев, переменных и ограничений на ЦПУ;
 * `python -m unittest fuzzyops.tests.test_fuzzy_optimization.TestFuzzyOptimization.test_check_complex_task_gpu` - Тест многокритериальной оптимизации при большом числе критериев, переменных и ограничений на ГПУ.


## Тесты алгоритмов нечетких нейтронных сетей

### Module`fuzzyops/tests/test_model.py`:
 * `python -m unittest fuzzyops.tests.test_model.TestFuzzyNN.test_classification` - Тестирование задачи классификации;
 * `python -m unittest fuzzyops.tests.test_model.TesCpuGPU.test_on_cpu` - Тестирование модели классификации на CPU;
 * `python -m unittest fuzzyops.tests.test_model.TesCpuGPU.test_on_gpu` - Тестирование модели классификации на GPU.


## Тестирование классических алгоритмов многокритериального анализа с нечеткими переменными

### Module`fuzzyops/tests/test_fuzzy_msa.py`:
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzyParetoPrecision` - Тестирование Нечеткой границы Паретто;
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzyParetoSpeed` - Тестирование Нечеткой границы Паретто на скорость выполнения;
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzySumSpeedCPU` - Тестирование Нечеткой взвешенной суммы на скорость на CPU;
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzySumSpeedGPU` - Тестирование Нечеткой взвешенной суммы на скорость на GPU;
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzyPairwisePrecision` - Тестирование Нечетких парных сравнений;
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzyPairwiseSpeed` - Тестирование Нечетких парных сравнений на скорость;
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzyHierarchyPrecision` - Тестирование Нечеткой аналитической иерархии;
 * `python -m unittest fuzzyops.tests.test_fuzzy_msa.TestFuzzyMSA.testFuzzyHierarchySpeed` - Тестирование Нечеткой аналитической иерархии на скорость.


## Тестирование алгоритмов нечеткого прогнозирования

### Module `fuzzyops/tests/test_prediction.py`:
 * `python -m unittest fuzzyops.tests.test_prediction.TestFuzzyLR.testLinearRegression` - Тестирование нечеткой линейно регрессии на поиск параметров модели;
 * `python -m unittest fuzzyops.tests.test_prediction.TestFuzzyLR.testPrediction` - Тест на прогнозирование значения из выборки нечеткой регрессией;


## Тестирование нечетких аналитических сетей

### Module `fuzzyops/tests/test_fan.py`:
 * `python -m unittest fuzzyops.tests.test_fan.TestFAN.testSimpleGraph` - Тестирование простого аналитического графа;
 * `python -m unittest fuzzyops.tests.test_fan.TestFAN.testComplexGraph` - Тестирование нечеткой аналитической сети с расчетом оценок на основе нечетких чисел;

