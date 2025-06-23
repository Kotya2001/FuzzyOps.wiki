# Instructions for working with the library

## Link to the library's source code documentation

 * https://fuzzyops.readthedocs.io/en/latest/

## Fuzzy numbers (fuzzification, defuzzification, fuzzy arithmetic)

### 1. Creating a fuzzy number

```python
from fuzzyops.fuzzy_numbers import Domain
# importing the Domain class
# Creating a domain (universal set, 'minimax' method)
d = Domain((1, 10, 1), name='d', method='minimax')
# Creating a domain (universal set, 'minimax' probabilistic method)
d2 = Domain((1, 10, 1), name="d2", method='prob')

# Creating fuzzy numbers in the d domain
d.create_number('triangular', 1, 3, 5, name='n1')
d.create_number('trapezoidal', 1, 3, 5, 7, name='n2')
d.create_number('gauss', 1, 5, name='n3')

# Displays a fuzzy number graph on the domain
d.plot()
```

### 2. Getting a fuzzy number

```python
from fuzzyops.fuzzy_numbers import Domain

# Creating a domain (universal set, 'minimax' method)
d = Domain((1, 10, 1), name='d', method='minimax')

d.create_number('trapezoidal', 1, 3, 5, 7, name='n2')

# trapezoidal number
fnum = d.get('n2') # or fnum = d.n2
# confidence degree
vals = fnum.values

# Getting the confidence degree for a specific value from the domain (torch.Tensor)
v = fnum(4)
print(v.item())
```

### 3. Operations between a crisp and a fuzzy number

```python
from fuzzyops.fuzzy_numbers import Domain

# Create a domain (universal set, 'minimax' method minimax)
d = Domain((1, 10, 1), name='d', method='minimax')

# Creating fuzzy numbers on the d domain
d.create_number('triangular', 1, 3, 5, name='n1')
d.create_number('trapezoidal', 1, 3, 5, 7, name='n2')
d.create_number('gauss', 1, 5, name='n3')


# Summation 
s = d.n2 + 5
# Summation 
r = d.n2 - 3
# Multiplication
f = d.n1 * 4

print(f)
```

### 4. Operations between fuzzy numbers

```python
from fuzzyops.fuzzy_numbers import Domain

# Creating a domain (universal set, 'minimax' method)
d = Domain((1, 10, 1), name='d', method='minimax')

# Creating fuzzy numbers on the d domain
d.create_number('triangular', 1, 3, 5, name='n1')
d.create_number('trapezoidal', 1, 3, 5, 7, name='n2')

# Summing fuzzy numbers
s = d.n2 + d.n3

# Opposing a fuzzy number
neg = d.n1.negation

# Term "maybe"
mb = d.n2.maybe

# Display the graph of the fuzzy number
s.plot()
mb.plot()
```

### 5. Defuzzification

```python
from fuzzyops.fuzzy_numbers import Domain

# Creating a domain (universal set, 'minimax' method)
d = Domain((1, 10, 1), name='d', method='minimax')

# Creating fuzzy numbers on the domain d
d.create_number('trapezoidal', 1, 3, 5, 7, name='n2')

# Defuzzification, using the right-max method
res1 = d.n2.defuzz('rmax')
# Using the center-of-gravity method
res2 = d.n2.defuzz()
# Using the left-max method
lmax = d.n2.defuzz('lmax')
# Using the center-max method
cmax = d.n2.defuzz('cmax')
```

### 6. Computing fuzzy numbers on GPU

```python
from fuzzyops.fuzzy_numbers import Domain

# Creating a domain (universal set, 'minimax' method minimax)
d = Domain((1, 10, 1), name='d', method='minimax')

# Creating fuzzy numbers on the d domain
d.create_number('triangular', 1, 3, 5, name='n1')
d.create_number('trapezoidal', 1, 3, 5, 7, name='n2')

d.to('cuda')

# Summing fuzzy numbers
s = d.n1 + d.n2

print(s)
```

## Fuzzy graphs (fuzzy factor models, fuzzy dominance relations, fuzzy transportation graphs)

### 1. Creating a fuzzy graph

```python
# importing the fuzzy graph class
from fuzzyops.graphs.fuzzgraph import FuzzyGraph

# creating a fuzzy graph of an undirected graph (edge_type = 'undirected')
# with node_number_math_type (type of calculation operations for vertices - 'min'),
# with node_number_eq_type (type of comparison operations for vertices - 'max')
# with edge_number_math_type (type of calculation operations for edges - 'mean'),
# with edge_number_eq_type (type of comparison operations for edges - 'base')
# the graph is built on triangular numbers
graph = FuzzyGraph(
 node_number_math_type='min',
 node_number_eq_type='max',
 edge_number_math_type='mean',
 edge_number_eq_type='base', )

# adding vertices
for i in range(10):
 graph.add_node()

# adding edges with an assigned fuzzy number
graph.add_edge(0, 2, [3, 1, 1])
graph.add_edge(0, 1, [2, 1, 1])
graph.add_edge(1, 3, [5, 1, 1])
graph.add_edge(1, 4, [1, 1, 1])
graph.add_edge(2, 5, [6, 1, 1])
graph.add_edge(2, 3, [4, 1, 1])
grap
```

### 2. Searching for the shortest distance between vertices

```python
# importing the fuzzy graph class
from fuzzyops.graphs.fuzzgraph import FuzzyGraph
# importing algorithms for finding the shortest path
from fuzzyops.graphs.algorithms.transport import shortest_path
# creating a fuzzy graph of an undirected graph (edge_type = 'undirected')
# with node_number_math_type (type of calculation operations for vertices - 'min'),
# with node_number_eq_type (type of comparison operations for vertices - 'max')
# with edge_number_math_type (type of calculation operations for edges - 'mean'),
# with edge_number_eq_type (type of comparison operations for edges - 'base')
# the graph is built on triangular numbers
graph = FuzzyGraph(
 node_number_math_type='min',
 node_number_eq_type='max',
 edge_number_math_type='mean',
 edge_number_eq_type='base', )

# adding vertices
for i in range(10):
 graph.add_node()

# adding edges with an odd number assigned to them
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

# getting the incidence matrix
matrix = graph.get_adjacency_matrix()

# Finding the shortest path between vertices (vertex list - path)
computedPath = shortest_path(graph, 0, 9)

print(computedPath)
```

### 3. Factor graph clustering

```python
# import the fuzzy graph class
from fuzzyops.graphs.fuzzgraph import FuzzyGraph
# import algorithms for MLE clustering
from fuzzyops.graphs.algorithms.factoring import mle_clusterization_factors
# create a fuzzy graph of an undirected graph (edge_type = 'undirected')
# with node_number_math_type (type of calculation operations for vertices - 'min'),
# with node_number_eq_type (type of comparison operations for vertices - 'max')
# with edge_number_math_type (type of calculation operations for edges - 'mean'),
# with edge_number_eq_type (type of comparison operations for edges - 'base')
# the graph is built on triangular numbers
graph = FuzzyGraph(
 node_number_math_type='min',
 node_number_eq_type='max',
 edge_number_math_type='mean',
 edge_number_eq_type='base', )

# adding vertices
for i in range(10):
 graph.add_node()

# adding edges with an odd number assigned to them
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

# List of cluster indices to which each graph node belongs.
clusters = mle_clusterization_factors(graph, 2)

print(clusters)
```


### 4. Checking the dominating set

```python
# importing the fuzzy graph class
from fuzzyops.graphs.fuzzgraph import FuzzyGraph
# importing the algorithms for checking dominance
from fuzzyops.graphs.algorithms.dominating import dominating_set, \
 fuzzy_dominating_set, is_dominating
# creating a fuzzy graph of an undirected graph (edge_type = 'undirected')
# with node_number_math_type (type of calculation operations for vertices - 'min'),
# with node_number_eq_type (type of comparison operations for vertices - 'max')
# with edge_number_math_type (type of calculation operations for edges - 'mean'),
# with edge_number_eq_type (type of comparison operations for edges - 'base')
# the graph is built on triangular numbers
graph = FuzzyGraph(
 node_number_math_type='min',
 node_number_eq_type='max',
 edge_number_math_type='mean',
 edge_number_eq_type='base', )

# adding vertices
for i in range(10):
 graph.add_node()

# adding edges with an odd number assigned to them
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
Checks whether the given set of nodes is dominant in the fuzzy graph.

A dominating set is a subset of the nodes of a graph such that
every node of the graph either belongs to this subset or is adjacent to
at least one node in this subset.
"""
dom1 = is_dominating(graph, {8, 9, 6, 0})
dom2 = is_dominating(graph, {8, 9, 6, 0, 1})

print(dom1, dom2)
```

### 5. Searching for any dominating set

```python
# importing the fuzzy graph class
from fuzzyops.graphs.fuzzgraph import FuzzyGraph
# importing algorithms for checking dominance
from fuzzyops.graphs.algorithms.dominating import dominating_set, \
 fuzzy_dominating_set, is_dominating
# creating a fuzzy graph of an undirected graph (edge_type = 'undirected')
# with node_number_math_type (type of calculation operations for vertices - 'min'),
# with node_number_eq_type (type of comparison operations for vertices - 'max')
# with edge_number_math_type (type of calculation operations for edges - 'mean'),
# with edge_number_eq_type (type of comparison operations for edges - 'base')
# the graph is built on triangular numbers
graph = FuzzyGraph(
 node_number_math_type='min',
 node_number_eq_type='max',
 edge_number_math_type='mean',
 edge_number_eq_type='base', )

# adding nodes
for i in range(10):
 graph.add_node()

# adding edges with an odd number assigned to them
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

# Finds any dominating set in the given fuzzy graph.
fd = dominating_set(graph)
res = is_dominating(graph, fd)
print(res)
```

### 6. Searching for a dominating set

```python
# importing the fuzzy graph class
from fuzzyops.graphs.fuzzgraph import FuzzyGraph
# importing algorithms for checking dominance
from fuzzyops.graphs.algorithms.dominating import dominating_set, \
 fuzzy_dominating_set, is_dominating
# creating a fuzzy graph of an undirected graph (edge_type = 'undirected')
# with node_number_math_type (type of calculation operations for vertices - 'min'),
# with node_number_eq_type (type of comparison operations for vertices - 'max')
# with edge_number_math_type (type of calculation operations for edges - 'mean'),
# with edge_number_eq_type (type of comparison operations for edges - 'base')
# the graph is built on triangular numbers
graph = FuzzyGraph(
 node_number_math_type='min',
 node_number_eq_type='max',
 edge_number_math_type='mean',
 edge_number_eq_type='base', )

# adding nodes
for i in range(10):
 graph.add_node()

# adding edges with an odd number assigned to them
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
Finds a dominating set of vertices in a given fuzzy graph,
where the connection between nodes should be stronger than the given fuzzy number.
"""
fd = fuzzy_dominating_set(graph, [3, 1, 1])
res = is_dominating(graph, fd)

print(fd, res)

```


### 7. Algorithm for solving the assignment problem on a fuzzy graph

```python
# import the fuzzy graph class
from fuzzyops.graphs.fuzzgraph import FuzzyGraph
# import the assignment problem solver
from fuzzyops.sequencing_assignment import FuzzySASolver

# create a fuzzy graph of an undirected graph (edge_type = 'undirected')
# with node_number_math_type (the type of calculation operations for vertices - 'min'),
# with node_number_eq_type (the type of comparison operations for vertices - 'max')
# with edge_number_math_type (the type of calculation operations for edges - 'mean'),
# with edge_number_eq_type (the type of comparison operations for edges - 'base')
# the graph is built on triangular numbers
graph = FuzzyGraph(
            node_number_math_type='min',
            node_number_eq_type='max',
            edge_number_math_type='mean',
            edge_number_eq_type='base',
        )

solver = FuzzySASolver()
solver.load_graph(graph)

# The number of tasks and the number of employees are the same (create lists with task names and employees)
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

# create a bipartite graph and assign a cost to an edge as a fuzzy value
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
# result - which executor to assign which task to and the final cost
print(result)
```


## Fuzzy logic (fuzzy inference by Mamdani algorithm and singleton)

### 1. Building a rule base for fuzzy inference by Mamdani algorithm

**_The algorithm allows you to build a rule base and perform fuzzy inference by Mamdani algorithm._**
**_For example, for such a rule base_**

 If the service is poor and the food is poor, then the tip is small;
 If the service is average, then the tip is average;
 If the service is excellent and the food is delicious, then the tips are generous.;

**_There are 3 rules, two fuzzy input variables (service and food quality) and a fuzzy output variable tip_**

```python

# importing classes for fuzzy inference using the Mamdani algorithm
from fuzzyops.fuzzy_logic import BaseRule, FuzzyInference
from fuzzyops.fuzzy_numbers import Domain

# Creating domains for the construction of fuzzy numbers of antecedents and consequents
service_domain = Domain((0, 10), name='service')
food_domain = Domain((0, 10), name='food')
tip_domain = Domain((0, 30), name='tip')

# Creating fuzzy terms for the antecedent "service quality"
service_domain.create_number('gauss', 2.123, 0, name='poor') # poor service
service_domain.create_number('gauss', 2.123, 5, name='good') # good service
service_domain.create_number('gauss', 2.123, 10, name='excellent') # excellent service

# Creating fuzzy terms for the antecedent "food quality"
food_domain.create_number('trapezoidal', -9, -1, 1, 9, name='bad') # bad food
food_domain.create_number('trapezoidal', 7, 9, 10, 10, name='good') # good food

# Creating fuzzy terms for the "tip size" consequent
tip_domain.create_number('triangular', 0, 5, 10, name="cheap") # small tips
tip_domain.create_number('triangular', 10, 15, 20, name="average") # medium tips
tip_domain.create_number('triangular', 20, 25, 30, name="generous") # generous tips

# creating a rule base (there is always one consequent, but there can be multiple antecedents)

"""
The rule base:
 If the service is bad and the food is bad, then the tip is small;
 If the service is average, then the tip is average;
 If the service is excellent and the food is delicious, then the tip is generous;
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
# initializing a fuzzy system
inference_system = FuzzyInference(domains={
    'service': service_domain,
    'food': food_domain,
    'tip': tip_domain,
}, rules=rules)

# input data for which you need to get the tip value
input_data = {
    'service': 3,
    'food': 10
}
# obtaining the value of the output variable (the defuzzified value for tips)
result = inference_system.compute(input_data)
print(result)
```




### 2. Building a rule base for fuzzy inference using the Singleton algorithm

**_The algorithm allows you to build a rule base and perform fuzzy inference using the Singleton algorithm.
This algorithm is used to build a rule base when the consequent value is clear (it is used for approximation tasks where there are input variables, an output variable, and the goal is to find the relationship between the output variable and the input variables)_**


```python
import numpy as np
from fuzzyops.fuzzy_numbers import Domain
from fuzzyops.fuzzy_logic import BaseRule, SingletonInference


# generating random parameters for triangular numbers
def generate_params(n, low, high):
    p = np.zeros((n, 3))
    for j in range(n):
        p[j, :] = np.random.uniform(low=low, high=high, size=(3,))
    return p


# Creating a test dataset
x = np.arange(start=0.01, stop=1, step=0.01)
# Значения целевой переменной
r = np.array([9.919, -6.175, 4.372, -3.680, 2.663, -2.227,
              1.742, -2.789, 11.851, -8.565, 0.938, -0.103])
size = r.shape[0]

# There is 1 feature and 1 target variable in the sample.
X = np.random.choice(x, size=size)
X = np.reshape(X, (size, 1))
data = np.hstack((X, np.reshape(r, (size, 1))))

low, high = np.min(data[:, 0]), np.max(data[:, 0])
# let's create random parameters for a triangular membership function
params = generate_params(size, low, high)
params.sort()

# Building a domain region for an input variable
x = Domain((np.min(data[:, 0]) - 2, np.max(data[:, 0]), 0.1), name='x')
for i in range(data.shape[0]):
    x.create_number('triangular', *params[i, :].tolist(), name=f"x_{i}")

# we build a Singleton-type rule base (the consequent value is one and it is a clear number)
rules = [
    BaseRule(antecedents=[('x', f'x_{i}')], consequent=data[:, -1][i])
    for i in range(data.shape[0])
]

inference_system = SingletonInference(domains={
    'x': x,
}, rules=rules)

# We submit the input data and get the result
input_data = {'x': 0.66}
result = inference_system.compute(input_data)
print(result)
```


## Fuzzy linear optimization (with conventional coefficients and with fuzzy coefficients)

### 1. Linear multi-objective optimization with fuzzy coefficients in the objective functions

**_This algorithm solves the problem of multi-objective linear optimization with fuzzy coefficients (parameters of the triangular LR-type membership function and unimodal) in the functions before the variables. The algorithm also calculates the interaction coefficients between the given functions (the objectives can cooperate, conflict, or be independent)_**

For example, there is this problem:

     f1(x) = A11 * x1 + B12 * x2 -> max;
     f2(x) = A21 * x1 + B22 * x2 -> max;
     f3(x) = A31 * x1 + B32 * x2 -> max;
     f4(x) = A41 * x1 + B42 * x2 -> max;
     f5(x) = A51 * x1 + B52 * x2 -> max;

     At the same time, the coefficients for x1 and x2 in each expression are fuzzy numbers of the LR type (triangular and unimodal),
     or rather, the coefficients for specifying a fuzzy number of this type
 
     It is necessary to find the values of x1, x2 (clear) and the value of the generalized function

     At the same time, there are the following restrictions:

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

# we set the fuzzy coefficients for the target functions to determine the interaction coefficients
f_num_params = np.array([
    [[4, 1, 7], [2, 0, 5]],
    [[2, 1, 3], [4, 2, 6]],
    [[3, -1, 4], [9, 5, 12]],
    [[4, 3, 8], [-1, -2, 1]],
    [[3, 1, 6], [-2, -4, 2]],
])

# we take modal values
C = f_num_params[:, :, 0]

C_f = []

# we create an array with fuzzy numbers to check them for LR-type compliance
for i in range(len(f_num_params)):
    lst = []
    for j in range(len(f_num_params[i])):
        coefs = [f_num_params[i][j].tolist()[1], f_num_params[i][j].tolist()[0], f_num_params[i][j].tolist()[2]]
        lst.append(coefs_domain.create_number('triangular', *coefs, name=f"c{i}{j}"))
    C_f.append(np.array(lst))

C_f = np.array(C_f)

# we check the correspondence of the fuzzy numbers with our coefficients, which correspond to the LR type
assert check_LR_type(C_f)

# the matrix of coefficients of constraints
A = np.array([[2, 3],
              [-1, 3],
              [2, -1]])

b = np.array([18, 9, 10])

# Find the coefficients and the table of how the functions relate to each other (Cooperate, Conflict, Independent)
alphas, interactions_list = get_interaction_matrix(f_num_params)
# Build the coefficients for the variables in the generalized objective function using the algorithm
final_coefs = calc_total_functions(alphas, C, interactions_list, n)

C_new = np.array([[final_coefs[0], final_coefs[1]]])

# Solving the optimization problem
opt = LinearOptimization(A, b, C_new, "max")
# we get optimal values
_, v = opt.solve_cpu() # _, v = opt.solve_gpu() - GPU computing
print(v)
```


### 2. Linear optimization

**_This algorithm solves linear optimization, it is necessary to set the matrix of coefficients for variables in functions, a vector of constraints, a matrix of coefficients for constraints._**


For example, there is this problem:

     f1(x) = A11 * x1 + B12 * x2 -> max;

     At the same time, the coefficients for x1 and x2 in each expression are ordinary even numbers
 
     It is necessary to find the values of x1, x2 (even) and the value of the generalized function

     At the same time, there are the following restrictions:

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


## Fuzzy Neural Networks (ANFIS Algorithm Approach)

### 1. Fuzzy Neural Networks ANFIS Algorithm (Model Training and Prediction)

**_The algorithm is designed to solve supervised learning problems (better suited for classification problems) using the ANFIS neuro-fuzzy architecture_**

```python
import pandas as pd
from fuzzyops.fuzzy_nn import Model
from sklearn.preprocessing import LabelEncoder
import torch

# Data for training the ANFIS model
classification_data = pd.read_csv("Iris.csv")
# We take only the first 2 features (you can take more)
n_features = 2
# We define the number of terms for each feature (the fuzzification layer builds this many fuzzy numbers)
n_terms = [5, 5]
# We set the number of output variables (in our case, we predict class 3, so we have 3 output variables)
n_out_vars1 = 3
# Learning rate
lr = 3e-4
# Task type
task_type1 = "classification"
# training subset size
batch_size = 2
# Type of membership function ('gauss' - Gaussian, 'bell' - generalized bell)
member_func_type = "gauss"
# Number of iterations
epochs = 100
# Flag, whether to display information during training
verbose = True
# Which device to use for training the model ('cpu', 'cuda')
device = "cpu" # "cuda" - training will be performed on the GPU

# Data
X_class, y_class = classification_data.iloc[:, 1: 1 + n_features].values, \
 classification_data.iloc[:, -1]

# Encoding the target variable, as it is represented by a string type
le = LabelEncoder()
y = le.fit_transform(y_class)

# initializing the model
model = Model(X_class, y,
              n_terms, n_out_vars1,
              lr,
              task_type1,
              batch_size,
              member_func_type,
              epochs,
              verbose,
              device=device)

# creating an instance of the class
m = model.train()
# prediction
res = m(torch.Tensor([[5.1, 3.5]]))
print(res)
print(torch.argmax(res, dim=1))
```



## Fuzzy forecasting (fuzzy linear regression)

### 1. Searching for fuzzy linear regression coefficients (a - the angular coefficient, b - the free term) and making a forecast

**_The algorithm is designed to build fuzzy linear regression with fuzzy input data (X, Y)._**

```python
"""
Regression with fuzzy data using the least squares method

Task: Estimation of the thermal conductivity of a material taking into account triangular fuzzy data

Task description:
It is necessary to estimate the dependence of the thermal conductivity λ(T) on the temperature T based on experimental
data with fuzzy errors represented by triangular membership functions

Input variables are the fuzzy variables of the measured temperature and the corresponding fuzzy variables of the measured thermal conductivity
Output variables are the coefficients of the thermal conductivity function a and b, where a is the angular coefficient, b is the constant term, and the RMSE of the solution
"""

from fuzzyops.prediction import fit_fuzzy_linear_regression, convert_fuzzy_number_for_lreg
from fuzzyops.fuzzy_numbers import Domain

# X data
temp_domain = Domain((0, 110, 0.01), name='Temperature')
# We write even numbers as triangular fuzzy numbers without tails
temp_values = [
    temp_domain.create_number('triangular', 18, 20, 22),
    temp_domain.create_number('triangular', 38, 40, 42),
    temp_domain.create_number('triangular', 58, 60, 62),
    temp_domain.create_number('triangular', 78, 80, 82),
    temp_domain.create_number('triangular', 98, 100, 102)
]

# Y data
tran_domain = Domain((1, 2, 0.01), name="Transcalency")
tran_values = [
    tran_domain.create_number('triangular', 1.2, 1.25, 1.3),
    tran_domain.create_number('triangular', 1.28, 1.35, 1.42),
    tran_domain.create_number('triangular', 1.35, 1.45, 1.55),
    tran_domain.create_number('triangular', 1.5, 1.62, 1.74),
    tran_domain.create_number('triangular', 1.65, 1.8, 1.95)
]

# regression coefficients where a is the angular coefficient, b is the constant term, and RMSE is the solution
a, b, error = fit_fuzzy_linear_regression(temp_values, tran_values)
print(a, b, error)

# The value for making a forecast
X_test = convert_fuzzy_number_for_lreg(temp_domain.create_number('triangular', 99, 103, 107))

# Making a forecast
Y_pred = (X_test * a) + b

print(Y_pred.to_fuzzy_number())
```


## Fuzzy Analytical Networks (Fuzzy Network Planning Model for Project/Task Management)

### 1. Finding the Most Feasible Project Implementation Option (Task Sequence and Alternative Selection)

**_The algorithm is designed to solve the problem of planning and managing any projects by selecting the most feasible route among multiple alternatives (specific project stages and multigraph edges)_**

```python
from fuzzyops.fuzzy_numbers import Domain
from fuzzyops.fan import Graph, calc_final_scores

# Creating a domain for building scores (degrees of feasibility of work,
# set by experts - scores can also be set using clear numbers)
# a node is a project execution stage in a fuzzy network model
score_domain = Domain((0, 1, 0.01), name='scores')

# there are two criteria for evaluating each stage (difficulty, availability of resources, so it is necessary to evaluate the final
# score)
score_domain.create_number('triangular', 0.4, 0.7, 0.9, name='complex_A')
score_domain.create_number('triangular', 0.4, 0.76, 1, name='sources_A')
A_score = calc_final_scores([score_domain.complex_A, score_domain.sources_A])

score_domain.create_number('triangular', 0.5, 0.7, 0.95, name='complex_A2')
score_domain.create_number('triangular', 0.4, 0.85, 1, name='sources_A2')
A2_score = calc_final_scores([score_domain.complex_A2, score_domain.sources_A2])

score_domain.create_number('triangular', 0.5, 0.77, 1, name='complex_B')
score_domain.create_number('triangular', 0.44, 0.89, 1, name='sources_B')
B_score = calc_final_scores([score_domain.complex_B, score_domain.sources_B])

score_domain.create_number('triangular', 0.3, 0.6, 0.91, name='complex_C')
score_domain.create_number('triangular', 0.4, 0.7, 1, name='sources_C')
C_score = calc_final_scores([score_domain.complex_C, score_domain.sources_C])

score_domain.create_number('triangular', 0.4, 0.61, 0.81, name='complex_D')
score_domain.create_number('triangular', 0.43, 0.7, 1, name='sources_D')
D_score = calc_final_scores([score_domain.complex_D, score_domain.sources_D])

score_domain.create_number('triangular', 0.5, 0.6, 0.91, name='complex_E')
score_domain.create_number('triangular', 0.5, 0.8, 1, name='sources_E')
E_score = calc_final_scores([score_domain.complex_E, score_domain.sources_E])

# we build a fuzzy analytical network (a sequence of work) and assign to each edge a degree of
# feasibility as the maximum of the degrees of feasibility of the vertices
graph = Graph()
graph.add_edge('Start', 'A', A_score)
graph.add_edge('Start', "A2", A2_score)
graph.add_edge('A', 'B', max(A_score, B_score))
graph.add_edge("A2", 'B', max(A2_score, B_score))
graph.add_edge('B', 'C', max(C_score, B_score))
graph.add_edge('C', 'D', max(C_score, D_score))
graph.add_edge('C', 'E', max(C_score, E_score))
graph.add_edge('D', 'End', D_score)
graph.add_edge('E', 'End', E_score)


# Finding the most feasible way to complete the project (the most preferred sequence of alternatives)
most_feasible_path = graph.find_most_feasible_path('Start', 'End')
if most_feasible_path:
    print(f"Most feasible path: {most_feasible_path}")
    print(f"Feasibility: {graph.calculate_path_fuzziness(most_feasible_path)}")
else:
    print("No path found.")

```




## Methods of multicriteria analysis with fuzzy variables; Pareto front, fuzzy weighted sum, fuzzy pairwise comparisons, fuzzy analytic hierarchy

### 1. Fuzzy Pareto front

**_The algorithm is used to check data for dominance by other solutions. A solution is considered to belong to the Pareto frontier only if it is not dominated by any other solution. For example, you can evaluate a set of data, suppose there are 4 product suppliers and two fuzzy selection criteria (price and quality), and you need to find the optimal set (the Pareto set).

```python
from fuzzyops.fuzzy_numbers import Domain

from fuzzyops.fuzzy_msa import fuzzy_pareto_solver

"""
The fuzzy Pareto boundary
"""

# Creating a domain for fuzzy numbers
d = Domain((0, 101), name='d', method='minimax')

# creating fuzzy numbers for criterion 1 (Price)
d.create_number('triangular', 1, 5, 11, name="x11")
d.create_number('triangular', 3, 5, 7, name='x12')
d.create_number('triangular', 0, 9, 13, name='x13')
d.create_number('triangular', 4, 5, 7, name='x14')

# creating fuzzy numbers for criterion 2 (Quality)
d.create_number('triangular', 3, 6, 13, name='x21')
d.create_number('triangular', 2, 7, 11, name='x22')
d.create_number('triangular', 5, 6, 7, name='x23')
d.create_number('triangular', 1, 4, 7, name='x24')

solutions = [
    [d.x11, d.x21],
    [d.x12, d.x22],
    [d.x13, d.x23],
    [d.x14, d.x24],
]

# Definition of the Pareto fuzzy boundary
pareto = fuzzy_pareto_solver(solutions)
print(pareto)
```



### 2. Fuzzy weighted sum

**_The algorithm is used to evaluate alternatives based on criteria with additional weights for each criterion using the weighted sum method_**

```python
from fuzzyops.fuzzy_numbers import Domain, FuzzyNumber, memberships

from fuzzyops.fuzzy_msa import fuzzy_sum_solver

"""
Fuzzy Pareto Frontier
"""

# Creating a domain for fuzzy numbers
d = Domain((0, 101), name='d', method='minimax')

# creating fuzzy numbers for criterion 1 (Price)
d.create_number('triangular', 1, 5, 11, name="x11")
d.create_number('triangular', 3, 5, 7, name='x12')
d.create_number('triangular', 0, 9, 13, name='x13')
d.create_number('triangular', 4, 5, 7, name='x14')

# creating fuzzy numbers for criterion 2 (Quality)
d.create_number('triangular', 3, 6, 13, name='x21')
d.create_number('triangular', 2, 7, 11, name='x22')
d.create_number('triangular', 5, 6, 7, name='x23')
d.create_number('triangular', 1, 4, 7, name='x24')

solutions = [
    [d.x11, d.x21],
    [d.x12, d.x22],
    [d.x13, d.x23],
    [d.x14, d.x24],
]

# Creating weights for each criterion (Price, Quality)
d.create_number('triangular', 1, 5, 11, name='weight1')
d.create_number('triangular', 3, 5, 7, name='weight2')

criteria_weights = [d.weight1, d.weight2]

# Weighted sum
weighted_sum = fuzzy_sum_solver(criteria_weights, solutions)
print("Fuzzy weighted sum:", weighted_sum)
```


### 3. Fuzzy pairwise comparisons

**_The algorithm is used to rank alternatives by priority, and the values of the criterion and alternatives are set as a pairwise comparison matrix. For example, there are three products and two criteria, and it is necessary to rank the alternatives (products) by criteria (price and quality)_**


```python
from fuzzyops.fuzzy_numbers import Domain
from fuzzyops.fuzzy_msa import fuzzy_pairwise_solver

# Создание домена для нечетких чисел
d = Domain((0, 101), name='d', method='minimax')

# Названия альтернатив и критериев
alternatives = ["Продукт 1", "Продукт 2", "Продукт 3"]
criteria = ["Стоимость", "Качество"]

# Data for the pairwise comparison matrix: for each alternative and each criterion, we construct a
# pairwise comparison matrix that compares the alternatives based on their preference for the given criterion.
d.create_number('triangular', 1, 2, 3, name='Cost11')
d.create_number('triangular', 1, 1, 3, name='Cost12')
d.create_number('triangular', 1, 2, 5, name='Cost13')

d.create_number('triangular', 1, 2, 4, name='Cost21')
d.create_number('triangular', 1, 2, 5, name='Cost22')
d.create_number('triangular', 2, 3, 3, name='Cost23')

d.create_number('triangular', 1, 2, 3, name='Cost31')
d.create_number('triangular', 2, 2, 2, name='Cost32')
d.create_number('triangular', 1, 2, 5, name='Cost33')

d.create_number('triangular', 1, 2, 5, name='Quality11')
d.create_number('triangular', 2, 3, 4, name='Quality12')
d.create_number('triangular', 1, 2, 3, name='Quality13')

d.create_number('triangular', 1, 2, 5, name='Quality21')
d.create_number('triangular', 1, 3, 4, name='Quality22')
d.create_number('triangular', 2, 2, 3, name='Quality23')

d.create_number('triangular', 1, 3, 4, name='Quality31')
d.create_number('triangular', 2, 3, 3, name='Quality32')
d.create_number('triangular', 1, 2, 4, name='Quality33')

# matrix of pairwise evaluations of all products based on 2 criteria
pairwise_matrices = [
    [
        [d.Cost11, d.Cost12, d.Cost13],
        [d.Cost21, d.Cost22, d.Cost23],
        [d.Cost31, d.Cost32, d.Cost33],
    ],
    [
        [d.Quality11, d.Quality12, d.Quality13],
        [d.Quality21, d.Quality22, d.Quality23],
        [d.Quality31, d.Quality32, d.Quality33],
    ],
]
# Pairwise comparisons
pairwise_result = fuzzy_pairwise_solver(alternatives, criteria, pairwise_matrices)
print("Fuzzy pairwise comparisons:", pairwise_result)
```

### 4. Fuzzy Analytical Hierarchy

**_The algorithm is used to build generalized estimates by the method of analytical hierarchy for each alternative on the basis of a matrix of pairwise comparisons of criteria, and also for building for each criterion a matrix of pairwise comparisons of alternatives. For example, taken two products with three criteria (quality, price, reliability) for which it is necessary to build estimates of alternatives_**

```python
from fuzzyops.fuzzy_numbers import Domain
from fuzzyops.fuzzy_msa import fuzzy_hierarchy_solver

# Creating a domain for fuzzy numbers
d = Domain((0, 101), name='d', method='minimax')

d.create_number('triangular', 1, 5, 11, name='cw11')
d.create_number('triangular', 3, 5, 7, name='cw12')
d.create_number('triangular', 0, 9, 13, name='cw13')

d.create_number('triangular', 4, 5, 7, name='cw21')
d.create_number('triangular', 3, 6, 13, name='cw22')
d.create_number('triangular', 2, 7, 11, name='cw23')

d.create_number('triangular', 5, 6, 7, name='cw31')
d.create_number('triangular', 1, 4, 7, name='cw32')
d.create_number('triangular', 2, 7, 11, name='cw33')

# Weights for each criterion
criteria_weights = [
    [d.cw11, d.cw12, d.cw13],
    [d.cw21, d.cw22, d.cw23],
    [d.cw31, d.cw32, d.cw33],
]

d.create_number('triangular', 3, 6, 13, name='cc11')
d.create_number('triangular', 3, 6, 13, name='cc12')

d.create_number('triangular', 5, 6, 7, name='cc21')
d.create_number('triangular', 2, 7, 11, name='cc22')

# Evaluation of criteria (cost criterion) for each alternative
cost_comparisons = [
    [d.cc11, d.cc12],
    [d.cc21, d.cc22],
]

d.create_number('triangular', 5, 6, 7, name='qc11')
d.create_number('triangular', 2, 7, 11, name='qc12')

d.create_number('triangular', 3, 6, 13, name='qc21')
d.create_number('triangular', 3, 6, 13, name='qc22')

# Criteria ratings (quality criterion) for each alternative
quality_comparisons = [
    [d.qc11, d.qc12],
    [d.qc21, d.qc22],
]

d.create_number('triangular', 1, 5, 11, name='rc11')
d.create_number('triangular', 3, 5, 7, name='rc12')

d.create_number('triangular', 4, 5, 7, name='rc21')
d.create_number('triangular', 3, 6, 13, name='rc22')

# Оценки критериев (критерий надежности) по каждой альтернативе
reliability_comparisons = [
    [d.rc11, d.rc12],
    [d.rc21, d.rc22],
]

alternative_comparisons = [cost_comparisons, quality_comparisons, reliability_comparisons]

# Аналитическая иерархия
hierarchy_result = fuzzy_hierarchy_solver(criteria_weights, alternative_comparisons)
print("Нечеткая аналитическая иерархия:", hierarchy_result)
```
