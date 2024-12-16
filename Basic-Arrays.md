## Basic Arrays

### Definition 
An array is a fixed-size, ordered collection of elements of the same type.

### Example
| Value 1 | Value 2 | Value 3 | Value 4 | Value 5 | |
|:-------:|:-------:|:-------:|:-------:|:-------:|-|
| 10      | 20      | 70      | 40      | 50      | elements|
| 0       | 1       | 2       | 3       | 4       | index|


### Declaration
```
int[] numbers;   // Preferred
int numbers[];   // Also valid
```

### Initialization
```
numbers = new int[5];  // Creates an array of size 5 with default values
int[] values = {10, 20, 70, 40, 50};  // Declares and initializes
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

## Array Length
Use the `length` property to get the size of the array:
```
System.out.println("Size: " + numbers.length);
```

## Arrays with Reference Types
```
String[] words = new String[3];
words[0] = "Hello";
```

## Limitations
1. Fixed Size: Use ArrayList or other collections for dynamic sizing.
2. Performance: Access is fast, but resizing and insertion at arbitrary positions are not supported.

## Utility Class: `java.util.Arrays`
```
import java.util.Arrays;

int[] arr = {5, 2, 8, 1};
Arrays.sort(arr);  // Sorts the array
System.out.println(Arrays.toString(arr));  // Prints the array
```

## Common Mistakes
1. __Index Out of Bounds__: Trying to access numbers[5] in an array of size 5.
2. __Null Pointer Exception__: Accessing an uninitialized object array element.
