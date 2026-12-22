<div align="left">

### 42_cursus_CPP_Modules![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)

<nav>

### Summary![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<ul>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#common-instructions">Common Instructions</a></li>
    <li><a href="#mandatory-part">Mandatory Part</a></li>
    <li><a href="#code-overview">Code Overview</a></li>
    <li><a href="#conclusion">Conclusion</a></li>
</ul>
</nav>

<div align="left">

### Introduction![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="introduction">

<div align="justify">

The **CPP Modules** are a series of progressive educational projects designed to teach the fundamentals of **object-oriented programming** in **C++**. These modules help students deepen their programming knowledge and explore specific concepts of the language, such as polymorphism, memory management, exceptions, and more.

The modules follow an increasing level of complexity, with each project focusing on a particular aspect of the language or a problem to solve. They cover both the basics and advanced concepts required to become proficient in object-oriented programming. This repository gathers the ten modules, from Module 00 to Module 09, one folder per module and one subfolder per exercise.

</div>
</section>
</div>

<div align="left">

### Common Instructions![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="common-instructions">

<ul>
    <li>The code must be compiled with <code>c++</code> and the flags <code>-Wall -Wextra -Werror</code>, and must still compile with <code>-std=c++98</code>. C++11 and later, as well as Boost, are forbidden.</li>
    <li>The functions <code>*printf()</code>, <code>*alloc()</code> and <code>free()</code> are forbidden.</li>
    <li><code>using namespace &lt;ns_name&gt;</code> and the <code>friend</code> keyword are forbidden unless the subject says otherwise.</li>
    <li>The STL containers and algorithms can only be used in Modules 08 and 09.</li>
    <li>From Module 02 onwards, classes must follow the Orthodox Canonical Form unless stated otherwise.</li>
    <li>Memory leaks must be avoided: anything allocated with <code>new</code> must be released.</li>
    <li>Class names are written in UpperCamelCase, and files containing class code are named after the class.</li>
    <li>Headers must be usable independently and protected against double inclusion. Functions are not implemented in headers, except for templates.</li>
    <li>Each exercise comes with its own Makefile, with at least the rules <code>$(NAME)</code>, <code>all</code>, <code>clean</code>, <code>fclean</code>, and <code>re</code>.</li>
</ul>
</section>
</div>

<div align="left">

### Mandatory Part![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="mandatory-part">

1. **Module 00: Basics of C++**  
   Introduction to C++, focusing on fundamental differences from C. Topics include:
   - Namespaces, classes and objects.
   - Constructors and destructors, member functions.
   - Standard input and output streams, static and const members.

2. **Module 01: Pointers and References**  
   Deep dive into memory handling and object manipulation:
   - Pointers, references, and memory allocation with `new` and `delete`.
   - Using destructors to prevent memory leaks.
   - Pointers to member functions and the `switch` statement.

3. **Module 02: Ad-hoc Polymorphism and Canonical Form**  
   Exploration of key abstraction concepts in C++:
   - Operator overloading.
   - The Orthodox Canonical Form of classes.
   - Conversions between integers, floats and a fixed-point number class.

4. **Module 03: Inheritance**  
   Understanding the principle of **inheritance**:
   - Base and derived classes.
   - Order of construction and destruction.
   - Multiple inheritance and the diamond problem.

5. **Module 04: Subtype Polymorphism, Abstract Classes and Interfaces**  
   Designing systems modeled with **abstract classes**:
   - Virtual functions and virtual destructors.
   - Deep copies of objects that own dynamic memory.
   - Using pure virtual methods and handling objects through interfaces.

6. **Module 05: Exceptions and Error Management**  
   Introduction to error management mechanisms in C++:
   - Using `try`, `catch`, and `throw` blocks.
   - Creating custom exception classes.
   - Handling errors in modular programs.

7. **Module 06: Casts and Explicit Conversions**  
   Advanced handling of **casting** in C++:
   - `static_cast`, `dynamic_cast`, `reinterpret_cast`, and `const_cast`.
   - Safe management of type conversions.
   - Identifying the real type of an object at runtime.

8. **Module 07: Templates**  
   Exploring **templates** for generic programming:
   - Class and function templates.
   - Benefits and limitations of templates.
   - Applications in structures like containers.

9. **Module 08: Templated Containers, Iterators and Algorithms**  
   First use of the **STL (Standard Template Library)**:
   - Using containers like `std::vector` and adapters like `std::stack`.
   - Using standard algorithms such as `std::find` and `std::sort`.
   - Working with iterators.

10. **Module 09: STL in Practice**  
    Three small programs, each built around a different container:
    - A bitcoin price lookup from a CSV database.
    - A Reverse Polish Notation calculator.
    - A merge-insertion sort, written twice with two different containers and timed.

</section>
</div>

<div align="left">

### Code Overview![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="code-overview">

<p>Each exercise lives in <code>Module_XX/exYY/</code> with its own Makefile (<code>c++ -Wall -Wextra -Werror -std=c++98</code>) and a <code>main.cpp</code> that exercises the classes. The executable is named after the exercise:</p>

```sh
cd Module_04/ex03 && make && ./AMateria
```

<h3>Module 00</h3>
<p><code>Module_00/</code> also has its own README describing the three exercises.</p>
<ul>
    <li><code>megaphone</code>: Prints its arguments in uppercase.</li>
    <li><code>Phonebook</code>: <code>Phonebook</code> and <code>Contact</code> classes, a phonebook of 8 contacts driven by the <code>ADD</code>, <code>SEARCH</code> and <code>EXIT</code> commands.</li>
    <li><code>Account</code>: <code>Account.cpp</code> rewritten from the provided header and log, with static members counting accounts, deposits and withdrawals.</li>
</ul>

<h3>Module 01</h3>
<ul>
    <li><code>BraiiiiiiinnnzzzZ</code> and <code>Moar_brainz</code>: Zombies allocated on the stack and on the heap, then a horde allocated in a single <code>new[]</code>.</li>
    <li><code>Hi_this_is_brain</code>: A string accessed through a pointer and through a reference.</li>
    <li><code>Unnecessary_violence</code>: <code>HumanA</code> holds its <code>Weapon</code> by reference, <code>HumanB</code> by pointer.</li>
    <li><code>Sed_is_for_losers</code>: Copies a file into <code>&lt;filename&gt;.replace</code>, replacing every occurrence of a string by another.</li>
    <li><code>Harl</code> and <code>harlFilter</code>: Log levels dispatched through an array of pointers to member functions, then filtered with a <code>switch</code>.</li>
</ul>

<h3>Module 02</h3>
<ul>
    <li><code>Fixed</code>, <code>Fixed_1</code>, <code>Fixed_2</code>: A fixed-point number class with 8 fractional bits, built up exercise after exercise: canonical form, conversions from and to <code>int</code> and <code>float</code>, comparison, arithmetic and increment operators.</li>
    <li><code>BSP</code>: A <code>Point</code> class and a function telling whether a point lies inside a triangle.</li>
</ul>

<h3>Module 03</h3>
<ul>
    <li><code>ClapTrap</code>, <code>ScavTrap</code>, <code>FragTrap</code>: A base class and two derived classes with their own attributes and abilities (<code>guardGate()</code>, <code>highFivesGuy()</code>).</li>
    <li><code>DiamondTrap</code>: Inherits from both <code>ScavTrap</code> and <code>FragTrap</code>, which inherit virtually from <code>ClapTrap</code>.</li>
</ul>

<h3>Module 04</h3>
<ul>
    <li><code>Animals</code>: <code>Animal</code>, <code>Dog</code> and <code>Cat</code> with a virtual <code>makeSound()</code>, and a <code>WrongCat</code> that does not override it and falls back to the <code>Animal</code> sound.</li>
    <li><code>Brain</code>: Dogs and cats own a <code>Brain</code> of 100 ideas, copied deeply.</li>
    <li><code>Abstract</code>: <code>Animal</code> becomes an abstract class.</li>
    <li><code>AMateria</code>: <code>Ice</code> and <code>Cure</code> materias cloned from a <code>MateriaSource</code> and equipped by a <code>Character</code>, through the <code>ICharacter</code> and <code>IMateriaSource</code> interfaces.</li>
</ul>

<h3>Module 05</h3>
<ul>
    <li><code>Bureaucrat</code>: Grades from 1 to 150, guarded by <code>GradeTooHighException</code> and <code>GradeTooLowException</code>.</li>
    <li><code>Form</code>: Forms signed by bureaucrats with a high enough grade.</li>
    <li><code>AForm</code>: An abstract form with three concrete forms: <code>ShrubberyCreationForm</code>, <code>RobotomyRequestForm</code> and <code>PresidentialPardonForm</code>.</li>
    <li><code>Intern</code>: Creates the right form from its name.</li>
</ul>

<h3>Module 06</h3>
<ul>
    <li><code>ScalarConverter</code>: A non-instantiable class converting a literal to <code>char</code>, <code>int</code>, <code>float</code> and <code>double</code>.</li>
    <li><code>Serializer</code>: Converts a pointer to <code>uintptr_t</code> and back with <code>reinterpret_cast</code>.</li>
    <li><code>Base</code>: Identifies whether a <code>Base</code> is an <code>A</code>, a <code>B</code> or a <code>C</code> with <code>dynamic_cast</code>, from a pointer and from a reference.</li>
</ul>

<h3>Module 07</h3>
<ul>
    <li><code>whatever</code>: Function templates <code>swap</code>, <code>min</code> and <code>max</code>.</li>
    <li><code>iter</code>: Applies a function to every element of an array.</li>
    <li><code>array</code>: An <code>Array</code> class template with bounds checking that throws <code>std::out_of_range</code>.</li>
</ul>

<h3>Module 08</h3>
<ul>
    <li><code>easyfind</code>: Finds a value in any container with <code>std::find</code>.</li>
    <li><code>span</code>: A <code>Span</code> class storing numbers in a <code>std::vector</code> and computing the shortest and longest span.</li>
    <li><code>Mutantstack</code>: <code>MutantStack</code> inherits from <code>std::stack</code> and exposes the iterators of its underlying container.</li>
</ul>

<h3>Module 09</h3>
<ul>
    <li><code>btc</code>: Loads <code>data.csv</code> into a <code>std::map</code> and prints the value of the amounts listed in an input file, using the closest earlier date when a date is missing.</li>
    <li><code>RPN</code>: Evaluates a Reverse Polish Notation expression with a <code>std::stack</code>.</li>
    <li><code>PmergeMe</code>: Sorts a sequence of positive integers with a <code>std::vector</code> and with a <code>std::list</code>, and prints the time taken by each. The numbers are paired, the smaller element of each pair is sorted, and the larger ones are inserted with a binary search (<code>std::lower_bound</code>).</li>
</ul>
<p>For <code>btc</code> and <code>RPN</code>, the whole program is written in <code>main.cpp</code>.</p>
</section>
</div>

<div align="left">

### Conclusion![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="conclusion">

<div align="justify">

Across the ten modules, the goals are to:

- Understand and master **object-oriented programming**.
- Acquire skills in **modularity** and **abstraction**.
- Develop a methodology to solve complex problems in C++.
- Get introduced to advanced concepts like **design patterns**, **memory management**, and optimization.

The CPP Modules are an excellent starting point to master C++ and prepare for more ambitious projects, such as graphics engines, simulators, or real-time applications.

</div>
</section>
</div>

</div>
