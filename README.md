# Python-Binary-Search-Logic
def binary_search(arr, target):
    low = 0
    high = len(arr) - 1

    while low <= high:
        mid = (low + high) // 2
        # Check if target is present at mid
        if arr[mid] == target:
            return mid
        # If target is greater, ignore left half
        elif arr[mid] < target:
            low = mid + 1
        # If target is smaller, ignore right half
        else:
            high = mid - 1
            
    return -1  # Target not found

# Test with a sorted list
data = [10, 20, 30, 40, 50, 60, 70]
target_val = 40

result = binary_search(data, target_val)
print(f"Target {target_val} found at index: {result}")
