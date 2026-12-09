# Quyruqli Özçaqirim

**Inglizça:** Tail Recursion<br>
**Rusça:** Хвостовая рекурсия<br>
**Ota-atama:** Özçaqirim<br>
**Soha:** Dasturlov<br>

**Quyruqli özçaqirim** — Dasturlovda topşiriqning özini çaqiriş eng sönggi amal bölgan özçaqirim turi. Qayta çaqiruvdan söng heç qanday qöşimça hisoblaş yoki amal bajarilmaydi, balki tayyor natija darhol qaytariladi. Bu usulda oraliq natija yorliq yoki murvat orqali keyingi çaqiruvga uzatilib boriladi. Agar tuzgiç yoki ağdargiç quyruqli özçaqirimni optimallaştira olsa, har safar hotirada yangi tahlam qavati oçilmaydi.

Quyruqsiz özçaqirimda har bir çaqiruv natijasi kutilgani uçun hotirada tahlam qatlamlari köpayib ketadi va bu hato (masalan, tahlam toşuvi) keltirib çiqarişiga olib keladi. Quyruqli özçaqirim esa hotira sarfini kamaytiradi va uzun ketma-ketliklarda barqarorroq işlaydi. Biroq `Python` tilida standart ağdargiç quyruqli özçaqirimni öz-boşqaruvli ravişda aylangiçga aylantirmaydi, şuning uçun çuqurlik çegarasi baribir mavjud böladi.

```text
quyruqsiz: hisobla(n) -> n + hisobla(n-1)  [tahlam ösadi]
quyruqli:  hisobla(n, jami) -> hisobla(n-1, jami+n) [sönggi amal]

```

```python
# Quyruqsiz özçaqirim: har qadamda tahlam qavati saqlanadi
def faktorial_quyruqsiz(n):
    if n == 0:
        return 1
    return n * faktorial_quyruqsiz(n - 1)


# Quyruqli özçaqirim: joriy natija 'natija' murvati orqali uzatiladi
def faktorial_quyruqli(n, natija=1):
    if n == 0:
        return natija
    return faktorial_quyruqli(n - 1, n * natija)


print(faktorial_quyruqsiz(5))  # 120
print(faktorial_quyruqli(5))   # 120

```

## Etiborga olingan muqobillar

- dumli
