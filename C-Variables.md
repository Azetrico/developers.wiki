# Variables in C
Creating a variable in C is quite simple, with the easiest variable to create being an integer, so let's start with integers! 

## Integer (`int`) Variables
The first type of variable, and the easiest type of variable, is an integer or int variable, which is a number without any decimals.

(`2` is a valid integer but `2.1` is not)

To define an int variable, use 
```c
int my_int = 1; /*Replace 1 with the number you want, of course!*/
```

Most modern (64-bit) computers can handle numbers from `–9,223,372,036,854,775,808` to `9,223,372,036,854,775,807`, which is pretty big, but you should be aware of this!

## Float (`float`) Variables
The second type of variable we will learn about are float ('float') variables, which is a number that can contain decimals (`float my_float = 2.1` is valid)

They are referenced in a `printf` using `%f` (ex. `printf("My float is %f", my_float);`)

You might see some extra 0s at the end while printing a float, but don't worry about that for now!

## Char ('char') Variables
The last type of variable we will learn about today is a `char` variable, which is also known as a string!

Char variables can store text (strings)

The easiest way to define a variable is `char * my_char = "text goes here";`

Doing this will create a variable named `my_char` with the string "text goes here"

# 🥇 Horray! You have completed this tutorial on variables!