# DPH Mental Math Without BS

Hello, I’m DPH. Here, I collect things I know about doing random arithmetic, trying to avoid extra words if possible, and demonstrating all necessary properties with examples and simple rules. Enjoy.

## Few Details About Notation
- **"Close"** simply means *reasonably* close.
- `|` means join two numbers together.
- `…` means part of the expression is hidden.
- `^` means exponentiation.
- `x`, `y` represent difference values.
- `N`, `m` represent multipliers.
- `k` represents powers.

## Multiplications

### 1. Numbers Close to 10
The core rule for the whole system. Modify one of the numbers based on the difference to the other, multiply by 10, and add the product of differences.

#### Rule #M.1.1
```math
(10 + x) \times (10 + y) = (10 + x + y)|0 + x \times y
```

**Examples:**
```math
13 \times 12 = (10 + 3) \times (10 + 2) = (10 + 3 + 2)|0 + 3 \times 2 = 15|0 + 6 = 156
```
```math
16 \times 17 = (10 + 7 + 6)|0 + 42 = 230 + 42 = 272
```
```math
14 \times 19 = (19 + 4)…  = (14 + 9)…  = 230 + 36 = 266
```
```math
8 \times 14 = (10 + 4 - 2)…  = (14 - 2)…  = (8 + 4)… = 12|0 + (-2) \times 4 = 12|0 - 8 = 112
```
```math
6 \times 17 = 13|0 - 7 \times 4 = 130 - 30 + 2 = 102
```
```math
23 \times 17 = 30|0 + 13 \times 7 = 300 + (10|0 - 9) = 300 + 100 - 9 = 391
```
```math
6 \times 8 = (6 - 2)… = (8 - 4)… = 40 + (-2) \times (-4) = 40 + 2 \times 4 = 48
```

### 2. Numbers Close to multiples of 10
Looks scary, but it’s just same thing as *#M.1.1* with multiplication by N on the first number at the end.

#### Rule #M.2.1
```math
(N \times 10 + x) \times (N \times 10 + y) = N \times ((N \times 10 + x + y)|0) + x \times y
```

**Examples:**
```math
23 \times 24 = 2 \times (20 + 3 + 4)|0 + 3 \times 4 = 2 \times 270 + 12 = 552
```
```math
23 \times 17 = 2 \times (20 + 3 - 3)|0 - 3 \times 3 = 2 \times 200 - 9 = 391
```
```math
32 \times 36 = 3 \times (36 + 2)… = 3 \times (32 + 6)… = 3 \times 380 + 2 \times 6 = 1140 + 12 = 1152
```

### 3. Numbers Close to powers of multiples of 10
You can generalize *#M.1.1* for any power of 10, such as 100 or 1000.

#### Rule #M.3.1
```math
(10^k + x) \times (10^k + y) = (10^k + x + y) \times 10^k + x \times y
```

#### Rule #M.3.2
```math
((N \times 10)^k + x) \times ((N \times 10)^k + y) = N \times ((N \times 10)^k + x + y) \times 10^k + x \times y
```

**Examples:**
```math
104 \times 103 = (104 + 3)… = (103 + 4)… = 107|00 + (-4) \times (-3) = 10712
```
```math
97 \times 94 = (97 - 6)… = (94 - 3)… = 91|00 + 3 \times 6 = 9118
```
```math
986 \times 998 = (986 - 2)|000 + 2 \times 14 = 984|000 + 28 = 984028
```
```math
2024 \times 2024 = 2 \times (2048|000) + 24 \times 24 = 4096|000 + 2 \times 280 + 16 = 4096|000 + 576 = 4096576
```

### 4. Numbers Close to 25, 50, or 75
Note that 50 = 100/2, 25 = 100/4, and 75 = 100 × 3/4.
Rules *M.4.2* and *M.4.3* may not be very useful on their own, but can help for more complicated tasks. 
*M.4.1* is very powerful.

#### Rule #M.4.1
```math
(50 + x) \times (50 + y) = ((50 + x + y)|00)/2 + x \times y
```

#### Rule #M.4.2
```math
(25 + x) \times (25 + y) = ((25 + x + y)|00)/4 + x \times y
```

#### Rule #M.4.3
```math
(75 + x) \times (75 + y) = ((75 + x + y)|00) \times (3/4) + x \times y
```

**Examples for Rule #M.4.1:**
```math
44 \times 46 = ((46 - 6)|00)/2 + 4 \times 6 = 4000/2 + 24 = 2024
```
```math
37 \times 54 = ((37 + 4)|00)/2 - 4 \times 13 = 4100/2 - 52 = 2050 - 50 - 2 = 1998
```
```math
61 \times 56 = 6700/2 + 66 = 3350 + 50 + 16 = 3416
```

**Examples for Rule #M.4.2:**
```math
26 \times 23 = 2400/4 - 2 = 600 - 2 = 598
```

**Examples for Rule #M.4.3:**
```math
73 \times 78 = 7600 \times 3/4 - 6 = 22800/4 - 6 = 11400/2 - 6 = 5700 - 6 = 5694
```

### 5. Numbers Close to Different Multiples of 10
A very important part, allowing us to multiply numbers that are not close to each other. Often, there are multiple ways for the same task, as shown in examples. Usually, it is preferable that second number is bigger than the first one, although for some cases you want the opposite, for example, with 50 and 100 cases. This can also be generalized to any power of 10.

#### Rule #M.5.1
```math
(m_1 \times 10 + x) \times (m_2 \times 10 + y) = ((m_2 \times 10 + y) + x \times (m_2/m_1)) \times m_1 + x \times y
```

**Examples:**
```math
12 \times 44 = (10 + 2) \times (40 + 4) = (44 + (2 \times 40/10)) \times 10 + 2 \times 4 = (44 + 8)|0 + 8 = 520 + 8 = 528
```
```math
14 \times 37 = (10 + 4) \times (40 - 3) = (37 + 4 \times 4)|0 - 3 \times 4 = 530 - 12 = 518
```
```math
23 \times 76 = (20 + 3) \times (80 - 4) = (76 + 3 \times 80/20) \times 20 - 4 \times 3 = 880 \times 2 - 12 = 1760 - 12 = 1748
```
```math
23 \times 76 = (25 - 2) \times (75 + 1) = (76 - 75/25 \times 2) \times 25 - 2 \times 1 = 

70 \times 25 - 2 = 70 \times 100/4 - 2 = 7000/4 - 2 = 3500/2 - 2 = 1750 - 2 = 1748
```
```math
27 \times 56 = (30 - 3) \times (60 - 4) = (56 - 2 \times 3) \times 30 + 12 = 1512
```
```math
27 \times 56 = (20 + 7) \times (60 - 4) = (56 + 7 \times 3) \times 20 - 28 = 770 \times 2 - 28 = 1540 - 28 = 1510 + 2 = 1512
```
```math
27 \times 56 = 3300/2 - 23 \times 6 = 1650 - (10 - 4) \times (20 + 3) = 1650 - (23 - 8)|0 + 12 = 1650 - 150 + 12 = 1512
```
```math
12 \times 94 = (94 + 20)|0 - 12 = 1140 - 12 = 1128
```
```math
16 \times 42 = (42 + 24)|0 + 12 = 672
```
```math
16 \times 42 = (42 - 8) \times 20 - 8 = 340 \times 2 - 8 = 680 - 10 + 2 = 672
```
```math
32 \times 67 = (67 + 2 \times 2) \times 30 + 14 = 710 \times 3 + 14 = 2130 + 14 = 2144
```
```math
53 \times 98 = (100 - 2) \times (50 + 3) = (98 + 3 \times 2) \times 50 - 6 = 104 \times 50 - 6 = 10400/2 - 6 = 5200 - 6 = 5194
```
```math
98 \times 53 = (50 + 3) \times (100 - 2) = (53 - 2/2)|00 - 6 = 5200 - 6 = 5194
```