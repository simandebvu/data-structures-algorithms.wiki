# Ruby_sort.rb

<details>
<summary>Bubble Sort</summary>
<br>
Sorting by comparing two elements at a time. Swaps items in list if they are in the wrong order.  Optimised by the variable `still_swapping`. <br>
1. Move from left to right<br>
2. If right element is greater than left element- swap.<br>
<br>
Time Complexity - O(n^2)
<br>
</details>

<details>
<summary>Selection Sort</summary>
Sorting by repeatedly finding the smallest element in and then placing it at the beginning of the sorted array.  It never makes more than O(n) swaps so it is ideal for situations where memory writes are expensive.<br><br>
Time Complexity - O(n^2)
<br>
1. Movement from left to right.<br>
2. Set the first item as a current minimum and current item.<br>
3. Current item starts to move along the array, if the minimum is found- update current minimum and swap.<br>
4. Creation of the first item in a sorted array.
<br>
</details>

<details>
<summary>Insertion Sort</summary>
<br>
Useful for a nearly sorted array. O(n) for small arrays.
<br>
1. Movement from left to right.<br>
2. Examine each element and compare to the left item.<br>
3. Insert it in the correct position in the sorted array. <br><br>
Time Complexity - O(n^2)
<br>
</details>

<details>
<summary>Shell Sort</summary>
<br>
A modification of the insertion sort. Adds a gap instead of adjacent items.
<br>
1. Movement from left to right.<br>
2. Examine elements far apart (the gap) and swap them if need be.<br>
3. Start reducing the gap <br><br>
Time Complexity - O(n^2)
<br>
</details>

<details>
<summary>Merge Sort</summary>
<br>
Uses the divide and conquer paradigm. Best in sorting linked lists and counting inversions in an array. 
<br>
1. Split the list until its children have one element only. <br>
2. Start merging them in the correct order. <br><br>
Time Complexity - O(n^2)(Worst case) Best Case O(n log n)
<br>
</details>

<details>
<summary>Quick Sort</summary>
<br>
Uses the divide and conquer paradigm. Prefered over merge sort.
<br>
1. You choose a pivot element. <br>
2. Items smaller than the pivot go to the left and items larger than the pivot go to the right. <br><br>
Time Complexity - O(n^2)(Worst case) Best Case O(n log n)
<br>
</details>