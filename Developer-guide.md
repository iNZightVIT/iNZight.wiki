# Welcome to the iNZight wiki!
This is a developer guide for a quick idea of how the current programming structure comes from.
This includes some ideas of object-oriented programming and functional programming discussion (the core is modify-in-place and copy-on-modify), where we used these two and why we used them there properly.

## The Basic Difference from complier/byte-code/Imperative programming to R
### complier and interpreter
I shouldn't be the correct guy to talk this here. However, if you are also lack of computer science background like me, I am happy to share something that I touch before when I try to write different parts of this app.

A naïve classification would be R using interpreter whereas Java, etc. using complier (some functional programming like LISP also uses compiler; R 2.14.0 version started to use complier to generate byte-code in the base function written in R code; many basic functions used pre-compiled C/C++ functions in R.). For GUI, complier mechanism provides a really helpful check and also the essential --- inheritance and reference marking before running time. I am not a computer scientist; what I saw is thousands of success project using compiler style to build their GUI app successfully. This mechanism (complier) ensure the variable binding would not be conflict and easy to be find across function/environment before the running time, the compile process will automatically test the possibility wrong.

R is more closing to functional programming (they suggest you to write functional programming but some packages provide you to touch the S3/S4/R5 or even prototype object-oriented system), interpreter plays a important role for normal R user than compiler did. However, this is often not a good tools for a real big GUI program. The basic character in GUI I think is the reference, this can be a benefit if you are a high experience CS guy or may be a potential threaten when your first language is R. Reference can save us many times to cope with cross functional environments problem, which always promise us to find the correct place of the variable sitting. In R, copy-on-modify, not modify-in-place, is the first principle. And you may also familiar with lexical scoping. We have done some ways to fix this, and work well so far. 

In summary, complier/Imperative programming encourage user to use modify-in-place whereas functional programming encourage user to use copy-on-modify. 

If you find they (code/program) are wrong please forgive the embarrass that we are not using the most proper tool to do the task.


### Reference semantics, lexical scoping and Mutable stage
I think this is the most important thing when you are trying to understand the advanced level of R. Hadley advanced R website gives a really precise explanation, you should check the two links first.

function:    http://adv-r.had.co.nz/Functions.html

environment: http://adv-r.had.co.nz/Environments.html

modification: http://adv-r.had.co.nz/memory.html#modification

Basically, R is using lexical scoping system and copy-on-modify. Every object/value passed as an argument in a function will be created a copy in this environment once they have been used. This garbage will automatically be cleaned once this function end. **This implies we can't easily use the default setting in R to achieve mutable object**. In GUI design, amounts of code are used for mutable variable/value input/output. We need a way to create mutable stage object. Meanwhile, lexical scoping can't easily to find object/value/variable across different function environment, example will show below:

### situation 1: lexical scoping allow us to print 1 from this code
`a <- 2 `

`g <- function() {`

`  a <- 1`

`  h <- function() {`

`    print(a)`

`  }`

`  h()`

`}`

`g()`
 
### situation 2: cross functional environment, print outcome is 2
However, the below is not straight forward:
`
a <- 2


g <- function(){

  a <- 1

}

g()

h <- function(){

  print(a)

}

h()
`
In GUI design, situation 2 is more high demand than situation 1. Situation 1 is the default setting from R. This  again is the reference problem. The next chapter I will give a more fully explanation of how different task requirement force us to use different strategy. 

Also, gWidget is the main source we used to create Gtk GUI in R. There are two version of gWidgets. iNZight V1 and VIT are using gWidget, iNZight V2 is using gWidget2. Most of the function share the same names between two version but have some slightly different. I will give a explanation later (_Chapter:The comparison of iNZight V1, V2 and even V3 discussion_).

## where we have used object-oriented programming and that we have used functional programming and why



## the comparison of iNZightVIT V1, V2 and even V3 discussion.

