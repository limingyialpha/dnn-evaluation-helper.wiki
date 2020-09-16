# Developing Tools

***


* **Slack** <br> communication and discussion
* **Zoom**  <br> online meeting <br> Please download the desktop version or the built-in version in **Slack apps**
* **Git** <br> version control <br> Please download the git
* **Github** <br> version control, wiki and organisation <br> **About the workflow**: we use [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) in our project.
* **Pycharm** <br> IDE <br> Please download the latest community version* **Anaconda** <br>  open-source distribution of the Python programming languages for data science <br> Please download the latest version 3.8--- and choose the **anaconda** as the interpreter in **Pycharm**


# Programming guidelines

***


## Project, package, module, class structures and a little bit of OOP
Please follow the following guidelines while coding:
1. [Python Modules and Packages – An Introduction](https://realpython.com/python-modules-packages/)
2. [Project Structure and Imports](https://dev.to/codemouse92/dead-simple-python-project-structure-and-imports-38c6#:~:text=Organize%20your%20modules%20into%20packages,root%20of%20your%20project's%20repository.)
3. [Python's Instance, Class, and Static Methods Demystified](https://realpython.com/instance-class-and-static-methods-demystified/)
4. [Differences between Public and Protected members](https://stackoverflow.com/questions/14671487/what-is-the-difference-in-python-attributes-with-underscore-in-front-and-back)

## Coding styles
Please **strictly** fllows the naming conventions(see 1)<br>
Please document **everything that needs to be documented**(see 2) and set the Docstring format in **Pycharm**-> **Python Intergrated Tools** to **NumPy**.<br>
Please add typing hints for **every** single method and class(see 3)<br>
1. [Python Naming Conventions](https://visualgit.readthedocs.io/en/latest/pages/naming_convention.html)
2. [Documenting Python Code: A Complete Guide](https://realpython.com/documenting-python-code/#commenting-vs-documenting-code)
3. [Python Type Checking (Guide)](https://realpython.com/python-type-checking/#type-systems)<br> [How do I specify that the return type of a method is the same as the class itself?](https://stackoverflow.com/questions/33533148/how-do-i-specify-that-the-return-type-of-a-method-is-the-same-as-the-class-itsel)
4. [Python String Formatting Best Practices](https://realpython.com/python-string-formatting/#3-string-interpolation-f-strings-python-36)

# Libraries:
***

1. importlib: managing resource imports<br> See: [Resource import in "Python import: Advanced Techniques and Tips"](https://realpython.com/python-import/)
2. pathlib: dealing with file systems<br> See: [Python 3's pathlib Module: Taming the File System](https://realpython.com/python-pathlib/)
3. openpyxl: excel reading and writing<br> See: [A Guide to Excel Spreadsheets in Python With openpyxl](https://realpython.com/openpyxl-excel-spreadsheets-python/)
4. pillow/PIL: image processing and manipulation: image manipulation <br> See: [How to Load and Manipulate Images for Deep Learning in Python With PIL/Pillow](https://machinelearningmastery.com/how-to-load-and-manipulate-images-for-deep-learning-in-python-with-pil-pillow/)
5. pickle: object serialization and deserialization <br> See: [The Python pickle Module: How to Persist Objects in Python](https://realpython.com/python-pickle-module/#serialization-in-python)<br> Potential problem: [Unable to load files using pickle and multiple modules](https://stackoverflow.com/questions/27732354/unable-to-load-files-using-pickle-and-multiple-modules)
6. numpy: scientific computing <br> See: Vorlesungen

# Software Arichitecture

***

The project follows a **Strichted Layered Architecture**:<br> A package in n level layer can only access the layer direct under it, the n-1 level layer.

* Layer 0: resources
* Layer 1: reference, dnn
* Layer 2: questionnaire
* Layer 3: stats

Each package has only one interface that allows the package in the layer direct above it to access its functionalities.<br>
These interfaces are the only public class in their packages.

The utilities package is outside the scope of the "**Strichted Layered Architecture**".<br>
It provides functionalities for all other packages.

The resources package has no application logic and only offers resources for the next upper level packages, the reference and dnn packages

# Package diagram
A -> B means B depends on A and B uses the functionality of A
![Package diagram](https://github.com/limingyialpha/dnn-evaluation-helper/blob/develop/docs/architecture/packages.png)

# Package descriptions
* **utilities**: provides utility objects like image, excel worksheet and pixels
* **resources**: provides resources for **reference** and **dnn**
* **reference**: data structures, logic and masks of the reference questionnaire, provides reference for **questionnaire**
* **dnn**: Deep Neural Network, provides box classifier for **questionnaire**
* **questionnaire**: data structures, logic of the scanned questionnaires, provides data for **stats**
* **stats**: generates statistics from questionnaires

