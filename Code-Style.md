# General

## Enums

They should be enum class

## Conditionals

Separated in a new line if there are more than 3 conditions.

# Intendation style

Tabs is the intendation space.

# If statements

If statements must have curly braces in an individual line.
Ex.

```
if(true)
{

}
```

# Naming

## Files

The file names (.h and .cpp) must match the class' name.

## Variables

Lowercase letters separated by '_'.
Ex. player_to_follow

## Functions

Starting with an uppercase letter and using camel case.
Ex. FollowPlayer()

## Enum

Enum cases should be written in uppercase letter and using underscores instead of spaces

# Order

## Header files

Header files must follow this order:
1. includes with <>
2. includes with ""
3. defines
4. forward declarations of classes and structs
5. typedefs
6. class declaration
7. public functions
8. private functions
9. public variables
10. private variables
11. friend classes

# Prefixes

Certain classes will need a prefix before their name, both in its files (.h and .cpp) and in the class itself.

These are:
- **Module:** For classes that inherit from class Module.
- **Panel:** For classes that inherit from class Panel.
- **Component:** For classes that inherit from class Component.
- **Resource:** For classes that inherit from class Resource.

# LOG messages
Use
- When we perform a task correctly

"Success" do**ing** something + specifiers
```
Ex. LOG(Success loading mesh from: %s, path);
```
- When a task fails

"Error" do**ing** something + specifiers.
```
Ex. LOG("Error loading mesh from %s, path");
```