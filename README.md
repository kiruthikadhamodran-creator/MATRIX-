🧠 Algorithm

Step 1: Read number of rows (n) and columns (m)

Step 2: Store matrix elements row-wise in a list

Step 3: Traverse matrix column-wise

Step 4: Combine characters into a single string

Step 5: Use Regular Expression to replace unwanted symbols between alphanumeric characters

Step 6: Print decoded output

🔍 Regular Expression Used
(?<=\w)[^\w]+(?=\w)

Explanation:

(?<=\w) ensures previous character is alphanumeric
[^\w]+ matches non-alphanumeric characters
(?=\w) ensures next character is alphanumeric

These matched characters are replaced with a single space.
