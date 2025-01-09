

Example Code
```java
public class VMallMartPoints {
    public static void main(String[] args) {
        // Example cases
        int points1 = calculatePoints(25); // Customer spends RM25
        int points2 = calculatePoints(40); // Customer spends RM40
        int points3 = calculatePoints(60); // Customer spends RM60

        // Display the results
        System.out.println("Customer spending RM25 earns: " + points1 + " points.");
        System.out.println("Customer spending RM40 earns: " + points2 + " points.");
        System.out.println("Customer spending RM60 earns: " + points3 + " points.");
    }

    // Method to calculate points based on spending
    public static int calculatePoints(int totalPrice) {
        int points = 0;

        if (totalPrice >= 20 && totalPrice <= 30) {
            points = 10;
        } else if (totalPrice >= 31 && totalPrice <= 40) {
            points = 20;
        } else if (totalPrice >= 41 && totalPrice <= 50) {
            points = 30;
        } else if (totalPrice > 51) {
            points = 40;
        }
        return points;
    }
}
```

Example Output
```
Customer spending RM25 earns: 10 points.
Customer spending RM40 earns: 20 points.
Customer spending RM60 earns: 40 points.
```