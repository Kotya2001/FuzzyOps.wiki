# Инструкция по запуску тестов

В папке `scr/fuzzyops/tests` располагаются тестовые сценарии работы алгоритмов библиотеки
После установки библиотеки, можно запускать тесты с помощью команд, представленных ниже
 

## Тесты для нечетких чисел (фаззификация, дефаззификация, нечеткая арифметика)

### Модуль `fuzzyops/tests/test_fuzz_defuzz.py`:
 * `python -m unittest fuzzyops.tests.test_fuzz_defuzz.TestFuzzyNumber.test_fuzz` - Тестирование создания нечетких чисел;
 * `python -m unittest fuzzyops.tests.test_fuzz_defuzz.TestFuzzyNumber.test_defuzz` - Тестирование методов дефаззификации;
 * `python -m unittest fuzzyops.tests.test_fuzz_defuzz.TestFuzzyNumber.test_operations` - Тестирование нечеткой арифметики;
 * `python -m unittest fuzzyops.tests.test_fuzz_defuzz.TestFuzzyNumber.test_str` - Тестирование строкового вывода класса нечеткого числа;
 * `python -m unittest fuzzyops.tests.test_fuzz_defuzz.TestFuzzyNumber.test_repr` - Тестирование вывода класса нечеткого числа;
 * `python -m unittest fuzzyops.tests.test_fuzz_defuzz.TestFuzzyNumber.test_functions` - Тестирование альфа среза и энтропии нечеткого числа;

### Модуль `fuzzyops/tests/test_speed.py`:
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cpu_minimax_add` - Теста на скорость операции сложения по медоту minmax между нечеткими числами, на обычном процессоре;
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cpu_prob_add` - Теста на скорость операции сложения по вероятностному методу между нечеткими числами, на обычном процессоре;
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cpu_minimax_mul` - Теста на скорость операции умножения по медоту minmax между нечеткими числами, на обычном процессоре;
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cpu_prob_mul` - Теста на скорость операции умножение по вероятностному методу между нечеткими числами, на обычном процессоре;
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cuda_minimax_add` - Теста на скорость операции сложения по minimax методу между нечеткими числами, на графическом процессоре;
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cuda_prob_add` - Теста на скорость операции сложения по вероятностному методу между нечеткими числами, на графическом процессоре;
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cuda_minimax_mul` - Теста на скорость операции умножения по minimax методу между нечеткими числами, на графическом процессоре;
 * `python -m unittest fuzzyops.tests.test_speed.TestSpeed.test_speed_cuda_prob_mul` - Теста на скорость операции умножения по вероятностному методу между нечеткими числами, на графическом процессоре;


## Тесты алгоритмов на нечетких графах

### Модуль `fuzzyops/tests/test_transport.py`:
 * `python -m unittest fuzzyops.tests.test_transport.TestTransport.test_shortest_path` - Тестирование поиска кратчайшего пути в нечетком графе.

### Модуль `fuzzyops/tests/test_factoring.py`:
 * `python -m unittest fuzzyops.tests.test_factoring.TestFactoring.test_mle_clustering` - Тестирование кластеризации узлов в нечетком графе с использованием метода MLE.

### Модуль `fuzzyops/tests/test_dominating.py`:
 * `python -m unittest fuzzyops.tests.test_dominating.TestDominating.test_is_dominating` - Проверка, является ли заданное множество вершин доминирующим в нечетком графе;
 * `python -m unittest fuzzyops.tests.test_dominating.TestDominating.test_dominating_set` - Тестирование поиска любого доминирующего множества в нечетком графе;
 * `python -m unittest fuzzyops.tests.test_dominating.TestDominating.test_fuzzy_dominating_set` - Тестирование поиска доминирующего множества в нечетком графе, где соединение между узлами должно быть сильнее заданного нечеткого числа.


### Модуль `fuzzyops/tests/test_sasolver.py`:
 * `python -m unittest fuzzyops.tests.test_sasolver.TestSASolver.testCaseFullGraph` - Тестирование полного графа (с равным числом исполнителей и задач) каждый исполнитель может быть назначени на каждую задачу;
 * `python -m unittest fuzzyops.tests.test_sasolver.TestSASolver.testCaseSparseGraph` - Тестирование случая (число исполнителей равно числу работ) каждый исполнитель может быть назначен какой-либо задаче (не обязательно всем задачам);
 * `python -m unittest fuzzyops.tests.test_sasolver.TestSASolver.testCaseWorkersGTTasks` - Тестирование, где число работников может быть больше числа задач и каждый исполнитель может быть назначен на любую задачу;
 * `python -m unittest fuzzyops.tests.test_sasolver.TestSASolver.testCaseTasksGTWorkers` - Тестирование, где число исполнителей меньше числа задач, и каждый работнико может быть назначен на любую задачу;
 * `python -m unittest fuzzyops.tests.test_sasolver.TestSASolver.testCaseNoAssignments` - Тестирование, где работники не назначаются на задачи (не создается двудольный граф).


## Тесты нечеткой логики

### Модуль `fuzzyops/tests/test_fuzzy_logic.py`:
 * `python -m unittest fuzzyops.tests.test_fuzzy_logic.TestFuzzyInference.test_fuzzy_inference_methods` - Тестирование нечеткого логического вывода;
 * `python -m unittest fuzzyops.tests.test_fuzzy_logic.TestFuzzyInference.test_fuzzy_inference_defuzz` - Тестирование нечеткого логического вывода с использованием различных методов дефаззификации.


