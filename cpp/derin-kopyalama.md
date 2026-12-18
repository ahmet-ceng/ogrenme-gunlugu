# C++'ta Derin Kopyalama

## Nerede karşılaştım?
C++ Programlamaya Giriş dersi kapsamında dinamik bellek (`new` ve `delete[]`) ile çalışan kendi metin sınıfımı yazarken bir nesneyi başka bir nesneye kopyaladığımda programın beklenmedik şekilde çöktüğünü fark ettiğimde karşılaştım.

## Ne öğrendim?
C++'ta varsayılan kopyalama kurucusu (copy constructor) ve atama operatörü yüzeysel kopyalama (shallow copy) yapar. Yani işaretçi (pointer) değişkeninin gösterdiği veriyi değil, yalnızca bellek adresini kopyalar. Bu durumda iki nesne aynı bellek alanını paylaşır; nesnelerden biri silindiğinde diğerinin işaretçisi geçersiz kalır ve bellek hatası oluşur. Derin kopyalamada ise yeni bir bellek alanı ayrılır ve veri byte byte bu yeni alana kopyalanır.

## Örnek
```cpp
#include <cstring>

class Metin {
    char* veri;
    int uzunluk;
public:
    // Derin kopyalama yapan copy constructor
    Metin(const Metin& diger) {
        uzunluk = diger.uzunluk;
        veri = new char[uzunluk + 1];
        std::strcpy(veri, diger.veri);
    }

    ~Metin() {
        delete[] veri;
    }
};
```
## Kaynak
[Microsoft Learn - Copy constructors and copy assignment operators (C++)](https://learn.microsoft.com/en-us/cpp/cpp/copy-constructors-and-copy-assignment-operators-cpp)
