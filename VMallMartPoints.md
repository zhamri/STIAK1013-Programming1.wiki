## Question

Assume that VMall Mart needs to determine the points their customers earn when buying goods from the mart. The point will be given based on the total price the customer spends, as follows:

| Total Price (RM) | Points |
|-------------------|--------|
| 20 – 30          | 10     |
| 31 – 40          | 20     |
| 41 – 50          | 30     |
| More than 51     | 40     |

1. WRITE `if..else` statement for the above conditions.
2. Assume a customer spends RM25, how much points he/she earns?
3. Assume a customer spends RM40, how much points he/she earns?
4. Assume a customer spends RM60, how much points she/he earns?

## Example Code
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