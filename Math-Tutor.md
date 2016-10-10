/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package mathtutor;

import java.util.Scanner;

/**
 *
 * @author olga
 */
public class MathTutor {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {

        String str;   // To hold input string
        int num1;   // number 1  
        int num2;   // number 2
        int choice = 0; // for menu choice
        int answer;
        //int questionAnswered= 0;
        //int answerCorrectly= 0;
        int total;
        num1 = (int) (Math.random() * 999 + 1);
        num2 = (int) (Math.random() * 999 + 1);

        boolean menuRepeat = true; //controls the repetition of the whole choice and calculation process 
        while (menuRepeat) // menu repitition loop
        {
            System.out.print("\nPlease choose one of the options below\n Enter 1 for addition \n Enter 2 for subtraction \n Enter 3 to quit the program\n :> ");
            // Create a Scanner object to read input.
            Scanner keyboard = new Scanner(System.in);
            boolean again = true; // cotrol variable for input validation loop
            while (again) // input validation loop
            {
                str = keyboard.nextLine(); // get a string containing an int number
                str = str.trim(); // remove any extra whitespace from string sides
                try // trying to convert string to integer, expecting exceptions
                {
                    choice = Integer.parseInt(str);  // convertion. 
                    // At this point exception may happen. 
                    again = false; // stop input validation loop
                    // continue with the program
                } catch (Exception e) // handle the exception below
                {
                    System.out.println("INPUT ERROR: Please enter an integer number!!\n");
                }

                if ((choice > 3 || choice < 1) && choice != 0) // invalid choice
                {
                    System.out.print("INPUT ERROR: " + str + " is INVALID choice, please try again\n:>");
                    again = true; // repeat input process
                }
                switch (choice) {
                    case 1: {
                        System.out.print("You chose addition!!\n  " + num1 + " + " + num2 + " = \n");
                        answer = keyboard.nextInt();
                        //questionAnswered++;
                        total = num1 + num2;
                    }
                    if (answer != total) {
                        System.out.print("\nWrong answer, the correct answer is " + total + "\n");
                    } else {
                        System.out.print("\nCorrect!");
                        //answerCorrectly++;
                    }
                    break;
                    case 2: {
                        System.out.print("\nYou chose subtraction!!\n  " + num1 + " - " + num2 + " = \n");
                        answer = keyboard.nextInt();
                        //questionAnswered++;
                        total = num1 - num2;
                    }
                    if (answer != total) {
                        System.out.print("\nWrong answer, the correct answer is " + total + "\n");
                    } else {
                        System.out.print("\nCorrect!");
                        //answerCorrectly++;
                    }
                    break;
                    case 3:
                        System.out.print("\nQuitting!! By-By!\n---------------\n");
                        System.exit(0);
                    default:
                        break;
                }
            }

        }
    }

}
