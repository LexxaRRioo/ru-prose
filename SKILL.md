---
name: ru-prose
description: |
  Rules for Russian prose. Use whenever writing, editing or reviewing Russian text: slides and
  speaker notes, course and lab materials, landing and sales copy, posts, emails, docs. Covers
  voice, word order, sentence length, linking, banned vocabulary, AI-slop patterns and
  punctuation, with до/после examples taken from the author's own edits. Load the medium file
  that matches the task (slides.md, course.md, posts.md), data-engineering.md for technical text
  about data platforms, and the author's conventions in author/.
---

# Russian prose rules

Every rule comes from the author's own manual edits. When in doubt, match those edits over any
general style advice, including the humanizer skill.

Tone: polite, direct, spoken-Russian phrasing, no lecture voice («не как в учебнике»).

Load by medium, in addition to this file. Then load the author's conventions: always
`author/general.md`, plus the `author/` file for the medium if it exists. On a conflict the
author's file wins over the medium file, and the medium file wins over this one.

| Text | Medium file | Author's file |
|---|---|---|
| Slides, speaker notes, talk outlines | `slides.md` | `author/slides.md` |
| Course materials, labs, exercises, anything a student carries out | `course.md` | `author/course.md` |
| Telegram and other social posts in the author's own channel | `posts.md` | `author/posts.md` |
| Emails, landing and sales copy, docs | this file only | - |

Technical text about data engineering also loads `data-engineering.md` and
`author/data-engineering.md`, whatever the medium.

This file and the medium files hold rules that work for any Russian text. `author/` holds one
author's choices: address forms per project, typography, signature formatting, words they dislike.

## Short text

Headings, captions, table cells, list items and diagram labels are read alone, with no sentence
around them. Write them all out as a plain list first: one per line, markup stripped, pulled from
HTML, SVG, scripts and tables. Read each line as a viewer who sees only that line, and check it:

1. **Who acts?** Find the actor of every verb, modal verbs included («должен выдержать»). Read the
   first noun as the subject; if the meaning changes, put the actor first.
   - «строки, которые уже лежат в таблице, читает снапшот» -> «снапшот читает строки, которые уже
     лежат в таблице»
   - «Отменённое до отправки на торги сервис удаляет» -> «Сервис удаляет то, что отменили до
     отправки на торги»
   When both nouns are names that do not decline, word order alone does not fix the direction: add
   the preposition. «Kafka читает Flink» -> «Flink читает из Kafka».
2. **Is every word clear without the slide?** No cut term, cut phrase or dropped verb. A heading
   that needs the slide to make sense gets rewritten.
   - «версия категории на день» -> «версия категории на закрытие дня»; «финансам нужен месяц» ->
     «финансам нужны данные за месяц»
   - «отдел - таблицу поручений» -> «отдел увидит таблицу поручений»
   - «Обычный или инкрементальный» -> «Снапшот: обычный vs инкремент»
   A light verb of role («ведёт», «владеет», «отвечает за», «обслуживает», «обеспечивает»,
   «обрабатывает», «покрывает») often stands for English own, handle, serve or cover. Ask what the
   subject does to the object with its hands, and put that verb in. This is a question, not a ban:
   «ведёт проект» and «за витрину отвечает команда» are normal Russian and stay.
   - «бэкенд плеера ведёт "продолжить просмотр"» -> «бэкенд плеера помнит, где зритель остановился»
   - «кто ведёт правило» -> «кто меняет логику»
3. **One name per thing.** Across the whole text a thing keeps one name and a word keeps one
   meaning. A tool's term follows its documentation and is given in full at first use: «слот
   репликации», then «слот». In one text «брокер» is the Kafka server or the trading company, not
   both.
4. **Time and certainty.** Tenses and time words agree inside the line. A risk that happens only
   sometimes takes «может»: «коннектор показывает RUNNING, когда слот не двигается» -> «коннектор
   может показывать RUNNING, когда слот не двигается».
5. **One reading.** Modifiers do not pile onto one noun, no phrase can attach to the wrong word,
   and two facts in one line get a link word.

## Drafting

- Write Russian directly. Never draft in English for later translation: translation is the
  source of the calques these rules ban. Never use an English calque where a normal Russian
  word exists.
- Short text comes from speech, not from a label. First say the thought aloud as to a colleague on
  a call, then shorten that sentence to the cell or heading. A cell shortened from a ready concept
  name tends to carry the English concept with it. When the reader asks «что значит X», the
  answer is usually the cell they needed.
- Before turning a fix into a rule («не пиши X, пиши Y»), look up both forms in live speech: the
  author's corpus if `author/` names one, and ordinary Russian texts on the web. If X lives
  naturally in another context, narrow the rule to the context where it fails, or keep the fix
  without a rule. A small corpus is a reference for how people say a thing; zero hits there is not
  proof that a phrase is wrong.
- Never let editing history leak into the text. No sentence argues against a version the reader
  never saw, justifies why something was added, or emphasises a correction. Test each sentence:
  would it read the same in a from-scratch draft? If not, rewrite it as a plain statement.
  Corrections belong in the chat reply.

## Voice

- The address form is set per project, and one text never mixes forms. Take it from the
  project's framing doc, its existing texts or `author/general.md`. If nothing settles it, ask.
  Never use the impersonal «следует выполнить».
- First-person plural present for joint actions: «Смотрим, какие базы данных видны», «Разберём
  это дальше». First-person singular only for the author's recommendations and opinions,
  sparingly: «рекомендую нажать Ctrl+B».
- Active verbs over bureaucratic passive:
  - До: «В этом материале будет описана концепция Lakehouse, показаны многие возможности Iceberg,
    проведено сравнение с DWH.»
  - После: «Мы разберём концепцию Lakehouse, пройдём по возможностям Iceberg на реальных
    операциях и сравним всё это с DWH.»
- Natural colloquialisms where a practitioner would say them: «грабли», «раскидывает по нодам»,
  «а то и по разным каталогам». The sentence around them stays grammatical and complete.
- Code, buttons and pages do not think, see or mention: «колонки, которые упоминает ваш `SELECT`»
  -> «колонки из вашего `SELECT`».

## Word order

Direct order: subject before predicate. Inversion is legal Russian, and generated text reaches for
it sentence after sentence, which makes the result sound literary and translated.

- До: «управляют им обычными HTTP-запросами» -> После: «им управляют обычными HTTP-запросами»
- До: «Отвечает Connect всегда в JSON» -> После: «Connect всегда отвечает в JSON»
- До: «Порядок Kafka гарантирует внутри партиции» -> После: «Kafka гарантирует порядок внутри
  партиции»

Inversion stays where the fronted word links the sentence to the previous one: «Отсюда два
написания одного имени». The test: does the first word repeat something the reader just read? If
a verb was pulled forward for rhythm, put it back.

**Actor at the end, object in front.** Russian marks both with the same form here, so the reader
cannot tell which noun acts until the sentence is over. Check 1 of «Short text» applies to every
sentence:

- До: «файл закрывает таймер» -> После: «таймер закрывает файл раньше счётчика»
- До: «Вечерний пик должен выдержать только приём событий» -> После: «Сервис приёма событий должен
  справиться с вечерним пиком»

**A place phrase in front is not a link.**

- До: «в `test` попадают только коммиты, готовые к релизу» -> После: «Ветка `test` принимает
  только коммиты, готовые к релизу»
- До: «В `dev` лежат изменения, которые ещё не прошли TEST» -> После: «`dev` содержит изменения,
  которые ещё не прошли TEST»

A noun in front of a code span («таблица», «колонка», «ветка») gives the sentence a subject. A
concrete verb («содержит», «хранит», «описывает») replaces the dash and «это». One fronted shape
stays: «для X есть Y».

**The object never opens an instruction.**

- До: «Коммит Трофима вы перенесёте в `test`» -> После: «Перенесите коммит Трофима в `test`»

**«X говорит, что...»** about a status line, field or response is a stamp. Say what it does:
«подтверждает», «означает только, что», «в ответе видно». For a field with a value, name the
value: «в `trace` лежит причина».

**An action noun does not act.** Put the real actor back, or drop the actor:

- До: «Удаление через REST API отключает коннектор» -> После: «Через REST API вы удаляете только
  сам коннектор»
- До: «Таблица собирает всё, что сломалось» -> После: «В таблице ниже собрано всё, что сломалось»

## Sentence length

Read the sentence aloud. Split it when the subject is lost by the end, when a subordinate clause
sits inside another subordinate clause, or when it holds more than three parts. The number of
commas is not a criterion.

- До: «Первую читает ваш исходный коннектор, третью - тот, который вы подняли в упражнении, а
  `..._pub2` не принадлежит никому.» -> После: «Первую читает ваш исходный коннектор, третью -
  тот, который вы подняли в упражнении. `..._pub2` не принадлежит никому.»

A деепричастный оборот is fine when its action and the main verb share a subject and happen
together. A separate thought gets its own sentence. An in-sentence enumeration of four or more
items becomes a bullet list. Two or more parallel parts (steps, tasks) go into a list.

Vary sentence length. Two short simple sentences in a row about the same thing are a reason to
join them, three in a row are an error.

Telegraphic fragments are out: every sentence has a verb unless it is a list item.

## Linking and weight

Text without links reads choppy and dry. Links go between sentences and clauses as words:
«поэтому», «а», «но», «после чего», «прежде чем». Keep linked thoughts (cause and effect, condition
and conclusion, concession, purpose) in one sentence: «потому что», «поэтому», «если», «хотя»,
«чтобы», «который». Separate sentences are for separate thoughts. Clauses follow one another and do
not nest. Among correct variants, the one with fewer words wins only if it still shows the link.

Cause first, then «поэтому», then the effect. A colon after a short verdict makes the reader work
out the link:

- До: «Новый коммит для повтора проверки не нужен: код не изменился» -> После: «Код не изменился,
  поэтому новый коммит для повтора проверки не нужен»

A general rule comes before the case it explains.

A preposition phrase is lighter than a bare case form when it names the means: «с помощью кнопки
**Clear Dag Run**», «в виде копии с другим хешем» (not «копией с другим хешем»).

## Claims

The author edits for substance as often as for style. These rules cover what a text claims.

- Keep the author's exact point and its limits. Do not reshape a story or argument into a neater,
  broader claim: «проблема не в том, что данные разные. Проблема в том, что КОД разный».
- Every claim about a tool or the reader's current stack must survive an expert's objection. No
  "always" where it is "often": «write 3 sql dialects - also not always true»; «свежесть около
  суток» rather than an inflated contrast.
- Unpack any compressed claim. If a sentence needs the author to ask «почему? объясни мысль», it
  is not done. A reference the reader cannot decode (a case name, a routing trick) is explained or
  cut.
- Name what the reader gains, not an abstract verdict or how the thing is built. A «почему X»
  gives the reasons a team picks X, in words the reader already knows:
  - До: «Название инструмента без этой цепочки ответом не считается» -> После: «Расширить
    кругозор и перестать предлагать инструменты по привычке»
  - До (почему Kafka): «топик `orders` читают загрузчик и сервис уведомлений» -> После: «уже есть
    во многих командах, понятно как сопровождать, хорошо масштабируется»
  - До: «Row-level deletes: position и equality delete-файлы» -> После: «UPDATE, DELETE и MERGE
    без перезаписи партиций»
- Neutral words for the reader's current setup: «привычный стек», never «старый стек».
- A conclusion never undercuts the text's own thesis («можно оставить всё как было»).
- Honest numbers. Hours, prices and workload are realistic, never flattering to the offer.
- A calculation shows where every number comes from, in plain notation: «2 млн», not «2e6».

## Logic of the argument

A paragraph that argues holds a claim and the reasons for it. Check the form of each such
paragraph: whether the claim follows from the reasons. Whether the reasons are true is a matter
for «Claims». When the `logika` skill (github.com/EvilFreelancer/logika) is installed, load its
`SKILL.md` and `references/errors.md` and follow its «Правка» mode. Without it, check by hand:

- The conclusion follows from the sentences before it. A premise the reader would dispute is
  stated in the text, or the conclusion goes.
- A term keeps one meaning through the paragraph. If «слой» starts as a schema and ends as a
  disk, the paragraph proves nothing.
- One case does not turn into a rule. A story from one project stays one project.
- An «или ... или» lists every option the reader would think of, or says why the others are out.
- «После» is not «потому что». A cause needs its mechanism in the text.

Fix by weakening the claim or by stating the missing premise. Never add a fact of your own to
save a conclusion: when the fix needs a fact only the author has, ask.

## Order of sections

Each section picks up where the previous one stopped. When the first line of a section does not
make that link by itself, the previous section ends with a bridge sentence that sets up the next
one:

- «Но это не даёт автоматическое повышение. Поэтому, если вас всё никак не повысят до сеньора на
  текущей работе, есть предложение.» -> next section: «Как проверить свой уровень»

When reviewing structure, read only the headings and the first and last sentence of each section.
If that skeleton does not read as one line of thought, move or bridge the sections.

## Rearranging blocks

Rearrange sections, paragraphs and sentences when that makes the text read more smoothly and
hold together better. The rules on word order and linking work inside a sentence. This pass works
on whole blocks:

- One thought per block. A paragraph that drifts to a second topic splits, and the second half
  joins the block that already covers that topic.
- Related blocks sit next to each other. When a later paragraph picks up a thought from three
  paragraphs back, move it up next to that thought.
- Context before detail: the general claim, then the example, then the exception. A definition
  comes before the first place that needs it.
- Within a paragraph, each sentence opens with something the previous one ended on. When two
  neighbours do not connect, swap them before you add a linking word.
- The last block leads into the ending (call to action, link, question). The reader should not
  have to jump topics to reach it.

Moving a block can strand a link word («поэтому», «а», «тоже») or a pronoun whose referent is now
below it. Reread every boundary you touched. Keep the author's content and wording: rearranging
changes order, not substance. List what moved in the chat reply.

## Banned vocabulary

Replace on sight, in any position (headings, body, captions, alt text):

| Banned | Use instead |
|---|---|
| «отказ» as a noun for an error | «ошибка». The verb stays legal: «ClickHouse откажется выполнять запрос» |
| «коннекция» | «подключение» |
| «представляет собой» | plain verb or dash construction: «Лабораторный стенд - небольшой кусок реального стека» |
| «молча», «молчит», «тихо», «тихий» for "without an explicit error" | name what is absent: «без явной ошибки», «`trace` пустой», «в логе ни одного сообщения», «ответ неполный, ошибки нет» |
| «плата», «цена», «компромисс», «чего стоит» for a trade-off or a cost | state both sides plainly: «`double` округляет до пятнадцати значащих цифр», «промежуточные версии строки не сохраняются» |
| «в данной работе», «на данный момент» | «в этой работе», «здесь», «сейчас» |

## AI-slop patterns

**One sentence template.** Generated Russian repeats one shape: subject + present-tense active
verb + object, and fills a missing subject with the impersonal plural («выгружают», «задают»,
«хранят»). Each sentence is correct; the distribution reads as non-native. The author's own text
has about 4 verbs ending in -ут/-ют per 1000 words; generated drafts had 18. Three
sentences in a row with a third-person plural verb are an error. Pick the form by what the sentence
is about, starting from the first that fits:

- the reader or the author and the reader act -> ты / вы / мы: «решается на блоке загрузки» ->
  «решаем на блоке загрузки»
- a process with no person in it -> -ся or a short participle:
  - До: «журнал, в который дописывают сообщения» -> После: «дописываются сообщения»
  - До: «Партицию выбирает хэш ключа» -> После: «Партиция выбирается по хэшу ключа»
  - До: «Подробно Iceberg разбирает урок 1.5» -> После: «разобран в уроке 1.5»
- an option or advice -> можно / полезно / нужно / лучше / могут + infinitive:
  - До: «На него ставят алерт» -> После: «Полезно ставить алёрт на лаг…»
  - До: «число партиций задают с запасом» -> После: «число партиций лучше задать с запасом»
- what the course does -> мы: «разбирают уроки 2.6 и 3.2» -> «разберём на уроках 2.6 и 3.2»
- a state -> находиться, быть, подходить: «Пока сообщения в retention» -> «Пока сообщения
  находятся в пределах retention»; «Так хранят текущее состояние» -> «Такой топик подходит для
  текущего состояния»
- a noun instead of the verb, when it stays concrete: «данные выгружают в озеро» -> «нужна выгрузка в озеро»

"Actor first" applies when the actor is named. "Active verbs over bureaucratic passive" bans
chains of «будет описана, показаны, проведено», not -ся verbs for a process.

**Epigram endings.** No punchline sentence that wraps the paragraph in a clever bow. State the
fact and stop.

- До: «Из трёх вариантов молча ошибается ровно один - тот, который выглядит самым обычным.»
- После: (deleted; the preceding sentences already said which variant fails)

**Rhetorical «не X, а Y».** Ban the strawman negation added for drama: nobody claimed X.

- До: «$snapshots, $manifests - не чёрный ящик, а обычные запрашиваемые таблицы» / «не экзотика,
  а обычный стек» -> После: «$snapshots, $manifests - обычные запрашиваемые таблицы» / «рабочая
  альтернатива классическому DWH»
- До (heading): «Две оси, а не одна» -> После: «Шарды и реплики как две оси»

Keep the contrast when the negated half tells the reader something they might wrongly assume:
«сортировка задаётся в запросе, а не в самой витрине». The rhetorical version is copular (the
negation sits right after a dash, «это» or «Дело»): «Это не пробел, а следствие устройства». The
informative version trails the real claim: «Проверка идёт по имени реплики, а не по пути». Drop
«не просто X» with or without the «а Y» half.

**Literary flourishes and drama.** Technical facts in plain words:

- До: «запросы, которые отвечают неправдой» -> После: «запросы, которые отвечают некорректно»
- До: «Перекос - половина беды. Вторая в том, что…» -> После: «Перекос - часть проблемы. Другая в
  том, что…»
- До: «Дальше - тот самый bronze-слой» -> После: «Дальше - bronze-слой»

**Intensifiers.** Cut «именно», «ровно», «буквально», «по-настоящему» unless the sentence is wrong
without them. «прямо» stays in «прямо из S3», «прямо сейчас».

**Minimisers.** «просто» says the thing is beneath attention:

- До: «Инициатор результаты просто складывает» -> После: «Инициатор складывает результаты»
- До: «вернул правдоподобный результат, просто неполный» -> После: «вернул правдоподобный
  результат, но неполный»

**Smileys.** No «:)». The sentence carries the tone or it has none. The author's files may allow
exceptions.

**Rule of three, anaphora.** Two items or a plain sentence instead of a rhythmic triple:

- До: «Ничего не почищено, ничего не типизировано толком, трогать нельзя» -> После: «Ничего не
  типизировано и не обработано толком, работать неудобно»

**Stacked adjectives and diminutives.** До: «реальный, изолированный кусочек общей песочницы» ->
После: «изолированный кусок общего стенда»

**Trailing reassurance and over-cautious qualifiers.** The fact reassures by itself:

- До: «можно выйти и вернуться позже, ничего не потеряв» -> После: «можно выйти и вернуться позже»
- До: «Она необратимо удаляет все ваши таблицы» -> После: «Она удаляет все ваши таблицы»

**Hedging asides.** One instruction instead of a lecture about edge cases. An aside stays when it
tells the reader what depends on the number: «20 или 50 тысяч, здесь важен порядок».

**Scene-setting openers.** In written text, start with content, not an announcement that content is
coming. Speaker notes may open with one spoken sentence about the topic:

- До: «Прежде чем трогать данные - коротко о модели, на которой держится всё остальное.» ->
  После: (deleted; the text starts with the first fact)

**Home-made metaphors as terms.** A figurative word nobody says in ordinary speech gives way to a
description of the action:

- До: «задать вопрос, который он открыл» -> После: «задавать вопросы в этом направлении»

**Dense clever compression.** A packed abstraction unpacks into what it means for the reader:

- До: «только то, что появляется, когда серверов становится больше одного» -> После: «только то,
  как меняется работа DE и какие грабли можно собрать при добавлении шардов»

**Headings.** Formal, descriptive noun phrases naming the mechanism or the object. No punchy or
would-be-witty titles.

- До: «Кто съел память», «Вставка, которая отчиталась раньше времени» -> После: «Использование
  памяти», «Очередь Distributed-таблицы»

## Punctuation and typography

- Reach for the dash only where grammar leaves no alternative: subject-predicate («Trino -
  распределённый SQL-движок»), verb gapping («совпавшие обновляем, отсутствующие - вставляем»),
  «это»-constructions, elliptical predicates. Everywhere else replace it without touching a word:
  - explanation or gloss -> `:`
  - apposition, or a «поэтому» / «если» clause -> `,`
  - two independent sentences welded together -> `.`
  - paired parenthetical -> `( )`
- No «clause - punchline» endings. Keep dash constructions at roughly 9 per 1000 words; above ~12
  the dash does work a colon, comma or full stop should do. The humanizer's "17-21 em dashes per
  1000 words is normal Russian" calibration does not apply.
- Product names keep official capitalisation and alphabet: ClickHouse, MinIO, Telegram (never
  «телеграмм»).

## Grammar

Style rules do not catch grammar errors, and style edits create new ones: a reordered or split
sentence often keeps a case ending from its old shape. Headings are the riskiest place because no
context around them prompts the reader to reparse.

- Verb government: the verb takes the case and preposition it needs.
  - До: «Один раз я тянул уход три месяца» -> После: «Один раз я тянул с уходом три месяца»
- Agreement: case, gender and number of every adjective, participle and pronoun match their noun,
  including across a comma or a moved clause.
- Collocation: words that do not go together in normal speech, even when each is correct alone.

## Self-check before handing text over

Run it on every new or changed sentence, even when the edit is a single sentence. A grep covers
only the word lists of item 4; every other item needs reading. Read once for each, in this order:

1. Short text: the list and the five checks of «Short text». Check 1 also runs on every
   sentence.
2. Any sentence where the subject is lost by the end or a clause nests in a clause; any chain of
   three short sentences about one thing.
3. Each «не ..., а ...»: does the negated half carry information?
4. Banned vocabulary from this file and `author/`, «просто», «именно», «ровно», dash count.
   Every verb ending in -ут/-ют: is it the impersonal plural, or the third one in a row?
   Every -ся verb: is there a person who acts?
5. Last sentence of each paragraph: epigram? First sentence of the text: announcement?
6. Any sentence that only makes sense against an earlier draft.
7. Claims: would an expert object? Is any thought compressed past what the reader can unpack? Is
   there a flattering number? Do the claim rules in `author/general.md` hold?
8. Logic: in each paragraph that argues, does the claim follow from its reasons? Run the checks of
   «Logic of the argument», with the `logika` skill when it is installed.
9. Headings plus first and last sentence of each section: one line of thought, every transition
   bridged?
10. Block order: one thought per paragraph, related blocks adjacent, context before detail, the
    last block leading into the ending. After any move, check the link words and pronouns at the
    seams.
11. Grammar, last, on the final text: one sentence at a time, headings included. For each verb,
    does it govern its object correctly? For each adjective, participle and pronoun, does it agree
    with its noun? Any pair of words a native speaker would not put together?
