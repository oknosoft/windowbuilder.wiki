- Унаследован от  [paper.Layer](http://paperjs.org/reference/layer/)
- Новые элементы попадают в активный слой-контур и не могут его покинуть

| Свойство | Тип | Описание |
|:---|:---|:---|
| profiles | Array | Массив всех профилей текущего контура |
| imposts | Array | Массив импостов текущего контура |
| glasses | function | Метод с сигнатурой `(hide, glass_only)` Возвращает массив заполнений + створок текущего контура |
| bounds | [Rectangle](http://paperjs.org/reference/rectangle/) | Габариты по внешним краям профилей контура |
| dimension_bounds | [Rectangle](http://paperjs.org/reference/rectangle/) | Габариты с учетом пользовательских размерных линий, чтобы рассчитать отступы автолиний |
| redraw | function | Перерисовывает элементы контура |
| save_coordinates | function | Заполняет вычисляемые поля в таблицах конструкций и координат |
