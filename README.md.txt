# Veri Yapıları Ödevi – Arama ve Sıralama Algoritmaları

## 📌 Proje Açıklaması
Bu projede temel arama ve sıralama algoritmaları Python ile uygulanmıştır. Amaç algoritmaların çalışma mantığını öğrenmek ve Big-O analizini anlamaktır.

---

## 🔎 Arama Algoritmaları

### Linear Search
- Diziyi baştan sona tarar
- Sırasız dizilerde kullanılabilir

**Zaman Karmaşıklığı:** O(n)

---

### Binary Search
- Sadece sıralı dizilerde çalışır
- Diziyi sürekli ikiye böler

**Zaman Karmaşıklığı:** O(log n)

---

## 🔢 Sıralama Algoritmaları

### Bubble Sort
- Komşu elemanları karşılaştırır

**O(n²)**

### Selection Sort
- En küçük elemanı seçip başa alır

**O(n²)**

### Insertion Sort
- Kart dizme mantığı

**O(n²)**

### Merge Sort
- Böl ve fethet mantığı

**O(n log n)**

### Quick Sort
- Pivot seçerek parçalar

**Ortalama: O(n log n)**

---

## ⚖️ Karşılaştırma

| Algoritma      | Zaman Karmaşıklığı |
|----------------|-------------------|
| Bubble Sort    | O(n²)             |
| Selection Sort | O(n²)             |
| Insertion Sort | O(n²)             |
| Merge Sort     | O(n log n)        |
| Quick Sort     | O(n log n)        |
| Linear Search  | O(n)              |
| Binary Search  | O(log n)         |

---

## ▶️ Çalıştırma

```bash
python main.py