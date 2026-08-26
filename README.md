# **ECE-2112-PA-1**
**Made by: Abigail T. Macdon | 2ECE-B**

This repository contains the contents of the *Programming Assignment 1* for the course subject **"Advanced Computer Programming and Algorithms"** for the First Semester of A.Y. 2026-2027. 

It includes three Python problems based on **Module 1 - Base Computing with Python** which are the following:

  **A. Word Rotation Problem**
  
  **B. Username builder Problem**
  
  **C. Bookend Swap Problem**

# **A. Word Rotation Problem**
Create a function that accepts a non-empty string and moves the first character of a word to the end while still keeping all other characters in original order.

The following string operations were used in this problem:

• **`rotate_word()`** - a function that accepts a non-empty string, in which this case is a **`text`** and returns the given modified string.

• **`text[1:]`** - this is one of the examples of using a string slicing as the **`1`** represents the "y" in the given string and the **`:`** means that we need to specify the range, in this case all of the succeeding characters including the first character.

**EXAMPLE:**
```text
python -> ython
012345 -> 12345
```

• **`text[0]`** - in this case, this uses a string indexing in which shows that the first character or the **`0`** index in the text will be moved at the very end of the string

**EXAMPLE:**

``` text
python -> ythonp
012345 -> 123450
```

• **`+`** - this is a string concatenation operator that combines the two strings into one string.

**EXAMPLE:**

```python
return text[1:] + text[0]
```

will now become like this:

``` text
"ython" + "p" = ythonp
```

• **`print()`** - this now will display the returned result to the user so it can show the output of each test.

# **B. Username Builder Problem**
In this problem, the username builder converts all the given first and last names to lowercases, removes the space between them, and joins them with one period (.), in order to create a username.

The following string operations were used in this problem:

• **`make_username()`** - this is a user-defined function created for this problem. In this case, it accepts two strings named **`first_name`** and **`last_name`**. 

• **`.lower`** - it is a string method that converts all uppercase letters to lowercase letters.

```text
"AdA" -> "ada"
```

• **`.replace`** - this is also a string method that replaces one part of a string with another. In this particular problem, it needed to remove the space, so, the **`" "`** represents a space and **`""`** shows that there should be no spaces available.

**EXAMPLE:**

```text
"Ada Lovelace" -> "AdaLovelace"
```
• **`.`** - as it is a username, a period between the first and last names is used to differentiate the two.

• **`+`** - this was also used as the previous one, a string concatenation operator to combines the processed lowercased first names, period, and lowercased last names.

**EXAMPLE:**

```python
return first_name + "." + last_name
```

• **`print()`** - displays the results of each tests case.

It should show the output of names like this after you shift + enter it:

```text
Ada Lovelace -> ada.lovelace
```

# **C. Bookend Swap Problem**
This function is also a user-defined function that unpacks a list of three variable that uses a list concatenation operation to make a function that exchanges the first and last elements of the variable while making sure to keep the original order of the middle variables.

The following string operations were used in this problem:

• **`swap_bookends()`**

• **`first, *middle, last = items`** - this shows that the list is separated into three parts:

  - `first`: this stores the first element.
  - `*middle`: has the elements between the first and last. It has asterisk because the middle elements could have more than one element in the list.
  - `last`: this stores the last element.

• **`[first]`** and **`[last]`** - the first and last element have square brackets to make them into a list.

• **`middle`** - the middle does not have a bracket as it is already a list.

• **`+`** - this concatenation now joins the three list together.

• **`print`** - after all of it, with the help of print functions it displays the result of the new lists.

**EXAMPLE:**
```text
[1, 2, 3, 4, 5, 6]

[first] = [1]
middle = [2, 3, 4, 5]
[last] = [6[
```
this will be the output after combining them all:
```text
[6, 2, 3, 4, 5, 1]
```

Thank you for reading!

To see the detailed and main python program for Programming Assignment 1, please click this link:
**https://github.com/abigailmacdon/ECE-2112-PA-1/blob/main/Problem%20Assignment%201.ipynb** and download. Open on Jupyter Notebook, then run all the cells. 

**README file Version History:**

August 23, 2025:
  - Initial README output uploaded.

August 25, 2025
  - Draft README file.

August 26, 2026
 - Finalization of the content on README file.
