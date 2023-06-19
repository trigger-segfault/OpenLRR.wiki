This page is a work in progress

# Gotchas when decompiling Ghidra code

### Floating point comparison


```cpp
// shorthand: f1 <= f2;
(ushort)((ushort)(f1 < f2) << 8 | (ushort)(f1 == f2) << 0xe) != 0;

// shorthand: f1 > f2;
(ushort)((ushort)(f1 < f2) << 8 | (ushort)(f1 == f2) << 0xe) == 0;
```

You may sometimes see both operations split up into register variables and compared later, like in `LegoObject_Callback_Update`.
```cpp
ushort u1 = (ushort)(f1 < f2) << 8;
ushort u2 = (ushort)(f1 == f2) << 0xe;

if ((ushort)(u1 | u2) != 0) {}
if ((ushort)(u1 | u2) == 0) {}
```

### Absolute value of integer

```cpp
int value;
// shorthand: (uint)std::abs(value);
uint sign = (int)value >> 0x1f; // The (int) cast is important if not already signed.
uint result = ((int)value ^ sign) - sign;
```

### Signed modulus by a power of 2

```cpp
int value;
// shorthand: value % 4;
// The operand for the modulus is determined by `& 3`
uint sign = (int)value >> 0x1f; // The (int) cast is important if not already signed.
int result = (((int)value ^ sign) - sign & 3 ^ sign) - sign;
```

### Unsigned modulus by a power of 2

```cpp
uint value;
// shorthand: value % 2;
uint result = value & 1;
// shorthand: value % 4;
uint result = value & 3;
// and so on...
```

### Division by a power of 2
```cpp
int value;
// shorthand: value / 2;
int result = value >> 1;
// shorthand: value / 4;
int result = value >> 2;
// and so on...
```

### Bitshift by variable amount

This one is special in that it's intended to reproduce undefined bitshift behaviour as defined by MSVC. When shifting N bits or more in an N-bit number, the actual shift ends up being the modulus of N.

```cpp
int value;
uint shift;
// shorthand: value >> shift;
int result = value >> (shift & 0x1f); // (shift % 32)
// shorthand: value << shift;
int result = value << (shift & 0x1f); // (shift % 32)
```

### Variable re-use with floating points

Sometimes functions end up re-using local variables, and sometimes only one of the instances treats the variable as a float. In this situation it's vital to determine in the assembly when the value is used as an integer and when it's used as a float.

* An integer is being loaded as a float when you see the instruction `FILD`.
* A float is being loaded when you see the instruction `FLD`.
* A float is being stored when you see the instruction `FSTP` (however note that a float can also be moved from one variable to another with `MOV`).

```cpp
float local;
uint ulocal;
struct U {
  uint ufield;
  float ffield;
};
U u;
// shorthand: uint local = 1;
local = 1.4013e-45;
// shorthand: float local = 100.0;
local = (float)&DAT_42c80000;
// shorthand: u.ufield = uint local;
u.ufield = (uint)local;
// shorthand: u.ffield = float local;
// It's very rare to see a blanket cast to float without any extra casts or __ftol being involved.
u.ffield = (float)ulocal;
```

### Pointer difference index

Sometimes in a loop, no index variable will be used, and instead the index will be determined by the difference between the addresses of two lists.

```cpp
short* list1;
short* list2;
short* pList1 = list1;
for (int i = 0; i < 10; i++) {
  // shorthand: list1[i] = value1;
  *pList1 = value1;
  // shorthand: list2[i] = value2;
  // Note that (int)pList1 - (int)list1 == (i * sizeof(short))
  *(short*)(((int)list2 - (int)list1) + (int)pList1) = value2;

  pList1++;
}
```