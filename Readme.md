# ZX Spectrum ULA 6C001

Восстановление нетлиста спектрумовской юлы (ревизия чипа - `S-ULA6C001 6790-VII`).

![ula6c001](/imgstore/ula6c001.png)

Все разделы пока на русском, но особо тут пока нет ничего, можно спокойно использовать DeepL для перевода.

## Datasets

- Оригинальные датасеты были получены из дискорда Silicon Pr0n, фотографии сделаны 4e71: https://reversing.pl/storage/ZX_ULA.jpg и использованы с разрешения автора
- Исходное изображение было уменьшено в 4 раза (т.к. топология не требует большого разрешения) и маски частично восстановлены для получения Master изображения: ZX_ULA_sm.jpg. Также тут: https://drive.google.com/file/d/1--3bO9DbVKPTjt3Om8gvpYQBYHB_Lc9T/view?usp=sharing

## Процесс исследования

1. Исходное изображение
2. Векторизация и определение базовых элементов  (ulabase.v)
3. Получение нетлиста (утилита Deroute) 
4. Экспорт нетлиста в верилог (утилита Deroute) 
5. Получение схемы чипа в популярной EDA (Xilinx PlanAhead, грузим верилог она сама рисует схему)
6. Вдумчивый анализ, дробление нетлиста на под-модули, названия сигналов, повторить с пункта 4 (необязательно)

## Документация (issue #12)

Собранная документация (GitHub Pages) — в [docs/index.html](/docs/index.html):
лендинг по умолчанию на английском (+ русская версия), страницы по модулям,
сигналам, падам, топологии и верификации. Исходники страниц — markdown в
`specs/`; сайт пересобирается скриптом [tools/gen_docs_site.py](/tools/gen_docs_site.py).

## Описание модулей (issue #4)

Разбор всех 19 модулей ULA (назначение, анализ вентилей, схемы, типовые
waves, модельный C++) лежит в [specs/ula-modules.md](/specs/ula-modules.md),
а погонный вентильный симулятор HDL — в [ulasim.py](/ulasim.py)
(запуск: `python3 ulasim.py` → `ula_waves.vcd` с типичным набором сигналов).

Схемы модулей (`imgstore/schematics/s_*.png`) рисуются скриптом
[tools/gen_schematics_gates.py](/tools/gen_schematics_gates.py)
(`python3 tools/gen_schematics_gates.py [модуль ...]`): вентили — стандартные
ANSI-символы NOT/AND/NAND/OR/NOR, связи — ортогональные, точно в выводы
элементов, под каждым элементом подписаны тип и имя (`nor3 g426`).
Раскладка и трассировка — в [tools/schem_layout.py](/tools/schem_layout.py)
(чистый Python, Graphviz не нужен; для PNG требуется `cairosvg`).

## Последовательностные элементы (issue #7)

Все триггероподобные блоки нетлиста — защёлки `GD`, ячейки-делители `FD`,
счётные ячейки H/V счётчиков (`TCE`, `TRCE`, `TRC`), сдвиговый регистр и
арбитр `contention` — собраны в [specs/seq.md](/specs/seq.md): инвентаризация
65 запоминающих кластеров по модулям, вырезки из аннотированного нетлиста
(`imgstore/seq/*.png`, генератор — [tools/gen_seq_crops.py](/tools/gen_seq_crops.py))
и список того, что ещё осталось свёрнуто в модули HDL.

## Таблица сигналов (issue #10)

Таблица всех внутренних сигналов ULA (название → откуда → куда → описание) —
в [specs/ula-signals.md](/specs/ula-signals.md)
(English: [ula-signals.en.md](/specs/ula-signals.en.md)); ссылка из раздела
схем дана в [specs/ula-modules.md](/specs/ula-modules.md).

## Дробление схемы полученной из нетлиста обратно на модули

В целом аннотирование схемы завершено и вырисовывается следующая картина:

![ula6c001_annotated](/imgstore/ula6c001_annotated.png)

## Примечание

Вот эти инверторы я НЕ включал в основной нетлист, т.к. они являются частью peripheral cells:

![peri_cell_nots](/imgstore/peri_cell_nots.png)

Однако, для получения сигнала /AE (address enable) один такой инвертор был использован (сами разработчики чипа задействовали peripheral cell для основной логики, выше также имеется pullup в ячейке /WE):

![peri_cell_nots_ae](/imgstore/peri_cell_nots_ae.png)

## Reference

- Названия сигналов из реверса Chris Smith: http://www.zxdesign.info/schematics.shtml
- Display for a computer by Richard Francis Altwasser: https://patents.google.com/patent/EP0107687B1
- Ferranty Archives (!): https://zx-pk.ru/threads/36801-dokumenty-po-ula.html , https://docs.google.com/spreadsheets/d/1_6S9HtXdFBRyo7NQ52pcOQgZlP1N_M-T