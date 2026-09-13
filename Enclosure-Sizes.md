# Enclosure sizes

Every artboard the tool knows, transcribed from the [Tayda UV Printing Service File Preparation Guide](https://www.taydaelectronics.com/uv-printing-service-guide-v1) (V2, 22 April 2026). Sizes are width × height in millimetres, in the orientation the guide uses. `MIN PIXELS` is the smallest image that reaches 300 DPI at that size; larger is fine.

`tayda-uv sides <enclosure>` prints the same table, and is the copy to trust if this page and the tool ever differ.

On every enclosure, side **A** is the face and the **Lid** is the back plate; they are the same size. **B** and **D** are the two short ends, **C** and **E** the two long sides. Tolerance is Tayda's printing accuracy, tighter on the face than elsewhere; it is not slack in the artboard.

## 125B

```
SIDE  ARTBOARD     MIN PIXELS @300DPI  TOLERANCE
A     62 × 117 mm  733 × 1382          ±0.50 mm
B     57 × 33 mm   674 × 390           ±1.00 mm
C     33 × 111 mm  390 × 1312          ±1.00 mm
D     57 × 33 mm   674 × 390           ±1.00 mm
E     33 × 111 mm  390 × 1312          ±1.00 mm
Lid   62 × 117 mm  733 × 1382          ±1.00 mm
```

## 1590A

```
SIDE  ARTBOARD    MIN PIXELS @300DPI  TOLERANCE
A     35 × 89 mm  414 × 1052          ±0.50 mm
B     30 × 25 mm  355 × 296           ±1.00 mm
C     25 × 83 mm  296 × 981           ±1.00 mm
D     30 × 25 mm  355 × 296           ±1.00 mm
E     25 × 83 mm  296 × 981           ±1.00 mm
Lid   35 × 89 mm  414 × 1052          ±1.00 mm
```

## 1590B

```
SIDE  ARTBOARD       MIN PIXELS @300DPI  TOLERANCE
A     56 × 108.5 mm  662 × 1282          ±0.50 mm
B     52 × 24 mm     615 × 284           ±1.00 mm
C     24 × 103 mm    284 × 1217          ±1.00 mm
D     52 × 24 mm     615 × 284           ±1.00 mm
E     24 × 103 mm    284 × 1217          ±1.00 mm
Lid   56 × 108.5 mm  662 × 1282          ±1.00 mm
```

## 1590BB

```
SIDE  ARTBOARD       MIN PIXELS @300DPI  TOLERANCE
A     90 × 115.5 mm  1063 × 1365         ±0.50 mm
B     84 × 29 mm     993 × 343           ±1.00 mm
C     29 × 110 mm    343 × 1300          ±1.00 mm
D     84 × 29 mm     993 × 343           ±1.00 mm
E     29 × 110 mm    343 × 1300          ±1.00 mm
Lid   90 × 115.5 mm  1063 × 1365         ±1.00 mm
```

## 1590BB2

```
SIDE  ARTBOARD       MIN PIXELS @300DPI  TOLERANCE
A     90 × 115.5 mm  1063 × 1365         ±0.50 mm
B     84 × 32 mm     993 × 378           ±1.00 mm
C     32 × 110 mm    378 × 1300          ±1.00 mm
D     84 × 32 mm     993 × 378           ±1.00 mm
E     32 × 110 mm    378 × 1300          ±1.00 mm
Lid   90 × 115.5 mm  1063 × 1365         ±1.00 mm
```

## 1590D

```
SIDE  ARTBOARD      MIN PIXELS @300DPI  TOLERANCE
A     113 × 182 mm  1335 × 2150         ±0.50 mm
B     105 × 48 mm   1241 × 567          ±1.00 mm
C     48 × 172 mm   567 × 2032          ±1.00 mm
D     105 × 48 mm   1241 × 567          ±1.00 mm
E     48 × 172 mm   567 × 2032          ±1.00 mm
Lid   113 × 182 mm  1335 × 2150         ±1.00 mm
```

## 1590DD

```
SIDE  ARTBOARD      MIN PIXELS @300DPI  TOLERANCE
A     117 × 185 mm  1382 × 2186         ±0.50 mm
B     110 × 29 mm   1300 × 343          ±1.00 mm
C     29 × 179 mm   343 × 2115          ±1.00 mm
D     110 × 29 mm   1300 × 343          ±1.00 mm
E     29 × 179 mm   343 × 2115          ±1.00 mm
Lid   117 × 185 mm  1382 × 2186         ±1.00 mm
```

## 1590XX

```
SIDE  ARTBOARD      MIN PIXELS @300DPI  TOLERANCE
A     117 × 141 mm  1382 × 1666         ±0.50 mm
B     112 × 32 mm   1323 × 378          ±1.00 mm
C     32 × 135 mm   378 × 1595          ±1.00 mm
D     112 × 32 mm   1323 × 378          ±1.00 mm
E     32 × 135 mm   378 × 1595          ±1.00 mm
Lid   117 × 141 mm  1382 × 1666         ±1.00 mm
```

## If a size looks wrong

The guide is versioned and Tayda revises it. Check the [live page](https://www.taydaelectronics.com/uv-printing-service-guide-v1) in a browser (it refuses non-browser requests), and if the table there has moved on, [open an issue](https://github.com/drlholloway/tayda-uv-artwork-processor/issues) or send a pull request against `internal/enclosure`. Do not adjust your artwork to match a number you suspect is stale.
