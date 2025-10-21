Version 1:
// Parent class 
class InventoryItem {
    protected String itemName;
    protected String companyName;
    protected double itemWeight;

    public InventoryItem(String itemName, String companyName, double itemWeight) {
        this.itemName = itemName;
        this.companyName = companyName;
        this.itemWeight = itemWeight;
    }

    // Display method (can be overridden)
    public void display() {
        System.out.println("Item: " + itemName + ", Company: " + companyName + ", Weight: " + itemWeight + " lbs");
    }

    // Update method (can be overridden & overloaded)
    public void update(String itemName) {
        this.itemName = itemName;
    }

    // Overload: update Item Name and Company
    public void update(String itemName, String companyName) {
        this.itemName = itemName;
        this.companyName = companyName;
    }
}

// Painkillers Section
class Painkiller extends InventoryItem {
    public Painkiller(String itemName, String companyName, double itemWeight) {
        super(itemName, companyName, itemWeight);
    }

    // Override display
    @Override
    public void display() {
        System.out.print("[Painkiller] ");
        super.display();
    }
}

// Bandages Section
class Bandage extends InventoryItem {
    public Bandage(String itemName, String companyName, double itemWeight) {
        super(itemName, companyName, itemWeight);
    }

    // Override display
    @Override
    public void display() {
        System.out.print("[Bandage] ");
        super.display();
    }
}

// Equipment Section
class Equipment extends InventoryItem {
    public Equipment(String itemName, String companyName, double itemWeight) {
        super(itemName, companyName, itemWeight);
    }

    // Override display
    @Override
    public void display() {
        System.out.print("[Equipment] ");
        super.display();
    }
}

// Main class demo:
public class InventoryControlSystemV1 {
    public static void main(String[] args) {
        Painkiller p = new Painkiller("Aspirin", "Bayer", 0.5);
        Bandage b = new Bandage("Gauze", "3M", 0.2);
        Equipment e = new Equipment("Thermometer", "Omron", 0.1);

        p.display();
        b.display();
        e.display();

        // Overloaded method
        p.update("Ibuprofen", "Advil");
        p.display();
    }
}
Version 2:
Version 2 of the code: 

import java.util.InputMismatchException;
import java.util.Scanner;

// Parent class
class InventoryItem {
    protected String name;
    protected String company;
    protected double weight; // in lbs

    public InventoryItem() {
        this.name = "";
        this.company = "";
        this.weight = 0.0;
    }

    public InventoryItem(String name, String company, double weight) {
        this.name = name;
        this.company = company;
        this.weight = weight;
    }

    // Method to update item details
    public void updateItem(String name, String company, double weight) {
        this.name = name;
        this.company = company;
        this.weight = weight;
    }

    // Overloaded method to update only name
    public void updateItem(String name) {
        this.name = name;
    }

    // Display method
    public void display() {
        System.out.println("Item Name: " + name);
        System.out.println("Company: " + company);
        System.out.println("Weight: " + weight + " lbs");
    }
}

// Derived classes
class Painkillers extends InventoryItem {
    public Painkillers(String name, String company, double weight) {
        super(name, company, weight);
    }

    @Override
    public void display() {
        System.out.println("Painkillers Item:");
        super.display();
    }
}

class Bandages extends InventoryItem {
    public Bandages(String name, String company, double weight) {
        super(name, company, weight);
    }

    @Override
    public void display() {
        System.out.println("Bandages Item:");
        super.display();
    }
}

class Equipment extends InventoryItem {
    public Equipment(String name, String company, double weight) {
        super(name, company, weight);
    }

    @Override
    public void display() {
        System.out.println("Equipment Item:");
        super.display();
    }
}

public class InventorySystemV2 {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Sample items
        Painkillers painkiller = new Painkillers("PainRelief", "PharmaInc", 0.5);
        Bandages bandage = new Bandages("StandardBandage", "HealCorp", 0.2);
        Equipment equipment = new Equipment("Stethoscope", "MedEquip", 1.0);

        try {
            // Example of safe input for weight
            System.out.println("Enter weight for Painkillers item:");
            double weightInput = scanner.nextDouble();
            if (weightInput <= 0) {
                throw new IllegalArgumentException("Weight must be positive.");
            }
            painkiller.updateItem("PainRelief", "PharmaInc", weightInput);
        } catch (InputMismatchException e) {
            System.out.println("Error: Invalid input for weight. Please enter a numeric value.");
        } catch (IllegalArgumentException e) {
            System.out.println("Error: " + e.getMessage());
        }

        // Display items
        painkiller.display();
        System.out.println();
        bandage.display();
        System.out.println();
        equipment.display();

        scanner.close();
    }
}
Version 3:
Version 3 of the code:

import java.util.Scanner;

// Custom exception class for invalid input
class InvalidInputException extends Exception {
    public InvalidInputException(String message) {
        super(message);
    }
}

// Parent class
class InventoryItem {
    protected String name;
    protected String company;
    protected String expiryDate; // e.g., "2024-12-31"
    protected String ageGroup;   // e.g., "Adult", "Child", etc.
    protected boolean waterproof;

    public InventoryItem() {
        this.name = "";
        this.company = "";
        this.expiryDate = "";
        this.ageGroup = "";
        this.waterproof = false;
    }

    public InventoryItem(String name, String company, String expiryDate, String ageGroup, boolean waterproof) {
        this.name = name;
        this.company = company;
        this.expiryDate = expiryDate;
        this.ageGroup = ageGroup;
        this.waterproof = waterproof;
    }

    // Method to update all details
    public void updateItem(String name, String company, String expiryDate, String ageGroup, boolean waterproof) {
        this.name = name;
        this.company = company;
        this.expiryDate = expiryDate;
        this.ageGroup = ageGroup;
        this.waterproof = waterproof;
    }

    // Display method
    public void display() {
        System.out.println("Item Name: " + name);
        System.out.println("Company: " + company);
        System.out.println("Expiry Date: " + expiryDate);
        System.out.println("Age Group: " + ageGroup);
        System.out.println("Waterproof: " + (waterproof ? "Yes" : "No"));
    }
}

// Derived class for Painkillers with additional attribute
class Painkillers extends InventoryItem {
    public Painkillers(String name, String company, String expiryDate, String ageGroup, boolean waterproof) {
        super(name, company, expiryDate, ageGroup, waterproof);
    }

    @Override
    public void display() {
        System.out.println("Painkillers Item:");
        super.display();
    }
}

// Similar classes for Bandages and Equipment
class Bandages extends InventoryItem {
    public Bandages(String name, String company, String expiryDate, String ageGroup, boolean waterproof) {
        super(name, company, expiryDate, ageGroup, waterproof);
    }

    @Override
    public void display() {
        System.out.println("Bandages Item:");
        super.display();
    }
}

class Equipment extends InventoryItem {
    public Equipment(String name, String company, String expiryDate, String ageGroup, boolean waterproof) {
        super(name, company, expiryDate, ageGroup, waterproof);
    }

    @Override
    public void display() {
        System.out.println("Equipment Item:");
        super.display();
    }
}

public class InventorySystemV3 {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        try {
            // Gather user input for a Painkillers item with validation
            System.out.println("Enter name:");
            String name = scanner.nextLine();

            System.out.println("Enter company:");
            String company = scanner.nextLine();

            System.out.println("Enter expiry date (YYYY-MM-DD):");
            String expiryDate = scanner.nextLine();
            if (!isValidDateFormat(expiryDate)) {
                throw new InvalidInputException("Invalid date format. Should be YYYY-MM-DD");
            }

            System.out.println("Enter age group:");
            String ageGroup = scanner.nextLine();

            System.out.println("Is waterproof? (Y/N):");
            String waterproofInput = scanner.nextLine();
            boolean waterproof;
            if (waterproofInput.equalsIgnoreCase("Y")) {
                waterproof = true;
            } else if (waterproofInput.equalsIgnoreCase("N")) {
                waterproof = false;
            } else {
                throw new InvalidInputException("Invalid input for waterproof. Enter Y or N.");
            }

            // Create an object
            Painkillers painkiller = new Painkillers(name, company, expiryDate, ageGroup, waterproof);
            System.out.println("\nItem created successfully:");
            painkiller.display();

        } catch (InvalidInputException e) {
            System.out.println("Error: " + e.getMessage());
        }

        scanner.close();
    }

    // Helper method to validate date format (simple check)
    public static boolean isValidDateFormat(String date) {
        return date.matches("\\d{4}-\\d{2}-\\d{2}");
    }
}
