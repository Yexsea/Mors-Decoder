# Mors Decoder

🇹🇷 [Türkçe](#-türkçe) | 🇬🇧 [English](#-english)

---

## 🇹🇷 Türkçe

Standart Latin harflerini (`A–Z`) ve Türkçe özel karakterleri (`Ç`, `Ğ`, `Ö`, `Ş`, `Ü`) destekleyen, C++ ile yazılmış hızlı ve hafif bir komut satırı **Mors Alfabesi Çözücü (Morse Code Decoder)** aracı.

### Kullanım

1. Program çalıştırıldığında Mors kodlarını boşlukla veya satır satır (`Enter` ile) harf harf girin.
2. Her Mors dizisi anında karşılık gelen harfe çevrilir ve biriktirilir.
3. Kelimeler arasına boşluk eklemek için tanımsız bir ayırıcı karakter (ör. `/`) girebilirsiniz.
4. İşlemi tamamlayıp birleştirilmiş tam metni görmek ve çıkmak için `+` girin.

**Örnek Girdi:**

```text
.... . .-.. .-.. --- / -.. ..-- -. -.-- .- +
```

**Çıktı:**

```text
HELLO DÜNYA
```

### Derleme ve Çalıştırma

```bash
g++ mors_decoder.cpp -o mors_decoder.exe
./mors_decoder.exe
```

---

## 🇬🇧 English

A lightweight C++ command-line **Morse Code Decoder** supporting standard Latin letters (`A–Z`) as well as extended Turkish characters (`Ç`, `Ğ`, `Ö`, `Ş`, `Ü`).

### Usage

1. Enter Morse code tokens separated by spaces or newlines.
2. Each token is decoded immediately and appended to the output buffer.
3. Any unrecognized separator token (such as `/`) inserts a word space (` `).
4. Enter `+` to print the complete decoded message and exit.

**Example Input:**

```text
.- -... +
```

**Output:**

```text
AB
```

### Build & Run

```bash
g++ mors_decoder.cpp -o mors_decoder.exe
./mors_decoder.exe
```

---

## Mors Alfabesi Tablosu / Morse Code Quick Reference

| Harf / Char | Mors / Morse | Harf / Char | Mors / Morse | Harf / Char | Mors / Morse |
| :---: | :--- | :---: | :--- | :---: | :--- |
| **A** | `.-` | **L** | `.-..` | **W** | `.--` |
| **B** | `-...` | **M** | `--` | **X** | `-..-` |
| **C** | `-.-.` | **N** | `-.` | **Y** | `-.--` |
| **D** | `-..` | **O** | `---` | **Z** | `--..` |
| **E** | `.` | **P** | `.--.` | **Ç** | `-.-..` |
| **F** | `..-.` | **Q** | `--.-` | **Ğ** | `--.-.` |
| **G** | `--.` | **R** | `.-.` | **Ö** | `---.` |
| **H** | `....` | **S** | `...` | **Ş** | `.--..` |
| **I** | `..` | **T** | `-` | **Ü** | `..--` |
| **J** | `.---` | **U** | `..-` | *(Boşluk / Space)* | `/` *(diğer / other)* |
| **K** | `-.-` | **V** | `...-` | *(Bitir / Finish)* | `+` |

---

## Lisans / License

Bu proje [MIT Lisansı](LICENSE) altında lisanslanmıştır. / Licensed under the [MIT License](LICENSE).
