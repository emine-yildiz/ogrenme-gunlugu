# Algoritma Nedir?
 
## Nerede karşılaştım?
 Bilgisayar Mühendisliğine Giriş ve programlama öğrenirken algoritma kavramıyla karşılaştım.

 ## Ne öğrendim? 
 Bir problemin çözümü için gerekli tüm adımları anlamlı biçimde ortaya koymak için tasarlanan, belirsizlik ve sonsuzluk içermeyen, giriş verilerine karşılık çıkış verileri üreten adımlar dizisidir. 

  ## Örnek
   Bir sayının çift mi tek mi olduğunu bulma:
    1.Kullanıcıdan bir sayı al.
    2.Sayıyı ikiye böl.
    3.Kalan 0 ise çift olduğunu yazdır.
    4.Kalan 0 değilse tek olduğunu yazdır. 

  ```cpp
#include <iostream>
using namespace std;

int main() {
    int sayi;
    cout << "Bir sayi girin: ";
    cin >> sayi;
    if (sayi % 2 == 0) {
        cout << "Cift sayi";
    } else {
        cout << "Tek sayi";
    }
    return 0;
}
```

## Kaynak
[Algoritma hakkında bilgi](https://www.britannica.com/science/algorithm)
