# Welcome to the iNZight wiki!
This is a developer guide for a quick idea of how the current programming structure comes from.
This includes some ideas of object-oriented programming and functional programming discussion, where we used these two and why we used them there properly.

## the basic difference from complier/byte-code programming to R
### complier and interpreter
I shouldn't be the correct guy to talk this here. However, if you are also lack of computer science background like me, I am happy to share something that I touch before when I try to write different parts of this app.

A naïve classification would be R using interpreter whereas Java, etc. using complier (some functional programming like LISP also uses compiler; R 2.14.0 version started to use complier to generate byte-code in the base functions; basic functions used quite a lot pre-compiled C/C++ functions in R.). For GUI, complier mechanism provides a really helpful check and also the essential --- inheritance and reference marking before you run the code. I am not a computer scientist; what I saw is thousands of success project using compiler style to build their app successfully. 

R is more closing to functional programming (they suggest you to write functional programming but some packages provide you to touch the S3/S4/R5 or even prototype object-oriented system), interpreter plays a important role for normal R user than compiler did. However, this is not a good tools for a real big GUI program. The basic character in GUI I think is the reference, this can be a benefit if you are a high experience CS guy or may be a potential threaten when your first language is R. Reference can save us many times to cope with cross functional environment problem, which always promise us to find the correct place of the variable sitting. In R, copy-on-modify, not modify-in-place, is the first principle. And you may also familiar with lexical scoping. We have done some ways to fix this, and work well so far. 

If you find they (code/program) are wrong please forgive the embarrass that we are not using the most proper tool to do the task.


### reference and lexical scoping
I think this is the most important thing when you are trying to understand the advanced level of R.


## where we have used object-oriented programming and that we have used functional programming and why



## the comparison of iNZightVIT V1, V2 and even V3 discussion.

