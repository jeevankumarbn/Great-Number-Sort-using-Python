n = int(input())
arr = list(map(int, input().split()))

is_even = []
is_odd = []

for num in arr:
    if num % 2 == 0:
        is_even.append(num)
    else:
        is_odd.append(num)

print(*is_even, *is_odd) 
