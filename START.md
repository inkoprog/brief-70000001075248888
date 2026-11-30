# START HERE: бриф на генерацию сайта
Внешняя инструкция: работай СТРОГО в этом порядке, забирая файлы по ссылкам
(ссылки отдают чистый текст и картинки без авторизации).

1. Прочитай инженерные правила и требования к полному выводу:
https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/SKILL_1.md
https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/SKILL_2.md

2. Прочитай индивидуальную дизайн-спецификацию (АРХИТЕКТУРА, ПАЛИТРА, ШРИФТЫ, HERO, ПОРЯДОК СЕКЦИЙ):
https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/DESIGN_SPEC.md

3. Прочитай основной бриф и проверенные данные компании:
https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/PROMPT_FINAL.txt

4. Список фото с описаниями:
https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/photos_manifest.json
Фотографии клиента. Используй ТОЛЬКО эти URL, подбирая слотам по смыслу описания; вставляй их напрямую в `<img src="...">` (никаких фотостоков и placeholder-сервисов):
   - https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/photos/stoyka_administratora_avtoservisa_nordwest_v_svetlom_pomesch.jpg  —  Стойка администратора автосервиса Nordwest в светлом помещении.
   - https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/photos/vnutrenniy_interer_pomescheniya_avtoservisa_s_retseptsiey_i_.jpg  —  Внутренний интерьер помещения автосервиса с рецепцией и кофемашиной.
   - https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/photos/prostornoe_pomeschenie_avtomasterskoy_s_avtomobilyami_na_pod.jpg  —  Просторное помещение автомастерской с автомобилями на подъёмниках.
   - https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/photos/prostornoe_pomeschenie_sovremennoy_avtomobilnoy_masterskoy_s.jpg  —  Просторное помещение современной автомобильной мастерской с подъемниками и автомобилями.
   - https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/photos/avtomehanik_remontiruet_avtomobil_na_podemnike_v_avtoservise.jpg  —  Автомеханик ремонтирует автомобиль на подъемнике в автосервисе
   - https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/photos/svetloe_pomeschenie_avtoservisa_s_dvumya_podemnikami_i_smotr.jpg  —  Светлое помещение автосервиса с двумя подъемниками и смотровой ямой.
   - https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/photos/siniy_avtomobil_na_podemnike_v_avtoservise.jpg  —  Синий автомобиль на подъемнике в автосервисе
   - https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/photos/avtomobilnyy_podemnik_i_stend_shod_razvala_v_pomeschenii_avt.jpg  —  Автомобильный подъемник и стенд сход-развала в помещении автомастерской.
   - https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/photos/prostornoe_pomeschenie_avtoservisa_s_podemnikami_i_avtomobil.jpg  —  Просторное помещение автосервиса с подъемниками и автомобилями
   - https://raw.githubusercontent.com/inkoprog/brief-70000001075248888/main/photos/gryaznyy_chernyy_pikap_na_podemnike_v_avtoservise.jpg  —  Грязный черный пикап на подъемнике в автосервисе.

5. Формат выдачи и пути:
- Верни проект строго ИЗ ТРЁХ ФАЙЛОВ: `index.html`, `style.css`, `script.js` (без React/Vite/Tailwind внутри готового сайта).
- В `index.html` подключай относительные пути БЕЗ начального слэша `/` и БЕЗ `type="module"`:
  `<link rel="stylesheet" href="style.css" />` и `<script src="script.js"></script>`.
- Сайт должен в точности следовать `DESIGN_SPEC.md` (не откатывайся к стандартному Split 50/50 + Tabs + Bento + Carousel).
- Код не сокращай и не обрывай.
