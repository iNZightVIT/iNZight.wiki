# Welcome to the iNZight wiki!
This is a developer guide for a quick idea of how the current programming structure comes from.
This includes some ideas of object-oriented programming and functional programming discussion (the core is modify-in-place and copy-on-modify), where we used these two and why we used them there properly.

## The Basic Difference from complier/byte-code/Imperative programming to R
### complier and interpreter
I shouldn't be the correct guy to talk this here. However, if you are also lack of computer science background like me, I am happy to share something that I touch before when I try to write different parts of this app.

A naïve classification would be R using interpreter whereas Java, etc. using complier (some functional programming like LISP also uses compiler; R 2.14.0 version started to use complier to generate byte-code in the base function written in R code; many basic functions used pre-compiled C/C++ functions in R.). For GUI, complier mechanism provides a really helpful check and also the essential --- inheritance and reference marking before running time. I am not a computer scientist; what I saw is thousands of success project using compiler style to build their GUI app successfully. This mechanism (complier) ensure the variable binding would not be conflict and easy to be find across function/environment before the running time, the compile process will automatically test the possibility wrong.

R is more closing to functional programming (they suggest you to write functional programming but some packages provide you to touch the S3/S4/R5 or even prototype object-oriented system), interpreter plays a important role for normal R user than compiler did. However, this is often not a good tools for a real big GUI program. The basic character in GUI I think is the reference, this can be a benefit if you are a high experience mainstream OO guy or may be a potential threaten when your first language is R. Reference can save us many times to cope with cross functional environments problem, which always promise us to find the correct place of the variable sitting, both in memory and in Hash Table. In R, copy-on-modify, not modify-in-place, is the first principle. And you may also familiar with lexical scoping. We have done some ways to fix this, and work well so far. 

For short, complier/Imperative programming encourage user to use modify-in-place whereas functional programming encourage user to use copy-on-modify. 

If you find they (code/program) are wrong please forgive the embarrass that we are not using the most proper tool to do the task.


### Reference semantics, lexical scoping and Mutable stage
I think this is the most important thing when you are trying to understand the advanced level of R. Hadley advanced-R website gives a really precise explanation, you should check the links first.

function:    http://adv-r.had.co.nz/Functions.html

environment: http://adv-r.had.co.nz/Environments.html

modification: http://adv-r.had.co.nz/memory.html#modification

Basically, R is using lexical scoping system and copy-on-modify. Every object/value passed as an argument in a function will be created a copy in this environment once they have been used. This garbage will automatically be cleaned once this function end. **This implies we can't easily use the default setting in R to achieve mutable object**. In GUI design, amounts of code are used for mutable variable/value input/output. We need a way to create mutable stage object. Meanwhile, lexical scoping can't easily to find object/value/variable across non-parent function environment, example will show below:
```R
### situation 1: lexical scoping allow us to print 1 from this code
a <- 2 
g <- function() {
  a <- 1
  h <- function() {
    print(a)
  }
  h()
}
g()
```
`g` function generate itself environment, and the calling environment of `h` function is here, thus, using `parent.frame` of `h` will return `g` environment. `a <- 1` will be the first match when we call `h`. However, the below is not straight forward:
```R 
### situation 2: cross functional environment, print outcome is 2
a <- 2
g <- function(){
  a <- 1
}
g()

h <- function(){
  print(a)
}
h()
```
If we have used `<<-` rather than `<-/=` we can update the `a` value to become 2 but violate the global variable `a` in global environment. In GUI design, situation 2 is more high demand than situation 1. Situation 1 is the default setting from R. This again is the reference problem. The next chapter I will give a more fully explanation of how different task requirement force us to use different strategy. 

Also, gWidget is the main source we used to create Gtk GUI in R. There are two version of gWidgets. gWidgets1 is using S4 inside whereas gWidgets2 is using S3. Most of the function share the same names between two version but have some slightly different. I will give a explanation later (_Chapter:The comparison of iNZight V1, V2 and even V3 discussion_).

## where we have used object-oriented programming and that we have used functional programming
1. iNZightVIT: gWidgets + R5

2. iNZight V1: gWidgets + env.object 

3. iNZight V2: gWidgets2 + R5

Currently, we are using gWidgets1 and gWigets2 in the same time (iNZight VIT + V2). The reason for not changing iNZightVIT to gWidgets2 is no time for this. 

Notice, env.object is using the `new.env()` to create a separate environment object which has the reference semantics and being introduced in environment link above.  

### Why --- the necessity in GUI passed-by-reference and When we not using it.
In GUI design, pass-by-reference promises us to only send memory address to different places rather than create a copy/clone. For big size data, this is a straight forward way to avoid memory leak. Any program with automatically garbage clean will affect a lot when memory leak. We are not too scaring this problem in iNZight but we are using the other benefit from pass-by-reference. One can then modify-in-place in somewhere that object not sitting. A simple example below shows a daily task in GUI:
```
modify <- function(x) {
  x$a <- 2
  invisible()
}
x_e <- new.env()
x_e$a <- 1
modify(x_e)
x_e$a
#> [1] 2
```
The `modify` is a function that will update `a` value such as data manipulation task modifying a object in a submenu window and this automatically update the value through all the other windows (Windows here can be parent or nonparent, i.e., parent class and its subclass or different independent classes). In a complex situation, we don't need extra code to achieve updating in functional programming but this happens implicitly and requires a extra care.   

For module design, I would like to make sure user click the button to open a window and the window itself only contains the current stage of data, which is no matter what the later change of our data the data in model fitting and time series, etc. should be the same as the data when we activate the module. I allow a copy in these modules to protect any possible change in the iNZight Base environment will affect the outcome of our data. Also, this can save a lot code for describing class if we have a clear vertical layer structure in sub module. 

A extra list here is describing some possible term I used that may be confused you.
iNZight Base: including data manipulation menu, graphics, etc.

iNZight Module: Advanced analysis modules such as modeling fitting and time series, MR, etc. You may also check the github iNZightModule repository.

In short, we are on purposely allowing iNZight Base environment to be high interactive where someplace changes all the others change whereas the iNZightModule will always make a copy once we call that module to ensure the data stage being lock in that calling time, and thus any changes between modules will not affect themselves respectively, changes happen in their own place.

## the comparison of iNZight V1, V2 and even V3 discussion.
### V1
In iNZight V1 version, previous developer used environment to act reference semantics. The syntax is following:
```R
modify <- function(x) {
  x$a <- 2
  invisible()
}
x_e <- new.env()
x_e$a <- 1
modify(x_e)
x_e$a
#> [1] 2
```
For short, using environment only gives us a fastest way (THIS < S4 < R5) to modify-in-place. Modify-in-place character is widely using in object-oriented system but using this we lack the other benefit from object-oriented programming (CLASS,etc.). The iNZight V1 version was using extensively e$ symbol (`e <- new.env()`) to storage almost every functions, variables and values. We thought this is not efficient (not too verbose but without CLASS in OOP) and also has conflict to the default lexical scoping. Usually, lexical scoping gives us a clearer path to find/read variables in enclosing environment. We consider V1 method (constructing a particular environment object by `new.env()` then pass this object to entry different layers or inside different functions) hard to debug or do independently test for the follower developer, we then decided to build in a new way.   

### V2
Honestly, V2 is not perfect. At that moment, we are facing several problems:

1. switching gWidget to gWidget2 (gWidget author give up and recreate gWidget2) 

2. constructing the iNZight modelfitting module

3. updating the iNZight base/graphics functionality (due to the problem in gWidget) 

What V1 did is not generally good in this stage, the V1 method even make developer hard to split the code into small piece to build and test. The following questions are essential requirement when we decide what kind of ability we should trade-off.

0. How we build the mutable stage in the code?

1. Do we need Class and its inherits？

2. Do we want the code to be complex, structural (like Java generic/C++ template) and double way (data used as input to one object, and this object output can use to update its input data, in JS, this is like double-bind)  or simple, fast and single way (only read data and then return image of tranformed or subset of data, no big requirement to be **synchronization** or write onto the data source) 

The project was planned as these:
1. I (Junjie Zeng) suggested to change to a more easy-read syntax. I took charge in the ModelFitting and TS.
2. Macro Kaupa suggested to use RC to mimic the MVC structure like in Java. He took charge in iNZight Base.

In my situation, the priority is to build a usable, robust enough and easy debug style for modelling fitting. I decided to use the default functional programming idea --- closure to create mutable stage. The detail you can read here:

Functional programming---Section “Mutable stage”: http://adv-r.had.co.nz/Functional-programming.html#closures

What I did is extensively rely on "<<-" to achieve assigning value to target variable in the parent calling environment. Because the interactive requirement in modelling fitting and time series module is not big (seldom times we need to use `<<-` which is return/write value to the last environment), so I can write less code, spend less time and consistent syntax like normal R did to write the function and focus the outcome on each environment. Notice here, I also use some functions provided by gWidget2 to achieve some hard reference (these functions are `svalue()`, `tags()`; you may see svalue extensively in the code. I am not too like to use `tags()` in gWidget because it allows you to write you program horizontal increase (Classes) not vertical increase （environments/functions layers）, R is stronger in vertical way in default. I think we should always try to find way to achieve parent-child struture not CLASSES).

I have solved the question 0 above, then we discuss question 1 and 2. There is no too big issue to use CLASS in the design of modelling fitting and time series module. Although I can use or I should use, at that moment, we have a time pressure to build model fitting module. Conservatively, there was seldom R users using R5 system; it may describe pretty well but nobody can answer us in University of Auckland quickly if we were too rely on R5. Thus, I decide not using R5 in this stage. 

Hadley did say the following:
> Modifying values in a parent environment is an important technique because it is one way to generate “mutable state” in R. Mutable state is normally hard because every time it looks like you’re modifying an object, you’re actually creating and then modfiying a copy. However, if you do need mutable objects and your code is not very simple, it’s usually better to use reference classes.

> If you’ve programmed in a mainstream OO language, RC will seem very natural. But because they can introduce side effects through mutable state, they are harder to understand. For example, when you usually call f(a, b) in R you can assume that a and b will not be modified. But if a and b are RC objects, they might be modified in the place. Generally, when using RC objects you want to minimise side effects as much as possible, and use them only where mutable states are absolutely required. The majority of functions should still be “functional”, and free of side effects. This makes code easier to reason about and easier for other R programmers to understand.

For macro's task, iNZight Base is the graph windows which require to reactive immediately to the data manipulation and visualization and automatically update value and graphics according to user behaviors. This is relied heavily on the "side-effect" part in object-oriented programming. R5 should be a good choice for him to create mutable stage in a more complex scenario. The more detail you can check below:

OO--- RC: http://adv-r.had.co.nz/OO-essentials.html#rc

You can also see the main panel, menu, submenu and subsubmenu are well structured because of R5. Classes can be defined as menu and its child submenu, etc. The gWidgets2 author suggest us to use RC and the final result is convincing.

So far, I have tried to display the history of that time when we take decision of how to build the program. We gained some valuable experience to use R5, gWidgets2 at that time. For a point of review, I personally think protytype-based programming can efficiently manage our code in GUI (not the computation part), less verbose and more precise. However, in other hands, this is not the R suggested class system, avoiding this potential problem should put into the first place. R5 is great, particularly in the big task, for modules in iNZight such as modelling fitting, time series, MR, I think it is some kinds of too much. However, if time permit, writing in R5 keep us an consistent way of code. (iNZightVIT also using R5) 

### V3
This is according to what I discuss with Hadley wickham in 2014 R auckland meetup event, my shiny experience and some embarrass situation in iNZight MAC version currently.
For V3 discussion, Hadley suggested to use HTML/CSS/JS to replace the traditional solution of Gtk. He also used **qt base** GUI tool, he think no that good, noticing gWidget2 also provide us an interface to **qtbase**.  Benefit of using HTML/CSS/JS can be concluded as: 1. larger community so that you can solve your questions easily. 2. supporting svg graphics so that we can have a more dynamic data visualization. 3. strong compatibility, mainly avoiding the problems from MAC.
The main disadvantage is to build server. However, the iNZight Online now is running on the science IT and testing well so far. It might be the prototype of iNZight V3.  