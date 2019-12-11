This class represents a complex function of type y=g(f1(x), f2(x)), where both f1, f2 are functions (or complex functions), 
 y and x are real numbers and g is an operation: plus, mul, div, max, min, comp (f1(f2(x))).

In addition, there is Enumeration that contains all the possible operation to execute.

see https://en.wikipedia.org/wiki/Complex_analysis#Complex_functions for more information about complex function.

This class implements complex_function interface(that its extends function) and support all the operation methods with plus, mul,div and more methods.

notice: there is a method 'equals' that compare between 2 functions that its bit limited - because we are aware that we cannot cover all comparisons when it comes to two complex functions because of their unique features: for example, comparing polynomial "3x" with complex function "(plus (x, 2x").
We bypassed this problem by logically comparing the two functions - by taking a certain range of X values and compared the f(x) values in the two functions.

