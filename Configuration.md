The functions are simplified. The available tags are:
### Equation
 * "linear" - this will just scale with the blocks encountered. The more this block exists, the more the factor with it
 * "constant" - this will just add the constant value each time. Doesn't matter how many
 * "log" - this will begin by giving close to the factor for a few, then quickly dropping to returning close to the floor
 * "parabolic" - this will do the opposite of log. As you add more, the return will increase greatly to the ceiling

###Constant Value
To understand this you need to know how the thing is calculated to begin with. The whole idea is factor * (equation + constant). By knowing this, the constant can be thought of as the constant in a function. Think y=mx + b. Here, the consant is b and x is the equation. M is the factor.

###Factor
This is what you should think of as the "block value". This will be multiplied by the return of the equation and the constant. So a better representation would be y=m(x + b). The reason you should think of this as the "block value" is because when the block count is zero, "x" in our representation will be 1. This is the default state or value you want to define. Let the equation scale it up or down. This factor can be negative as well. That means it will push towards negative y values so make sure to define a floor and ceiling, if you want to be nice. You can also use decimal values to expand or shrink the range of the equation.

###Ceiling
This is simply your max value. The equations can quickly outrun values you were expecting and this limits it a bit. Say you used parabolic, at some point it would start rapidly approaching infinity and you don't want your values getting that high. Its just not the best idea.

###Floor
Same as ceiling but the lower bound. Use these two together to define the area you want to use.

[Example Configuration](http://pastebin.com/b2EiSKkT)

###Video Information
[!["Click to Watch"](http://img.youtube.com/vi/ZreKydzSPDk/0.jpg)](http://www.youtube.com/watch?v=ZreKydzSPDk)
