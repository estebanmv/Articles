## Articles on NP-Complete problems in Quantum Computing
I have developed two manuscripts about searching protocols in quantum computing that I have not been able to post elsewhere. I thus post
them here so that there is evidence of the time they where written. I feel that in the middle of an avalanche of AI-generated mathematical
results, some evidence of these writings must be there in the internet. I feel both documents could form one, in fact, the introduction has
repeated segments. An independent introduction will be produced in due time. 
Neither of these results used any asistance of AI nor human.

### First document
The first document `SrchBound.pdf` was produced in 2024 but was stored
because it could not be posted anywhere. It basically states the fact that given a 
target state, a quantum channel that has that state as a fixed point can be 
produced by separating the channel in a fixed point element plus a completeness 
rest labeled 'B'. The article proves that if the 'B' is close enough to the target 
state, the channel arrives through iterations to the fixed point (within some error) 
in time logarithmic with respect to the dimension of the Hilbert space. This result 
hints to the possibility of constructing channels that converge to a desired fixed point 
in a fast manner. As the result is the fixed point by construction it does not have 
the soufflé problem of Grover's search algorithm.

### Second document
Inspired by the previous result, the second document `SATAlg.pdf` (which was produced
in july of this year) presents an 
algorithm to solve k-SAT problems with a quantum channel. It takes a previous 
algorithm and modifies it so that it solves a k-SAT problem. The process consists 
of building a channel that has the ground state of a Hamiltonian as its fixed point. 
This can be achieved only with knowledge of the conditions of the SAT problem at hand. 
We also assume that a variational algorithm can provide an approximation of the 
ground state in polynomial time. One can calculate the convergence rate of this 
channel through several iterations. It is proved that the convergence rate is 
exponentially fast with respect to the number of applications of the channel. 
The number of iterations yields a logarithmic dependence with the Hilbert space 
dimension of the input to achieve a desirable error rate.
