# program-to-calculate-sum-of-digit-of-a-given-number-until-number-reduces-to-single-digit.
number = int(input(&quot;Enter number: &quot;))

# Finding sum
total_sum = 0
step = 1

condition = True

while condition:

while number:
total_sum += number%10
number //= 10

print(&quot;Step-%d Sum: %d&quot; %(step, total_sum))
number = total_sum
total_sum = 0
step += 1
condition = number &gt; 9
