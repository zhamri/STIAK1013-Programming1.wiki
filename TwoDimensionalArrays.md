### Common Use Cases
1. Matrix Representation: Useful in representing grids, matrices, or tables.
2. Game Boards: For board games like chess and tic-tac-toe.
3. Image Processing: Represent pixel values of an image.

### Declaration
```java
int[][] zhamriArray;
```

### Initialization
With size:
```java
zhamriArray = new int[3][4]; // 3 rows and 4 columns
```

With values:
```java
int[][] zhamriArray = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
```

OR
```java
int[][] zhamriArray = new int[][]{
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9}
};
```

### Accessing an element
```java
int value = zhamriArray[1][2]; // Gets the element in 2nd row and 3rd column
```

### Modify an element
```java
zhamriArray[0][0] = 10; // Sets the element in the 1st row and 1st column to 10

```

### Length Property
* `zhamriArray.length` gives the number of rows.
* `zhamriArray[rowIndex].length` gives the number of columns in a specific row.


### Iterating using Nested Loops
```java
for (int i = 0; i < zhamriArray.length; i++) { // Rows
    for (int j = 0; j < zhamriArray[i].length; j++) { // Columns
        System.out.print(zhamriArray[i][j] + " ");
    }
    System.out.println();
}
```

### Iterating using Enhanced For Loop
```java
for (int[] row : zhamriArray) {
    for (int val : row) {
        System.out.print(val + " ");
    }
    System.out.println();
}
```

### Example Code
```java
public class TwoDArrayExample {
    public static void main(String[] args) {
        int[][] zhamriArray = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };

        // Print the 2D array
        for (int i = 0; i < zhamriArray.length; i++) {
            for (int j = 0; j < zhamriArray[i].length; j++) {
                System.out.print(zhamriArray[i][j] + " ");
            }
            System.out.println();
        }
    }
}
```

```
1 2 3
4 5 6
7 8 9
```

### Multidimensional Arrays
Java supports arrays with more than two dimensions, e.g., 3D arrays, but they are rarely used due to increased complexity.

Example
```java
int[][][] zhamriArray;
```
