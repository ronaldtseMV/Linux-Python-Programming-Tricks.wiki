Regular expression library in python ---> import re

Suppose a sentence like this "I love C++ C++ C++...." and we want to count the occurrence of C++

First, use re.finditer("C++",str) to get a iterable cell. But this cannot be used to measure the count. We need to convert it into list. Following that obtain the len of list:

`len(list(re.finditer("C++",str)))`