# kupon-yayin

Kupon uygulamasının telefonda indirdiği **yayın dosyaları**. Kaynak kod burada değildir.

| Dosya | Ne |
|---|---|
| `ajan-betik.json` | Ajan betiği (Yemeksepeti + Trendyol Go). `surum` + `betik` metni ECDSA P-256 / SHA-256 ile imzalıdır; uygulama gömülü açık anahtarla doğrulamadan kabul etmez. |
| `katalog.json` | Dış indirim kataloğu (`kupon-katalog/1`); banka, operatör, üyelik kampanyaları. Uygulama yalnızca daha yeni `surum` geldiğinde alır. |

Uygulama bu dosyaları şu adreslerden okur:

- https://raw.githubusercontent.com/OzanBurak/kupon-yayin/main/ajan-betik.json
- https://raw.githubusercontent.com/OzanBurak/kupon-yayin/main/katalog.json

Yeni betik yayınlamak: Mac'te `node ios/paketle.js && node araclar/betik-imzala.js`, ardından `yayin/ajan-betik.json` buraya. İmza anahtarı yalnızca Mac'te durur, bu depoya hiç girmez.
