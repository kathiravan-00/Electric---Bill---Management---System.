# Electric---Bill---Management---System.
import java.util.Scanner;

public class ElectricityBillManagement {

    static Scanner sc = new Scanner(System.in);

    // Consumer Details
    static int consumerNumber;
    static String consumerName;
    static String phoneNumber;
    static String address;

    // Electricity Details
    static int unitsConsumed;
    static double billAmount;
    static double fineAmount;
    static double totalAmount;

    // Payment Details
    static int delayDays;

    // Method 1 - Display Menu
    public static void displayMenu() {

        System.out.println("\n======================================");
        System.out.println(" ELECTRICITY BILL MANAGEMENT SYSTEM ");
        System.out.println("======================================");
        System.out.println("1. Add Consumer Details");
        System.out.println("2. View Consumer Details");
        System.out.println("3. Update Monthly Units");
        System.out.println("4. Generate Bill");
        System.out.println("5. Exit");

        System.out.print("Enter Your Choice: ");
    }

    // Method 2 - Add Consumer Details
    public static void addConsumerDetails() {

        System.out.print("Enter Consumer Number: ");
        consumerNumber = sc.nextInt();
        sc.nextLine();

        System.out.print("Enter Consumer Name: ");
        consumerName = sc.nextLine();

        System.out.print("Enter Phone Number: ");
        phoneNumber = sc.nextLine();

        System.out.print("Enter Address: ");
        address = sc.nextLine();

        System.out.print("Enter Units Consumed: ");
        unitsConsumed = sc.nextInt();

        System.out.println("\nConsumer Details Saved Successfully!");
    }

    // Method 3 - View Consumer Details
    public static void viewConsumerDetails() {

        System.out.print("\nEnter Consumer Number: ");
        int searchNumber = sc.nextInt();

        if (searchNumber == consumerNumber) {

            System.out.println("\n========== CONSUMER DETAILS ==========");
            System.out.println("Consumer Number : " + consumerNumber);
            System.out.println("Consumer Name   : " + consumerName);
            System.out.println("Phone Number    : " + phoneNumber);
            System.out.println("Address         : " + address);
            System.out.println("Units Consumed  : " + unitsConsumed);
        }
        else {

            System.out.println("Consumer Not Found!");
        }
    }

    // Method 4 - Update Monthly Units
    public static void updateUnits() {

        System.out.print("\nEnter Consumer Number: ");
        int searchNumber = sc.nextInt();

        if (searchNumber == consumerNumber) {

            System.out.print("Enter New Units Consumed: ");
            unitsConsumed = sc.nextInt();

            System.out.println("Monthly Units Updated Successfully!");
        }
        else {

            System.out.println("Consumer Not Found!");
        }
    }

    // Method 5 - Generate Bill
    public static void generateBill() {

        System.out.print("\nEnter Consumer Number: ");
        int searchNumber = sc.nextInt();

        if (searchNumber == consumerNumber) {

          
           // Bill Calculation

if (unitsConsumed <= 100) {

    billAmount = 0;

}
else if (unitsConsumed <= 200) {

    billAmount = (unitsConsumed - 100) * 2.25;

}
else if (unitsConsumed <= 400) {

    billAmount = (100 * 2.25) +
                 ((unitsConsumed - 200) * 4.50);

}
else if (unitsConsumed <= 500) {

    billAmount = (100 * 2.25) +
                 (200 * 4.50) +
                 ((unitsConsumed - 400) * 6);

}
else {

    billAmount = (100 * 2.25) +
                 (200 * 4.50) +
                 (100 * 6) +
                 ((unitsConsumed - 500) * 8);
}
            System.out.print("Enter Delay Days After 10 Days: ");
            delayDays = sc.nextInt();

            // Fine Calculation
            if (delayDays > 0) {

                fineAmount = delayDays * 50;
            }
            else {

                fineAmount = 0;
            }

            totalAmount = billAmount + fineAmount;

            System.out.println("\n============= ELECTRICITY BILL =============");
            System.out.println("Consumer Number : " + consumerNumber);
            System.out.println("Consumer Name   : " + consumerName);
            System.out.println("Phone Number    : " + phoneNumber);
            System.out.println("Address         : " + address);

            System.out.println("\nUnits Consumed  : " + unitsConsumed);
            System.out.println("Bill Amount     : ₹" + billAmount);

            System.out.println("\nBill Payment Time : 10 Days");

            System.out.println("Delay Days      : " + delayDays);
            System.out.println("Fine Amount     : ₹" + fineAmount);

            System.out.println("--------------------------------------");
            System.out.println("Total Amount    : ₹" + totalAmount);
        }
        else {

            System.out.println("Consumer Not Found!");
        }
    }

    // Main Method
    public static void main(String[] args) {

        int choice;

        while (true) {

            displayMenu();

            choice = sc.nextInt();

            switch (choice) {

                case 1:
                    addConsumerDetails();
                    break;

                case 2:
                    viewConsumerDetails();
                    break;

                case 3:
                    updateUnits();
                    break;

                case 4:
                    generateBill();
                    break;

                case 5:
                    System.out.println("Thank You!");
                    System.exit(0);

                default:
                    System.out.println("Invalid Choice!");
            }
        }
    }
}
