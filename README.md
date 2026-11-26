# IEEE-754 Single-Precision Decoder

A C++ program that reconstructs a 32-bit IEEE-754 single-precision floating-point value directly from its raw bit representation.

## Features

- Extracts the sign bit
- Extracts the 8-bit exponent
- Extracts the 23-bit mantissa/fraction
- Applies the IEEE-754 exponent bias of 127
- Reconstructs normalized floating-point values
- Handles denormalized/subnormal values
- Handles positive and negative infinity
- Handles NaN values
- Uses an automated test harness to compare reconstructed values against native `float` values

## Technologies and Concepts

- C++17
- IEEE-754 floating-point representation
- Bit masks and shifts
- Binary representation
- Normalized and denormalized numbers
- Exponent bias
- Infinity and NaN handling
- Computer systems / architecture concepts

## Project Structure

```text
ieee754-floating-point-decoder/
├── src/
│   └── main.cpp
├── .gitignore
└── README.md
```

## Build and Run

From the repository root:

```bash
g++ -std=c++17 -Wall -Wextra -pedantic src/main.cpp -o ieee754-decoder
./ieee754-decoder
```

On Windows with MinGW:

```bash
g++ -std=c++17 -Wall -Wextra -pedantic src/main.cpp -o ieee754-decoder.exe
ieee754-decoder.exe
```

## How It Works

The decoder separates a 32-bit input into three IEEE-754 fields:

```text
sign | exponent | mantissa
 1        8          23
```

For normalized values, it reconstructs the number using the implicit leading `1` in the significand and an exponent adjusted by the bias. It separately handles zero/subnormal values and the special exponent pattern used for infinity and NaN.

## Verification

The included test harness generates floating-point values, reads their raw 32-bit representation, decodes those bits with the custom `ieee_754` function, and compares the result with the original value.

Current verification run:

```text
SUCCESS 10/10 passed
```

## What I Worked On

My implementation focused on the `ieee_754` decoding function, including:

- Sign, exponent, and mantissa extraction
- Bias adjustment
- Normalized value reconstruction
- Subnormal value handling
- Infinity and NaN handling
- Applying the final sign to the decoded value

This project reinforced low-level concepts related to floating-point representation and computer architecture.
