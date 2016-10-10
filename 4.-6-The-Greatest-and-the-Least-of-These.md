
    package greatestandleast;
    import java.util.Scanner;
    public class GreatestAndLeast {
    public static void main(String[] args) {
        int num = 0, max = 0, min = 0;
        int count = 0;
        String str;

        System.out.print("==============================================================");
        System.out.print("\nPlease enter a positive integers to compare. Enter -99 to quit.");
        System.out.print("\n==============================================================");
        System.out.print("\nNumbers: ");

        Scanner keyboard = new Scanner(System.in);
        while (true) // input validation loop  
        {
            System.out.print("Enter an integer number please: ");
            str = keyboard.nextLine(); // get a string containing an int number
            str = str.trim(); // remove any extra whitespace from string sides        
            try // trying to convert string to integer, expecting exceptions
            {
                num = Integer.parseInt(str);  // convertion.           
     // At this point exception may happen.           
     // Exception will throw execution into the "catch" block right away           
     //If convertion went well, execution coninues to the next statement below           
                //again = false;
     // stop input validation loop           
     // continue with the program         
            } catch (Exception e) // handle the exception below         
            {
                System.out.println("INPUT ERROR: Please enter an integer number!!");
                System.out.println(e.getMessage());
                continue;
            }

            if (num == -99) {
                if (count == 0) {
                    System.out.println("\nNo numbers were entered");
                } else {
                    System.out.println("\nThe largest number: " + max + "\nThe smallest number: " + min);
                }
                System.exit(0);
            }

            if (count == 0) {
                max = num;
                min = num;
            } else if (num > max) {
                max = num;
            } else if (num < min) {
                min = num;
            }
            count++;
         }
       }
      }
