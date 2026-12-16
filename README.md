# Kovan telefon sayfası

Kovan'ın telefondaki ekranı. Tek dosya: `index.html`.

- Bu depoda **veri ve anahtar yoktur.** Sayfa, eşleşmemiş bir telefonda yalnız "Bu telefon eşleşmemiş" yazar.
- Eşleştirme anahtarı bilgisayardaki kareli koddan telefona geçer; adresin `#` sonrasında durduğu için sunucuya gönderilmez.
- Telefon ile bilgisayar arasındaki mesajlar uçtan uca şifrelidir (AES-256-GCM).

Dosya elle düzenlenmez; `node bin/kovan.mjs telefon sayfa <klasör>` ile üretilir.
