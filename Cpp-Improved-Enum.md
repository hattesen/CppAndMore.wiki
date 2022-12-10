# WORK IN PROGRESS

# Feature overview

* [Built-in Iterator Support](Built-in-Iterator-Support)
* [Built-in to/from string](Built-in-tofrom-string)
  `EnumClass.to_string()` and `ÉnumClass:value value(const char* name) const` using enum identifiers
* [Optional Constructor and Members](#Optional-constructor-and-Members)
  Allows custom member variables and/or methods to be added to enum values.

Note: adding enum value constructor and/or members removes the "classic enum" representation via ineger values and the ability to assign integers directly to the enum value.

## Built-in Iterator Support

```C++
// C++Ng proposed
enum class BinaryOperator {Add, Subtract, Multiply, Divide}; // FIXME: need new sytax to destinguish from "classic" enums

std::cout << "Number of enum values: " << BinaryOperator.size() << endl;
// Number of enum values: 4

for (auto& op : BinaryOperator) {
  std::cout << op;
}
// Add, Subtract, Multiply, Divide

```

## Built-in to/from string

```C++
// C++20 ...
enum class BinaryOperator {Add, Subtract, Multiply, Divide};
```

```C++
// C++Ng proposed
enum class BinaryOperator {Add, Subtract, Multiply, Divide};

BinaryOperator divOp = BinaryOperator.from("Divide"); // questionable implementation: no access to constructor, return static member

std::cout << std::string(BinaryOperator::Multiply) << " and " << std::string(divOp) << endl;
// Multiply and Divide
```

## Optional Constructor and Members

```C++
// C++Ng proposed
<template T>
class BinaryOperator {
  enum { // enum class syntax needs to be adjusted to allow general class operations to be applied
    Add("+") {
      template <class T>
      T operator(const T lh, const T rh) const {return lh + rh;}
    },
    Subtract("-") {
      template <class T>
      T operator(const T lh, const T rh) const {return lh - rh;}
    },
    Multiply("*") {
      template <class T>
      T operator(const T lh, const T rh) const {return lh * rh;}
    },
    Divide("/") {
      template <class T>
      T operator(const T lh, const T rh) const {return lh / rh;}
    }
  }

private:
  // Only privately constructable
  BinaryOperator(const std:string& rep): rep{rep} {}
  const string rep;

public:
  template <class T>
  std::ostream& operator << (ostream os&, const BinaryOperator bo);

  template <class T>
  virtual T operator() (const T lh, const T rh) = 0;
};

std::ostream& operator << (ostream os&, BinaryOperator bo) {
  ostream << bo.rep;
}

int main() {
  std::cout "Add: " << BinaryOperator::Add << std::endl;
  // Add: +

  BinaryOperator multiply = BinaryOperator::Multiply;
  int lh = 2;
  int rh = 3;
  std::cout << lh << multiply << rh << " = " << multiply(2, 3) << endl;
  // 2*3 = 6 
}
```
