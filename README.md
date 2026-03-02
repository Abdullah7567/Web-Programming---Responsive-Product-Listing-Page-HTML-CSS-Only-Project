1) Hangi layout yöntemlerini nerede kullandım?
- Header: Flex (logo solda, menü sağda; flex-wrap ile dar ekranda alta iner)
- Filtre satırı: Flex (arama + chip'ler; flex-wrap ile kırılır)
- Ürün listesi: CSS Grid (>=1024px 4 sütun, 600–1023px 2 sütun, <600px 1 sütun)

2) Breakpoint’lerim neler?
- >=1024px: grid 4 sütun (varsayılan)
- 600–1023px: @media (max-width: 1023px) -> grid 2 sütun
- <600px: @media (max-width: 599px) -> grid 1 sütun, header menü alt satıra düşebilir

3) Öğrendiklerim / zorlandıklarım (3–5 madde)
- Grid kolon sayısını breakpoint’lere göre ayarlamak ve kart aralıklarını tutarlı tutmak.
- Sticky header + blur arkaplan ile okunabilirliği bozmadan şık bir üst bar yapmak.
- :focus-visible kullanarak klavye ile gezinmede net odak göstermek.
- Hover/active efektlerini abartmadan (küçük translate + shadow) ayarlamak.
- CSS değişkenleri ile renk/radius/shadow değerlerini tek yerden yönetmek.
