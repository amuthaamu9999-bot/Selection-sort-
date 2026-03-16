# Selection Sort Application Example

marks = [78, 45, 90, 62, 55]

n = len(marks)

for i in range(n):
    min_index = i
    
    for j in range(i+1, n):
        if marks[j] < marks[min_index]:
            min_index = j
    
    marks[i], marks[min_index] = marks[min_index], marks[i]

print("Student marks in ascending order:")
for m in marks:
    print(m)# Selection-sort-
Practical programs
