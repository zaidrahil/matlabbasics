# MATLAB learning guide

## 1. The MATLAB workspace

MATLAB evaluates commands and stores named values in the workspace. A script is a sequence of commands saved in a `.m` file. Use `% comment` to explain intent. A semicolon ends a statement and suppresses its displayed result; omit it when inspecting a result.

```matlab
radius = 3;
area = pi * radius^2
```

Here `pi` is a built-in constant. `^ ` raises a scalar to a power. Use `;` after intermediate assignments to keep the Command Window readable.

## 2. Vectors, matrices, and indexing

Square brackets create arrays. Spaces or commas separate columns; semicolons separate rows.

```matlab
row = [10 20 30];
column = [10; 20; 30];
A = [1 2 3; 4 5 6];
A(2, 3)   % row 2, column 3
A(:, 2)   % every row in column 2
A(1, :)   % every column in row 1
```

MATLAB indexing starts at **1**. Parentheses select array elements. `size(A)` returns row and column counts, `numel(A)` returns the total element count, and `length(A)` returns the largest dimension. Prefer `size` when a specific dimension matters.

The colon operator makes regularly spaced values: `1:5` gives `[1 2 3 4 5]`; `0:0.5:2` gives values from 0 to 2 in steps of 0.5.

## 3. Matrix and element-wise math

`*`, `/`, and `^` represent linear-algebra operations. The dot forms `.*`, `./`, and `.^` apply the operation separately to matching elements.

```matlab
x = [1 2 3];
y = [4 5 6];
products = x .* y
squares = x .^ 2
dotProduct = x * y'
```

Array dimensions must be compatible. A row vector times its transpose (`y'`) is a scalar dot product; trying to multiply two row vectors with `*` is generally a dimension error.

## 4. Built-in functions and logical indexing

Functions take inputs in parentheses and return results. Examples include `sum(x)`, `mean(x)`, `max(x)`, `sqrt(x)`, and `zeros(m,n)`. MATLAB applies many numeric functions element by element to arrays.

```matlab
scores = [65 82 91 48];
passed = scores >= 60;
passingScores = scores(passed)
```

The comparison creates a logical array. Using that logical array as an index selects matching values. For matrices, use `A(A > 0)` to select positive entries from all positions.

## 5. Plotting

`plot(x,y)` draws a 2-D line plot. Add labels and a title so readers can understand the axes.

```matlab
x = 0:0.1:2*pi;
y = sin(x);
plot(x, y, 'LineWidth', 1.5)
xlabel('x (radians)')
ylabel('sin(x)')
title('Sine wave')
grid on
```

The `x` and `y` arrays must have compatible lengths. `hold on` lets you add another series to the current axes; call `legend` to identify multiple series.

## 6. Decisions, loops, and functions

```matlab
for k = 1:3
    fprintf('Iteration %d\n', k)
end

if mean(scores) >= 60
    disp('Class average is passing')
else
    disp('Class average needs improvement')
end
```

MATLAB closes blocks with `end`. A function in its own file can accept inputs and return outputs:

```matlab
function result = rectangleArea(width, height)
    result = width .* height;
end
```

Use a descriptive function name and document the expected input sizes. For element-wise behavior, use `.*`; for matrix multiplication, use `*`.

## 7. Common errors and debugging

- **Index exceeds array bounds:** check that indices start at 1 and do not exceed `size(A)`.
- **Arrays have incompatible sizes:** inspect `size(x)` and `size(y)`; use transpose or reshape only when the intended math supports it.
- **Unexpected matrix multiplication:** decide whether you want linear algebra (`*`) or element-wise math (`.*`).
- **Variable appears in workspace unexpectedly:** clear values deliberately with `clear name`; avoid `clear all` in reusable scripts unless needed.
- **Plot looks wrong:** verify that x and y have the same number of points and that axes labels describe the data.

Inspect values with `whos`, `size(A)`, and `disp(A)`. Run a script one section at a time when tracking down an error.

## Practice

1. Create a 3-by-3 matrix and display its second row and third column.
2. Generate (x) from 0 to (2\pi), calculate `sin(x)` and `cos(x)`, and plot both with a legend.
3. Given a vector of exam marks, use logical indexing to select marks at least 70 and calculate their mean.
4. Write a function that returns the circumference of a circle for a vector of radii.

