
<div align="center">

---

## About

A spaceship hits a spacetime anomaly, half the passengers vanish into another dimension, and you get the flight records to figure out who. Great premise for a dataset.

The modelling part took maybe twenty minutes. Everything else went into the data — which is exactly the point.

### What actually happened

I started with a guess: people in cryosleep are locked in their cabins, so they can't have spent anything on ship services. Ran a `groupby` to check. Turned out sleepers spent *exactly* zero — not "almost", not "close to". Zero across all five services.

That's better than a correlation, it's a rule. And a rule you can use: if someone's `CryoSleep` is missing but they bought something, they were definitely awake. Doesn't work backwards though — plenty of awake passengers just didn't buy anything. So I filled what I could by logic and the rest by mode, after checking how often that guess is right (83%, if you're curious).

Then there's `Cabin`, which looks like `B/0/P` — deck, room number, side of the ship, all glued into one string with thousands of unique values. Useless as a feature, one-hot would blow up into thousands of columns. Split it on the slash and you get three perfectly good features instead.

The thing I'm most pleased with is `NoSpending` — literally just a flag for "total spending is zero". It separates the classes about as well as `CryoSleep` does: 30% vs 79% transport rate. A one-line feature doing the work of the best column in the dataset.

Group size turned out to matter too. `PassengerId` is formatted as `group_number`, so people travelling together share a prefix — and solo travellers were transported noticeably less often than those flying in a group of four.

### Result

**0.77881** on the leaderboard. Local validation said 0.77.

Honestly that near-match is the part I care about more than the score. If your local number is way better than your leaderboard number, something leaked — you accidentally used test data somewhere. The fact that they line up means the pipeline is clean: medians and modes come from train only, the scaler is fitted on train only, and all the preprocessing lives in one function so the test set can't drift out of sync.

Top of the leaderboard sits around 0.81. That gap is roughly where linear models run out of road — you need trees to pick up the interactions. That's the next version of this.

### Tech

`Python` · `pandas` · `numpy` · `scikit-learn` · `matplotlib` · `seaborn`

### Running it

Download the data from the [competition page](https://www.kaggle.com/competitions/spaceship-titanic/data), put `train.csv` and `test.csv` in a `data/` folder, open the notebook, run it top to bottom. You get `submission.csv` at the end.

<div align="right"><a href="#-spaceship-titanic">↑ top</a></div>

---

## О проекте

Космический корабль влетает в пространственно-временную аномалию, половина пассажиров исчезает в другом измерении, а тебе выдают бортовые записи и предлагают разобраться, кого именно. Отличная завязка для датасета.

Сама модель заняла минут двадцать. Всё остальное время ушло на данные — и в этом, собственно, вся суть.

### Как это было

Начал с догадки: люди в криосне заперты в каютах, значит потратить на сервисы корабля они ничего не могли. Проверил через `groupby`. Оказалось, спящие тратили *ровно* ноль — не «почти», не «около». Ноль по всем пяти сервисам.

Это уже не корреляция, а правило. И правилом можно пользоваться: если `CryoSleep` пропущен, но человек что-то купил — он точно бодрствовал. В обратную сторону не работает, куча бодрствующих просто ничего не покупала. Так что часть пропусков я заполнил логикой, остальное модой — предварительно проверив, насколько часто такая догадка верна (83%, если интересно).

Дальше `Cabin`, который выглядит как `B/0/P` — палуба, номер комнаты и сторона корабля, склеенные в одну строку с тысячами уникальных значений. Как признак бесполезен, one-hot раздулся бы на тысячи столбцов. Разбиваем по слешу — получаем три вполне рабочих признака.

Больше всего доволен `NoSpending` — буквально флаг «суммарные траты равны нулю». Он разделяет классы примерно так же хорошо, как `CryoSleep`: доля переноса 30% против 79%. Признак в одну строку делает работу лучшего столбца в датасете.

Размер группы тоже оказался важен. `PassengerId` устроен как `группа_номер`, то есть летевшие вместе делят префикс — и одиночек переносило заметно реже, чем тех, кто летел вчетвером.

### Результат

**0.77881** на лидерборде. Локальная валидация показывала 0.77.

Честно говоря, это совпадение меня радует больше самого скора. Если локальная оценка сильно лучше лидерборда — значит где-то протекло, ты случайно задействовал тестовые данные. А раз цифры сошлись, пайплайн чистый: медианы и моды берутся только из train, scaler обучается только на train, и вся подготовка живёт в одной функции, чтобы тест не разъехался с обучающей выборкой.

Вершина лидерборда — где-то 0.81. Этот разрыв примерно там, где у линейных моделей заканчивается дорога: чтобы поймать взаимодействия признаков, нужны деревья. Это и будет следующая версия.

### Стек

`Python` · `pandas` · `numpy` · `scikit-learn` · `matplotlib` · `seaborn`

### Как запустить

Скачай данные со [страницы конкурса](https://www.kaggle.com/competitions/spaceship-titanic/data), положи `train.csv` и `test.csv` в папку `data/`, открой ноутбук, прогони сверху вниз. На выходе будет `submission.csv`.

<div align="right"><a href="#о-проекте">↑ наверх</a></div>
