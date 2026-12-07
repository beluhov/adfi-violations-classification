[English](#english) | [Български](#bulgarian)

<a id="english"></a>

# Violation Types and Risk Indicators in Ex-Ante Financial Control

## 1. Installation

Python is not needed to read the publication — the PDF and the no-code notebook in Section 2 open directly. The installation below is needed only to re-run the computations.

The executable notebook runs offline in **Python 3.13** using the dependency version ranges in `requirements.txt` (`pandas`, `numpy`, `scipy`, `scikit-learn`, `matplotlib`, `statsmodels`, `jupyter`, `nbconvert`, `nbformat`, `ipykernel`).

```bash
# Windows:
py -3.13 -m venv .venv
# Linux / macOS:
python3.13 -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

pip install -r requirements.txt
jupyter lab ADFI_Violations_Classification_print_EN.ipynb
```

## 2. Files

- **`ADFI_Violations_Classification_print_EN.ipynb`** — Full executable analysis notebook with Python code, statistical tests, and figure generation reading strictly from the local `data/` directory.
- **`ADFI_Violations_Classification_print_EN_nocode.ipynb`** — Clean Markdown publication notebook without code cells, prepared for direct reading in GitHub or JupyterLab.
- **`ADFI_Violations_Classification_EN.pdf`** — Print-ready PDF version of the publication.

## 3. Data and Methodology

This study classifies public procurement and financial control findings from 560 inspection reports of the Public Financial Inspection Agency (ADFI) on general-education schools under procedure BG-RRP-1.015 of the National Recovery and Resilience Plan, published from August 2024 to October 2026.

**Input data (`data/`).** All computations rely on three primary local CSV files:
- `data/adfi_reports_meta.csv` — register metadata for all 560 ADFI inspection reports;
- `data/adfi_classification.csv` — 1,824 classified analytical rows across 488 reports (72 reports have no rows because they hold neither a finding nor a conclusion that the classifier could assign to a class);
- `data/adfi_classification_verbatim.csv` — verbatim inspector basis and conclusion per row, with personal names masked as `[име]`.

Derived output tables used for verification and figures are stored in `data/derived/` alongside `data/MANIFEST.csv`.

**Methodological approach.** Every ADFI report is normalized under a single key `YYYY/MM/stem` (year/month/report name) for deterministic joins across tables and audited for personal data. The study distinguishes two analytical units: a **finding** (one assessed requirement; 1,373 findings in total: 784 with a violation and 589 without) and a **row** (one finding in one class; 1,824 rows in total: 1,148 `violation_with_act`, 55 `violation_without_act`, and 621 `no_violation`, yielding 1,203 violation rows across 410 reports). Findings are mapped to a structured taxonomy of 53 risk practices arranged in 11 sections by procurement and financial-control stage. Reliability is verified through three checks: (1) a deterministic **rule-based check** on 97 cited legal provisions across 50 of the 53 classes, measuring consistency between the cited provision and the assigned class; (2) a manual verbatim provenance check against the ADFI text; and (3) a 5-fold `GroupKFold` TF-IDF logistic regression (a trained model that tries to predict the class from the cited provisions alone; the reports are split into 5 parts and the model is tested on reports it has not seen). Concentration is tested via cumulative class share with a 2,000-resample cluster bootstrap of whole reports (whole reports are redrawn 2,000 times to see how much the result would change in another sample; this accounts for the findings within one report not being independent), and inter-directorate differences across `FID1`–`FID7` are tested via permutation chi-squared tests (10,000 shuffles) with Benjamini–Hochberg (`BH`) adjustment (they check whether the difference between directorates is larger than chance by shuffling the directorates 10,000 times; the BH adjustment controls the false discovery rate when many classes are tested at once).

## 4. Economic Findings for Financial Control

**An indicator is not a proven violation.** Every statistical result and classifier label in this study is a formal signal of risk for ex-ante control attention, not a judicial determination.

**Economic meaning of the hypotheses.** The financial controller of the school checks every commitment before it is entered into, and the time for this is limited. The two hypotheses say how to allocate it. Below, a *case of violation* is one type of violation in one finding of the ADFI.

Hypothesis `H1a` tests whether a few types of violation carry the larger part of the cases of violation that the ADFI establishes. If ten of the 53 types cover at least 80% of the cases, the controller can prevent most of them with a short checklist of ten items. If the hypothesis is not confirmed, the control has to cover a wider range of acts, and more time has to be planned for it.

Hypothesis `H1b` tests whether the seven directorates of the ADFI (`FID1`–`FID7`) assess the same act of the school as a violation equally often. If they do not, the risk that the school is sanctioned for the same act depends partly on which directorate inspects it. Then the controller cannot be guided by the practice of one directorate. The controller has to remove the disputed requirement already in the documentation, before the school enters into the commitment.

**What is measured.** Of the 560 ADFI reports under procedure BG-RRP-1.015, 410 (73.21% of the 560 reports) contain at least one violation. The 784 findings with a violation generate 1,203 *cases of violation* (one type of violation in one finding). Unless stated otherwise, percentages below are shares of these 1,203 cases.

![Analytical rows by class of the classifier](fig_pdf/F5_rows_by_class_en.png)

*Figure: Analytical rows by class of the classifier (53 classes in two panels). Source: `data/adfi_classification.csv`.*

**Concentration: `H1a` is not confirmed.** The ten most frequent violation types carry 938 of the 1,203 cases (77.97%), below the 80% threshold; eleven types are needed to reach 80% (80.55%). Across 2,000 whole-report bootstrap resamples, the 80% threshold is reached in only 19.95% of resamples. A short ten-item checklist is therefore not enough to prevent the larger part of the violations.

![Violation rows by class and cumulative share](fig_pdf/F8_class_concentration_en.png)

*Figure: Violation rows by class and cumulative share (`C(10) = 77.97%`, below the 80% rule). Source: `data/derived/class_concentration.csv`.*

`C(10)` is the combined share of the 10 most frequent violation types in all 1,203 cases.

**Where the violations are concentrated.** The violations are not scattered at random. 903 of the 1,203 cases (75.06%) are in the tender documentation (sections 2–4: requirements for the subject of the procurement, for tenderers, and for tenders). Four specific acts of the school carry 607 of the 1,203 cases (50.46%) across 292 of the 410 reports with a violation:
- setting the content of the technical proposal (work programme, strategy, approach to risk) as a condition for admission to evaluation (182 cases);
- requiring the tenderer to have its own service base or maintenance system (171 cases);
- requiring an information-security or service-management certificate (ISO/IEC 27001, 27701, 20000-1) in a supply contract (141 cases);
- combining unrelated supplies in one procurement without lots (113 cases).

Because these defects are visible in the tender documents before contract signature, ex-ante control before commitment is the cheapest point of intervention: correction requires only amending the documentation, whereas after signature the budget is already committed and the violation can only be established.

**Differences between directorates: `H1b` is confirmed for three of six eligible types.** Among the six violation types with at least 10 reports with a violation and at least 10 reports without a violation, the share of reports recording the act as a violation differs substantially across `FID1`–`FID7` in three classes:
- unrelated supplies without lots (`2.02`): 79%–87% in `FID3`, `FID5`, and `FID6`, against 25%–48% in the other directorates;
- information-security certificate (`3.02`): 100% in `FID4` and `FID5`, against 40% in `FID1`;
- quality, environmental, or occupational-safety certificate (`3.03`, ISO 9001, 14001, 45001): 0% in `FID2` to 77% in `FID6`.

Because sanction risk for the same requirement varies depending on which directorate inspects the school, prevention must rely on removing disputed requirements from the documentation before commitment rather than on expecting a more lenient inspection.

![Share of units with a violation by directorate](fig_pdf/F9_directorate_shares_en.png)

*Figure: Share of units with a violation by directorate (`FID1`–`FID7`) for classes with BH `q < 0.05`. Source: `data/derived/heterogeneity_by_class.csv`.*

BH `q < 0.05` means that the difference between the directorates is statistically significant even after the correction for the many classes tested.

**Ex-ante financial control findings (Section 10) and cited provisions.** Only 43 of the 1,203 cases (3.57%) concern the financial control itself (22 cases of commitment or payment without ex-ante control, 20 cases without a double signature, and 1 case without an introduced ex-ante control procedure; 0 findings under Art. 237b PPA, which does not prove such control was exercised). Almost all remaining cases are recorded under procurement law: the Public Procurement Act (PPA) is cited in 1,094 of the 1,203 cases (90.94%). Weaknesses of ex-ante control therefore appear in ADFI reports mainly indirectly, through the PPA violations that control failed to stop. Furthermore, the rule-based check shows that the cited legal provision alone does not identify the specific act (class micro F1 = 0.2211; micro F1 is a measure from 0 to 1 of the match between the predicted class and the recorded one; 1 means a full match): Art. 2(2) PPA is cited on its own in 254 violation findings spanning 16 different acts. In 1,136 of the 1,203 cases (94.43%), the violation type follows directly from ADFI's own wording (and only 67 cases rest on interpretive reading; 167 cases, or 13.9%, have weaker provenance).

![Section 10 rows by class and across affected reports](fig_pdf/F10_ex_ante_control_en.png)

*Figure: Section 10 rows by class and across the 11 affected reports. Source: `data/derived/ex_ante_control_by_class.csv`.*

---

<a id="bulgarian"></a>

# Видове нарушения и индикатори за риск в предварителния финансов контрол

## 1. Инсталация

Python не е нужен, ако искате само да прочетете публикацията — PDF файлът и публикацията без код от раздел 2 се отварят директно. Инсталацията по-долу е нужна само за повторно изпълнение на изчисленията.

Изпълнимата тетрадка работи офлайн в **Python 3.13** с диапазоните от версии на библиотеките в `requirements.txt` (`pandas`, `numpy`, `scipy`, `scikit-learn`, `matplotlib`, `statsmodels`, `jupyter`, `nbconvert`, `nbformat`, `ipykernel`).

```bash
# Windows:
py -3.13 -m venv .venv
# Linux / macOS:
python3.13 -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

pip install -r requirements.txt
jupyter lab ADFI_Violations_Classification_print_BG.ipynb
```

## 2. Файлове на разработката

- **`ADFI_Violations_Classification_print_BG.ipynb`** — Пълна изпълнима разработка с Python код, статистически тестове и генериране на графиките, работеща единствено върху локалната папка `data/`.
- **`ADFI_Violations_Classification_print_BG_nocode.ipynb`** — Чиста Markdown публикация без кодови клетки, подготвена за директно четене в GitHub или JupyterLab.
- **`ADFI_Violations_Classification_BG.pdf`** — Готов за печат PDF файл на публикацията.

## 3. Изходни данни и методически подход

Изследването класифицира констатациите по обществени поръчки и финансов контрол от 560 инспекционни доклада на Агенцията за държавна финансова инспекция (АДФИ) за общообразователни училища по процедура BG-RRP-1.015 от Националния план за възстановяване и устойчивост, публикувани от август 2024 до октомври 2026 г.

**Изходни данни (`data/`).** Всички изчисления стъпват на три основни локални CSV файла:
- `data/adfi_reports_meta.csv` — регистърни метаданни за всички 560 инспекционни доклада на АДФИ;
- `data/adfi_classification.csv` — 1 824 класифицирани аналитични реда в 488 доклада (72 доклада нямат редове, защото не съдържат нито констатация, нито заключение, което класификаторът да отнесе към клас);
- `data/adfi_classification_verbatim.csv` — дословно основание и заключение на инспекторите на АДФИ за всеки ред, с маскирани лични имена `[име]`.

Производните таблици за проверките и графиките се съхраняват в `data/derived/`, придружени от `data/MANIFEST.csv`.

**Методически подход.** Всеки доклад се нормализира под единен ключ `YYYY/MM/stem` (година/месец/име на доклада) за еднозначно свързване между таблиците и преминава одит за лични данни. Изследването разграничава две аналитични единици: **констатация** (едно преценено изискване; общо 1 373 констатации — 784 с нарушение и 589 без нарушение) и **ред** (една констатация в един клас; общо 1 824 реда — 1 148 с нарушение и АУАН, 55 с нарушение без АУАН и 621 без нарушение, което дава 1 203 реда с нарушение в 410 доклада). Констатациите се отнасят към единен класификатор от 53 рискови практики в 11 раздела според етапа на поръчката и финансовия контрол. Надеждността се проверява чрез три теста: (1) детерминистична **проверка по правила** върху 97 цитирани правни разпоредби за 50 от 53-те класа, измерваща съгласуваността между цитираната разпоредба и класа; (2) ръчна проверка на всеки ред спрямо дословния текст на АДФИ; и (3) 5-кратна `GroupKFold` TF-IDF логистична регресия (обучен модел, който се опитва да познае класа само от цитираните разпоредби; докладите се разделят на 5 части и моделът се проверява върху доклади, които не е виждал). Концентрацията се проверява чрез кумулативен дял и кластърен бутстрап с 2 000 повторни извадки на цели доклади (2 000 пъти се теглят наново цели доклади, за да се види колко би се променил резултатът при друга извадка; така се отчита, че констатациите в един доклад не са независими), а различията между дирекциите `ДИД1`–`ДИД7` — чрез пермутационни хи-квадрат тестове (10 000 пермутации) с корекция на Benjamini–Hochberg (`BH`) (проверяват дали разликата между дирекциите е по-голяма от случайната, като 10 000 пъти разбъркват дирекциите; корекцията BH ограничава дела на фалшивите открития, когато се проверяват много класове едновременно).

## 4. Икономически изводи за финансовия контрол

**Индикаторът не е доказано нарушение.** Всеки статистически показател и етикет от класификатора в настоящото изследване е формален сигнал за риск в помощ на предварителния контрол, а не правно установяване на нарушение.

**Икономическо значение на хипотезите.** Финансовият контрольор в училището проверява всяко задължение, преди то да бъде поето, а времето му за това е ограничено. Двете хипотези казват как да го разпредели. По-долу *случай на нарушение* е един вид нарушение в една констатация на АДФИ.

Хипотеза `H1a` проверява дали малко видове нарушения носят по-голямата част от случаите на нарушение, които АДФИ установява. Ако десет от 53-те вида обхващат поне 80% от случаите, контрольорът може с кратък контролен списък от десет точки да предотврати повечето от тях. Ако хипотезата не се потвърди, контролът трябва да обхване по-широк кръг от действия и за него трябва да се планира повече време.

Хипотеза `H1b` проверява дали седемте дирекции на АДФИ (`ДИД1`–`ДИД7`) преценяват едно и също действие на училището като нарушение еднакво често. Ако не го правят, рискът училището да бъде санкционирано за едно и също действие зависи отчасти от това коя дирекция го проверява. Тогава контрольорът не може да се ръководи от практиката на една дирекция. Той трябва да отстрани спорното изискване още в документацията, преди училището да поеме задължението.

**Какво се измерва.** В 410 от 560-те доклада на АДФИ по процедура BG-RRP-1.015 (73,21% от 560-те доклада) е установено поне едно нарушение. 784-те констатации с нарушение дават 1 203 *случая на нарушение* (един вид нарушение в една констатация). Процентите по-долу са от тези 1 203 случая, освен където е казано друго.

![Аналитични редове по класове на класификатора](fig_pdf/F5_rows_by_class_bg.png)

*Фигура: Аналитични редове по класове на класификатора (53 класа в два панела). Източник: `data/adfi_classification.csv`.*

**Концентрация: `H1a` не се потвърждава.** Десетте най-чести вида нарушения носят 938 от 1 203-те случая (77,97%), под прага от 80%, като за достигане на 80% са нужни единадесет вида (80,55%). При 2 000 повторни извадки на цели доклади прагът от 80% се достига само в 19,95% от извадките. Следователно кратък списък от десет точки не е достатъчен, за да предотврати по-голямата част от нарушенията.

![Редове с нарушение по класове и кумулативен дял](fig_pdf/F8_class_concentration_bg.png)

*Фигура: Редове с нарушение по класове и кумулативен дял (`C(10) = 77,97%`, под прага от 80%). Източник: `data/derived/class_concentration.csv`.*

`C(10)` е общият дял на 10-те най-чести вида нарушения от всички 1 203 случая.

**Къде са съсредоточени нарушенията.** Нарушенията не са разпръснати случайно. 903 от 1 203-те случая (75,06%) са в документацията за участие (раздели 2–4 — изискванията към предмета на поръчката, към участниците и към офертите). Четири конкретни действия на училището носят 607 от 1 203-те случая (50,46%) в 292 от 410-те доклада с нарушение:
- съдържанието на техническото предложение (работна програма, стратегия, подход към риска) е поставено като условие за допускане до оценка (182 случая);
- от участника се изисква собствена сервизна база или система за поддръжка (171 случая);
- при поръчка за доставка се изисква сертификат за информационна сигурност или управление на услуги (ISO/IEC 27001, 27701, 20000-1) (141 случая);
- разнородни доставки са обединени в една поръчка без обособени позиции (113 случая).

Тези пороци се виждат в документите преди подписването на договора. Икономически това е най-евтиният момент за намеса: поправката изисква само промяна в документацията, докато след подписването бюджетът вече е обвързан и нарушението може само да бъде установено.

**Различия между дирекциите: `H1b` се потвърждава за три от шест допустими вида.** При шестте вида нарушения с поне 10 доклада с нарушение и поне 10 доклада без нарушение делът на докладите, в които действието е преценено като нарушение, се различава съществено между `ДИД1`–`ДИД7` при три класа:
- разнородни доставки без обособени позиции (`2.02`): от 79% до 87% в `ДИД3`, `ДИД5` и `ДИД6` срещу 25%–48% в останалите дирекции;
- сертификат за информационна сигурност (`3.02`): 100% в `ДИД4` и `ДИД5` срещу 40% в `ДИД1`;
- сертификат за качество, околна среда или безопасност на труда (`3.03`, ISO 9001, 14001, 45001): от 0% в `ДИД2` до 77% в `ДИД6`.

Тъй като рискът от санкция за едно и също изискване зависи от това коя дирекция проверява училището, превенцията трябва да стъпва на премахване на спорното изискване още в документацията, вместо да се разчита на по-снизходителна проверка.

![Дял на единиците с нарушение по дирекции](fig_pdf/F9_directorate_shares_bg.png)

*Фигура: Дял на единиците с нарушение по дирекции (`ДИД1`–`ДИД7`) при класовете с BH `q < 0,05`. Източник: `data/derived/heterogeneity_by_class.csv`.*

BH `q < 0,05` означава, че разликата между дирекциите е статистически значима и след корекцията за многото проверени класове.

**Нарушения на самия финансов контрол (Раздел 10) и цитирани разпоредби.** Само 43 от 1 203-те случая (3,57%) засягат самия финансов контрол (22 случая без предварителен контрол, 20 случая без двоен подпис и 1 случай без въведен ред за предварителен контрол; 0 констатации по чл. 237б от ЗОП, което не доказва, че такъв контрол е упражнен). Почти всичко останало е записано по правилата за обществените поръчки: ЗОП е цитиран в 1 094 от 1 203-те случая (90,94%). Слабостта на предварителния контрол личи в докладите главно косвено — чрез нарушенията по ЗОП, които той не е спрял. Същевременно проверката по правила показва, че цитираната разпоредба сама по себе си не определя класа (микро F1 по клас = 0,2211; микро F1 е мярка от 0 до 1 за съвпадението на прогнозирания клас със записания, 1 означава пълно съвпадение): чл. 2, ал. 2 ЗОП е цитиран самостоятелно в 254 констатации с нарушение, засягащи 16 различни действия. В 1 136 от 1 203-те случая (94,43%) видът на нарушението следва пряко от думите на АДФИ (само в 67 случая стъпва на прочита на автора; при 167 случая, или 13,9%, записът е по-слаб).

![Редове от Раздел 10 по класове и в засегнатите доклади](fig_pdf/F10_ex_ante_control_bg.png)

*Фигура: Редове от Раздел 10 по класове и в 11-те засегнати доклада. Източник: `data/derived/ex_ante_control_by_class.csv`.*
