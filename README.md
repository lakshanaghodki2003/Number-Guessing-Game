import java.util.Random;
import java.util.Scanner;

// Main Class
    public class NumberGuessingGame {
    public static void main(String[] args) {
        GuessGame game = new GuessGame();
        game.play();
    }
}
// Abstraction
abstract class Game {
    abstract void play();
}

// Encapsulation
      class NumberGenerator {
      private int number;

      public void generateNumber() {
        Random rand = new Random();
        number = rand.nextInt(100) + 1; // number between 1 and 100
    }

    public int getNumber() {
        return number;
    }
}

// Inheritance
    class GuessGame extends Game {

    NumberGenerator generator = new NumberGenerator();

    // Polymorphism (method overriding)
    @Override
    void play() {
        Scanner sc = new Scanner(System.in);
        generator.generateNumber();
        int guess;
        int attempts = 0;

        System.out.println("Guess a number between 1 and 100");

        do {
            System.out.print("Enter your guess: ");
            guess = sc.nextInt();
            attempts++;

            if (guess > generator.getNumber()) {
                System.out.println("Too high!");
            }
            else if (guess < generator.getNumber()) {
                System.out.println("Too low!");
            }
            else {
                System.out.println("Correct! You guessed in " + attempts + " attempts.");
            }

        } while (guess != generator.getNumber());

        sc.close();
    }
}
