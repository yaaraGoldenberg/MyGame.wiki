# Welcome to the MyGame wiki!

![image](https://user-images.githubusercontent.com/44780644/50993262-e3b67380-1521-11e9-868a-886ab804f566.png)

We would like to create an algorithm that is similar to the famous algorithm dijkstra.
In order for the algorithm to work best we will create number of functions that we will explain now:

### The first function is boxesPoints:
This function finds all the points that are not in another box.
When we calculated the path to where we want to go to, we need to know all the options we can use. 

### The second function is IsCut:
In this function we calculated if the line from where we are to where we want to go is cuts any of the boxes side.
We want to know if the path to next location goes through one of the boxes, so we will create this function.

### The third funcion is Neighbors:
In this function we find all of the box corners that the point cant go to without cutting a side of one of the boxes.  
We want to know all the boxes corners that our player could go to without go through one of the boxes, so we will
create this function.

### The fourth funcion is Closest:
In this function we would like to calculate the closest fruit or the closest packman to the player.
We want to know which fruit or Pacman is closest to the player considering the distance between them and whether
there is a box in their way.

### The fifth function is ClosestGhost:
In this function we check whether there is a close ghost to the player.
We would like to know if there is a ghost about a meter away from the player, so we will
create this function.

### The sixth function is stillThere:
In this function we check whether the point to which we go is still in the same place.
We would like to know if the location of our next point is still the same, so we will
create this function.

### The seventh function is playerStartPoint:
In this function we randomly select the player's initial position.
We would like to determine the player's starting position to be one of the fruits location, so we will
create this function. 

### The eighth is path:
In this function we wuold like to use all of the functions above so we could activate the dijkstra algorithm.
We want to activate dijkstra algorithm considering all the functions we will create.


Or Shemesh & Yaara Goldenberg.