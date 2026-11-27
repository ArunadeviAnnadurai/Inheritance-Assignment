[UniversityStudent.java](https://github.com/user-attachments/files/35513935/UniversityStudent.java)# Inheritance-Assignment
[CompanyStaff.java](https://github.com/user-attachments/files/35513805/CompanyStaff.java)
package com.java.basics;


class Staff {
    String name;
    double salary;

    Staff(String name, double salary) {
        this.name = name;
        this.salary = salary;
    }
}

class SoftwareDeveloper extends Staff {
    String programmingLanguage;

    SoftwareDeveloper(String name, double salary, String programmingLanguage) {
        super(name, salary);
        this.programmingLanguage = programmingLanguage;
    }

    void displayDetails() {
        System.out.println("Developer - Name: " + name + ", Salary: " + salary + ", Language: " + programmingLanguage);
    }
}

class QualityTester extends Staff {
    String testingTool;

    QualityTester(String name, double salary, String testingTool) {
        super(name, salary);
        this.testingTool = testingTool;
    }

    void displayDetails() {
        System.out.println("Tester - Name: " + name + ", Salary: " + salary + ", Tool: " + testingTool);
    }
}

public class CompanyStaff {
    public static void main(String[] args) {
        SoftwareDeveloper dev = new SoftwareDeveloper("Karthik", 45000.0, "Java");
        QualityTester tester = new QualityTester("Divya", 38000.0, "Selenium");

        dev.displayDetails();
        tester.displayDetails();
    }
}


[RentalVehicles.java](https://github.com/user-attachments/files/35513843/RentalVehicles.java)
package com.java.basics;

class RentalVehicle {
    void start() {
        System.out.println("Vehicle engine started.");
    }

    void stop() {
        System.out.println("Vehicle engine stopped.");
    }
}

class RentalCar extends RentalVehicle {
    void displayType() {
        System.out.println("Type: Four-wheeler Car");
    }
}

class RentalBike extends RentalVehicle {
    void displayType() {
        System.out.println("Type: Two-wheeler Bike");
    }
}

public class RentalVehicles{
    public static void main(String[] args) {
        RentalCar car = new RentalCar();
        car.displayType();
        car.start();
        car.stop();

        System.out.println();

        RentalBike bike = new RentalBike();
        bike.displayType();
        bike.start();
        bike.stop();
    }
}


[BankAccounts.java](https://github.com/user-attachments/files/35513889/BankAccounts.java)
package com.java.basics;

class AccountBase {
    String holderName;
    double balance;

    AccountBase(String holderName, double balance) {
        this.holderName = holderName;
        this.balance = balance;
    }

    void showBaseDetails() {
        System.out.println("Account Holder: " + holderName + " , Balance: " + balance);
    }
}

class RegularSavings extends AccountBase {
    double interestRate;

    RegularSavings(String holderName, double balance, double interestRate) {
        super(holderName, balance);
        this.interestRate = interestRate;
    }

    void showSavingsDetails() {
        showBaseDetails();
        System.out.println("Savings Tier: Regular , Interest Rate: " + interestRate + "%");
    }
}

class EliteSavings extends RegularSavings {
    double loungeAccessLimit;

    EliteSavings(String holderName, double balance, double interestRate, double loungeAccessLimit) {
        super(holderName, balance, interestRate);
        this.loungeAccessLimit = loungeAccessLimit;
    }

    void showEliteDetails() {
        showSavingsDetails();
        System.out.println("Savings Tier: Premium/Elite , Annual Perk Limit: " + loungeAccessLimit);
    }
}

public class BankAccounts {
    public static void main(String[] args) {
        EliteSavings eliteAcc = new EliteSavings("Aruna", 125000.0, 4.5, 15000.0);
        eliteAcc.showEliteDetails();
    }
}

[StoreCatelog.java](https://github.com/user-attachments/files/35513914/StoreCatelog.java)
package com.java.basics;

class StoreItem {
    int productId;
    double price;

    StoreItem(int productId, double price) {
        this.productId = productId;
        this.price = price;
    }
}

class GadgetItem extends StoreItem {
    String category = "Electronics";

    GadgetItem(int productId, double price) {
        super(productId, price);
    }

    void displayProduct() {
        System.out.println("Category: " + category + " ,ID: " + productId + ", Price: " + price);
    }
}

class ApparelItem extends StoreItem {
    String category = "Clothing";

    ApparelItem(int productId, double price) {
        super(productId, price);
    }

    void displayProduct() {
        System.out.println("Category: " + category + ",ID: " + productId + ", Price: " + price);
    }
}

class BookItem extends StoreItem {
    String category = "Books";

    BookItem(int productId, double price) {
        super(productId, price);
    }

    void displayProduct() {
        System.out.println("Category: " + category + " ,ID: " + productId + ", Price: " + price);
    }
}

public class StoreCatelog {
    public static void main(String[] args) {
        GadgetItem gadget = new GadgetItem(201, 29999.0);
        ApparelItem apparel = new ApparelItem(202, 1499.0);
        BookItem book = new BookItem(203, 599.0);

        gadget.displayProduct();
        apparel.displayProduct();
        book.displayProduct();
    }
}



[Uploading UniversityStudent.java…]()
package com.java.basics;

class UniversityPerson {
    String name;
    int age;

    UniversityPerson(String name, int age) {
        this.name = name;
        this.age = age;
        System.out.println("UniversityPerson constructor executed.");
    }
}

class EnrolledStudent extends UniversityPerson {
    int rollNumber;

    EnrolledStudent(String name, int age, int rollNumber) {
        super(name, age);
        this.rollNumber = rollNumber;
        System.out.println("Student Entrolled");
    }

    void displayStudentInfo() {
        System.out.println("Roll No: " + rollNumber + " , Name: " + name + " , Age: " + age);
    }
}

public class UniversityStudent{
    public static void main(String[] args) {
        EnrolledStudent st = new EnrolledStudent("Meena", 21, 504);
        st.displayStudentInfo();
    }
}

