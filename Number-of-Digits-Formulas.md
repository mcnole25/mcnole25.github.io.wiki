These are my formulas for the number of _integer digits_ in very large numbers.

("Digit digits" means the count of digits in the value is that many digits long.)

e.g. 123456789012345 --> 15 digits --> double digit count

## Powers of 10

Number of digits in 10^n: `n + 1`

Number of digits in 10^10^n: `10^n + 1`

Digit digits in 10^10^n: `n + 1`

Digit digit digits in 10^10^10^n: `n + 1`

## Lowest n-digit numbers

Lowest n-digit number: `10^(n - 1)`

Lowest n-digit-digit number: `10^(10^(n - 1) - 1)`

Lowest n-digit-digit-digit number: `10^(10^(10^(n - 1) - 1) - 1)`

## Powers of 2

Number of digits in 2^n: `log10(2) * n + 1`

Number of digits in 2^2^n: `log10(2) * 2^n + 1`

Digit digits in 2^2^n: `~log10(2) * n - log10(log2(10)) + 1`

## Factorial

Number of digits in n!: `~log10(n/e) * n` (Stirling's approximation)