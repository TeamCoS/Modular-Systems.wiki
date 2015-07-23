
##How it works
The idea behind the configuration of block values has changed from the past versions. The concept behind the block values revolves around one function that you fill in. When a structure is formed, it will count the total amount of each type of block. If you had 10 stone in the structure, 10 will be passed into the function assigned to that block. There are three functions for each block: speed, efficiency, and multiplicity. I'll explain how to use each later but for now know they effect those values in the completed structure.

##Editing Values
By default, the mod comes with many values already assigned to blocks. I've done my best to balance each block and for the most part all vanilla blocks have values. However, there can be a large number of blocks when more mods come into play. I've given users with OP level of 3 or above the ability to edit the values in-game without having to restart the server or have the client update anything. You can edit any block value but not the material values. The material values come into play if a block does not have a mapping in the block values but does belong to either the stone of metal material family.

To edit a value, you have two options. You can either open the blockValues.json file in the config directory of the mod, or you can type _/configureBlockValues_ into the chat and it will open the GUI for editing values.
Here is what that GUI will look like:
![Block Values Config Screen](http://i.imgur.com/hpkLuj3.png)


###<span style="color:red">**1**: Title</span>
The title will display what block you are currently editing along with what function. This will help you make sure you're configuring the right function

###<span style="color:orange">**2**: Graph</span>
This is the main attraction. This graph will display the current function that you have entered. On the Y-Axis, that is the return from the function. The floor and ceiling make up the ends of the axis. The X-Axis is how many block would be in the structure. The end value is how many you need to reach the floor or ceiling. Any more than that and the value will not change. So using the image above as an example, at 100 blocks the iron block will return 100. The meaning of the return values will be explain below as each function used them differently. This graph is your biggest tool to visualize how your values change the function. The light grey bar is the 0 of the Y-Axis and the black line is the equation.

Written below the graph is the function the values are filling in, this will also apply for section 4
* _m1_: This is the scale factor numerator. This will be divided by m2 and then used to scale the graph larger or smaller
* _m2_: This is the scale factor denominator. This along with m1 give you many options for scaling the graph. DO NOT USE ZERO FOR THIS VALUE
* _t_: This is the X Offset value. A positive value will shift the entire function to the left and vice versa
* _p_: This is the power of the function. 1 will be linear, 2 quadratic and so on. This gives you more options to the shape of the function. If you want a value to give diminishing or greater returns as the numbers increase, this is a good place to start
* _b_: This is the Y Offset. A positive value will shift the entire function up and vice versa
* _c_: This is the ceiling of the function. No matter how many blocks are in the structure, once this value is reached the return will not increase
* _f_: This is the floor of the function. This is the same as the ceiling but in reverse

###<span style="color:yellow">**3**: Control</span>
Here are the buttons to switch what function you are working on. The save button will send a packet to all client to update their values if you are on a server. The functions will save live if you're on a single player world, but it doesn't hurt to press save. If you hold the left shift button, the save will turn into a delete button. This will remove the current block from the registry and delete all functions associated with it.

###<span style="color:green">**4**: Value Input</span>
See number 2 above to see what the values mean.
Here you can edit the values of the function. It will update the graph as you enter them. The buttons will move the value by one. If you have entered an invalid value into the field, it will turn red. Please don't try to save when the text is red.

###<span style="color:blue">**5**: Block slot</span>
Place the block you want to edit here. The GUI will hold the block while you edit. When you close the GUI, it will try to put that block back into your inventory but if there is no space it will just drop in the world. 

<br>

#Functions 
So now that we've been over how to change the values, let me explain what each function means and how to best use them. Remember, the best way to see how the values work is just to try them out and see.

###Speed
This function is very simple. The value returned is how many ticks will be added or removed from the time it takes to smelt an item. A vanilla furnace takes 200 ticks to smelt 1 item. So by taking 100 ticks off, that is twice as fast. It is good practice to have more speed lower the efficiency to balance things out. So a negative speed value is a good thing and a positive is a bad thing.

###Efficiency
This is similar to speed as the value is how many ticks are added to the burn time of the current fuel. However, in this case positive is a good thing as you want things to burn longer and negative is a bad thing as it lowers your efficiency. As such, it is good practice to have better efficiency lower speed to help balance things out.

###Multiplicity
This one is very different from the other two. The return value represents how many more smelting operations occur at the same time. So if you have a multiplicity of 2, then when the arrow reaches the end two items will be smelted. These values should be much lower than then the other two and should never go negative. By giving more operations, it is good practice to really lower the speed and efficiency. As one value here can essentially double the speed the values for the other two must reflect this. Please keep that in mind when creating values.


I know this is a little complicated. There isn't really an easy way to explain it either. There is a lot of math involved and I've done my best to give you the tools to clearly see and edit the values. If you're confused, see how I've done some of the default values and just play around with it