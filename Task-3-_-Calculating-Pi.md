The goal of this task is to exercise [loops and conditionals](https://docs.python.org/3/tutorial/controlflow.html).

In this task you are expected to calculate the value of π (Pi) using a [Taylor series](https://en.wikipedia.org/wiki/Taylor_series) to the 7th digit after the decimal point (i.e. 3.1415926)

In a module called `task3`, write a function `pi(n)` that implements the following formula using `n` terms (summands):

    π = 4 - 4/3 + 4/5 - 4/7 + 4/9 - 4/11 + 4/13 ...

The more terms you add (the higher `n`), the better you approximate the value of π.
Try different `n` values to see how many are required to reach the desired precision of 7 digits after the decimal point. 

Don't worry if your program takes several seconds to complete the computation - this method is one of the least efficient algorithms for approximating the value of π.

You can find a bit more theory on this method of calculating π here: Su, Francis E., et al. "[Taylor-made Pi.](https://www.math.hmc.edu/funfacts/ffiles/30001.1-3.shtml)" *Math Fun Facts*.