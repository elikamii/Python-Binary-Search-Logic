# Python-Binary-Search-Logic
def binary_search(arr, target):
   def binary_search_recursive(arr, low, high, target):
    """A recursive implementation of Binary Search."""
    # Base case: target not present
    if low > high:
        return -1

    mid = (low + high) // 2

    # If element is present at the middle itself
    if arr[mid] == target:
        return mid
    
    # If element is smaller than mid, it can only be present in left subarray
    elif arr[mid] > target:
        return binary_search_recursive(arr, low, mid - 1, target)
    
    # Else the element can only be present in right subarray
    else:
        return binary_search_recursive(arr, mid + 1, high, target)

# Test cases
data = [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]
target = 23

# Initial call
result = binary_search_recursive(data, 0, len(data) - 1, target)

print(f"Sorted Data: {data}")
if result != -1:
    print(f"✅ Target {target} found at index: {result}")
else:
    print(f"❌ Target {target} not found in list.")
