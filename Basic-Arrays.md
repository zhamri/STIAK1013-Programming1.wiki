## Basic Arrays

### Definition 
An array is a fixed-size, ordered collection of elements of the same type.

### Declaration
```
int[] numbers;   // Preferred
int numbers[];   // Also valid
```

### Initialization
```
numbers = new int[5];  // Creates an array of size 5 with default values
int[] values = {1, 2, 3, 4, 5};  // Declares and initializes
```

### Declaration and Initialization
```
int[] numbers = new int[5];
int numbers[] = new int[5];
```

## Key Characteristics
1. Fixed Size: Once declared, the size of an array cannot be changed.
2. Indexed: Elements are accessed using zero-based indices (e.g., numbers[0] for the first element).
3. Homogeneous: All elements in an array must be of the same data type.
4. Default Values: When an array is initialized, its elements have default values:
```
int, long, short, byte → 0
double, float → 0.0
char → '\u0000' (null character)
boolean → false
Objects → null
```

## Common Operations

#### Assigning Values:
```
numbers[0] = 10;
```

#### Accessing Values:
```
int first = numbers[0];
int second = numbers[1];
int third = numbers[2];
```

#### Iterating Through an Array:

1. Using a __for loop__:
```
for (int i = 0; i < numbers.length; i++) {
    System.out.println(numbers[i]);
}
```

2. Using an __enhanced for loop__:
```
for (int num : numbers) {
    System.out.println(num);
}
```



