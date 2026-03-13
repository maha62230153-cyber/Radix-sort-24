
# Radix Sort Program

def countingSort(arr, exp):
    n = len(arr)
    output = [0]*n
    count = [0]*10

    for i in range(n):
        index = arr[i]//exp
        count[index%10] += 1

    for i in range(1,10):
        count[i] += count[i-1]

    i = n-1
    while i >= 0:
        index = arr[i]//exp
        output[count[index%10]-1] = arr[i]
        count[index%10] -= 1
        i -= 1

    for i in range(n):
        arr[i] = output[i]

def radixSort(arr):
    max1 = max(arr)
    exp = 1
    while max1/exp > 0:
        countingSort(arr, exp)
        exp *= 10

n = int(raw_input("Enter number of elements: "))
arr = []

for i in range(n):
    x = int(raw_input("Enter element: "))
    arr.append(x)

radixSort(arr)

print "Sorted elements are:"
for i in arr:
    print i

OUTPUT 

Enter number of elements: 5
Enter element: 170
Enter element: 45
Enter element: 75
Enter element: 90
Enter element: 802

Sorted elements are:
45
75
90
170
802
