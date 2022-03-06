
The awk command is used for text processing in Linux. Although, the sed command is also used for text processing, but it has some limitations, 
so the awk command becomes a handy option for text processing. It provides powerful control to the data.

The Awk is a powerful scripting language used for text scripting. It searches and replaces the texts and sorts, validates, and indexes the database.
```
$ awk options 'selection _criteria {action }' input-file > output-file
```
## AWK Operations: 
(a) Scans a file line by line 
(b) Splits each input line into fields 
(c) Compares input line/fields to pattern 
(d) Performs action(s) on matched lines 

## Useful For: 
(a) Transform data files 
(b) Produce formatted reports 

## Programming Constructs: 
(a) Format output lines 
(b) Arithmetic and string operations 
(c) Conditionals and loops 


Built-In Variables In Awk
```
NR: NR command keeps a current count of the number of input records. Remember that records are usually lines. Awk command performs the pattern/action statements once for each record in a file. 
NF: NF command keeps a count of the number of fields within the current input record. 
FS: FS command contains the field separator character which is used to divide fields on the input line. The default is “white space”, meaning space and tab characters. FS can be reassigned to another character (typically in BEGIN) to change the field separator. 
RS: RS command stores the current record separator character. Since, by default, an input line is the input record, the default record separator character is a newline. 
OFS: OFS command stores the output field separator, which separates the fields when Awk prints them. The default is a blank space. Whenever print has several parameters separated with commas, it will print the value of OFS in between each parameter. 
ORS: ORS command stores the output record separator, which separates the output lines when Awk prints them. The default is a newline character. print automatically outputs the contents of ORS at the end of whatever it is given to print. 
```
# SCENARIOS:
employee.txt 
```
ajay manager account 45000
sunil clerk account 25000
varun manager sales 50000
amit manager account 47000
tarun peon sales 15000
deepak clerk sales 23000
sunil peon sales 13000
satvik director purchase 80000 
```
prints every line of data
```
$ awk '{print}' employee.txt
ajay manager account 45000
sunil clerk account 25000
varun manager sales 50000
amit manager account 47000
tarun peon sales 15000
deepak clerk sales 23000
sunil peon sales 13000
satvik director purchase 80000 
```

Print the lines which match the given pattern
```
$ awk '/manager/ {print}' employee.txt 
ajay manager account 45000
varun manager sales 50000
amit manager account 47000 
```

Splitting a Line Into Fields
```
$ awk '{print $1,$4}' employee.txt 
ajay 45000
sunil 25000
varun 50000
amit 47000
tarun 15000
deepak 23000
sunil 13000
satvik 80000 
```
1) To print the first item along with the row number(NR) separated with ” – “ from each line in geeksforgeeks.txt:  
```
$ awk '{print NR "- " $1 }' geeksforgeeks.txt 
1 - A
2 - Tarun
3 – Manav    
4 - Praveen
```
2) To return the second row/item from geeksforgeeks.txt: 

The question should be:- To return the second column/item from geeksforgeeks.txt:
```
$ awk '{print $2}' geeksforgeeks.txt 
A12
B6
M42
```
3) To print any non empty line if present  
```
$ awk 'NF < 0' geeksforgeeks.txt
here NF should be 0 not less than and the user have to print the line number also:

correct answer : awk ‘NF == 0 {print NR}’  geeksforgeeks.txt

OR 

awk ‘NF <= 0 {print NR}’  geeksforgeeks.txt

```
4) To find the length of the longest line present in the file:  
```
$ awk '{ if (length($0) > max) max = length($0) } END { print max }' geeksforgeeks.txt
13
0
```
5) To count the lines in a file:  
```
$ awk 'END { print NR }' geeksforgeeks.txt 
3
```
6) Printing lines with more than 10 characters:  
```
$ awk 'length($0) > 10' geeksforgeeks.txt 
Tarun    A12    1
Praveen    M42    3
```
7) To find/check for any string in any specific column:  
```
$ awk '{ if($3 == "B6") print $0;}' geeksforgeeks.txt
```
8) To print the squares of first numbers from 1 to n say 6:  
```
$ awk 'BEGIN { for(i=1;i<=6;i++) print "square of", i, "is",i*i; }' 
square of 1 is 1
square of 2 is 4
square of 3 is 9
square of 4 is 16
square of 5 is 25
square of 6 is 36
```