![](https://media.licdn.com/media/gcrc/dms/image/C4E12AQE-J8Omr6q-PQ/article-cover_image-shrink_720_1280/0?e=2123344800&v=beta&t=I_I0248oL68rrhngpBCFl1yQfMaO-bIO0espDON8U0c)

# The Cells
At the time of writing this article, there are seven different types of cells; three herbivores, two carnivores, a vulture and a tree-type cell. Note that the herbivores don't feed on trees. Apart from the difference in what each cell regards as a food source, cells also use different methods to acquire the food. The "breeds" are: HuntClosest (HC), HuntFirst (HF), HuntLargest (HL), Leech, Predator, Vulture & Tree. The first three hunt down sugar tiles (ie. small plants) that have different amount of food in it (1-10). HC, as it's name implies, will simply go for the closest sugar tile it can see whereas HF will iterate over it's field of vision (FOV) in the traditional way two-dimensional arrays' indexes are accessed (left to right, top to bottom). HL will look over it's entire FOV and go for the largest source in sight. Note that it will stop looking if it finds a source with 10 food in it.
# Mutation and Evolution
No simulation of life would be interesting without giving the actors the ability to change over time. I've given all my cells identical attributes which are as follows:

`vision, speed, efficiency, bite size, trail size`

I have modelled mutation in CellSIM to be similar to Darwin's Theory of Evolution; adapt or die. There is a certain energy threshold that when reached, it will cause any one cell to use 70% of it's energy to divide itself. The copy of the cell will be nearly identical to the parent cell; it will gain a very slight advantage in one of those attributes. I was curious to see how one breed's evolution would affect the other breeds given that they are dependant.
# Breed Dependency
![](https://media.licdn.com/dms/image/C4E12AQEZN58-GEqbjQ/article-inline_image-shrink_1500_2232/0?e=2123344800&v=beta&t=7fops_w422r5kuZdQpUw9sh0u-Gch9d4dUCE_1rBhz8)

I have observed breed dominance. A certain breed's dominance over the world will most definitely affect other breeds - as is the case in the real world. A lot of sugar tiles will give rise to many herbivores, which will in turn allow predators to grow in numbers. This will give vultures a great source of food. Note that vultures spawn a source of 10 food every time they consume a dead cell, thus increasing the amount of food for herbivores in the world.

Apart from food being available, a great effect on breed dominance has the breed's mutation path. Depending on which attributes were increased through mitosis, a breed dominance might come in the form of a flash (great spike in numbers followed by a rapid decline due to the world's reaction) or true dominance (the breed has evolved into a form that can survive the world's natural reaction to it's increased population).

In the future I hope to add more behaviours and/or breeds to give the simulation more depth.