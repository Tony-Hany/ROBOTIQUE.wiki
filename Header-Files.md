# Introduction
A header file in C programming language is a file that contains declarations of functions, macros, and data types used in a program. These declarations are used to inform the compiler about the properties of the functions, macros, and data types before they are used in the code.
# Include Guard
The header file starts with an include guard, which is a preprocessor directive that prevents the file from being included more than once in the same source code file. The include guard uses a unique identifier, which is typically the name of the header file in all caps with an underscore and the letter 'H' appended to it.
>### Code Template
>Example of the implementation of the include guard
> ```c
>#ifndef HEADER_FILE_NAME_H
>#define HEADER_FILE_NAME_H
> /*HEADER FILE*/
>#endif
# C++ Compatability
The #ifdef __cplusplus and #endif directives are used to declare the header file's content as C++ code if the file is being compiled as C++. This ensures that the C++ compiler understands the code in the header file correctly.
>### Code Template
>Example of the implementation of the code
> ```c
>#ifdef __cplusplus
>extern "C" {
>#endif
>/* Declarations of functions, macros, and data types */
>
>#ifdef __cplusplus
>}
>#endif
# Function Declarations

>### Code Template
>Function declarations in header files typically include the following information:
> ```c
>/**
> * @brief   Brief description of the function.
> * 
> * @param   Parameter description (if applicable).
> * 
> * @return  Return value description (if applicable).
> *
> * \warning Important considerations (if applicable) 
> */
>void function_name(parameter_type parameter);

Using the above syntax will help programmers when using the functions as will have an easy explanation on why and how to use them.

# Important Lists
We should also mention that the header files is where a programmer should create his/her enumeration types. This can be done as follows:

>### Code Template
>Function declarations in header files typically include the following information:
> ```c
>typedef enum {
>    Option1,
>    Option2,
>    Option3,
>    Option4,
>} type_name;

This can be very usefull if you want the programmer to pass a ```type_name``` to the function, so basically a Option1,2,3 or 4.


