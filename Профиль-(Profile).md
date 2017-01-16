Виртуальный класс `ProfileItem` описывает общие свойства профиля и раскладки
```
. BuilderElement          # Абстрактный элемент
└─ ProfileItem            # Абстрактный профиль
   ├─ Profile             # Рама, Створка, Импост, Штульп
   ├─ Onlay               # Раскладка
   ├─ ProfileAddl         # Доборный и расширительный профили
   └─ ProfileConnective   # Соединительный профиль
```
Важнейшие свойства профиля

| Свойство | Тип | Описание |
|:---|:---|:---|
| generatrix | [Path](http://paperjs.org/reference/path/) | Образующая - унаследована от [BuilderElement](Элемент-(BuilderElement)), - прямая или кривая линия, определяющая размеры, положение и форму профиля |
| b | [Point](http://paperjs.org/reference/point/) | Координаты начальной точки - первой вершины образующей. Вычисляется, как  `generatrix.firstSegment.point` |
| e | [Point](http://paperjs.org/reference/point/) | Координаты конечной точки - последней вершины образующей. Вычисляется, как  `generatrix.firstSegment.point` |
| inset | [CatInserts](Справочник-Вставки) | Вставка, унаследована от [BuilderElement](Элемент-(BuilderElement)), по ней вычисляется номенклатура и сдвиг рёбер относительно образующей |
| rays | ProfileRays | Опорные точки и лучи |
| corns | function | Координаты вершин (cornx1...corny4) - свойство только для чтения |