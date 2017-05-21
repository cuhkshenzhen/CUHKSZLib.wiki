GitHub: https://github.com/cuhkshenzhen/CUHKSZLib

Document can be found here: https://cuhkshenzhen.github.io/CUHKSZLib/

Project Maintainers:

余鹏飞 Pengfei YU (115010271)

余湘港 Xianggang YU (115010273)

叶晓星 Xiaoxing YE (115010270)

黄轩 Xuan HUANG (115010159)

## What we have done?

### Common:

-  Adopted C++ 11 standard.
-  Highly depends on CI (Continuous Integration) to test the library in multi-platforms (Linux, macOS and Windows) and under different compilers (G++, Clang and MSVC).
-  Unit tests are written to test our library. Also, gtest (Google test framework) is used to simplified the process.
-  Able to be pre-compiled and use later.
-  Use CMake to auto-generate Makefile, more flexible.
-  Code reviewed by teammates, reducing errors.
-  Samples that make users easily understand how to use our library.
-  No external library is used, and the prebuilt binary is less than 1MB
-  Project files for famous IDEs (Qt creator, Visual Studio, etc.) are provided

### Algorithms

-  `mapAll` function for containers: You are able to loop the whole container and apply a function to each of them. Result will be returned.
-  Container filter: Similar to `mapAll`, while all elements where the function returns true will be returned.
-  Zip: [Cartesian product](https://en.wikipedia.org/wiki/Cartesian_product) of containers. Works like the same function in Python.
-  Kmp Search:  [Knuth–Morris–Pratt algorithm](https://en.wikipedia.org/wiki/Knuth%E2%80%93Morris%E2%80%93Pratt_algorithm), a algorithm invented by Knuth, Morris and Pratt that enables fast string searching.
-  Edit Distance: [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance), the least number of steps to change one string to another. Widely used in spelling check and other text based AI.

### Utils

-  Base64 Encode & Decode: 

   >  **Base64** is a group of similar [binary-to-text encoding](https://en.wikipedia.org/wiki/Binary-to-text_encoding) schemes that represent [binary data](https://en.wikipedia.org/wiki/Binary_data) in an [ASCII](https://en.wikipedia.org/wiki/ASCII) string format by translating it into a [radix](https://en.wikipedia.org/wiki/Radix)-64 representation.  
   >
   >  — Wikipedia (https://en.wikipedia.org/wiki/Base64) 

   In this library, you can encode or decode a string using Base64 scheme.

- urlEncode: You can encode a string to be used in a query part of a URL, as a convenient way to pass variables to the web page.

- urlDecode: A reverse function of urlEncode. Decode a string into its originated form.

- JSON (Simple form)

   -  **JSON** (JavaScript Object Notation) is a lightweight data-interchange format. It is easy for humans to read and write. 
   -  In this library, you can parse an JSON string into a C++ object. You may also build an JSON object from scratch.
   -  The API is very simple and it supports range-based iteration (new feature in C++ 11)

- stringCast: You may cast a string to any type you want (need to have operator>> method).

### Random

- Simple random functions like `randomInt`, `randomDouble`, can be easily used either by free functions or by class object
- Generating random number according to certain random distribution, including: Bernoulli, binomial, chi-squared, exponential, gamma, geometric, negative binomial, normal, Poisson, Student-t, uniform (both discrete and continuous). These distributions can all be used by simply call their `next` method.

### Math functions

- Common used functions: gcd, lcm, factorial, permutation number, binomial number
- Statistics functions: sum, mean, (sample and population) variance and standard deviation
- Fast integer pow (binary power): Use divide and conquer to compute the power of an integer faster and more precisely (comparing to the `std::pow`)

### Data structures

- Trie: A set like data structure optimized for storing strings, (https://en.wikipedia.org/wiki/Trie). Implementing with the DAT (Double Array Trie) which is invented by J. Aoe, K. Morimoto and K. Sato in 1992. It has a simple interface so the user can use it as if it is a set. It also supports range based for loop.

- BST(Splay Tree): Binary Search Tree, using splay to balance the height to make average height become log(2, n), support dynamic maintain order, find k-th element, dynamic insert and erase. Using template for ValueType, make it more flexible.

- SegmentTree: Using binary divide and conquer algorithm and flag, support interval add, interval mul, query inteval max, query interval min, query interval sum. Using a std::vector to initialize, using template ValueType support flexible type.

### Graph
- Vertex: a graph vertex class, including id, val, inEdges and outEdges member. Use with Edge, can deal with almost all graph problem.

- Edge: use with Vertex, including Vertex from, to, val, valid member, can deal with almost all graph problem, except network flow, may be add capacity into it in the future.

- Tree: including fa, sons, ancestor(using doubly). Support LCA and gitDistance with time complexity O(logn), implement.

### Geometry
- Point: use template to decide the num of space, support n-space point. Also use as GVector, support all the operator of vector, including addition, subtraction, dot product, cross product, etc.

- Line: use a point and a vector to define a line. Support 3 free function: getIntersection, disToLine, disToSegment 

- Circle: use a point and radius to define a line. Support interface getArea, getPerimeter, getPoint(by rad).

### Containers
- Redesign the interface of some container classes: For `Map`, remove `find` and `equal_range` method, replaced with `contains`. For `MultiMap`, using a modified `find` method to return a set of value with correspond key, `equal_range` method is also removed. For other containers, the methods are similar to stl containers.

## Project Structure and Responsibility

#### Xuan HUANG (115010159)

-  math
-  others
-  DFS & BFS algorithm

#### Xiaoxing YE (115010270)

-  Utils

#### Pengfei YU (115010271)

-  Safer random library
-  string
-  math functions
-  KMP Algorithm

#### Xianggang YU (115010273)

-  Simpler interface for standard library

| File Name                                | Responser              |
| ---------------------------------------- | ---------------------- |
| ./Doxyfile                               | Pengfei YU             |
| ./appveyor.yml                           | Pengfei YU             |
| ./samples/random.cpp                     | Pengfei YU             |
| ./samples/stringCast.cpp                 | Xiaoxing YE            |
| ./samples/trie.cpp                       | Pengfei YU             |
| ./src/algorithm/edit_distance.cpp        | Pengfei YU             |
| ./src/algorithm/kmp.cpp                  | Pengfei YU             |
| ./src/base64/base64_functions.cpp        | Xiaoxing YE            |
| ./src/graph/Edge.cpp                     | Xuan HUANG             |
| ./src/graph/Tree.cpp                     | Xuan HUANG             |
| ./src/graph/BST.cpp                      | Xuan HUANG             |
| ./src/graph/Vertex.cpp                   | Xuan HUANG             |
| ./src/geometry/Line.cpp                  | Xuan HUANG             |
| ./src/include/algorithm/Filter.h         | Xiaoxing YE            |
| ./src/include/algorithm/Map.h            | Xiaoxing YE            |
| ./src/include/algorithm/Zip.h            | Xiaoxing YE            |
| ./src/include/algorithm/algorithm_functions.h | Pengfei YU             |
| ./src/include/algorithm.h                | Pengfei YU             |
| ./src/include/base64/base64_functions.h  | Xiaoxing YE            |
| ./src/include/base64.h                   | Xiaoxing YE            |
| ./src/include/containers/*               | Xianggang YU           |
| ./src/include/containers.h               | Pengfei YU             |
| ./src/include/geometry/Circle.h          | Xuan HUANG             |
| ./src/include/geometry/Point.h           | Xuan HUANG             |
| ./src/include/geometry/Line.h            | Xuan HUANG             |
| ./src/include/geometry.h                 | Xuan HUANG             |
| ./src/include/graph/Vertex.h             | Xuan HUANG             |
| ./src/include/graph/Edge.h               | Xuan HUANG             |
| ./src/include/graph/Tree.h               | Xuan HUANG             |
| ./src/include/graph/BST.h                | Xuan HUANG             |
| ./src/include/graph/SegmentTree.h        | Xuan HUANG             |]
| ./src/include/graph.h                    | Xuan HUANG             |
| ./src/include/json/Json.h                | Xiaoxing YE            |
| ./src/include/json/json_functions.h      | Xiaoxing YE            |
| ./src/include/json.h                     | Xiaoxing YE            |
| ./src/include/math_utils/Fraction.h      | Xuan HUANG             |
| ./src/include/math_utils/Matrix.h        | Xuan HUANG             |
| ./src/include/math_utils/math_functions.h | Pengfei YU             |
| ./src/include/math_utils.h               | Pengfei YU             |
| ./src/include/network/network_functions.h | Xiaoxing YE            |
| ./src/include/network.h                  | Xiaoxing YE            |
| ./src/include/random/*                   | Pengfei YU             |
| ./src/include/random.h                   | Pengfei YU             |
| ./src/include/string_utils/StringCast.h  | Xiaoxing YE            |
| ./src/include/string_utils/Trie.h        | Pengfei YU             |
| ./src/include/string_utils.h             | Pengfei YU             |
| ./src/include/utils/error.h              | Xiaoxing YE/Pengfei YU |
| ./src/include/utils.h                    | Pengfei YU             |
| ./src/json/Json.cpp                      | Xiaoxing YE            |
| ./src/json/json_functions.cpp            | Xiaoxing YE            |
| ./src/math_utils/binary_pow.cpp          | Pengfei YU             |
| ./src/math_utils/statistics.cpp          | Pengfei YU             |
| ./src/math_utils/MatrixTest.cpp          | Xuan Huang             |
| ./src/math_utils/BigNumTest.cpp          | Xuan Huang             |
| ./src/math_utils/FractionTest.cpp        | Xuan Huang             |
| ./src/network/network_functions.cpp      | Xiaoxing YE            |
| ./src/random/*                           | Pengfei YU             |
| ./src/string_utils/Trie.cpp              | Pengfei YU             |
| ./tests/algorithm/algorithm_test.cpp     | Xiaoxing YE/Pengfei YU |
| ./tests/base64/base64_functions_test.cpp | Xiaoxing YE            |
| ./tests/containers/list_test.cpp         | Xianggang YU           |
| ./tests/containers/map_test.cpp          | Xianggang YU           |
| ./tests/containers/multimap_test.cpp     | Xianggang YU           |
| ./tests/containers/multiset_test.cpp     | Xianggang YU           |
| ./tests/containers/queue_test.cpp        | Xianggang YU           |
| ./tests/containers/set_test.cpp          | Xianggang YU           |
| ./tests/containers/stack_test.cpp        | Xianggang YU           |
| ./tests/containers/vector_test.cpp       | Xianggang YU           |
| ./tests/json/JsonTest.cpp                | Xiaoxing YE            |
| ./tests/json/json_functions_test.cpp     | Xiaoxing YE            |
| ./tests/math_utils/math_functions_test.cpp | Pengfei YU             |
| ./tests/network/network_functions_test.cpp | Xiaoxing YE            |
| ./tests/random/*                         | Pengfei YU             |
| ./tests/string_utils/TrieTest.cpp        | Pengfei YU             |
| ./tests/string_utils/string_functions_test.cpp | Xiaoxing YE            |
| ./tests/test_main.cpp                    | Pengfei YU             |
| ./tests/geometry/PointTest.cpp           | Xuan HUANG             |
| ./tests/geometry/LineTest.cpp            | Xuan HUANG             |
| ./tests/geometry/CircleTest.cpp          | Xuan HUANG             |
| ./tests/graph/BSTTest.cpp                | Xuan HUANG             |
| ./tests/graph/SegmentTreeTest.cpp        | Xuan HUANG             |
| ./tests/graph/TreeTest.cpp               | Xuan HUANG             |
| ./tests/graph/VertexTest.cpp             | Xuan HUANG             |
| ./tests/graph/EdgeTest.cpp               | Xuan HUANG             |

## What we have learned?

Xiaoxing Ye:

-  How to write readable codes. We work in team and do code reviews by companions, so it is very necessary to write codes that others can read.
-  How to adopt knowledges learned in course into actual practice. For example in JSON, template classes are widely used since it is a container. Many others like function pointers, iterators, overridden methods are also used.

Pengfei Yu:

* How to design and implement the inherent hierarchy. As the random distribution classes all have a base class: Distribution, which is a virtual abstract class and provide a next public method only. So that the user can assign any random distribution to a Distribution pointer and use the next method.
* How to use the C++ RAII(Resource Acquisition Is Initialization) principle and smart pointers to avoid the use of raw pointers.
* How to write unit tests and integration tests with google test framework.
* How to implement the algorithms which are described in natural language and pseudocode.

Xianggang Yu:

- How to use Github to cooperate with group members.
- How to use the standard library. Since my work is to simplify the interface of standard library, so I thoroughly learned the standard library. Not only I learned how to use it, but I also got a clearer understanding of standard library.
- How to design template class interface in the client's position. Some interfaces of standard library containers are not user-friendly to clients, thus I need to refine them in my code.
- How to write unit tests with google test framework.

Xuan HUANG

- How to really cooperate with other group members. Although I have programmed a lot, I always work alone with contest problem. Even in undergraduate research with prof.Yang, I do my work nearly alone. Through this project, I got many experiences about cooperation, first negotiate with others about coding style, directory structure, compatibility, etc. Of course, also much experience about git, especially how to deal with horrible conflict.

- Because I have joined the training of IO(), when I went to class, I always think it is so simple that I no need to listen. However, in this project, I use many technology in class which may never appear in IO, like function objects, overload iterator, template, friend, etc. By using them, I get a better understanding. Various situation of reference, pointer, const notation, static notation also make me more skillful about them.

- Of course, I have learned many things beyond class. Like how to write CMakeLists.txt to use cmake to generate Makefile to compile project file. I did several tutorials in http://cmake.org, and learned from Pengfei YU. Learning how to use delegate construction to make construction clearer and easier updated. Moreover, we use google test to do the unit test, I also learned how to use google test to test code easier than traditional using `assert`.

## What we have not done (compared with the proposal)?

Utils

- Network (get and post method): It is hard to implement a network library from scratch, since we only use standard library and there is no such methods to use. If we adopt third-party libraries like cURL or boost, it violates our goal (to minimize the requirement).

Error function now is just a macro that outputs the error message and the function where the error happens. The stack information is not included.

Graph

- DFS & BFS: this two algorithm are too flexible in various situation to generalize and it is very easy to implement in certain situation. They are not like BST, so we don't implement it.
