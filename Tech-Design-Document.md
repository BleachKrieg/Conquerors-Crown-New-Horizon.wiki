**Unnamed Game**  
**BleachKrieg**  
**08/03/2020**  
**TDD v0.6**

This Tech Design Document can be updated until the desired goals for an alpha version are decided.

# Table of Contents
* [1. Introduction](#introduction)
* [2. Technical Goals](#technical-goals)
* [3. Target Platform](#target-platform)
* [4. External Tools to Develop](#external-tools-to-develop)
* [5. Branching Policy](#branching-policies)
* [6. Code Style Guidelines](#code-style-guidelines)
  * [6.1. Naming Conventions](#naming-conventions)
  * [6.2. Variables](#variables)
  * [6.3. Loops](#loops)
  * [6.4. Conditionals](#conditionals)
  * [6.5. Classes and Structs](#classes-and-structs)
  * [6.6. XML](#xml)
  * [6.7. Comments](#comments)
  * [6.8. Clean and Efficient](#clean-and-efficient)
* [7. UML](#uml)
* [8. Target Hardware](#target-hardware)
* [9. Performance Budgets](#performance-budgets)
* [10. Data Layout](#data-layouts)
* [11. Version List](#version-list)
* [12. External Libraries](#external-libraries)
* [13. Build Delivery Method](#build-delivery-method)

# 1. Introduction
This is the Tech Design Document for **Unnamed Game**. This project will be developed using C++ as coding language, STL as an internal library and SDL as an external library.

# 2. Technical Goals
  * 2D Ortogonal Map
  * Random Enemy Waves
  * Resource Management
  * Allied Entities Control
  * Artificial Intelligence for Entities
  * Building & Upgrading
  * RTS Battle System

# 3. Target Platform
|Hardware       |Requirements                        |
|:------------- |:---------------------------------- |
|CPU            |2.4 Ghz i3 or greater (4 HW threads)|
|GPU            |nVidia: GT 430 or better desktop GPU|
|RAM            |4096 MB                             |
|Free Disk Space|250 MB                              |
|OS             |Windows 10 (any version)            |

# 4. External Tools to Develop
To develop this project will be used Visual Studio Community 2017 v15.9, and Tiled.

# 5. Branching Policy
The team will use a Feature Branching Development, trying to use a Gitflow like policy. So, the repository will have two main branches: master and develop(development).
Every time someone wants to implement a new feature, a new branch will be branch off from the develop branch, to avoid further issues. Once the feature is created, the develop branch will merge into the feature branch, to solve all the merging issues that can occur, and then, when solved, merge it into the develop branch. (make sure to check the work done before merging)  
The features will stack up in the develop branch, so it's important for the developers to keep the feature branches they are using updated. Once it has all the features to launch a release version, the develop branch will create a pull request to a release branch, the testing will be done, and after bug fixing, the code will be merged back into develop, and merged into master branch to create the release build. If, after launching a release, a bug is found, a hotxif branch should be created and proceed as when solving bugs in the release branch. To create this hotfix branch is optional, since the code is the same as in the release branch, so it could be merged or pulled into release, solve the bugs and then launch a release again.

![branches-example](https://github.com/Va1-Ha11-A/Proyecto-II/blob/master/Wiki/images/BranchPolicy.png?raw=true)
*GitHub Branching Policy diagram*

# 6. Code Style Guidelines
To keep the code clean and efficient it is needed to maintain a set of rules when the code is developed. So that, these are the guidelines:
  ## 6.1. Naming Conventions
* All names, for variables, classes, methods and others, must be written in english.
* All names, for variables, classes, methods and others, must never have more than one meaning.
* Work with private variables, and use Get/Set methods to get or set the varaibles values. Do not use synonyms.
### Indentation:  
*using Allman style*
```
if (x == limit)
{
setX(1);
}
```
```
for (uint i = 0; i < max_value; ++i)
{
//code
}
```
```
while (i < max_value)
{
// code
}
```
### Variables:
must be in lowercase
* Single Name:
```
width
```
* Compound Name:  
All in lowercase, with low bar
```
life_points
```
  ## 6.2. Variables
  ## 6.3. Loops
  ## 6.4. Conditionals
  ## 6.5. Classes and Structs
  ## 6.6. XML
  ## 6.7. Comments
  ## 6.8. Clean and Efficient
# 7. UML
# 8. Target Hardware
# 9. Performance Budgets
# 10. Data Layout
# 11. Version List
# 12. External Libraries
# 13. Build Delivery Method
