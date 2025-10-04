**Top-N Function Package**
*Overview*

top_n is a simple Python function that returns the top n highest numerical values from a given list or array, sorted in descending order. It is particularly useful in scenarios where you need to identify the highest scores, values, or rankings from a dataset without fully sorting the entire array.

The function uses a basic bubble sort approach to partially sort the list and then extracts the top n elements.

*Features*

Accepts any list or array-like object containing numerical values.

Returns the top n elements sorted in descending order.

Lightweight, with no external dependencies.

def top_n(items, n):
    """Return the top n items in an array, in descending order.

**Function Signature**
    Args:
        items (array): list or array-like object containing numerical values.
        n (int): number of top items to return.

    Returns:
        array: top n items, in descending order.
    """

*Example Usage*
    from top_n_module import top_n  # Replace with actual module name

    result = top_n([8, 3, 2, 7, 4], 3)
    print(result)
# Output: [8, 7, 4]

**How It Works**

Internally, the function performs the following steps:

Uses a simplified bubble sort to partially sort the list.

Extracts the last n elements from the sorted portion (these are the largest).

Reverses the list to return the result in descending order.

**Installation**

As this is a simple utility function, no installation is required unless you package it into a module. To use in your project:

Save the function in a .py file (e.g., top_n_module.py).

Import and use it in your code.

**Limitations**

The function modifies the original input list. If the original data should remain unchanged, consider passing a copy of the list.

Uses a basic sorting approach; not optimized for large datasets. For production-grade performance, consider using Python's built-in sorted() or heapq module.

**License**

This package is open-source and free to use under the MIT License.
   