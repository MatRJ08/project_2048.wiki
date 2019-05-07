## 1) Description of the project
Upgraded version of the game 2048, where the user can select the numeric that he want the numbers to show up. The game also have a local leader-board. The game have some basic rules.


## 3) Algorithms

### 3.1) Detect the keyboard

For the keyboard detector is used pygame. After the game confirms that you can use your nickname (explained in 3.), pygame are going to init.
The game  create a really small window that only is used for the keyboard detection. This first detect if you press a key, after that, if you press some arrow or one of the WASD keys, is going to move all the numbers in that direction.

### 3.2) Moving the numbers
When the game already know which arrow did you press, it's going to check all the positions of the 2 dimensions array, and store in another array all the numbers that aren't "0". After that, it proceeds to move the numbers. If you want move to the right of to the left 

### 3.?)You win if some of your numbers/blocks reach 2048
The game detects when 

### 3.?)You louse when you cant move or when you overpass the 5:00 of game-play 