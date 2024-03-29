# Lab 10 Report - Data Informatics

Date: 3/28/2024

## Summary

The purpose of this lab was to introduce the Python programming language. After learning and practicing with a number of commands, including input() and open(), the main project within the lab was to write a function to reverse the order of an input string. This was done by initializing the output string as an empty string. A for loop was then used to read characters from the input string and add them to the front of the output string, and the output string is returned. 

## Code
``` python
def reverse(instring):                            
    backwardslongline = ''                        # initialize output string as an empty string
    for x in instring:                            # iterate through each character of input string
        backwardslongline = x + backwardslongline # adds the next character of the string to the beginning of backwardslongline
    return backwardslongline                      # return backwardslongling as output of reverse function

# Call the reverse function to test on a given string
reverse('bananas')
```
Open [Anaconda Notebook](https://anaconda.cloud/share/notebooks/9ad6ac82-4913-428e-938e-80a343765fe4/overview) or download lab file in depository to run code.

## Conclusion

This lab provided an introductory Python coding challenge in which we were able to apply the commands learned and discussed in the related lecture. The end goal of the lab was to write a function that could return an input string in backwards order. With the code shown above, the function is able to effectively return the input string in reverse order, as intended. This practice with Python has the opportunity to prove useful in a variety of applications, including web design and data analysis. Python is a relatively simple programming language, making it optimal for writing concise and digestible code. This has led to it has becoming one of the most popular languages, and it is frequently used by both programmers and non-programmers alike. 