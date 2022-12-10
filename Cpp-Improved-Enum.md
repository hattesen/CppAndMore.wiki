# Feature overview
* Built-in iterator support
* [Built-in to/from string](Built-in-tofrom-string)
  ´EnumClass.to_string()´ and ´ÉnumClass:value value(const char* name) const´ using enum identifiers
* [Optional constructor](#Optional-constructor)
  Allows custom member variables and/or methods to be added to enum values.

## Built-in to/from string
´´´C++
// C++11 ...
enum class BinaryOperators {Add, Subtract, Multiply, Divide};
´´´


## Optional constructor

´´´C++
// C++11 ...
enum class BinaryOperators {
  Add,
  Subtract,
  Multiply,
  Divide};
´´´

´´´C++
// C++Ng 
class BinaryOperator {
  enum { // enum class syntax needs to be adjusted to allow general class operations to be applied
    Add("+"),
    Subtract("-"),
    Multiply("*"),
    Divide("/")
  }

private:
  // Only privately constructable
  BinaryOperators(std:string& rep): rep{rep} {}
  const string& rep;

public:
  template <class T>
  std::ostream& operator << (ostream os&, BinaryOperator bo);

  template <class T>
  virtual T operator() (T lh, T rh) = 0; // FIXME implement operator() for each enum value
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
´´´
