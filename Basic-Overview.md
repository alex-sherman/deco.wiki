DECO makes it easy to parallelize programs by making use of Python decorators. Decorators are basically annotations that can be applied to functions and DECO adds two of them.

# @concurrent
The first and most important decorator is `@concurrent`. This will get applied to the functions you want to be run in parallel, in separate processes or threads.

### Basic usage
This uses processes and default parameters

```python
@concurrent
def work():
    ...
```

### Custom parameters
Any arguments passed to the `@concurrent` constructor will be passed to the constructor of the concurrency backend (usually Pool, [whose documentation is here](https://docs.python.org/2/library/multiprocessing.html#module-multiprocessing.pool))

```python
@concurrent(processes = 2)
def work():
    ...
```

### Using threads
By default `@concurrent` will use multiple processes through the Pool API. It can also uses threads through the multiprocessing.threadpool API. The same rules for passing parameters applies, and ThreadPool mimic's the constructor of Pool.

```python
@concurrent.threaded(processes = 2)
def work():
    ...
```