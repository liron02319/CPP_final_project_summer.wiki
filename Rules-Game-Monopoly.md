# CPP_final_project_summer
# Final project - Monopoly
The final project is a version of the familiar and well-known game "Monopoly". Monopoly is a board game that contains 2-8 players and is based on the business world. In this project you will realize a version of the game intended for 2 to 8 players playing through the same computer.


## The Rules of the game
The game consists of a board containing 40 squares surrounding it, each square can represent a street, train lines, special squares and more. Below we will detail the different types of slots.


### the board slots
As you know, the board is divided into 40 different slots where in each slot the player can perform different actions. You have to build a dynamic board that allows adding more slots to the game. The requested format is according to the following table: https://shorturl.at/T3HfV

#### streets
The street square belongs to any color group out of 8 possible color groups. Each street has a name, price, rental cost, house price and rental price with a house and also rental price with a hotel. A player can build a house on any street only if he owns all the streets belonging to the same color group. When a player lands on a street belonging to another player, he is obligated to pay him rent according to what is built on that street - if the street is empty (ie without a house) the player will pay the rent for that street, but if the street contains a house, the player will pay the rent according to the following rules: the rent increases 2x with each additional house. That is, the rent is: the rent of one house, multiplied by 2 (the number of houses minus 1). If the street contains a hotel, the player will pay the rent with the hotel. The types of colors, the names of the streets and the prices are at your discretion.


##### building houses
As a reminder, a player can only build a house on a certain street if he owns all the streets belonging to the same color group. You can purchase up to 4 houses per street and then also a hotel according to the following rules:

* To buy another house, the player must build the same number of houses in the other color groups (ie, let's say I have 2 streets belonging to the same color group and in one I built a house and in the other I didn't. It is not possible to build another house on the first street, until a house is built on the second street).
* An additional house can be built for the price of a normal house (meaning if the cost of building a house is NIS 100, then the cost of each additional house will also be NIS 100).
* A hotel can only be built after 4 houses have been built on the same street. The price of the hotel is the price of 4 houses + NIS 100.


#### trains
The game has 4 trains, one train on each side of the board. The cost of each train is NIS 200. When a player lands on another player's train, he will pay him a tax according to the number of trains of the player he landed on:

*  One train - 50 shekels
*  2 trains - 100 shekels
*  3 trains - NIS 150
*  4 trains - NIS 200


#### special slots
The board contains special slots of different types.

* Surprise slot - if the player lands on this slot he gets some kind of "surprise", for example a get out of jail card or a credit to the account. The surprises must be dynamic - meaning that additional surprises can be created all the time. You have at your disposal an example of surprises that can appear in the game in the monopoly_chance_cards.txt file.
 * "Free parking" slot - if the player lands in this slot, he ends his turn and passes it to the next player.
 * Tax slots - if the player lands on slots of this type, he pays a tax of NIS 100.
 * "Go to jail" slot - if the player lands on this slot, he goes to jail and plays according to the rules of this slot.
 * The electric company and the water company - the board contains 2 slots for the water company and the electric company. The cost to a company is NIS 150 and if a player lands on such a slot that is owned by another player, he must pay that player the amount of the roll multiplied by ten.

#### Jail (the prison)

A player can go to jail only if he landed on the "go to jail" square or received 3 times in a row "double" in the rolls of the dice. The player is in prison for 3 turns during which he can try to get out of prison in the following ways:

 * use the get out of jail card (which you get from the surprise box).
 * Pay a fine of NIS 50.
 * roll the dice and get a "double".

If 3 turns have passed and the player has not been able to get out of jail, he must pay a tax of NIS 50 and then he gets out of jail.




### the game progress
Each player starts the game with 1500 shekels and in turn rolls 2 dice and moves on the board according to the result of the roll and according to the following rules:

  * If the player lands on a free street, he can purchase that street.
 *  If the player passed the starting slot, he receives NIS 200 to his account.
  * If the player lands on a special slot, he acts according to the rules of that slot (for example, if he lands on a tax payment slot, the player has to pay tax from the account).
  * If the result of the roll is "double" the player gets another turn to play. If he got a "double" 3 times in a row, he goes to jail according to the rules of "go to jail".
 *  If the player lands on another player's property he must pay him rent/tax according to the rules of the slots.
 *  If a player cannot afford to pay an additional tax he is "bankrupt" and exits the game. If the player goes bankrupt because of a debt to any player, all of that player's assets (including the money) go to the player who owns the debt. If the debt is to the bank, the ownership of the streets is erased.

If the player lands on any slot that is not "go to jail" or "free parking" the player can build houses on his property according to the rules of the game



### win the game

A player can only win the game if one of two things happen:

  *  All other players went bankrupt.
   * The player owns 4000 shekels.

