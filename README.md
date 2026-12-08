## 1. Průměr ★
Mělo by vypsat `Průměr: 3.0`, ale vypíše `3.0` a pak `Průměr: None`.

```python
def prumer(cisla):
    celkem = 0
    for n in cisla:
        celkem += n
    print(celkem / len(cisla))

vysledek = prumer([1, 2, 3, 4, 5])
print("Průměr:", vysledek)
```

## 2. Celkový součet ★
Mělo by vypsat `150`, ale vypisuje `50`.

```python
ceny = [20, 30, 50, 50]

for c in ceny:
    celkem = 0
    celkem += c

print(celkem)
```

## 3. Největší číslo ★★
Mělo by vypsat `9`, ale vypisuje `3`.

```python
def najdi_nejvetsi(cisla):
    nejvetsi = cisla[0]
    for n in cisla:
        if n > nejvetsi:
            nejvetsi = n
        return nejvetsi

print(najdi_nejvetsi([3, 7, 9, 2]))
```

## 4. Jména ★
Mělo by vypsat všechna jména. Vypíše je, ale pak spadne na `IndexError`.

```python
jmena = ["Jarmil", "Bořek", "Ema"]

for i in range(len(jmena) + 1):
    print(jmena[i])
```

## 5. Kontrola věku ★
Mělo by napsat, jestli je uživatel dospělý. Spadne na `TypeError: '>=' not supported between instances of 'str' and 'int'`.

```python
vek = input("Kolik ti je? ")

if vek >= 18:
    print("Dospělý")
else:
    print("Není dospělý")
```

## 6. Klikání ★★
Mělo by počítat kliky. Hned při prvním zavolání spadne na `UnboundLocalError`.

```python
kliky = 0

def klik():
    kliky = kliky + 1
    print("Kliky:", kliky)

klik()
klik()
```

## 7. Odpočet ★
Mělo by odpočítávat od 5 do 1 a pak vypsat `Start!`. Nikdy neskončí.

```python
odpocet = 5

while odpocet > 0:
    print(odpocet)
    odpocet - 1

print("Start!")
```

## 8. Počítání slov ★★
Mělo by vypsat `{'kočka': 2, 'pes': 1}`. Spadne na `KeyError: 'kočka'`.

```python
slova = ["kočka", "pes", "kočka"]
pocty = {}

for s in slova:
    pocty[s] += 1

print(pocty)
```

## 9. Záloha, která není zálohou ★★
Původní seznam by se neměl změnit, ale oba seznamy nakonec mají 4 prvky.

```python
skore = [10, 20, 30]
zaloha = skore

skore.append(40)

print("Skóre:", skore)
print("Záloha:", zaloha)
```

## 10. Odstranění záporných čísel ★★★
Mělo by vypsat `[3, 5]`, ale vypisuje `[-2, 3, 5]`. Žádná chyba, jen špatný výsledek.

```python
cisla = [-1, -2, 3, -4, 5]

for n in cisla:
    if n < 0:
        cisla.remove(n)

print(cisla)
```

## 11. Načtení uložené hry ★★
Mělo by načíst mazlíčka ze souboru `mazlicek.json`, nebo vytvořit nového, když soubor neexistuje. Když soubor chybí, stejně spadne na `FileNotFoundError`.

```python
import json

try:
    with open("mazlicek.json") as f:
        mazlicek = json.load(f)
except ValueError:
    print("Uložená hra nenalezena, vytvářím nového mazlíčka.")
    mazlicek = {"jmeno": "Bob", "hlad": 0}

print(mazlicek["jmeno"])
```

## 12. Kouzelná mřížka ★★★
Mělo by dát `X` jen do levého horního rohu, ale `X` se objeví na začátku **každého** řádku.

```python
mrizka = [["."] * 3] * 3

mrizka[0][0] = "X"

for radek in mrizka:
    print(" ".join(radek))
```

Výstup:

```
X . .
X . .
X . .
```
