# Week 6 Assignment - Error Handling & Debugging

- safe_tools.py: Contains three functions for safe division, number conversion, and dictionary lookups.

## Reflection

An if statement can check whether text meets a condition, but it cannot safely convert "abc" into a number. The int() conversion raises a ValueError, which must be handled using try and except.
