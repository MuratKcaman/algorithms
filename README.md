#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

vector<int> findDivisors(int number) {
    vector<int> divisors;

    if (number == 0) return divisors;

    number = abs(number);

    for (int i = 1; i * i <= number; i++) {
        if (number % i == 0) {
            divisors.push_back(i);

            if (i != number / i) {
                divisors.push_back(number / i);
            }
        }
    }

    sort(divisors.begin(), divisors.end());
    return divisors;
}

int main() {
    int a, b;

    cout << "Enter first integer: ";
    cin >> a;

    cout << "Enter second integer: ";
    cin >> b;

    cout << "Sum: " << a + b << endl;
    cout << "Difference: " << a - b << endl;
    cout << "Product: " << a * b << endl;

    cout << "Divisors of the first number (" << a << "): ";

    vector<int> divisors = findDivisors(a);

    for (int i = 0; i < divisors.size(); i++) {
        cout << divisors[i] << " ";
    }

    cout << endl;

    return 0;
}
