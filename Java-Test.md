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