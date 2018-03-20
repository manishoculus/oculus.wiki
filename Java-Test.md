## Q1. Modify the code below to use a more faster and easier approach
```
public class Player {
  private Weapon weapon;
  private String name;

  public Player(String name, Weapon weapon) {
    this.name = name;
    this.weapon = weapon;
  }

  public void setWeapon(Weapon weapon) {
    this.weapon = weapon;
  }

  public void action() {
    if (this.weapon.type == "knife") {
      System.out.println("Perform knife attack");
    } else {
      if (this.weapon.type == "revolver") {
        System.out.println("Perform revolver attack");
      } else {
        if (this.weapon.type == "Plasma Gun") {
          System.out.println("Perform plasma gun attack");
        }
      }
    }
  }
}
```
##### The code written above is using multiple `IF ELSE` conditions which makes it very difficult to add more conditions related to weapon.type to the code and the code processes slow as well. So I would like you to make required changes in this code so that the code can be modified easily. Basically I need this code to be written on the principal of `"open to extension, closed to modification"`

## Q2. Create a Java program to create an output based on the input provided below:
```
Example Input: AAABBAAAAABBBCCCCCCCCCAAAAA
Example Output: 3A2B5A3B9C5A
```
##### Some programming logic has to be used to produce an output as asked in the question so that it is dynamic

## Q3. Program to read log file and produce output based on analysis
```
9/24/2016 The Magnificent Seven 133min 126min Action
9/30/2016 Miss Peregrine's Home for Peculiar Children 127min 100min Fantasy
11/5/2015 Trolls 92min 40min Fantasy
11/5/2015 Doctor Strange 115min 110min Fantasy
11/19/2016 Fantastic Beasts and Where to Find Them 133min 120min Fantasy
11/12/2016 Arrival 116min 20min SciFi
```
##### Write a program that will read this log file and produce the following information:

1. An ordered list of movies watched by length
2. The average percentage of the movie that this user watches. That is, if a movie is 60 minutes long and the user watched 30 minutes of the movie, the percentage watched is 50%. What is this average over all movies watched.
3. The user’s favourite genre of movies. This is determined by first removing all movies where the user watched less than 50% of the movie then counting the movies in each genre that remains.

## Q4. Write a program to determine if an input string is a `Palindrome`

## Q5. Write a program to output the sound produced based on animal name using abstract class.
```
Example input(Animal Name): Dog
Example output(Animal Sound): Woof

Example input(Animal Name): Cat
Example output(Animal Sound): Meow

```
##### You can use 5-6 static animals for this. This program should use error handling as well in case the input animal is not in the code library.

## Q6. Answer the following Puzzle with a valid logic.
You have a set of 3 light switches outside a closed door. One of them controls the light inside the room. With the door closed from outside the room, you can turn the light switches on or off as many times as you would like.

You can go into the room - one time only - to see the light. You cannot see the whether the light is on or off from outside the room, nor can you change the light switches while inside the room.

No one else is in the room to help you. The room has no windows.

Based on the information above, how would you determine which of the three light switches controls the light inside the room?

## Q7. Please answer this puzzle:
A man has a medical condition that requires him to take two kinds of pills, call them P1 and P2. The man must take one P1 pill and one P2 pill each day, or he will die. If he takes more than 1 pill of the same kind per day, he will die. Both pills look exactly the same (same weight, color, shape, size, etc…;).

The pills are taken by first dissolving them in water.

One day, as he is about to take his pills, he takes out one P1 pill from the P1 jar and puts it in a glass of water. Then he accidentally takes out two P2 pills from the P2 jar and puts them in the water. Now, he is in the situation of having a glass of water with three dissolved pills, one P1 pill and two P2 pills. Unfortunately, the pills are very expensive, so the thought of throwing out the water with the 3 pills and starting over is out of the question.

How should the man proceed in order to get the right quantity of P1 and P2 while not wasting any pills?

## Q8. Tell me about a past situation where you had to juggle multiple projects with competing deadlines.
## Q9. You’ve just picked up a call from a customer who claims to have not received his shipment, even though UPS confirms it was delivered. What do you do?
## Q10. A customer has just posted a negative review to the company’s Facebook page and you’re in charge of responding. How do you handle it?
