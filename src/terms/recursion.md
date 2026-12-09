# Özçaqirim

**Inglizça:** Recursion<br>
**Rusça:** Рекурсия<br>
**Soha:** Dasturlov<br>

**Özçaqirim** — Dasturlovda bir topşiriqning öz içida özini qayta çaqirişi orqali muammoni yeçiş usuli. Bu usulda murakkab vazifa kiçikroq, ammo şaklan bir hil bölgan qismlarga ajratiladi. Çeksiz aylangiç yuzaga kelmasligi uçun topşiriqda albatta töhtaş şarti (asosiy holat) bölişi şart. Har bir qayta çaqiruv malumotlari hotiradagi tahlam qismida vaqtinça saqlanadi.

Özçaqirim ikki asosiy turga bölinadi: quyruqsiz va quyruqli. Quyruqsiz özçaqirimda qayta çaqiruvdan keyin yana hisoblaş yoki amal bajariladi va natija tahlamga qaytib kelganda yakunlanadi. Quyruqli özçaqirimda esa özini çaqiriş topşiriqdagi eng sönggi amal böladi, şuning uçun tuzgiç yoki ağdargiç yangi tahlam qavati yaratmasdan hotirani tejay oladi.

```text
topşiriq(n)
  ├── agar n == 0 -> qaytim (töhtaş)
  └── aks holda   -> topşiriq(n - 1)

```

```python
def yigindi_quyruqsiz(n):
    # Töhtaş şarti
    if n == 0:
        return 0
    # Qaytimdan keyin + n qöşiladi (quyruqsiz)
    return n + yigindi_quyruqsiz(n - 1)


def yigindi_quyruqli(n, jami=0):
    # Töhtaş şarti: yakuniy natija qaytariladi
    if n == 0:
        return jami
    # Özini çaqiriş eng sönggi amal (quyruqli)
    return yigindi_quyruqli(n - 1, jami + n)


print(yigindi_quyruqsiz(4))  # 10
print(yigindi_quyruqli(4))   # 10
```

## Etiborga olingan muqobillar

- rekursiya
- qaytariq
