# Инструкция по работе с библиотекой

## Нечеткие числа (физзификация, дефаззификация, нечеткая арифтемтика)

### 1. Создание нечеткого числа

```python
from fuzzyops.fuzzy_numbers import Domain
# импорт класса Domain
# Создание домена (универсального множества, 'minimax' метод минимаксный)
d = Domain((1, 10, 1), name='d', method='minimax')
# Создание домена (универсального множества, 'minimax' метод вероятностный)
d2 = Domain((1, 10, 1), name="d2", method='prob')

# Создание нечетких чисел на домене d
d.create_number('triangular', 1, 3, 5, name='n1')
d.create_number('trapezoidal', 1, 3, 5, 7, name='n2')
d.create_number('gauss', 1, 5, name='n3')

# Отобразит график нечеткого числа на домене
d.plot()
```

### 2. Получение нечеткого числа

```python
from fuzzyops.fuzzy_numbers import Domain

# Создание домена (универсального множества, 'minimax' метод минимаксный)
d = Domain((1, 10, 1), name='d', method='minimax')

d.create_number('trapezoidal', 1, 3, 5, 7, name='n2')

# трапецеидальное число
fnum = d.get('n2') # or fnum = d.n2
# степение уверенности
vals = fnum.values

# Получение степени уверенности для конкретного значения из домена (torch.Tensor)
v = fnum(4)
print(v.item())
```

### 3. Операции между четким и нечетким числом

```python
from fuzzyops.fuzzy_numbers import Domain

# Создание домена (универсального множества, 'minimax' метод минимаксный)
d = Domain((1, 10, 1), name='d', method='minimax')

# Создание нечетких чисел на домене d
d.create_number('triangular', 1, 3, 5, name='n1')
d.create_number('trapezoidal', 1, 3, 5, 7, name='n2')
d.create_number('gauss', 1, 5, name='n3')


# Суммирование 
s = d.n2 + 5
# Суммирование 
r = d.n2 - 3
# Умножение
f = d.n1 * 4

print(f)
```

### 4. Операции между нечеткими числами

```python
from fuzzyops.fuzzy_numbers import Domain

# Создание домена (универсального множества, 'minimax' метод минимаксный)
d = Domain((1, 10, 1), name='d', method='minimax')

# Создание нечетких чисел на домене d
d.create_number('triangular', 1, 3, 5, name='n1')
d.create_number('trapezoidal', 1, 3, 5, 7, name='n2')

# Суммирование нечетких чисел
s = d.n2 + d.n3

# Противоположное нечеткое чисел
neg = d.n1.negation

# Терм "возможно"
mb = d.n2.maybe

# Отобразить гарафик нечеткого числа
s.plot()
mb.plot()
```

### 5. Дефаззификация

```python
from fuzzyops.fuzzy_numbers import Domain

# Создание домена (универсального множества, 'minimax' метод минимаксный)
d = Domain((1, 10, 1), name='d', method='minimax')

# Создание нечетких чисел на домене d
d.create_number('trapezoidal', 1, 3, 5, 7, name='n2')

# Дефаззификаци, методом правого максимума
res1 = d.n2.defuzz('rmax')
# методом центра тяжести
res2 = d.n2.defuzz()
# методом левого максимума
lmax = d.n2.defuzz('lmax')
# методом центрального максимума
cmax = d.n2.defuzz('cmax')
```

### 6. Вычисление нечетких чисел на GPU

```python
from fuzzyops.fuzzy_numbers import Domain

# Создание домена (универсального множества, 'minimax' метод минимаксный)
d = Domain((1, 10, 1), name='d', method='minimax')

# Создание нечетких чисел на домене d
d.create_number('triangular', 1, 3, 5, name='n1')
d.create_number('trapezoidal', 1, 3, 5, 7, name='n2')

d.to('cuda')

# Суммирование нечетких чисел
s = d.n1 + d.n2

print(s)
```

## Нечеткие графы (нечеткие факторные модели, отношения нечеткого доминирования, нечеткие транспортные графы)

### 1. Создание нечеткого графа

```python
# импорт класса нечеткого графа
from fuzzyops.graphs.fuzzgraph import FuzzyGraph

# создание нечеткого графа неориентированного графа (параметр edge_type = 'undirected')
# с node_number_math_type (типом операций вычисления для вершин - 'min'),
# с node_number_eq_type (типом операций сравнени для вершин - 'max')
# с edge_number_math_type (типом операций вычисления для ребер - 'mean'),
# с edge_number_eq_type (типом операций сравнени для ребер - 'base')
# граф строится на треугольных числах
graph = FuzzyGraph(
    node_number_math_type='min',
    node_number_eq_type='max',
    edge_number_math_type='mean',
    edge_number_eq_type='base', )

# добавление вершин
for i in range(10):
    graph.add_node()

# добавление ребер с назначением им нечеткого числа
graph.add_edge(0, 2, [3, 1, 1])
graph.add_edge(0, 1, [2, 1, 1])
graph.add_edge(1, 3, [5, 1, 1])
graph.add_edge(1, 4, [1, 1, 1])
graph.add_edge(2, 5, [6, 1, 1])
graph.add_edge(2, 3, [4, 1, 1])
graph.add_edge(3, 6, [3, 1, 1])
graph.add_edge(4, 7, [4, 1, 1])
graph.add_edge(5, 6, [4, 1, 1])
graph.add_edge(5, 8, [2, 1, 1])
graph.add_edge(6, 7, [5, 1, 1])
graph.add_edge(7, 9, [3, 1, 1])
graph.add_edge(8, 9, [3, 1, 1])

# получение матрицы инцедентности
matrix = graph.get_adjacency_matrix()
```

### 2. Поиск кратчайшего расстояние между вершинами

```python
# импорт класса нечеткого графа
from fuzzyops.graphs.fuzzgraph import FuzzyGraph
# импорт алгоритмов для поиска кратчайшего пути
from fuzzyops.graphs.algorithms.transport import shortest_path
# создание нечеткого графа неориентированного графа (параметр edge_type = 'undirected')
# с node_number_math_type (типом операций вычисления для вершин - 'min'),
# с node_number_eq_type (типом операций сравнени для вершин - 'max')
# с edge_number_math_type (типом операций вычисления для ребер - 'mean'),
# с edge_number_eq_type (типом операций сравнени для ребер - 'base')
# граф строится на треугольных числах
graph = FuzzyGraph(
            node_number_math_type='min',
            node_number_eq_type='max',
            edge_number_math_type='mean',
            edge_number_eq_type='base', )

# добавление вершин
for i in range(10):
    graph.add_node()

# добавление ребер с назначением им нечеткого числа
graph.add_edge(0, 2, [3, 1, 1])
graph.add_edge(0, 1, [2, 1, 1])
graph.add_edge(1, 3, [5, 1, 1])
graph.add_edge(1, 4, [1, 1, 1])
graph.add_edge(2, 5, [6, 1, 1])
graph.add_edge(2, 3, [4, 1, 1])
graph.add_edge(3, 6, [3, 1, 1])
graph.add_edge(4, 7, [4, 1, 1])
graph.add_edge(5, 6, [4, 1, 1])
graph.add_edge(5, 8, [2, 1, 1])
graph.add_edge(6, 7, [5, 1, 1])
graph.add_edge(7, 9, [3, 1, 1])
graph.add_edge(8, 9, [3, 1, 1])

# получение матрицы инцедентности
matrix = graph.get_adjacency_matrix()

# Поиск кратчайшего пути между вершинами (список вершин - путь)
computedPath = shortest_path(graph, 0, 9)

print(computedPath)
```

### 3. Кластеризация факторного графа

```python
# импорт класса нечеткого графа
from fuzzyops.graphs.fuzzgraph import FuzzyGraph
# импорт алгоритмов для MLE кластеризация
from fuzzyops.graphs.algorithms.factoring import mle_clusterization_factors
# создание нечеткого графа неориентированного графа (параметр edge_type = 'undirected')
# с node_number_math_type (типом операций вычисления для вершин - 'min'),
# с node_number_eq_type (типом операций сравнени для вершин - 'max')
# с edge_number_math_type (типом операций вычисления для ребер - 'mean'),
# с edge_number_eq_type (типом операций сравнени для ребер - 'base')
# граф строится на треугольных числах
graph = FuzzyGraph(
            node_number_math_type='min',
            node_number_eq_type='max',
            edge_number_math_type='mean',
            edge_number_eq_type='base', )

# добавление вершин
for i in range(10):
    graph.add_node()

# добавление ребер с назначением им нечеткого числа
graph.add_edge(0, 2, [3, 1, 1])
graph.add_edge(0, 1, [2, 1, 1])
graph.add_edge(1, 3, [5, 1, 1])
graph.add_edge(1, 4, [1, 1, 1])
graph.add_edge(2, 5, [6, 1, 1])
graph.add_edge(2, 3, [4, 1, 1])
graph.add_edge(3, 6, [3, 1, 1])
graph.add_edge(4, 7, [4, 1, 1])
graph.add_edge(5, 6, [4, 1, 1])
graph.add_edge(5, 8, [2, 1, 1])
graph.add_edge(6, 7, [5, 1, 1])
graph.add_edge(7, 9, [3, 1, 1])
graph.add_edge(8, 9, [3, 1, 1])

# Список индексов кластеров, к которым принадлежит каждый узел графа.
clusters = mle_clusterization_factors(graph, 2)

print(clusters)
```


### 4. Проверка доминирующего множества

```python
# импорт класса нечеткого графа
from fuzzyops.graphs.fuzzgraph import FuzzyGraph
# импорт алгоритмов для проверки на доминантность
from fuzzyops.graphs.algorithms.dominating import dominating_set, \
    fuzzy_dominating_set, is_dominating
# создание нечеткого графа неориентированного графа (параметр edge_type = 'undirected')
# с node_number_math_type (типом операций вычисления для вершин - 'min'),
# с node_number_eq_type (типом операций сравнени для вершин - 'max')
# с edge_number_math_type (типом операций вычисления для ребер - 'mean'),
# с edge_number_eq_type (типом операций сравнени для ребер - 'base')
# граф строится на треугольных числах
graph = FuzzyGraph(
            node_number_math_type='min',
            node_number_eq_type='max',
            edge_number_math_type='mean',
            edge_number_eq_type='base', )

# добавление вершин
for i in range(10):
    graph.add_node()

# добавление ребер с назначением им нечеткого числа
graph.add_edge(0, 2, [3, 1, 1])
graph.add_edge(0, 1, [2, 1, 1])
graph.add_edge(1, 3, [5, 1, 1])
graph.add_edge(1, 4, [1, 1, 1])
graph.add_edge(2, 5, [6, 1, 1])
graph.add_edge(2, 3, [4, 1, 1])
graph.add_edge(3, 6, [3, 1, 1])
graph.add_edge(4, 7, [4, 1, 1])
graph.add_edge(5, 6, [4, 1, 1])
graph.add_edge(5, 8, [2, 1, 1])
graph.add_edge(6, 7, [5, 1, 1])
graph.add_edge(7, 9, [3, 1, 1])
graph.add_edge(8, 9, [3, 1, 1])

"""
Проверяет, является ли заданное множество узлов доминирующим в нечетком графе.

Доминирующее множество - это подмножество узлов графа, такое что
каждый узел графа либо принадлежит этому подмножеству, либо смежен с
хотя бы одним узлом из этого подмножества.
"""
dom1 = is_dominating(graph, {8, 9, 6, 0})
dom2 = is_dominating(graph, {8, 9, 6, 0, 1})

print(dom1, dom2)
```

### 5. Поиск любого доминирующего множества

```python
# импорт класса нечеткого графа
from fuzzyops.graphs.fuzzgraph import FuzzyGraph
# импорт алгоритмов для проверки на доминантность
from fuzzyops.graphs.algorithms.dominating import dominating_set, \
    fuzzy_dominating_set, is_dominating
# создание нечеткого графа неориентированного графа (параметр edge_type = 'undirected')
# с node_number_math_type (типом операций вычисления для вершин - 'min'),
# с node_number_eq_type (типом операций сравнени для вершин - 'max')
# с edge_number_math_type (типом операций вычисления для ребер - 'mean'),
# с edge_number_eq_type (типом операций сравнени для ребер - 'base')
# граф строится на треугольных числах
graph = FuzzyGraph(
            node_number_math_type='min',
            node_number_eq_type='max',
            edge_number_math_type='mean',
            edge_number_eq_type='base', )

# добавление вершин
for i in range(10):
    graph.add_node()

# добавление ребер с назначением им нечеткого числа
graph.add_edge(0, 2, [3, 1, 1])
graph.add_edge(0, 1, [2, 1, 1])
graph.add_edge(1, 3, [5, 1, 1])
graph.add_edge(1, 4, [1, 1, 1])
graph.add_edge(2, 5, [6, 1, 1])
graph.add_edge(2, 3, [4, 1, 1])
graph.add_edge(3, 6, [3, 1, 1])
graph.add_edge(4, 7, [4, 1, 1])
graph.add_edge(5, 6, [4, 1, 1])
graph.add_edge(5, 8, [2, 1, 1])
graph.add_edge(6, 7, [5, 1, 1])
graph.add_edge(7, 9, [3, 1, 1])
graph.add_edge(8, 9, [3, 1, 1])

# Находит любое доминирующее множество в заданном нечетком графе.
fd = dominating_set(graph)
res = is_dominating(graph, fd)
print(res)

```

### 6. Поиск доминирующего множества

```python
# импорт класса нечеткого графа
from fuzzyops.graphs.fuzzgraph import FuzzyGraph
# импорт алгоритмов для проверки на доминантность
from fuzzyops.graphs.algorithms.dominating import dominating_set, \
    fuzzy_dominating_set, is_dominating
# создание нечеткого графа неориентированного графа (параметр edge_type = 'undirected')
# с node_number_math_type (типом операций вычисления для вершин - 'min'),
# с node_number_eq_type (типом операций сравнени для вершин - 'max')
# с edge_number_math_type (типом операций вычисления для ребер - 'mean'),
# с edge_number_eq_type (типом операций сравнени для ребер - 'base')
# граф строится на треугольных числах
graph = FuzzyGraph(
            node_number_math_type='min',
            node_number_eq_type='max',
            edge_number_math_type='mean',
            edge_number_eq_type='base', )

# добавление вершин
for i in range(10):
    graph.add_node()

# добавление ребер с назначением им нечеткого числа
graph.add_edge(0, 2, [3, 1, 1])
graph.add_edge(0, 1, [2, 1, 1])
graph.add_edge(1, 3, [5, 1, 1])
graph.add_edge(1, 4, [1, 1, 1])
graph.add_edge(2, 5, [6, 1, 1])
graph.add_edge(2, 3, [4, 1, 1])
graph.add_edge(3, 6, [3, 1, 1])
graph.add_edge(4, 7, [4, 1, 1])
graph.add_edge(5, 6, [4, 1, 1])
graph.add_edge(5, 8, [2, 1, 1])
graph.add_edge(6, 7, [5, 1, 1])
graph.add_edge(7, 9, [3, 1, 1])
graph.add_edge(8, 9, [3, 1, 1])

"""
Находит доминирующее множество верщин в заданном нечетком графе,
где соединение между узлами должно быть сильнее заданного нечеткого числа.
"""
fd = fuzzy_dominating_set(graph, [3, 1, 1])
res = is_dominating(graph, fd)

print(fd, res)

```


### 7. Алгоритм решения задачи о назначениях на нечетком графе

```python
# импорт класса нечеткого графа
from fuzzyops.graphs.fuzzgraph import FuzzyGraph
# импорт решаееля задачи о назначении
from fuzzyops.sequencing_assignment import FuzzySASolver

# создание нечеткого графа неориентированного графа (параметр edge_type = 'undirected')
# с node_number_math_type (типом операций вычисления для вершин - 'min'),
# с node_number_eq_type (типом операций сравнени для вершин - 'max')
# с edge_number_math_type (типом операций вычисления для ребер - 'mean'),
# с edge_number_eq_type (типом операций сравнени для ребер - 'base')
# граф строится на треугольных числах
graph = FuzzyGraph(
            node_number_math_type='min',
            node_number_eq_type='max',
            edge_number_math_type='mean',
            edge_number_eq_type='base',
        )

solver = FuzzySASolver()
solver.load_graph(graph)

# Число задач и число работников одинаково (создаем списки с названиями задач и исполнителей)
solver.load_tasks_workers(
    [
        'task_A',
        'task_B',
        'task_C'
    ],
    [
        'worker_X',
        'worker_Y',
        'worker_Z'
    ]
)

# создаем двудольный граф и назначаем ребру стоимость как нечеткое значение
solver.load_task_worker_pair_value('task_A', 'worker_X', [6, 1, 2])
solver.load_task_worker_pair_value('task_A', 'worker_Y', [3, 1, 1])
solver.load_task_worker_pair_value('task_A', 'worker_Z', [2, 1, 2])
solver.load_task_worker_pair_value('task_B', 'worker_X', [4, 2, 1])
solver.load_task_worker_pair_value('task_B', 'worker_Y', [5, 1, 1])
solver.load_task_worker_pair_value('task_B', 'worker_Z', [1, 1, 1])
solver.load_task_worker_pair_value('task_C', 'worker_X', [2, 1, 1])
solver.load_task_worker_pair_value('task_C', 'worker_Y', [3, 2, 1])
solver.load_task_worker_pair_value('task_C', 'worker_Z', [2, 1, 2])

result = solver.solve()
# результат - какому исполнителю какую задачу назначить и итоговая стоимость
print(result)
```


## Нечеткая метаэвристическая оптимизация (Непрерывный алгоритм муравьиных колоний)

### 1. Оптимизация параметров нечеткой системы

**_Основной задачей данного раздела являлась настройка параметров нечетких систем (параметров функции принадлежности)._**
**_Данный алгоритм метаэвиристической оптимизации подходит для аппроксимации каких-либо функций, от одной или нескольких переменных._**
**_На вход подаются параметры для задачи оптимизации, а также матрица объекты-признаки (каждый признак по сути является переменной), с данными для аппроксимации целевой переменной (также должна присутствовать в матрице объекты-признаки)._**


```python
import numpy as np
# Импорт классов непрерывного алгоритма муравьиных колоний
from fuzzyops.fuzzy_optimization import AntOptimization, FuzzyBounds

# Создание тестового набора данных
x = np.arange(start=0.01, stop=1, step=0.01)
# Значения целевой переменной
r = np.array([9.919, -6.175, 4.372, -3.680, 2.663, -2.227,
              1.742, -2.789, 11.851, -8.565, 0.938, -0.103])
size = r.shape[0]

# В выборке 1 признак и 1 целевая переменная, необходимо найти
# значения функций принадлежности теругольной форма для 12 термов (число наблюдений в выборке)
X = np.random.choice(x, size=size)
X = np.reshape(X, (size, 1))
data = np.hstack((X, np.reshape(r, (size, 1))))

array = np.arange(12)
rules = array.reshape(12, 1)

# Инициализация параметров для алгоритма
opt = AntOptimization(
    data=data,
    k=5,
    q=0.8,
    epsilon=0.005,
    n_iter=100,
    ranges=[FuzzyBounds(start=0.01, step=0.01, end=1, x="x_1")],
    r=r,
    n_terms=12,
    n_ant=55,
    mf_type="triangular",
    base_rules_ind=rules
)
# Поиск оптимальных параметров функций принадлежности
_ = opt.continuous_ant_algorithm()
print(opt.best_result)
```


## Нечеткая логика (нечеткий логический вывод по алгоритму Мамдани и синглтон)

### 1. Построение базы правил для нечеткого логического вывода по алгоритму Мамдани

**_Алгоритм позволяет построить базу правил и произвести нечеткий логический вывод по алгоритму Мамдани._**
**_Например, для такой базы правил_**

    Если сервис плохой и еда плохая, то чаевые маленькие;
    Если сервис средний, то чаевые средние;
    Если сервис отличный и еда вкусная, то чаевые щедрые;

**_Здесь 3 правила, две нечетки входные переменные (сервис и качество еды) и нечетка выходная переменная чаевые_**

```python
# импорт классов для осуществления нечеткого логического вывода по алгоритму мамани
from fuzzyops.fuzzy_logic import BaseRule, FuzzyInference
from fuzzyops.fuzzy_numbers import Domain

# Создание доменов для значений посроения нечетких чисел антецендентов и консеквента
service_domain = Domain((0, 10), name='service')
food_domain = Domain((0, 10), name='food')
tip_domain = Domain((0, 30), name='tip')

# Создание нечетких термов для антецендента "качество сервиса"
service_domain.create_number('gauss', 2.123, 0, name='poor') # плохой сервис
service_domain.create_number('gauss', 2.123, 5, name='good') # хороший сервис
service_domain.create_number('gauss', 2.123, 10, name='excellent') # отличный сервис

# Создание нечетких термов для антецендента "качество еды"
food_domain.create_number('trapezoidal', -9, -1, 1, 9, name='bad') # плохая еда
food_domain.create_number('trapezoidal', 7, 9, 10, 10, name='good') # хорошая еда

# Создание нечетких термов для консеквента "размер чаевых"
tip_domain.create_number('triangular', 0, 5, 10, name="cheap") # маленькие чаевые
tip_domain.create_number('triangular', 10, 15, 20, name="average") # сердние чаевые
tip_domain.create_number('triangular', 20, 25, 30, name="generous") # щедрые чаевые

# создание базы правил (консеквент всегда один, а антецедентов может быть несколько)
"""
База правил:
    Если сервис плохой и еда плохая, то чаевые маленькие;
    Если сервис средний, то чаевые средние;
    Если сервис отличный и еда вкусная, то чаевые щедрые;
"""
rules = [
    BaseRule(
        antecedents=[('service', 'poor'), ('food', 'bad')],
        consequent=('tip', 'cheap'),
    ),
    BaseRule(
        antecedents=[('service', 'good')],
        consequent=('tip', 'average'),
    ),
    BaseRule(
        antecedents=[('service', 'excellent'), ('food', 'good')],
        consequent=('tip', 'generous'),
    ),
]
# инициализация нечеткой системы
inference_system = FuzzyInference(domains={
    'service': service_domain,
    'food': food_domain,
    'tip': tip_domain,
}, rules=rules)

# входные данные, для которых нужно получить значение чаевых
input_data = {
    'service': 3,
    'food': 10
}
# получение значения выходное переменной (дефаззифициарованное значение для чаевых)
result = inference_system.compute(input_data)
print(result)
```




### 2. Построение базы правил для нечеткого логического вывода по алгоритму Синглтон

**_Алгоритм позволяет построить базу правил и произвести нечеткий логический вывод по алгоритму Синглтон.
Данные алгоритм применяется для построения базы правил в случае, когда значение консеквента четкое (применяется для задач аппроксимации, где есть входные переменные, есть выходная переменная и необходимо найти зависимость выходной переменной от входных)_**


```python
import numpy as np
from fuzzyops.fuzzy_numbers import Domain
from fuzzyops.fuzzy_logic import BaseRule, SingletonInference


# генерируем случаынйе параметры для треугольных чисел
def generate_params(n, low, high):
    p = np.zeros((n, 3))
    for j in range(n):
        p[j, :] = np.random.uniform(low=low, high=high, size=(3,))
    return p


# Создание тестового набора данных
x = np.arange(start=0.01, stop=1, step=0.01)
# Значения целевой переменной
r = np.array([9.919, -6.175, 4.372, -3.680, 2.663, -2.227,
              1.742, -2.789, 11.851, -8.565, 0.938, -0.103])
size = r.shape[0]

# В выборке 1 признак и 1 целевая переменная, необходимо найти
X = np.random.choice(x, size=size)
X = np.reshape(X, (size, 1))
data = np.hstack((X, np.reshape(r, (size, 1))))

low, high = np.min(data[:, 0]), np.max(data[:, 0])
# создадим случайные параметры для треугольной функции принадлежности
params = generate_params(size, low, high)
params.sort()

# Строим доменную область для входной переменной
x = Domain((np.min(data[:, 0]) - 2, np.max(data[:, 0]), 0.1), name='x')
for i in range(data.shape[0]):
    x.create_number('triangular', *params[i, :].tolist(), name=f"x_{i}")

# строим базу правил типа Синглтон (значение консеквента одно и это четкое число)
rul = [
    BaseRule(antecedents=[('x', f'x_{i}')], consequent=data[:, -1][i])
    for i in range(data.shape[0])
]

inference_system = SingletonInference(domains={
    'x': x,
}, rules=rul)

# Подаем данные на вход получаем результат
input_data = {'x': 0.66}
result = inference_system.compute(input_data)
print(result)
```


## Нечеткая линейная оптимизация (с обычными коэффициентами и с нечеткими коэффициентами)

### 1. Линейная многоцелевая оптимизация с нечеткими коэффициентами при целевых функциях

**_Данный алгоритм решает задачу многоцелевой линейно оптимизации, при нечетких коэффициентах (параметры функции принадлежности треугольного LR-вида и унимодальные) в функциях перед переменными. Также в процессе вычисления рассчитываются коэффициенты взаимодействия между заданными функциями (цели могу кооперировать, конфликтовать и быть независимыми)_**

Например, есть вот такая вот задача:

     f1(x) = A11 * x1 + B12 * x2 -> max;
     f2(x) = A21 * x1 + B22 * x2 -> max;
     f3(x) = A31 * x1 + B32 * x2 -> max;
     f4(x) = A41 * x1 + B42 * x2 -> max;
     f5(x) = A51 * x1 + B52 * x2 -> max;

     При этом коэффициенты при x1 и x2 в каждом выржении являются нечеткими числами типа LR (теругольное и унимодальное),
     точнее коэффициентами для задания нечеткого числа такого типа
    
     Необходимо найти значения x1, x2 (четкие) и значение обобщенной функции

     При этом есть вот такие вот ограничения:

     2 * x1 + 2 * x2 <= 8;
     -x1 + 3 * x2 <= 9;
     2 * x1 - x2 <= 10;
    
```python
from fuzzyops.fuzzy_optimization import LinearOptimization, calc_total_functions,\
    get_interaction_matrix, check_LR_type, calc_total_functions
from fuzzyops.fuzzy_numbers import Domain

import numpy as np

coefs_domain = Domain((-20, 50, 1), name='coefs')
n = 5

# задачем нечеткие коэффициента при целевых функицях, для определения коэффициентов взаимодейтсвия
f_num_params = np.array([
    [[4, 1, 7], [2, 0, 5]],
    [[2, 1, 3], [4, 2, 6]],
    [[3, -1, 4], [9, 5, 12]],
    [[4, 3, 8], [-1, -2, 1]],
    [[3, 1, 6], [-2, -4, 2]],
])

# берем модальные значения
C = f_num_params[:, :, 0]

C_f = []

# создаем массив с нечеткими числами для их проверки на соответствие LR-типу
for i in range(len(f_num_params)):
    lst = []
    for j in range(len(f_num_params[i])):
        coefs = [f_num_params[i][j].tolist()[1], f_num_params[i][j].tolist()[0], f_num_params[i][j].tolist()[2]]
        lst.append(coefs_domain.create_number('triangular', *coefs, name=f"c{i}{j}"))
    C_f.append(np.array(lst))

C_f = np.array(C_f)

# проверяем соответствие нечетких чисел с нашмим коэффициентами, что соответствуют LR-типу
assert check_LR_type(C_f)

# матрица коэффициентов ограничений
A = np.array([[2, 3],
              [-1, 3],
              [2, -1]])

b = np.array([18, 9, 10])

# Находим коэффициенты и таблицу как функции соотносятся друг с другом (Кооперируют, Конфликтуют, Независят)
alphas, interactions_list = get_interaction_matrix(f_num_params)
# Строим коэффициенты при переменных у обобщенной целевой функции по алгоритму
final_coefs = calc_total_functions(alphas, C, interactions_list, n)

C_new = np.array([[final_coefs[0], final_coefs[1]]])

# Рещаем задачу оптмизации
opt = LinearOptimization(A, b, C_new, "max")
# получаем оптимальные значения
_, v = opt.solve_cpu() # _, v = opt.solve_gpu() - вычисление на ГПУ
print(v)
```


### 2. Линейная оптимизация

**_Данный алгоритм решает линейной оптимизации, необходимо задать матрицу коэффициентов при переменных в функциях, вектор ограничений, матрицу коэффициентов при ограничениях._**


Например, есть вот такая вот задача:

     f1(x) = A11 * x1 + B12 * x2 -> max;

     При этом коэффициенты при x1 и x2 в каждом выржении являются обычными четкими числами
    
     Необходимо найти значения x1, x2 (четкие) и значение обобщенной функции

     При этом есть вот такие вот ограничения:

     2 * x1 + 2 * x2 <= 18;
     -x1 + 3 * x2 <= 9;
     2 * x1 - x2 <= 10;

```python
from fuzzyops.fuzzy_optimization import LinearOptimization

import numpy as np


# задачем коэффициента при целевых функицях
C = np.array([
    [4, 2],
])


# матрица коэффициентов ограничений
A = np.array([[2, 3],
              [-1, 3],
              [2, -1]])

b = np.array([18, 9, 10])

# Рещаем задачу оптмизации
opt = LinearOptimization(A, b, C, "max")
# получаем оптимальные значения
_, v = opt.solve_cpu() # _, v = opt.solve_gpu()
print(v)
```


## Нечеткие нейтронные сети (подход с алгоритмом ANFIS, подход использованием нечетких чисел вместо четких при обучении)

### 1. Нечеткие нейтронные сети алгоритм ANFIS (Обучение модели)

**_Алгоритм предназначен для решения задач обучения с учителем (классификации и регрессии, лучше подходит для задач классификации) с помощью нейро-нечеткой архитектуры ANFIS_**

Запросы по обучению модели принимаются по адресу `/api/fuzzy_nn/train`, Метод `POST`

**_Примечание: данные в запрос (.csv, .json) прикрепляются как файлы._**

Формат входных данных о конфигурации .json:

```json
{
  "features": [
    "SepalLengthCm",
    "SepalWidthCm"
  ],
  "target": [
    "Species"
  ],
  "task_type": "classification",
  "n_terms": [
    5,
    5
  ],
  "lr": 3e-4,
  "batch_size": 8,
  "member_func_type": "gauss",
  "epochs": 100,
  "use_gpu": false
}
```

где: 
 * features - список колонок с названиями признаков из данных .csv, которые надо использовать при обучении;
 * target - название колонки целевой переменной из признаков с данными .csv;
 * task_type - тип задачи обучения с учителем ("classification", "regression");
 * n_terms - список чисел о количестве термов, которые используются при обучении модели (Первый слой в модели ANFIS - фаззификация, поэтому для признаков в ключе "features" необходимо задать число термов к каждому признаку. Так, здесь используется 2 признака, значит, n_terms - должен быть список из двух элементов);
 * lr - шаг обучения (learning rate);
 * batch_size - размер подвыборки (при обучении данные делятся на подборки размера batch_size, и модель порционно обучается);
 * member_func_type - тип функции принадлежности "gauss" - гауссовская функция принадлежности, "bell" - функция обобщенного колокола;
 * epochs - число итераций обучения;
 * use_gpu - использовать ГПУ при обучении (true - использовать, false - использовать ЦПУ).

Входной файл с данными .сsv

<img width="469" alt="image" src="https://github.com/user-attachments/assets/66a0c5ba-af44-401f-9f74-5af2f01d2033" />

Формат выходного файла .json:

```json
{
 "data": "9033e099c4cd717a0613e742c32b47e817694b0b68e7fe608c9884b8e9e32d46", "message": "ok", "status": 200}
```

где: 
 * data - хэш файла с конфигурацией модели и данными (ключ в бд Redis);
 * message - сообщение;
 * status - статус, код возврата сервера. 


### 2. Нечеткие нейтронные сети алгоритм ANFIS (Получение предсказания)

Запросы по получению предсказаний модели принимаются по адресу `/api/fuzzy_nn/get`, Метод `GET`

**_Примечание: Данные передаются в теле запроса_**

Формат входных данных .json:

```json
{
  "file_hash": "9033e099c4cd717a0613e742c32b47e817694b0b68e7fe608c9884b8e9e32d46",
  "input": [
    [
      5.1,
      3.5
    ]
  ]
}
```

где: 
 * file_hash - хэш файла с конфигурацией модели и данными (ключ в бд Redis), полученный после обучения;
 * input - двумерный массив входных данных (значения конкретных признаков необходимо передавать в порядке, в котором были указаны признаки при обучении в ключе "features" - "features": ["SepalLengthCm", "SepalWidthCm"], так 5.1 относится к "SepalLengthCm", а 3.5 к  "SepalWidthCm")

Формат выходных данных .json:

```json
{
 {"data": {"class": "Iris-setosa"}, "message": "ok", "status": 200}
}
```

где: 
 * class - предсказанный класс;
 * message - сообщение;
 * status - статус, код возврата сервера. 


### 3. Нечеткие нейтронные сети (Использование нечетких числе вместо четких при обучении)

**_Алгоритм использует в качестве данных для обучения и предсказания нечеткие числа, подходит для небольших задач обучения_**

Запросы по получению предсказаний модели принимаются по адресу `/api/fuzzy_nn2/get`, Методы `GET`, `POST`

**_Примечание: Данные передаются в теле запроса_**

Формат входных данных .json:

```json
{
  "config": {
    "layerSize": [
      2,
      2,
      1
    ],
    "domainValues": [
      -100,
      100,
      1
    ],
    "method": "minimax",
    "fuzzyType": "triangular",
    "actiovationType": "linear",
    "epochs": 100
  },
  "X_Train": [
    [
      {
        "name": "Inside1",
        "params": [
          3,
          4,
          6
        ]
      },
      {
        "name": "Outside1",
        "params": [
          2,
          3,
          7
        ]
      }
    ],
    [
      {
        "name": "Inside2",
        "params": [
          2,
          3,
          5
        ]
      },
      {
        "name": "Outside2",
        "params": [
          3,
          5,
          6
        ]
      }
    ],
    [
      {
        "name": "Inside3",
        "params": [
          0,
          1,
          2
        ]
      },
      {
        "name": "Outside3",
        "params": [
          -1,
          0,
          1
        ]
      }
    ]
  ],
  "y_train": [
    [
      {
        "name": "Power1",
        "params": [
          -1,
          3,
          5
        ]
      }
    ],
    [
      {
        "name": "Power2",
        "params": [
          0,
          2,
          4
        ]
      }
    ],
    [
      {
        "name": "Power3",
        "params": [
          -1,
          0,
          3
        ]
      }
    ]
  ],
  "input_data": [
    {
      "name": "Inside",
      "params": [
        -1,
        0,
        1
      ]
    },
    {
      "name": "Outside",
      "params": [
        -1,
        2,
        3
      ]
    }
  ]
}
```

где: 
 * config - настройки для нечеткой нейтронной сети;
 * layerSize - список, длина которого соответствует количеству слоев в нечеткой сети, а элементы, количество нейронов в каждом слое;
 * domainValues - список из трех элементов для задания доменной области для нечетких чисел (первое число - левая граница, второе число - правая граница, третье - шаг);
 * method - метод для нечетких вычислений ("minimax" - минимаксный, "prob" - вероятностный);
 * fuzzyType - тип функции принадлежности, доступны следующие значения: "gauss" - гауссовское число, "trapezoidal" - трапецеидальное, "triangular" - треугольное (для всех нечетких чисел в данных тип должен быть одинаковый, поэтому задается 1 раз);
 * actiovationType - тип функции активации в слоях ("linear", "relu);
 * epochs - число эпох при обучении;
 * X_Train - двумерный массив, где по строкам задаются число объектом, по столбам признаки (в данном случае пытаемся предсказать мощность нагревателя, которое зависит от температуры внутри и снаружи);
 * name - имя признака;
 * params - параметры функции принадлежности (в зависимости "fuzzyType" параметры функций принадлежности - для **"gauss"** - первое значение стандартное отклонение, второе значение - среднее значение; для **"trapezoidal"** - 4 значение, соответствующие следующему правилу a <= b <= c <= d, **"triangular"** - 3 значение, соответствующие следующему правилу a <= b <= c);
 * y_train - двумерный массив таргетов (предсказываемая переменная, в данном случае мощность нагревателя);
 * name - имя переменной;
 * params - параметры функции принадлежности (в зависимости "fuzzyType" параметры функций принадлежности - для **"gauss"** - первое значение стандартное отклонение, второе значение - среднее значение; для **"trapezoidal"** - 4 значение, соответствующие следующему правилу a <= b <= c <= d, **"triangular"** - 3 значение, соответствующие следующему правилу a <= b <= c);
 * input_data - одномерный массив с данными для предсказания в порядке, в котором были переданы обучающие данные (сначала "Inside", затем "Outside");

Формат выходных данных .json:

```json
{
 "data": {"res": [4]}, "message": "ok", "status": 200
}
```

где: 
 * data - данные;
 * res - предсказание алгоритма (числовое значение);
 * message - сообщение;
 * status - статус, код возврата сервера. 



## Нечеткое прогнозирование (нечеткая линейная регрессия)

### 1. Поиск коэффициентов нечеткой линейной регрессии (a - угловой коэффициент, b - свободный член) и осуществление прогноза

**_Алгоритм предназначен для построения нечеткой линейной регрессии при нечетких входных данных (Х, Y)._**

Запросы по получению коэффициентов нечеткой линейной регрессии и предсказанию принимаются по адресу `/api/fpred/get`, Методы `GET`, `POST`

**_Примечание: Данные передаются в теле запроса_**

Формат выходных данных .json:

```json
{
  "X": {
    "domain": {
      "start": 0,
      "end": 110,
      "step": 0.01,
      "name": "Temperature"
    },
    "data": [
      {
        "a": 18,
        "b": 20,
        "c": 22
      },
      {
        "a": 38,
        "b": 40,
        "c": 42
      },
      {
        "a": 58,
        "b": 60,
        "c": 62
      },
      {
        "a": 78,
        "b": 80,
        "c": 82
      },
      {
        "a": 98,
        "b": 100,
        "c": 102
      }
    ]
  },
  "Y": {
    "domain": {
      "start": 1,
      "end": 2,
      "step": 0.01,
      "name": "Transcalency"
    },
    "data": [
      {
        "a": 1.2,
        "b": 1.25,
        "c": 1.3
      },
      {
        "a": 1.28,
        "b": 1.35,
        "c": 1.42
      },
      {
        "a": 1.35,
        "b": 1.45,
        "c": 1.55
      },
      {
        "a": 1.5,
        "b": 1.62,
        "c": 1.74
      },
      {
        "a": 1.65,
        "b": 1.8,
        "c": 1.95
      }
    ]
  },
  "input": {
    "a": 41,
    "b": 50,
    "c": 52
  }
}
```

где: 
 * X - список нечетких значений данных независимой переменной;
 * domain - данные о домене, на котором будут строится нечеткие треугольные числа (**"start"** - левая граница области, **"end"** - правая граница области, **"step"** - шаг, **"name"** - название независимой переменной);
 * data - данные о параметрах функции принадлежности для каждого наблюдения (В данном случае строится оценка теплопроводности в зависимости от температуры с учетом нечетких треугольных данных). **"a"** - левая граница треугольного нечеткого числа, **"b"** - середина треугольного нечеткого числа, **"c"** - правая треугольного нечеткого числа;
 * Y - список наблюдений зависимой переменной;
 * domain - данные о домене, на котором будут строится нечеткие треугольные числа (**"start"** - левая граница области, **"end"** - правая граница области, **"step"** - шаг, **"name"** - название зависимой переменной);
 * data - данные о параметрах функции принадлежности для каждого наблюдения (В данном случае строится оценка теплопроводности в зависимости от температуры с учетом нечетких треугольных данных). **"a"** - левая граница треугольного нечеткого числа, **"b"** - середина треугольного нечеткого числа, **"c"** - правая треугольного нечеткого числа;
 * input - входные данные из области независимой переменной, для которых требуется найти значение зависимой переменной (**"a"** - левая граница треугольного нечеткого числа, **"b"** - середина треугольного нечеткого числа, **"c"** - правая треугольного нечеткого числа) **(Эти данные являются необязательными, можно просто найти коэффициенты нечеткой регрессии)**.


Формат выходных данных .json:

```json
{
 "data": {"a": 0.010789935477077961, "b": 0.8083937168121338, "err": 0.40394705413186155, "prediction": 1.8870618343353271},
  "message": "ok", "status": 200
}
```

где: 
 * data - данные;
 * a - угловой коэффициент; 
 * b - свободные член;
 * err - значение ошибки rmse;
 * prediction - предсказанное значение;
 * message - сообщение;
 * status - статус, код возврата сервера.


## Нечеткие аналитические сети (нечеткая модель сетевого планирования для управления проектами/задачами)

### 1. Поиск наиболее осуществимого варианта реализации проекта (последовательность задач и выбор альтернативы)

**_Алгоритм предназначен для решения зада планирования и управления какими-либо проектами, посредством выбора наиболее осуществимого маршрута среди множества альтернатив (конкретные стадии реализации проекта, ребра мультиграфа)_**

Запросы по построению нечеткой аналитической сети и получению наиболее осуществимого варианта реализации проекта принимаются по адресу `/api/fan/get`, Методы `GET`, `POST`

**_Примечание: Данные передаются в теле запроса_**

Формат входных данных .json:

```json
[
  {
    "start": "Start",
    "end": "A",
    "score": 0.67
  },
  {
    "start": "Start",
    "end": "A2",
    "score": 0.72
  },
  {
    "start": "A",
    "end": "B",
    "score": 0.76
  },
  {
    "start": "A2",
    "end": "B",
    "score": 0.76
  },
  {
    "start": "B",
    "end": "C",
    "score": 0.65
  },
  {
    "start": "C",
    "end": "D",
    "score": 0.7
  },
  {
    "start": "C",
    "end": "E",
    "score": 0.62
  },
  {
    "start": "D",
    "end": "End",
    "score": 0.62
  },
  {
    "start": "E",
    "end": "End",
    "score": 0.7
  }
]
```

где: 
 Данные представляют из себя список ребер графа
 * start - название начальное вершины ребра;
 * end - название конечной вершины ребра; 
 * score - степень осуществимости этапа реализации проекта, число в диапазоне от 0 до 1 (Ребро  **"start"** - **"end"**).


Формат выходных данных .json:

```json
{
  "data": {"best_alternative": ["A2", "B"], "most_feasible_path": ["Start", "A2", "B", "C", "E", "End"]},
  "message": "ok",
  "status": 200
}
```

где: 
 * best_alternative - список лучших альтернатив выполнения проекта;
 * most_feasible_path - список вариантов последовательности работ - наиболее осуществимый вариант выполнения проекта;
 * message - сообщение;
 * status - статус, код возврата сервера. 




## Методы многокритериального анализа с нечеткими переменными; граница Паретто, нечеткая взвешенная сумма, нечеткие парные сравнения, нечеткая аналитическая иерархия

### 1. Нечеткая граница Парето

**_Алгоритм используется для проверки данных на доминирование другими решениями. Решение считается принадлежащим границе Парето только если оно не доминируется ни одним другим, Например можно произвести оценку среди какого-либо множества данных, предположим, имеется 4 поставщика продукции, имеются два нечетких критерия выбора (Цена и качество) - необходимо найти оптимальный набор (Множество Парето)_**

Запросы по получению границы Парeтто с нечеткими данными принимаются по адресу `/api/fuzzy_msa/get`, Методы `GET`, `POST`

**_Примечание: Данные передаются в теле запроса_**

Формат входных данных .json:


```json
{
	"task_type": "pareto",
	"msa_data": {
		"domain": {
			"start": 0,
			"stop": 101,
			"step": 1
		},
		"numType": "triangular",
		"data": [
			[
				{
					"range": [
						1,
						5,
						11
					],
					"name": "cost1"
				},
				{
					"range": [
						3,
						6,
						13
					],
					"name": "quality1"
				}
			],
			[
				{
					"range": [
						3,
						5,
						7
					],
					"name": "cost2"
				},
				{
					"range": [
						2,
						7,
						11
					],
					"name": "quality2"
				}
			],
			[
				{
					"range": [
						0,
						9,
						13
					],
					"name": "cost3"
				},
				{
					"range": [
						5,
						6,
						7
					],
					"name": "quality3"
				}
			],
			[
				{
					"range": [
						4,
						5,
						7
					],
					"name": "cost4"
				},
				{
					"range": [
						1,
						4,
						7
					],
					"name": "quality4"
				}
			]
		]
	}
}
```

где: 
 * task_type - тип задачи ("pareto" - "Нечеткая граница Паретто", "fsum" - "Нечеткая взвешенная сумма", "pairs" - нечеткеи попарные сравения, "hier" - нечеткая аналитическая иерархия);
 * msa_data - данные;
 * domain - информация о домене для создания нечетких чисел (**"start"** - левая граница, **"stop"** - правая граница, **"step"** -  шаг);
 * numType - Тип функции принадлежности для создаваемых нечетких чисел ("triangular" -  теругольный тип, "trapezoidal" - трапецеидальные тип, "gauss" -  гауссовский); 
 * data - двухмерная матрица данных (в данном примере размерность матрицы 4 х 2 - 4 альтернативы (поставщика), 2 критерия), данные в матрице задаются нечеткими числами - ключ "range" - массив трех значений (так как выбранный тип создания треугольный) в следующей последовательности (a <= b <= c), для трапецеидальный чисел (a <= b <= c <= d), для гауссовских два числа (стандартное отклонение, среднее значение), name - название нечеткого числа.


Формат выходных данных .json:

```json
{
 "data": {"result": [[5.6666669845581055, 7.3333330154418945], [7.333333492279053, 6.0]]}, 
 "message": "ok", 
 "status": 200}
```

где: 
 * result - Парето оптимальное множество;
 * message - сообщение;
 * status - статус, код возврата сервера. 



### 2. Нечеткая взвешенная сумма

**_Алгоритм используется для оценки по критериям альтернатив с дополнительными весами по каждому критерию, с помощью метода взвешенной суммы_**


Запросы по получению Нечеткой взвешенной суммы принимаются по адресу `/api/fuzzy_msa/get`, Методы `GET`, `POST`

**_Примечание: Данные передаются в теле запроса_**

Формат входных данных .json:

```json
{
	"domain": {
		"start": 0,
		"stop": 101,
		"step": 1
	},
	"numType": "triangular",
	"data": {
		"criteria_weights": [
			{
				"range": [
					1,
					5,
					11
				],
				"name": "w1"
			},
			{
				"range": [
					3,
					5,
					7
				],
				"name": "w2"
			}
		],
		"alternatives_scores": [
			[
				{
					"range": [
						1,
						5,
						11
					],
					"name": "cost1"
				},
				{
					"range": [
						3,
						6,
						13
					],
					"name": "quality1"
				}
			],
			[
				{
					"range": [
						3,
						5,
						7
					],
					"name": "cost2"
				},
				{
					"range": [
						2,
						7,
						11
					],
					"name": "quality2"
				}
			],
			[
				{
					"range": [
						0,
						9,
						13
					],
					"name": "cost3"
				},
				{
					"range": [
						5,
						6,
						7
					],
					"name": "quality3"
				}
			],
			[
				{
					"range": [
						4,
						5,
						7
					],
					"name": "cost4"
				},
				{
					"range": [
						1,
						4,
						7
					],
					"name": "quality4"
				}
			]
		]
	}
}
```

где:
 * task_type - тип задачи ("pareto" - "Нечеткая граница Паретто", "fsum" - "Нечеткая взвешенная сумма", "pairs" - нечеткеи попарные сравения, "hier" - нечеткая аналитическая иерархия);
 * msa_data - данные; 
 * domain - информация о домене для создания нечетких чисел (**"start"** - левая граница, **"stop"** - правая граница, **"step"** -  шаг);
 * numType - Тип функции принадлежности для создаваемых нечетких чисел ("triangular" -  теругольный тип, "trapezoidal" - трапецеидальные тип, "gauss" -  гауссовский); 
 * data - данные для задачи;
 * criteria_weights - массив нечетких весов для каждого критерия (2 критерия), данные задаются нечеткими числами - ключ "range" - массив трех значений (так как выбранный тип создания треугольный) в следующей последовательности (a <= b <= c), для трапецеидальный чисел (a <= b <= c <= d), для гауссовских два числа (стандартное отклонение, среднее значение), name - название нечеткого числа;
 * alternatives_scores - двухмерная матрица данных (в данном примере размерность матрицы 4 х 2 - 4 альтернативы (поставщика), 2 критерия), данные в матрице задаются нечеткими числами - ключ "range" - массив трех значений (так как выбранный тип создания треугольный) в следующей последовательность (a <= b <= c), для трапецеидальный чисел (a <= b <= c <= d), для гауссовских два числа (стандартное отклонение, среднее значение), name - название нечеткого числа.




Формат выходных данных .json:

```json
{
 "data": {"result": [5.6666669845581055,5,5.999999046325684,5]}, 
 "message": "ok", 
 "status": 200}
```

где: 
 * result - Список обобщенных оценок для каждой альтернативы.
 * message - сообщение;
 * status - статус, код возврата сервера. 



### 3. Нечеткие попарные сравнения

**_Алгоритм используется для ранжирования альтернатив по приоритетам, также задаются значения критерия, альтернатив в качестве матрицы попарных сравнений, например есть три продукта и два критерия - необходимо отранжировать альтернативы (продукты) по критериям (цена качество)_**


Запросы по расчету с помощью алгоритма нечетких пожарных сравнений принимаются по адресу `/api/fuzzy_msa/get`, Методы `GET`, `POST`

**_Примечание: Данные передаются в теле запроса_**

Формат входных данных .json:

```json
{
	"domain": {
		"start": 0,
		"stop": 101,
		"step": 1
	},
	"numType": "triangular",
	"alternatives": [
		"Produc1",
		"Product2",
		"Product3"
	],
	"criteria": [
		"Cost",
		"Quality"
	],
	"pairwise_matrices": [
		[
			[
				{
					"range": [
						1,
						2,
						3
					],
					"name": "Cost11"
				},
				{
					"range": [
						1,
						1,
						3
					],
					"name": "Cost12"
				},
				{
					"range": [
						1,
						2,
						5
					],
					"name": "Cost13"
				}
			],
			[
				{
					"range": [
						1,
						2,
						4
					],
					"name": "Cost21"
				},
				{
					"range": [
						1,
						2,
						5
					],
					"name": "Cost22"
				},
				{
					"range": [
						2,
						3,
						3
					],
					"name": "Cost23"
				}
			],
			[
				{
					"range": [
						1,
						2,
						3
					],
					"name": "Cost31"
				},
				{
					"range": [
						2,
						2,
						2
					],
					"name": "Cost32"
				},
				{
					"range": [
						1,
						2,
						5
					],
					"name": "Cost33"
				}
			]
		],
		[
			[
				{
					"range": [
						1,
						2,
						5
					],
					"name": "Quality11"
				},
				{
					"range": [
						2,
						3,
						4
					],
					"name": "Quality12"
				},
				{
					"range": [
						1,
						2,
						3
					],
					"name": "Quality13"
				}
			],
			[
				{
					"range": [
						1,
						2,
						5
					],
					"name": "Quality21"
				},
				{
					"range": [
						1,
						3,
						4
					],
					"name": "Quality22"
				},
				{
					"range": [
						2,
						3,
						3
					],
					"name": "Quality23"
				}
			],
			[
				{
					"range": [
						1,
						3,
						4
					],
					"name": "Quality31"
				},
				{
					"range": [
						2,
						3,
						3
					],
					"name": "Quality32"
				},
				{
					"range": [
						1,
						2,
						4
					],
					"name": "Quality33"
				}
			]
		]
	]
}
```

где: 
 * task_type - тип задачи ("pareto" - "Нечеткая граница Паретто", "fsum" - "Нечеткая взвешенная сумма", "pairs" - нечеткеи попарные сравения, "hier" - нечеткая аналитическая иерархия);
 * msa_data - данные;
 * domain - информация о домене для создания нечетких чисел (**"start"** - левая граница, **"stop"** - правая граница, **"step"** -  шаг);
 * numType - Тип функции принадлежности для создаваемых нечетких чисел ("triangular" -  теругольный тип, "trapezoidal" - трапецеидальные тип, "gauss" -  гауссовский); 
 * alternatives - список названий альтернатив;
 * criteria - список названий критериев;
 * pairwise_matrices - трехмерная матрица пожарных сравнений (размерность 2 х 3 х 3) - 2 число критериев, 3 число альтернатив 3 - число альтернатив (парарная матрица), данные задаются нечеткими числами - ключ "range" - массив трех значений (так как выбранный тип создания треугольный) в следующей последовательности (a <= b <= c), для трапецеидальный чисел (a <= b <= c <= d), для гауссовских два числа (стандартное отклонение, среднее значение), name - название нечеткого числа.



Формат выходных данных .json:

```json
{
 "data": {"result":[["Produc1",0.5],["Product2",0.25],["Product3",0.25]]}, 
 "message": "ok", 
 "status": 200}
```

где: 
 * result - Список отранжированных альтернатив по построенным алгоритмом оценкам.
 * message - сообщение;
 * status - статус, код возврата сервера. 


### 4. Нечеткая аналитическая иерархия

**_Алгоритм используется для построения обобщенных оценок методом аналитической иерархии для каждой альтернативы на основе матрицы попарных сравнений критериев, а также для с построением для каждого критерия матрицы попарного сравнения альтернатив. Например, взято два продукта с тремя критериями (качество, цена, надежность) для которых необходимо построить оценки альтернатив_**

Запросы по расчету с помощью алгоритма нечеткой аналитической иерархии принимаются по адресу `/api/fuzzy_msa/get`, Методы `GET`, `POST`

**_Примечание: Данные передаются в теле запроса_**

Формат входных данных .json:


Формат входного файла .json:

```json
{
	"domain": {
		"start": 0,
		"stop": 101,
		"step": 1
	},
	"numType": "triangular",
	"criteria_weights": [
		[
			{
				"range": [
					1,
					5,
					11
				],
				"name": "cw11"
			},
			{
				"range": [
					1,
					1,
					3
				],
				"name": "cw12"
			},
			{
				"range": [
					1,
					2,
					5
				],
				"name": "cw13"
			}
		],
		[
			{
				"range": [
					1,
					2,
					4
				],
				"name": "cw21"
			},
			{
				"range": [
					1,
					2,
					5
				],
				"name": "cw22"
			},
			{
				"range": [
					2,
					3,
					3
				],
				"name": "cw23"
			}
		],
		[
			{
				"range": [
					1,
					2,
					3
				],
				"name": "cw31"
			},
			{
				"range": [
					2,
					2,
					2
				],
				"name": "cw32"
			},
			{
				"range": [
					1,
					2,
					5
				],
				"name": "cw33"
			}
		]
	],
	"comparassions": [
		[
			[
				{
					"range": [
						1,
						2,
						5
					],
					"name": "cc11"
				},
				{
					"range": [
						1,
						2,
						5
					],
					"name": "cc12"
				}
			],
			[
				{
					"range": [
						1,
						2,
						5
					],
					"name": "cc21"
				},
				{
					"range": [
						1,
						2,
						5
					],
					"name": "cc22"
				}
			]
		],
		[
			[
				{
					"range": [
						5,
						6,
						7
					],
					"name": "qc11"
				},
				{
					"range": [
						2,
						7,
						11
					],
					"name": "qc12"
				}
			],
			[
				{
					"range": [
						3,
						6,
						13
					],
					"name": "qc21"
				},
				{
					"range": [
						3,
						6,
						13
					],
					"name": "qc22"
				}
			]
		],
		[
			[
				{
					"range": [
						1,
						5,
						11
					],
					"name": "rc11"
				},
				{
					"range": [
						3,
						5,
						7
					],
					"name": "rc12"
				}
			],
			[
				{
					"range": [
						4,
						5,
						7
					],
					"name": "rc21"
				},
				{
					"range": [
						3,
						6,
						13
					],
					"name": "rc22"
				}
			]
		]
	]
}
```

где: 
 * task_type - тип задачи ("pareto" - "Нечеткая граница Паретто", "fsum" - "Нечеткая взвешенная сумма", "pairs" - нечеткеи попарные сравения, "hier" - нечеткая аналитическая иерархия);
 * msa_data - данные;
 * domain - информация о домене для создания нечетких чисел (**"start"** - левая граница, **"stop"** - правая граница, **"step"** -  шаг);
 * numType - Тип функции принадлежности для создаваемых нечетких чисел ("triangular" -  теругольный тип, "trapezoidal" - трапецеидальные тип, "gauss" -  гауссовский);
 * criteria_weights - матрица попарных сравнений критериев (3 критерия), размерность - 3х3. В качестве данных выступают веса попарного сравнения каждого критерия с каждым, данные задаются нечеткими числами - ключ "range" - массив трех значений (так как выбранный тип создания треугольный) в следующей последовательности (a <= b <= c), для трапецеидальный чисел (a <= b <= c <= d), для гауссовских два числа (стандартное отклонение, среднее значение), name - название нечеткого числа;
 * comparassions - матрица попарного сравнения альтернатив по каждому критерию, размерность матрицы - 3х2х2, где 3 - число критериев, 2 - число альтернатив, данные задаются нечеткими числами - ключ "range" - массив трех значений (так как выбранный тип создания треугольный) в следующей последовательности (a <= b <= c), для трапецеидальный чисел (a <= b <= c <= d), для гауссовских два числа (стандартное отклонение, среднее значение), name - название нечеткого числа.



Формат выходных данных .json:

```json
{
 "data": {"result":[28.811939239501953,22.971296310424805]}, 
 "message": "ok", 
 "status": 200}
```

где: 
 * result - Список построенных алгоритмом оценок (ранжирование по убыванию) для каждой альтернативы.
 * message - сообщение;
 * status - статус, код возврата сервера. 
