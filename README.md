# Linear-search-p10
Practice program
# Linear Search Example
def linear_search(arr, key):
    for i in range(len(arr)):
        if arr[i] == key:
            return i
    return -1
students = [101, 102, 103, 104, 105]
key = int(input("Enter roll number to search: "))
result = linear_search(students, key)
if result != -1:
    print("Student found at index:", result)
else:
    print("Student not found")

 Output:
 Output:
Enter roll number to search: 104
Student found at index: 3
