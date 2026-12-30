# colors

Colors and styles for text in the terminal, for [Sugya](https://github.com/yoirchalks/sugya).
It needs no permissions.

```sh
sugya add colors
```

```text
לשנא דארמית
אייתי "@colors"

יהא צ ליהוי צבעים(אין)
תא שמע(צ.אדום("שגיאה: ") צרף צ.מודגש("אין קובץ"))
תא שמע(צ.רקע_כחול(צ.לבן("כותרת")))
תא שמע(צ.גוון("כתום", 255, 128, 0))
```

`צבעים(לאו)` returns every text unchanged, for example when the output goes to a file.

| Methods | Result |
|---|---|
| `שחור` `אדום` `ירוק` `צהוב` `כחול` `סגול` `תכלת` `לבן` `אפור` | color of the text |
| `רקע_שחור`, `רקע_אדום` and so on | color behind the text |
| `מודגש` `עמום` `נטוי` `קו_תחתון` | bold, dim, italic, underlined |
| `גוון(טקסט, א, י, כ)` | any color, by red, green and blue from 0 to 255 |

A style inside a color keeps the color. A color inside another color ends both, so join
the parts instead. Not every terminal shows every style.

`demo.sugya` shows them all:

```sh
sugya run demo.sugya
```

Files that contain the invisible character Escape, which starts a terminal command, are
`main.sugya` and `test.sugya`. It appears only in the constant at the top of each.
