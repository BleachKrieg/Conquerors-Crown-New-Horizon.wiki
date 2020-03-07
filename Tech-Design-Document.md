**Unnamed Game**  
**BleachKrieg**  
**08/03/2020**  
**TDD v0.8**

This Tech Design Document can be updated until the desired goals for an alpha version are decided.

# Table of Contents
* [1. Introduction](#1-introduction)
* [2. Technical Goals](#2-technical-goals)
* [3. Target Platform](#3-target-platform)
* [4. External Tools to Develop](#4-external-tools-to-develop)
* [5. Branching Policy](#5-branching-policies)
* [6. Code Style Guidelines](#6-code-style-guidelines)
  * [6.1. Naming Conventions](#61-naming-conventions)
  * [6.2. Variables](#62-variables)
  * [6.3. Loops](#63-loops)
  * [6.4. Conditionals](#64-conditionals)
  * [6.5. Classes and Structs](#65-classes-and-structs)
  * [6.6. XML](#66-xml)
  * [6.7. Comments](#67-comments)
  * [6.8. Clean and Efficient](#68-clean-and-efficient)
* [7. UML](#7-uml)
* [8. Target Hardware](#8-target-hardware)
* [9. Performance Budgets](#9-performance-budgets)
* [10. Data Layout](#10-data-layouts)
* [11. Version List](#11-version-list)
* [12. External Libraries](#12-external-libraries)
* [13. Build Delivery Method](#13-build-delivery-method)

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

Anything that is not code or development related, can be pushed into develop branch directly.

![branches-example](https://github.com/Va1-Ha11-A/Proyecto-II/blob/master/Wiki/images/BranchPolicy.png?raw=true)
*GitHub Branching Policy diagram*

# 6. Code Style Guidelines
To keep the code clean and efficient it is needed to maintain a set of rules when the code is developed. So that, these are the guidelines:
  ## 6.1. Naming Conventions
* All names, for variables, classes, methods and others, must be written in english.
* All names, for variables, classes, methods and others, must never have more than one meaning.
* Numbers should be avoided in any case.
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
All in lowercase, separated with underscore
```
life_points
```
* Long term variables should be written like explained in the past two points.
* Temportal variables, like indexes, counters, etc. can be short or one letter variables. For example:
```
i
count
```
* Generic Variables:  
When a variable is used only once inside a module, and can be named as its type, it should be named as it.
```
Collider*    collider;
```
* Declaration:
When declared, between the variable type and the variable name, should not be a space, but tabs. When there are small blocks of declared variables, the should be aligned. (no need to be aligned if they are in different blocks)
```
uint          life_points;
PlayerState   player_state;
uint          armor;

// same file, different block

uint    number;
bool    activated;
```
### Enums:
Must be completely in uppercase and words separated with underscore.
```
COLLIDER_TYPE
```
* Enum items must start with the name of the item, for a better code development, followed with the name of the enum. If the name of the enum is long and composed it can be shortened.
```
enum PLAYER_STATE_MACHINE
{
IDLE_STATE,
// or
IDLE_PSM,
}
```
* When creating a variable of the enum, the variable should be named after the enum.
```
COLLIDER_TYPE    collider_type;
```
* When changing an enum type variable, must be done using the enum item.
```
collider_type = COLLIDER_TYPE::WALL_COLLIDER;
```
### Constants:
Must be all uppercase using underscore to separate words, as enums.
```
MAX_COLLIDERS
```
### Functions & Methods:
* Must be define what it does.
* All written in lower case, except the first letter of each word(can be more than one word).
```
Blit();
CheckState();
```
Code lines should not be too long and get off the screen for one of the sides. So that, we can split the code lines to keep easy to read. It can be split like:  
  * After a comma
  * After an operator  
If the code is splited in more than one line, all the lines should be aligned with the beginning of the start of the expression.
```
if ((collider.type == BULLET_COLLIDER && collider_two.type == HEAD_COLLIDER) ||
    (collider.type == BULLET_COLLIDER && collider_two.type == HEAD_COLLIDER))
```
### Includes:
The includes should separated between types and ordered by:
1. Internal Libraries
2. External Libraries
3. Own Files
```
#include <vector>
#include <array>

#include "SDL/include/SDL_rect.h"

#include "entities.h"
```
### Variable in iterators:
* If it is a number use i and, j and k for nested loops.
* Else, use standard naming convention.
```
for (int i = 0; i < limit; ++i)
```
  ## 6.2. Variables
* When naimng a variable that represents a collection of it, the name must be in plural.
int values[];
Bool variables should use the is prefix
bool isSet, isVisible, isOpen;
  ## 6.3. Loops
  ## 6.4. Conditionals
  ## 6.5. Classes and Structs
  ## 6.6. XML
  ## 6.7. Comments
  ## 6.8. Clean and Efficient
code blocks for better reading and understanding
comments
# 7. UML
# 8. Target Hardware
# 9. Performance Budgets
# 10. Data Layout
# 11. Version List
# 12. External Libraries
# 13. Build Delivery Method

[Go Back to Top](#table-of-contents)
