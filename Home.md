# Lab 10 Report - Data Informatics

Date: 3/28/2024

## Summary

The purpose of this lab was to introduce the python coding language. After learning and practicing with a number of commands, including input() and open(), the main project within the lab was to write a function to reverse the order of an input string.

Your function will take an input string and return an output string. Before the loop begins the output string will be initialized as the empty string. Then, using the for loop, characters will be read from the input string and pre-pended to the output string, reversing the input.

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

Overall, this lab provided a 