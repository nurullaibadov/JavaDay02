# ☕ Java Gün 2 — Temel Konular

Bu dosyada Java'nın temel yapı taşlarını öğreniyoruz.

---

## 📚 Konu Listesi

| # | Konu | Açıklama |
|---|------|----------|
| 1 | Değişkenler | int, double, boolean, String, char |
| 2 | If / Else | Koşullu ifadeler |
| 3 | For Döngüsü | Belirli sayıda tekrar |
| 4 | While Döngüsü | Koşul sağlandığı sürece tekrar |
| 5 | Diziler | Aynı tipte birden fazla veri |
| 6 | Metodlar | Tekrar kullanılabilir kod blokları |

---

## 🔢 1. Değişkenler ve Veri Tipleri

```java
int yas = 20;           // Tam sayı
double boy = 1.75;      // Ondalıklı sayı
boolean ogrenciMi = true; // true/false
String isim = "Ahmet";  // Metin
char harf = 'A';        // Tek karakter
```

---

## ❓ 2. If / Else

```java
int not = 75;

if (not >= 90) {
    System.out.println("AA");
} else if (not >= 80) {
    System.out.println("BA");
} else {
    System.out.println("FF — Kaldın!");
}
```

---

## 🔁 3. For Döngüsü

```java
for (int i = 1; i <= 5; i++) {
    System.out.println(i + ". tekrar");
}
```

- `int i = 1` → başlangıç
- `i <= 5` → koşul (ne zaman dur)
- `i++` → her seferinde 1 artır

---

## 🔄 4. While Döngüsü

```java
int sayac = 1;
while (sayac <= 5) {
    System.out.println("Sayac: " + sayac);
    sayac++;
}
```

---

## 📦 5. Diziler (Arrays)

```java
String[] renkler = {"Kırmızı", "Mavi", "Yeşil"};

// Normal for
for (int i = 0; i < renkler.length; i++) {
    System.out.println(renkler[i]);
}

// For-each (daha kolay)
for (String renk : renkler) {
    System.out.println(renk);
}
```

---

## 🛠️ 6. Metodlar

```java
// void — geriye bir şey döndürmez
static void topla(int a, int b) {
    System.out.println(a + b);
}

// int — geriye tam sayı döndürür
static int carp(int a, int b) {
    return a * b;
}

// String — geriye metin döndürür
static String selamla(String ad) {
    return "Merhaba, " + ad;
}
```

---

## ▶️ Nasıl Çalıştırılır?

### Replit'te:
1. `Gun2.java` dosyasını Replit'e yükle
2. "Run" butonuna bas
3. Konsol çıktısını gör ✅

### Terminalden:
```bash
javac Gun2.java
java Gun2
```

---

## 💡 Beklenen Çıktı

```
===== 1. DEĞİŞKENLER =====
İsim: Ahmet
Yaş: 20
Boy: 1.75
Öğrenci mi? true
Harf: A

===== 2. IF / ELSE =====
Harf notu: BB

===== 3. FOR DÖNGÜSÜ =====
1. tekrar
2. tekrar
3. tekrar
4. tekrar
5. tekrar

===== 4. WHILE DÖNGÜSÜ =====
Sayac: 1
Sayac: 2
...

===== 5. DİZİLER =====
0. renk: Kırmızı
1. renk: Mavi
2. renk: Yeşil
3. renk: Sarı

===== 6. METODLAR =====
10 + 20 = 30
Çarpım sonucu: 30
Merhaba, Mehmet! Java öğreniyorsun, harika!
```

---

## 📅 Sonraki Adım — Gün 3

- Nesne Yönelimli Programlama (OOP)
- Class ve Object kavramı
- Constructor
- Encapsulation (private/public)
