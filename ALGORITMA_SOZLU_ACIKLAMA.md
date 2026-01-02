# COLLATZ CIPHER - SÖZLÜ ALGORİTMA AÇIKLAMASI

## GENEL BAKIŞ

Bu algoritma, Collatz sanısını kullanarak her karakter için benzersiz bir anahtar üreten ve XOR işlemiyle şifreleme yapan bir simetrik şifreleme sistemidir. Algoritma, her karakter için pozisyon, mesaj uzunluğu, master key ve entropi kullanarak deterministik ama öngörülemez seed'ler üretir.

## AŞAMA AŞAMA AÇIKLAMA

### 1. SEED HESAPLAMA (Hybrid Yaklaşım)

Her karakter için şifreleme yapmadan önce, o karakterin pozisyonuna göre bir seed (tohum) değeri hesaplanır. Bu seed, Collatz algoritmasının başlangıç noktası olacaktır.

**Seed hesaplama bileşenleri:**

- **Fibonacci Offset:** Karakterin pozisyonuna göre Fibonacci serisi kullanılarak bir offset değeri hesaplanır. İlk karakter için 0, ikinci için +1, üçüncü için -1, dördüncü için +2 şeklinde devam eder.

- **Context Offset:** Karakterin pozisyonu ve mesajın toplam uzunluğu kullanılarak karmaşık bir formülle hesaplanan bir offset. Bu formül pozisyonun karesi ve uzunluğun karesi gibi terimler içerir.

- **Master Key Offset:** Gizli master key'in SHA-256 hash'inden türetilen bir offset. Bu, master key bilinmeden şifrelemenin çözülememesini sağlar.

- **Entropy Offset:** Sistem entropi kaynaklarından (işletim sistemi rastgele sayıları, zaman, process ID) türetilen bir offset. Bu, gerçek rastgeleliğe yakın bir değer sağlar.

- **Hash Offset:** Önceki karakterlerin hash zincirinden türetilen bir offset. Bu, her karakterin önceki karakterlere bağlı olmasını sağlar.

Tüm bu offset'ler toplanarak bir base_seed oluşturulur. Bu base_seed, master key ile birleştirilip 1000 kez SHA-256 ile hash'lenir (key stretching). Sonuç, minimum 10000 değerine sahip bir seed'e dönüştürülür.

### 2. COLLATZ DİZİSİ ÜRETİMİ

Hesaplanan seed değeri, Collatz algoritmasına girdi olarak verilir. Collatz algoritması şu kurallara göre çalışır:

- Eğer sayı çift ise: sayıyı 2'ye böl
- Eğer sayı tek ise: sayıyı 3 ile çarp ve 1 ekle

Bu işlem, sayı 1'e ulaşana kadar veya sayı 2'nin bir kuvvetine (2, 4, 8, 16, 32, ...) gelene kadar devam eder. 2'nin kuvvetine gelindiğinde algoritma durdurulur çünkü bu noktadan sonra hep aynı sonuçlar üretilir ve bu bir güvenlik açığı oluşturur.

Bu işlem sonucunda bir sayı dizisi elde edilir. Örneğin, seed 6389 ise: [6389, 19168, 9584, 4792, 2396, 1198, 599, ...] gibi bir dizi oluşur.

### 3. BİT DÖNÜŞÜMÜ

Collatz dizisindeki her sayı, tek veya çift olmasına göre bir bit değerine dönüştürülür:

- Tek sayı → 1
- Çift sayı → 0

Bu işlem sonucunda bir bit dizisi elde edilir. Örneğin: [1, 0, 0, 0, 1, 0, 1, ...]

### 4. DİZİ UZUNLUĞU (L)

Bit dizisinin uzunluğu L olarak kaydedilir. Bu değer, daha sonra AKACU sayısının hesaplanmasında kullanılacaktır.

### 5. VON NEUMANN DENGELEME

Bit dizisindeki 0 ve 1'lerin sayısını dengelemek için Von Neumann unbiasing tekniği uygulanır. Bu teknik şu şekilde çalışır:

- Bit dizisi çiftler halinde işlenir
- [0, 1] çifti → 0 olarak kaydedilir
- [1, 0] çifti → 1 olarak kaydedilir
- [0, 0] ve [1, 1] çiftleri atlanır

Bu işlem sonucunda daha dengeli bir bit dizisi elde edilir. Eğer bu işlem sonucunda boş bir dizi oluşursa, orijinal bit dizisi kullanılır.

### 6. AKACU SAYISI HESAPLAMA

AKACU (Adım Adım Karakter Uzunluğu) sayısı, L değerinin Collatz algoritmasına sokulmasıyla hesaplanır:

1. L değeri Collatz algoritmasına sokulur ve bir sayı dizisi elde edilir
2. Bu diziden bir bit dizisi oluşturulur
3. Bit dizisi soldan başlayarak onluk sayıya çevrilir
4. Bu sayının mod L'si alınır
5. Eğer bu sonuç L ile aralarında asalsa (GCD = 1), bu değer AKACU olarak kullanılır
6. Eğer aralarında asal değilse, soldan bir bit azaltılarak işlem tekrarlanır
7. Aralarında asal bir değer bulunana kadar bu işlem devam eder

### 7. FİNAL ANAHTAR ÜRETİMİ

Orijinal bit dizisi ile AKACU sayısının bit dizisi XOR işlemine tabi tutulur. Bu işlem sonucunda final_key adında yeni bir bit dizisi oluşturulur:

```
final_key[i] = original_bits[i] XOR akacu_bits[i % length(akacu_bits)]
```

Eğer final_key'in uzunluğu 8'den küçükse, key tekrar edilerek 8 bite kadar genişletilir.

### 8. ŞİFRELEME (XOR)

Karakterin ASCII kodunun 8 bitlik gösterimi, final_key ile XOR işlemine tabi tutulur:

```
encrypted_bits[j] = char_bits[j] XOR final_key[j % length(final_key)]
```

Bu işlem sonucunda şifreli bitler elde edilir. Bu bitler bir karakter koduna dönüştürülür. Eğer bu kod 0-255 aralığının dışındaysa, mod 256 işlemiyle bu aralığa getirilir.

### 9. SONUÇ

Şifreli karakter, sonuç dizisine eklenir. Bu işlem, mesajdaki her karakter için tekrarlanır. Tüm karakterler işlendikten sonra, şifreli metin oluşturulmuş olur.

## ÖZELLİKLER

- **Simetrik Şifreleme:** Aynı algoritma hem şifreleme hem de deşifreleme için kullanılır
- **Pozisyon Bazlı:** Her karakter için pozisyonuna göre farklı seed üretilir
- **Master Key:** Gizli master key bilinmeden şifreleme çözülemez
- **Key Stretching:** Seed, 1000 kez hash'lenerek güçlendirilir
- **Entropi:** Sistem entropi kaynakları kullanılarak rastgelelik sağlanır
- **Hash Chaining:** Her karakter, önceki karakterlerin hash zincirine bağlıdır

## GÜVENLİK

Algoritma, master key bilinmeden çözülemeyecek şekilde tasarlanmıştır. Collatz sanısının matematiksel karmaşıklığı, key stretching, entropi ve hash chaining gibi tekniklerle birleştirilerek yüksek güvenlik seviyesi sağlanır.

