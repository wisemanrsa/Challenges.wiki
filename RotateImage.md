************You are given an n x n 2D matrix that represents an image. Rotate the image by 90 degrees (clockwise).

**Example**

```For

a = [[1, 2, 3],
     [4, 5, 6],
     [7, 8, 9]]
the output should be

rotateImage(a) =
    [[7, 4, 1],
     [8, 5, 2],
     [9, 6, 3]]```

[time limit] 3000ms (cs)
[input] array.array.integer a

Guaranteed constraints:
1 ≤ a.length ≤ 100,
a[i].length = a.length,
1 ≤ a[i][j] ≤ 104.

**Solution**

```int[][] rotateImage(int[][] a) {
    int[][] matrix = new int[a.Length][];
    var loop = 0;
    int row = 0;

    while(loop <= a.Length - 1)
    {
        int col = 0;
        int[] arr = new int[a.Length];
        for (int i = a.Length -1; i >= 0; i--)
        {
            arr[col] = a[i][loop];
            col++;
        }
        matrix[row] = arr;
        loop++;
        row++;
    }

    return matrix;
}```