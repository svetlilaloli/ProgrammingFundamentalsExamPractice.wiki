# Barcode Generator

The equipment in a Christmas decoration shop is breaking down. Items that contain even numbers in their barcode can't be marked by the cashiers. Your task is to write a program that generates all barcodes that do NOT contain even numbers.
## Input
Two four-digit numbers marking the range of barcodes you need to change.
- First line - four-digit number - the start of the range. Integer [1000… 9999]
- Second line - four-digit number - the end of the range. Integer [1000… 9999]
## Output
All "barcodes" that do NOT contain an even number must be printed on the console, separated by space.
## Examples
Input|Output|Comments
-----|------|--------
2345<br>6789|3355 3357 3359 3375 3377 3379 3555 3557 3559 3575 3577 3579 3755 3757 3759 3775 3777 3779 5355 5357 5359 5375 5377 5379 5555 5557 5559 5575 5577 5579 5755 5757 5759 5775 5777 5779|We take the first, second, third and the fourth digit of the two numbers, respectively from the first number as a start and from the second number as an end value. We check the ranges between each of the digits of the first four-digit number and each of the digits of the second four-digit number. If there is an even number we ignore it in the result.
3256<br>6579|3357 3359 3377 3379 3557 3559 3577 3579 5357 5359 5377 5379 5557 5559 5577 5579|
1365<br>5877|1375 1377 1575 1577 1775 1777 3375 3377 3575 3577 3775 3777 5375 5377 5575 5577 5775 5777|