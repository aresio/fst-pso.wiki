This page collects a list of possible pitfalls in the use of FST-PSO. If you cannot find your issue in this list, please write an e-mail to: [nobile@disco.unimib.it](mailto:nobile@disco.unimib.it).

* **My code crashes by saying "ImportError: No module names fcl.Reader"**
<br/>**Solution**: install the [ANTL3 python runtime](https://github.com/antlr/antlr3/tree/master/runtime/Python).
<br/>**Explanation**: this problem is due to missing ANTLR3 python runtime. FST-PSO relies on pyfuzzy for the memberships evaluation. pyfuzzy, in turn, exploits ANTLR3 to parse the FCL files.

* **My code crashes by saying "ERROR: the specified function does not seem to implement a correct fitness function"**
<br/>**Solution**: check the correctness of the fitness function passed to the `set_fitness()` method. 
<br/>**Explanation**: the fitness function must accept a vector of real values as input argument, and return a single real value as output. If you are sure that your fitness function is correct, please check that it has no bugs. You can also disable the correctness check by passing the optional argument `skip_test=True` to `set_fitness()`.

