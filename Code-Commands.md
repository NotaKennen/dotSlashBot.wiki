# Commands in the compiler
### These are all the commands that you can use when running programs, also including a small explanation of them

_Arguments with () are optional, arguments with [] are mandatory._

* respond (VAR) [Text/Variable]
> Leaves a response to be sent at the end of the execution of the script. Using the VAR in the middle, will print out the result of a variable instead of a text

* var [variable name] [variable value]
> Assigns a value to a variable. Unlike most programming languages, you don't need the '=' symbol.

* math [variable] [value 1] [operator] [value 2]
> Will do some simple math stuff, and afterwards store the result into the '[variable]'

* if [operator 1] [condition] [operator 2] [line] (else-line)
> Conditionals, if the value is true, goes to '[line]', else it'll go to '(else-line)'. The conditional symbols are just like Python's

* goto [line]
> Skips all lines and jumps to any line in the program.

* request [variable] [request type (usually 'get' or 'post')] [address] (decoding type)

* random [variable] [minimum] [maximum]

* quit 