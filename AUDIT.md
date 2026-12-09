# KingOfLinks — Structural Audit Report

> Generated after full inspection of all HTML files, the SQLite database (13,249 hadiths), and the Python parser.

---

## 1. HTML Block Structure (What it Should Be)

Every `hadith-block` in every HTML file should follow this exact pattern:

```html
<div class="hadith-block">
  <div class="scholar-name">اسم العالم</div>         <!-- Scholar's personal name -->
  <div class="book-info">
    <span class="book-title">اسم الكتاب</span>       <!-- Book title only -->
    <span class="chapter-info">باب / كتاب / فصل</span> <!-- Chapter / section (optional) -->
  </div>
  <div class="ref-info">
    <span><span class="ref-label">الجزء: </span><span class="ref-value">N</span></span>
    <span><span class="ref-label">الصفحة: </span><span class="ref-value">N</span></span>
  </div>
  <div class="hadith-text">
    <span class="hadith-number">N</span>              <!-- Hadith number (optional) -->
    <p>نص الحديث</p>
  </div>
</div>
```

---

## 2. Confirmed Field Definitions

| Field | CSS Class | Should Contain | Maps to DB Column |
|---|---|---|---|
| Scholar name | `div.scholar-name` | Personal name of the scholar/narrator (e.g. **ابن حجر العسقلاني**) | `source_name` |
| Book title | `span.book-title` | Title of the book only (e.g. **فتح الباري شرح صحيح البخاري**) | `book_name` |
| Chapter info | `span.chapter-info` | Chapter/section path within the book | _(part of book context)_ |
| Volume | `div.ref-info` > `ref-value` after `الجزء` | Integer volume number | `volume` |
| Page | `div.ref-info` > `ref-value` after `الصفحة` | Page number | `page` |
| Hadith text | `div.hadith-text` | The actual narration text | `hadith_text` |
| Hadith number | `span.hadith-number` | Numeric ID within the book | `hadith_number` |

---

## 3. All Identified Data Quality Problems

### Problem A — `scholar-name` contains a TOPIC DESCRIPTION instead of a name
**Scale: ~1,127 records in DB**

The `div.scholar-name` is filled with a descriptive topic phrase instead of an actual scholar name. These are parenthesised topic headers that were mistakenly placed in the scholar field during the HTML generation.

**Examples found in HTML files:**
```html
<!-- WRONG -->
<div class="scholar-name">ابن تيمية يقر برواية الشاب الأمرد ويصححه</div>
<div class="book-info"><span class="book-title">ابن تيمية</span></div>

<!-- CORRECT should be -->
<div class="scholar-name">ابن تيمية</div>
<div class="book-info"><span class="book-title">درء تعارض العقل والنقل</span></div>
```

**Pattern in DB:** `source_name` values starting with `( ` and containing long topic text like:
- `( أحاديث وروايات في تحريف القرآن )`
- `( أبو حنيفة النعمان )`
- `( أبو بكر لا يعرف الأحكام الشرعية )`

These are **page topics**, not scholar names. The scholar name ended up in `book-title` instead.

---

### Problem B — `scholar-name` contains a HADITH NUMBER
**Scale: ~124 records in DB**

Hadith sequence numbers (like `3743`, `629`, `الحديث : ( 178 )`) appear in `div.scholar-name` instead of in `span.hadith-number` inside `div.hadith-text`.

**Example:**
```html
<!-- WRONG -->
<div class="scholar-name">‏3743</div>
<div class="book-info">
  <span class="book-title">حدثنا : ‏ ‏سليمان بن حرب...</span>  <!-- narrator chain in wrong place -->
</div>

<!-- CORRECT should be -->
<div class="scholar-name">البخاري</div>
<div class="book-info"><span class="book-title">صحيح البخاري</span> <span class="chapter-info">- كتاب فضائل الصحابة</span></div>
<div class="hadith-text">
  <span class="hadith-number">3743</span>
  <p>حدثنا : سليمان بن حرب...</p>
</div>
```

---

### Problem C — `scholar-name` is a SINGLE LETTER (`ا`)
**Scale: scattered across multiple files**

Appears when the block was split mid-sentence during HTML generation. The `ا` is the first letter of the next scholar's name that got cut off.

**Example from files:**
```html
<div class="scholar-name">ا</div>
<div class="book-info">
  <span class="book-title">أبو يعلى ابن الفراء</span>  <!-- scholar name in book field -->
  <span class="chapter-info">- ابطال التأويلات...</span>
</div>
```

Here the **real scholar** is `أبو يعلى ابن الفراء` and the **real book** is `ابطال التأويلات لأخبار الصفات`. Both fields are swapped.

---

### Problem D — `scholar-name` contains EDITORIAL NOTES
**Scale: scattered**

Editorial/source notes appear in scholar-name:
```html
<!-- WRONG -->
<div class="scholar-name">[النص طويل لذا استقطع منه موضع الشاهد ]</div>
<div class="book-info"><span class="book-title">صحيح البخاري</span></div>
```

The note `[النص طويل لذا استقطع منه موضع الشاهد ]` belongs inside `div.hadith-text` as a `<p>` tag, not in scholar-name. The scholar is missing entirely from this block.

---

### Problem E — `scholar-name` contains a QURANIC VERSE
**Scale: isolated cases**

HTML block was split at the wrong `<hr>` and Quranic verse text ended up in scholar-name:
```html
<!-- WRONG -->
<div class="scholar-name">سورة : { وَاللَّيْلِ إِذَا يَغْشَى @ وَالنَّهَارِ إِذَا تَجَلَّى @ ( الليل : 1</div>
<div class="book-info"><span class="book-title">2 ) }</span></div>
```
This is a broken split — the verse should be inside `hadith-text` and there should be a proper scholar/book header.

---

### Problem F — `book-title` contains the SCHOLAR NAME (swapped fields)
**Scale: very common**

Scholar name ends up in `span.book-title` while `div.scholar-name` is wrong, empty, or has only a single letter.

**Example:**
```html
<!-- WRONG -->
<div class="scholar-name">ا</div>
<div class="book-info">
  <span class="book-title">أبو يعلى ابن الفراء</span>
  <span class="chapter-info">- ابطال التأويلات لأخبار الصفات - فصل ثان</span>
</div>

<!-- CORRECT -->
<div class="scholar-name">أبو يعلى ابن الفراء</div>
<div class="book-info">
  <span class="book-title">ابطال التأويلات لأخبار الصفات</span>
  <span class="chapter-info">- فصل ثان يتعلق بليلة الإسراء</span>
</div>
```

---

### Problem G — `book-title` contains NARRATOR CHAIN TEXT
**Scale: moderate**

A full `حدثنا / أخبرنا` narrator chain appears inside `span.book-title` instead of inside `div.hadith-text`.

**Example:**
```html
<!-- WRONG -->
<div class="scholar-name">الكليني</div>
<div class="book-info">
  <span class="book-title">محمد بن يحيى، عن سعد بن عبد الله ،عن إبراهيم بن محمد الثقفي، عن علي بن المعلى...</span>
</div>

<!-- CORRECT -->
<div class="scholar-name">الكليني</div>
<div class="book-info">
  <span class="book-title">الكافي</span>
  <span class="chapter-info">- كتاب الحجة - باب مولد النبي (ص)</span>
</div>
<div class="hadith-text">
  <p>محمد بن يحيى، عن سعد بن عبد الله ،عن إبراهيم بن محمد الثقفي...</p>
</div>
```

---

### Problem H — `book-title` contains COMBINED Scholar + Book (no separator standard)
**Scale: common**

Multiple separator styles are used to combine scholar and book in one field:

```html
<!-- Variations all found in files: -->
<span class="book-title">السيد الخوئي -كتاب الطهارة</span>
<span class="book-title">صحيح البخاري -كتاب فضائل الصحابة</span>
<span class="book-title">صحيح مسلم-كتاب الإيمان</span>
<span class="book-title">صحيح مسلم-كتابالرضاع- باب :التحريم بخمس رضعات</span>
```

**Correct split:** Everything before the `-` goes into `scholar-name`, everything after is `book-title` + `chapter-info`.

---

### Problem I — `book-title` contains a QURANIC VERSE REFERENCE as book name
**Scale: isolated**

```html
<!-- WRONG -->
<div class="scholar-name">صحيح البخاري</div>
<div class="book-info">
  <span class="book-title">سورة المائدة : 117</span>
  <span class="chapter-info">- باب : { كُنتُ عَلَيْهِمْ شَهِيدًا... }</span>
</div>

<!-- CORRECT -->
<div class="scholar-name">البخاري</div>
<div class="book-info">
  <span class="book-title">صحيح البخاري</span>
  <span class="chapter-info">- تفسير سورة المائدة (117) - باب : { كُنتُ عَلَيْهِمْ شَهِيدًا... }</span>
</div>
```

The Quran verse reference is a chapter location, not the book title.

---

### Problem J — `book-title` is EMPTY or just a partial letter
**Scale: 4,253 records with empty book_name in DB (32%)**

Many blocks have `div.scholar-name` correctly filled but `span.book-title` is missing or just `"ا"`. The book title needs to be added.

---

## 4. Special Folder Patterns

### `Threef/` — Content organized by Scholar/Book, not topic
Files `1Bkhari.html` through `27Taleefat.html` each represent one book/scholar's narrations. In these files:
- `div.scholar-name` correctly holds the book name (e.g. `صحيح البخاري`)
- But `span.book-title` often holds chapter headers or narrator chains
- The scholar's personal name (e.g. محمد بن إسماعيل البخاري) is never shown — only the book title appears in `scholar-name`

### `Daeefa/` — Shia weak hadiths
Same structure as all other folders. `scholar-name` = Shia scholar, `book-title` = the Shia book (الكافي, بحار الأنوار, etc.). Issues: narrator chains land in `book-title`.

### `Mkhalfoon/` — Deep subfolder nesting (2 levels)
Files like `Mkhalfoon/1Abubaker/4Fltah.html`. CSS path: `../../modern.css`. Structure is otherwise identical.

### `ImamAli/`, `ImamHussain/`, etc. — Mix of Sunni and Shia sources
Both Sunni books (صحيح البخاري, مسند أحمد) and Shia books (الكافي, بحار الأنوار) appear. The same `scholar-name` / `book-title` rules apply for both.

---

## 5. Database Impact Summary

| Issue | Affected DB Column | Count |
|---|---|---|
| Empty `source_name` | `source_name` | 450 |
| `source_name` = topic description | `source_name` | ~1,127 |
| `source_name` = hadith number | `source_name` | 124 |
| Empty `book_name` | `book_name` | 4,253 |
| `book_name` = scholar name (swapped) | `book_name` | significant |
| `book_name` = narrator chain | `book_name` | moderate |
| `book_name` = combined scholar+book | `book_name` | common |

---

## 6. Normalization Goals (Next Step)

When cleaning/standardizing, apply these rules to every `hadith-block`:

1. **`div.scholar-name`** → Must be a **person's name only** (النووي، البخاري، ابن حجر العسقلاني). No numbers, no topic text, no verse text, no editorial notes.

2. **`span.book-title`** → Must be a **book title only** (صحيح البخاري، الكافي، بحار الأنوار). No scholar name, no narrator chain, no chapter path.

3. **`span.chapter-info`** → All chapter/section/باب/كتاب paths go here. Can be multiple spans.

4. **`div.hadith-text` > `span.hadith-number`** → All numeric hadith identifiers (e.g. `3743`) go here.

5. **Splitting combined fields** — When `span.book-title` contains `Scholar - Book`, split on `-` and place the scholar in `div.scholar-name`.

6. **`[النص طويل...]` editorial note** → Move to first `<p>` in `div.hadith-text`.

---

## 6b. Multi-Book Scholar Disambiguation

Several scholars authored multiple books. The correct book title depends on **file/folder context** and **volume number**. Known mappings:

### الطبراني — Volume determines which معجم:
| Volume range | Book title |
|---|---|
| ج1–2 | المعجم الصغير |
| ج3–10 | المعجم الأوسط |
| ج11+ | المعجم الكبير |

### ابن حجر العسقلاني — Context determines book:
| File context | Book title |
|---|---|
| Rijal/narrator criticism files | تقريب التهذيب **or** تهذيب التهذيب **or** لسان الميزان |
| Hadith commentary context | فتح الباري شرح صحيح البخاري |
| Companion biographies | الإصابة في تمييز الصحابة |
| General | الإصابة في تمييز الصحابة (default) |

### الذهبي — Context determines book:
| File context | Book title |
|---|---|
| Rijal/narrator criticism | ميزان الاعتدال في نقد الرجال |
| Companion/scholar biographies | سير أعلام النبلاء |
| Brief narrator entries | الكاشف في معرفة من له رواية |
| Default | سير أعلام النبلاء |

### البيهقي — Context determines book:
| File context | Book title |
|---|---|
| Fiqh/legal topics | السنن الكبرى |
| Prophet's life/miracles | دلائل النبوة |
| Faith/creed | شعب الإيمان |
| Default | السنن الكبرى |

### الطبري — Name ambiguity (TWO different scholars):
- **الطبري** (d. 310H): محمد بن جرير — books: تفسير الطبري (جامع البيان), تاريخ الأمم والملوك
- **المحب الطبري** (d. 694H): أحمد بن عبد الله — books: ذخائر العقبى في مناقب ذوي القربى, الرياض النضرة في مناقب العشرة
- When `bt` = 'ذخائر العقبى', scholar **must** be **المحب الطبري**, not الطبري.
- **Confirmed fix**: `ImamAli/1AlAyat/34Serran.html` b12 corrected from `الطبري` to `المحب الطبري`.

---

## 6c. Patterns Discovered During Automated Cleanup (Sessions 5–6)

### Pattern K — Missing scholar-name div entirely (structural absence)
**Distinct from Problem F:** The `<div class="scholar-name">` element is completely absent from the block (not just empty). The `span.book-title` holds the scholar name as its entire content.

```html
<!-- WRONG — div entirely missing -->
<div class="hadith-block">
  <div class="book-info">
    <span class="book-title">الطبراني</span>    <!-- scholar name stored here -->
  </div>
  ...
</div>

<!-- CORRECT -->
<div class="hadith-block">
  <div class="scholar-name">الطبراني</div>
  <div class="book-info">
    <span class="book-title">المعجم الكبير</span>
  </div>
  ...
</div>
```
**Fix:** Insert new `<div class="scholar-name">` before `<div class="book-info">`, set book-title from global mapping.

### Pattern L — scholar_eq_book (both fields contain the same scholar name)
After inserting a missing scholar-name div (Pattern K), both `scholar-name` and `book-title` contain the same value. This happens when the only available data was the scholar name — there was no separate book title stored.

**Fix:** Apply book title from global scholar→book mapping (see §6b), using in-file context first (other blocks in same file with same scholar), then volume-number logic (الطبراني), then global default.

### Pattern M — Truncated book-title fragments
`span.book-title` contains only a partial word: `'ا'`, `'تا'`, `'كتا'`, `'شر'`, `'ك'`. These are the first letter(s) of a book title that was truncated during HTML generation.

**Fix:** Infer book title from scholar + file context. If the fragment matches the start of a known book title (e.g. `'كتا'` → كتاب السنة or كتاب الصلاة), use that. Otherwise flag for live-data verification.

### Pattern N — Quran surah name in scholar-name (variant of Problem E)
`div.scholar-name` contains a surah name only (e.g. `'البقرة'`, `'آل عمران'`) while `span.book-title` contains the Quran verse text. This differs from Problem E (long verse text in sn) — here only the surah name appears.

**Root cause:** The block's first line was a Quran verse context header; the surah name was extracted as the "scholar."

**Fix:** Scholar should be the actual hadith scholar whose citation follows. If the block is purely a verse header with a citation, the scholar and book are both unknown without live data.

**Open instance:** `ImamAli/1AlAyat/34Serran.html` b1 — sn=`البقرة`, bt=Quran verse, ref=ج1/ص708. Live page appears to show ابن رشد but text was garbled. **Flagged for manual review.**

### Pattern O — Combined content in scholar-name (Problem H variant in sn field)
Scholar-name contains combined `Scholar - Book - Chapter` text:
```html
<div class="scholar-name">ابن عساكر -تاريخ دمشق- حرف : ا</div>
```
**Fix:** Split on ` -`: first part → scholar-name, second part → book-title, third part → chapter-info.

---

## 6d. Missing Page Numbers (Pattern P)

**Scale: 624 blocks across 171 files** (as of session 6)

Blocks have `الجزء:` (volume) but no `الصفحة:` (page). The page number exists on the live site but was omitted from the local HTML.

**Live site URL pattern:** `http://kingoflinks.net/{folder}/{path}.htm` (note `.htm` not `.html`)

**Fetch constraint:** The web_fetch tool only allows URLs provided by the user or appearing in search results. Fetching 171 files requires the user to provide URLs in batches.

**Arabic number encoding:** Live pages return garbled Arabic text (encoding issues in the markdown extraction). Numbers remain readable but Arabic labels are corrupted. Use numeric patterns only for extraction.

**Format variations found on live site:**
- Simple page: `ص123`
- Span: `ص100 / 101`  
- Multi-page: `ص274 / 176 / 419`
- Range: `ص140 إلى 149` (stored as `140 - 149`)

**رقم الحديث vs صفحة:** Some blocks on the live site use `رقم الحديث:` (hadith number) instead of `الصفحة:`. When fixing, check which label type is used per block on the live site.

---

## 7. Known Good Examples (Reference)

The following blocks are correctly structured and can serve as templates:

**Sunni book reference (correct):**
```html
<div class="hadith-block">
  <div class="scholar-name">ابن حجر العسقلاني</div>
  <div class="book-info">
    <span class="book-title">فتح الباري شرح صحيح البخاري</span>
    <span class="chapter-info">- كتاب الحدود - باب : رجم الحبلي من الزنا إذا أحصنت</span>
  </div>
  <div class="ref-info">
    <span><span class="ref-label">الجزء: </span><span class="ref-value">12</span></span>
    <span><span class="ref-label">الصفحة: </span><span class="ref-value">129</span></span>
  </div>
  <div class="hadith-text">
    <p>النص طويل لذا استقطع منه موضع الشاهد</p>
    <p>- .... قوله : ( فوالله ما كانت بيعة أبي بكر الا فلتة )...</p>
  </div>
</div>
```

**Shia book reference (correct):**
```html
<div class="hadith-block">
  <div class="scholar-name">الشهيد الثاني</div>
  <div class="book-info">
    <span class="book-title">شرح اللمعة</span>
  </div>
  <div class="ref-info">
    <span><span class="ref-label">الجزء: </span><span class="ref-value">3</span></span>
    <span><span class="ref-label">الصفحة: </span><span class="ref-value">96</span></span>
  </div>
  <div class="hadith-text">
    <p>- ... علي بن أبي حمزة البطائني وهو من الكذابين...</p>
  </div>
</div>
```

**With hadith number (correct):**
```html
<div class="hadith-block">
  <div class="scholar-name">الدارقطني</div>
  <div class="book-info">
    <span class="book-title">رؤية الله</span>
    <span class="chapter-info">- ذكر الرواية عن أم الطفيل امرأة أبي بن كعب</span>
  </div>
  <div class="ref-info">
    <span><span class="ref-label">الجزء: </span><span class="ref-value">1</span></span>
    <span><span class="ref-label">الصفحة: </span><span class="ref-value">358</span></span>
  </div>
  <div class="hadith-text">
    <span class="hadith-number">286</span>
    <p>286 - حدثنا : محمد بن اسماعيل الفارسي...</p>
  </div>
</div>
```

---

## 8. Open Issues — Require Manual Review

The following issues could NOT be resolved automatically. Each is flagged with the exact file, block, and reason.

### 8a. Unresolvable scholar-name blocks

| File (live URL) | Block | Issue | Reason |
|---|---|---|---|
| http://kingoflinks.net/ImamAli/1AlAyat/34Serran.htm | b1 | sn=`البقرة` (SURAH_IN_SN) | Live page showed garbled Arabic; first block appears to reference ابن رشد ج1/ص708 but cannot confirm. Page already set. |
| http://kingoflinks.net/ImamAli/1AlAyat/34Serran.htm | b12 | sn=`الطبري` but book=`ذخائر العقبى` | ذخائر العقبى was written by **المحب الطبري** (d.694H), not الطبري the historian (d.310H). Scholar name likely wrong. |

### 8b. Missing page numbers still requiring live URL fetches

624 blocks across 171 files need صفحة values from the live site. Full list in session audit output. Waiting for user to provide URLs in batches.

---

## 9. Session Progress Log

| Session | Commits | Issues Fixed | Issues Remaining |
|---|---|---|---|
| Sessions 1–4 | Multiple | loose_p, frag_note, bad_scholar in 5 folders | All other folders |
| Session 5 | b3ff4b4, ffa682b, b250f93, 9a302cb | 122 loose_p, 508 loose_p, 133 scholars, 1344 missing scholar divs | missing_page, scholar_eq_book, empty_scholar |
| Session 6 | ea4cb88, caf0d12 | 1076 scholar_eq_book, 64 empty scholars, partial pages | 624 missing_page, 2 open manual-review |


---

## 10. Clean-Text Block Parsing Logic

When a live page is fetched as clean text (not garbled markdown), each hadith-block appears in this exact pattern:

```
Scholar — Book Title — Chapter/section context
الجزء : ( N ) - رقم الصفحة : ( N )

[ النص طويل لذا استقطع منه موضع الشاهد ]

- .... hadith text ...
```

**Mapping to HTML fields:**

| Clean-text part | HTML field |
|---|---|
| First line before first ` - ` | `div.scholar-name` |
| Second part (book name) | `span.book-title` |
| Third part (chapter/section/verse reference) | `span.chapter-info` |
| `الجزء : ( N )` | `ref-label` الجزء + `ref-value` N |
| `رقم الصفحة : ( N )` | `ref-label` الصفحة + `ref-value` N |
| `[ النص طويل... ]` + narration | `div.hadith-text` > `<p>` |

**Separator between blocks on live page:** ` --- ` (three hyphens)

**Confirmed example** from `34Serran.htm` b1:
```
ابن كثير - تفسير ابن كثير - تفسير سورة البقرة : 272
تفسير قوله تعالى : { لَّيْسَ عَلَيْكَ هُدَاهُمْ ... }
الجزء : ( 1 ) - رقم الصفحة : ( 708 )
[ النص طويل لذا استقطع منه موضع الشاهد ]
- .... وقال ابن أبي حاتم : ...
```
→ scholar=`ابن كثير`, book=`تفسير ابن كثير`, chapter=`تفسير سورة البقرة : 272 - تفسير قوله تعالى...`, ج=1, ص=708

**Note on `رقم الصفحة` label:** Live pages use `رقم الصفحة :` (with رقم). HTML blocks use `الصفحة:` (without رقم). Both map to the same `ref-label` = `الصفحة:` in HTML. Some blocks use `رقم الحديث:` instead — these are hadith-numbered sources, stored in `span.hadith-number`, not `ref-info`.


---

## 11. Scholar → Book Mapping (Confirmed)

When `scholar_eq_book` occurs (sn=bt), or when bt is empty, use this confirmed mapping:

| Scholar | Correct Book Title | Notes |
|---|---|---|
| ابن قدامة | المغني | Default when no chapter context |
| ابن قدامة | الشرح الكبير | When chapter-info mentions الشرح الكبير |
| الطحاوي | شرح مشكل الآثار | When context is hadith analysis |
| الطحاوي | شرح معاني الآثار | When context is fiqh |
| الآجري | الشريعة | Default |
| الشربيني | السراج المنير شرح الجامع الصغير | When ج=4 |
| البكري الدمياطي | إعانة الطالبين | Default |
| اليعقوبي | تاريخ اليعقوبي | Default |
| ابن عبد البر | الاستيعاب في معرفة الأصحاب | Companion biographies |
| الصنعاني | تفسير عبد الرزاق | Tafsir context |
| الصنعاني | المصنف | Hadith collection context |

---

## 12. الطبراني Volume→Book Rule (Confirmed)

| Local ج value | Correct book | Action |
|---|---|---|
| ج1–2 | المعجم الصغير | Keep volume, fix bt |
| ج3–10 | المعجم الأوسط | Keep volume, fix bt |
| ج11+ | المعجم الكبير | Keep volume, fix bt |

**Example fixed:** `Mkhalfoon/24Waleed/4Saher.html` b7 had local ج2/bt=المعجم الصغير → live showed ج8/ص234 → corrected to ج8/bt=المعجم الأوسط.

When local volume contradicts the الطبراني rule, trust live page volume over local.

---

## 13. Typo Fixes Found

| Wrong | Correct | Location |
|---|---|---|
| تقسير ابن أبي حاتم | تفسير القرآن العظيم | 18Khoms/2,3,4 b19,b9,b12 — scholar should be ابن أبي حاتم not الرازي |
| ابن قدامه | ابن قدامة | Multiple files |
| ابن ابي شيبة | ابن أبي شيبة | Multiple files |

**Note on تفسير ابن أبي حاتم:** The book is correctly titled `تفسير القرآن العظيم`. The scholar field sometimes shows `الرازي` (his family name), but should be `ابن أبي حاتم` (عبد الرحمن بن أبي حاتم الرازي). Always use `ابن أبي حاتم` as scholar name.

---

## 14. Hadith-Text Must Always Be Present

**CRITICAL RULE (added session 7):** The `hadith-text` div must ALWAYS be present when the live page shows narration content. A block with scholar/book/ref but no `hadith-text` is a content loss error — not a formatting issue.

**Rule:** Hadith text always appears **after** page numbers in clean-text format:
```
الجزء : ( N ) - رقم الصفحة : ( N )
[ النص طويل... ]
- .... hadith text
```

If `hadith-text` is missing from a local block, check live page and restore the full narration with proper `<span class="hadith-number">` + `<p>` structure.

**Fixed examples:**
- `ImamHussain/4Syed/16IbnAsaker.html` b5: hadith 3250 narrator chain restored
- `ImamHussain/4Syed/16IbnAsaker.html` b6: hadith 3840 narrator chain restored
- `ImamHussain/4Syed/16IbnAsaker.html` b9: two أنس بن مالك and حميد بن أنس paragraphs restored

---

## 15. Data Injection Error — Critical Warning

**NEVER apply page/volume data from one file to blocks in a different file.**

Session 7 caught a critical error: page data from `ImamAli/1AlAyat/1Ttheer/19IbnAsaker.html` was accidentally applied to `ImamHussain/4Syed/16IbnAsaker.html` b8-b11, producing completely wrong volume+page values (ج13/208 etc. instead of the correct ترجمة pages).

**Prevention rule:** Before applying any live-page data to a block, ALWAYS verify:
1. The local block's scholar/book matches what the live page shows for that block
2. The volume number matches
3. The hadith number (if present) matches

If any field mismatches, DO NOT apply — flag as open issue instead.

---

## 16. Session Progress Log (Updated)

| Session | Commits | Fixes Applied | Missing Pages After |
|---|---|---|---|
| Sessions 1–4 | Multiple | loose_p, frag_note, structural fixes in 4 folders | — |
| Session 5 | b3ff4b4–9a302cb | 1,876 structural fixes | 624 |
| Session 6 | ea4cb88–caf0d12 | 1,076 scholar_eq_book, 64 empty scholars | 618 |
| Session 7 | 50e6a10–4907dcb | 34Serran b1/b10/b12/b19/b20, 70 المحب الطبري | 596 |
| Session 8 | 652bd00–a7f7713 | Batch 1: 22 pages + 6 vols + 12 structural | 596→ |
| Session 9 (sitemap) | 0b1e05c–a5f855f | 57 pages, 8 vols, 20+ structural, hadith-text restores | 561 |
| Session 10 | 93fb789 | 64 pages + 30 structural (6 large files) | 497 |

**Current state (Session 10 end):** missing_page=497, empty_scholar=1, scholar_eq_book=0



## 17. Live-verification findings — AhlAlBait batch 25 (2026-10-20)

This is an **additive live-source audit note**; historical audit metrics above must not be treated as present-day verification.

- Target pages: `AhlAlBait/3Mbahala/6IbnKatheer.html` (4 original source blocks), `7Syooti.html` (2), `8Tabari.html` (6).
- All three were missing an independent original Quranic `page-intro`. Its omission can escape a block-count audit.
- Full passage diffs showed omitted Quran wrappers `{ }`, sura/verse citations (`آل عمران : 61`; `آل عمران : 59 - 60 - 61`), diacritics, punctuation and small text fragments. A 95–99% similarity score is not sufficient, even if paragraphs appear to align.
- The three HTML files were revised and their committed contents re-read on `main` (commits `62ea6273`, `f66d7bcf`, `8febfe37`), followed by checklist update `33305cda` (recorded 75/210).
- **Residual defect requiring follow-up:** in `AhlAlBait/3Mbahala/8Tabari.html`, source/hadith number `2634` remained both inside a `hadith-number` element and at the beginning of a `<p>` element. Directly verify live original and remove only the redundant duplication, preserving the hadith number once in the correct field. The prior `[x]` does not supersede this documented issue.
- New regression checks: missing `page-intro` at page start; text extraction stripping `{ }`, `@`, Quran verse labels or combining paragraphs; number duplication across elements; original heading mistakenly placed in `hadith-text`; bibliographic information displaced into other fields; original source headings and sequential hadith-block boundaries.
- A clean automated audit or successful commit alone does **not** meet the DONE rule; source text, ownership, and block structure must all be verified, and the exact committed file must be re-read.

**Resolution 2026-10-20:** The previously noted duplicate number `2634` in `AhlAlBait/3Mbahala/8Tabari.html` has been corrected after direct comparison with the original `kingoflinks.net` page. It now appears only once in the HTML `hadith-number` field; the redundant number in the following paragraph was removed. HTML commit: `504dcd46`, re-fetched and checked from `main`. The earlier note is retained as historical evidence of the failure mode.


## Required Audit Sign-off: Complete Fix Only (2026-10-20)

**Zero tolerated known discrepancies at batch sign-off.** Audit all three layers separately against the *current* original: (1) complete meaningful content, (2) correct ownership in `page-intro`, `scholar-name`, `book-title`, `chapter-info`, `ref-info`, `hadith-number`, `hadith-text`, editorial and analysis fields, and (3) one-to-one ordered source-block boundaries. Restore all missing, altered, moved or duplicated text, including Quran punctuation, verse references, unusual characters and bibliographic markers. A partial repair or a matching count is never a pass. Commit repairs, read the final committed files back from `main`, and perform full post-commit checks before checklist sign-off. If any known discrepancy or verification gap remains, the batch is **not finished** and the next batch may not start.


## Live-source audit additions — recurring failure modes, batches 46–50 (2026-10-21)

Use this as a **per-page and per-block sign-off checklist**, alongside the earlier three-gate verification requirement:

- [ ] Match `sitemap.xml` original URL and decode original correctly (including `windows-1256` where applicable); verify entire original, not earlier reports.
- [ ] Check page heading, independent `page-intro` where present, navigation, all original source counts and boundaries in order.
- [ ] Require `scholar-name` as a standalone field, not nested under `book-info` (observed in `9Khleefa/3Muslim.html`, `7Hakim.html`).
- [ ] Validate complete `book-title` against the source; reject truncated titles (observed `ا` in `8Njoom.html`) or titles inferred from a chapter or scholar.
- [ ] Assign every source-specific book/chapter/section heading to `chapter-info`, not `hadith-text`. Verify every repeated heading separately (34 sources in `9Khleefa/4IbnHnbal.html`).
- [ ] Count each independent source block even where hadith numbers repeat (e.g. `1821` in `3Muslim.html`); require number ownership only in `hadith-number` without redundant opening-body duplication.
- [ ] Compare complete narration across original/local paragraph splits **within the same block**; then inspect for small missing words, punctuation and Quran text even if similarity is >99% (e.g. `وأنا أمان لأصحابي` in `8Njoom.html`).
- [ ] Preserve editorial-note brackets and classify source judgments independently under `analysis-note` (e.g. `نوع الحديث : صحيح`).
- [ ] Allow only certain, meaning-preserving repairs of clear accidental split words, e.g. `ر سول`→`رسول`, `ا لترمذي`→`الترمذي`, `ا لمستدرك`→`المستدرك`, `حد يث`→`حديث`, `ا لجزء`→`الجزء`; document them as typo normalizations, not source omissions. **Do not** normalize ambiguous/source-significant spelling, numerals, references or religious quotations without evidence.
- [ ] For `Main*.html`, audit each ordinal, destination, unique label, count, order and page total; `7SafinatNooh/Main61.html` was a concrete failure with 13 repeated labels and erroneous counts.
- [ ] If Sandbox expires or quota blocks creation, resume an available named session and repeat any interrupted original-source comparisons; technical failure is not a pass.
- [ ] Commit all repairs, re-fetch the latest committed contents (`main` or exact commit SHA, avoiding stale raw-cache responses), redo the three gates and only then mark `tjek.md` entries `[x]`.

**Audit principle:** A difference traceable solely to an indisputable stray space/word split may be corrected; otherwise the original is authoritative. Do not silently excuse other mismatches using the typographical exception.


## Narrator evaluation card audit (2026-10-21)

- [ ] When an original page has a narrator-assessment grid/table, count each original narrator cell and each assessor–verdict pair; compare them **cell by cell and in order** against `narrator-card` and `narrator-evaluation` elements. Preserve all independent remarks in `narrator-remark`.
- [ ] Verify structured field ownership: `narrator-name` = narrator only; `evaluation-scholar` = assessing scholar only; `evaluation-text` = exact original assessment only; separate source citations and hadiths retain their own fields. Never replace missing attributions by guesswork.
- [ ] Check shared `modern.css` and responsive layout: 3 columns desktop, 2 tablet, 1 mobile; original Arabic readable, all assessments immediately visible, no per-page inline styling duplicates.
- [ ] **Verify deployed assets**, not only repository files: live page must contain the intended `narrator-card` markup **and** live `/modern.css` must include `.narrator-grid` and corresponding styles. If deployment is stale, redeploy the right `main` commit and re-check the public site.
- [ ] Preserve full original bibliography, commentary and independent source boundaries alongside narrator cards. A passed card/UI audit does not replace full original-to-local three-gate page verification.
- [ ] Regression examples: `10Hrbhom/2Trmethee.html` 6 cards / 22 assessments and `3IbnMajah.html` 6 cards / 31 assessments, checked against the original tables (53 assessments total). These totals are specific to these pages, **not** a template count for future pages.


## Mandatory independent character-by-character original-text verification (2026-10-27)

**Completion gate — non-negotiable:** A page is NOT fully verified merely because the deployed HTML matches a locally reconstructed HTML file, because source counts match, or because GitHub matches deployment. The reconstruction itself MUST be independently checked against the actual corresponding `kingoflinks.net` original `.htm` page.

1. Retrieve the actual original URL identified in `sitemap.xml` (decode `windows-1256` correctly when applicable) and the FINAL committed GitHub `.html` version. Use original source HTML/text, not another local reconstruction, old audit, checklist tick, or cached raw GitHub response as the independent authority.
2. Identify **every** meaningful original text segment in DOM/source reading order: title / `page-intro`, ALL source headers, author, book, chapter, volume/page/page ranges, hadith numbers, full narration, Quranic content including diacritics and `{ }`, editorial notes, footnotes (`الحاشية`, `الحاشية رقم`), analyses, separators and any text outside `<p>` elements. Do not lose text split among nested elements or text nodes.
3. Map each original segment to the correct structural owner in the FINAL committed HTML; compare **character by character** for content, punctuation, digits, Arabic letters, Quranic diacritics, brackets, symbols, and editorial wording, **for every individual original text segment**, not only totals or representative samples. Separately confirm field ownership and independent source/block boundaries/order; equal words appearing in the wrong field do not pass.
4. Account explicitly for purely presentational HTML markup and documented harmless whitespace/entity normalisation. Do **not** silently erase real characters or meaningful spacing to force a match. Only fix unambiguous source typographical/spacing defects under the existing narrowly qualified project rule, documenting the exception. Any unexplained mismatch or original text without a mapped destination is a **failure** requiring correction and another complete comparison.
5. Perform the comparison against the **post-commit** file, not only the pre-commit candidate. Record a per-page evidence summary (number of original segments vs. verified mapped segments, original source blocks vs. local `hadith-block` count/order, exact comparison result, and every justified normalisation/exception). The production check is additional, **not a substitute** for independent original-to-final-content comparison.
6. Only after **zero unexplained original-to-committed-content mismatches**, correct ownership and source grouping, all corrections committed, and deployment aftercheck may the page be marked `[x]` in `tjek.md`. Never advance a batch with missing character-level verification; reopen earlier `[x]` pages if this evidence was not actually collected.

**Mandatory wording in status reports:** Distinguish “deployment matches reconstruction” from “every original text segment independently compared character by character to final committed HTML.” Never report full original fidelity or absolute no-missing-content verification unless the latter check was actually performed and passed.


## Seerah batch 13 — independent original-source aftercheck (2026-10-27)

Scope, against the corresponding `kingoflinks.net` `.htm` originals decoded as `windows-1256`, and the committed/deployed `.html` pages:
- `Seerah/1Zahf/OTH/18Other.html`: 8/8 independent source blocks; 8/8 complete narration texts found as contiguous matching sequences in the original after whitespace normalisation; 8/8 volume/page pairs equal; numbered hadith values present.
- `Seerah/2Mnafig12.html`: 3/3 source blocks; 3/3 matching narration texts; 3/3 volume/page pairs equal; hadith number 2779 preserved.
- `Seerah/3Hawdh.html`: 20/20 bibliographic source blocks; 20/20 matching narration texts; 20/20 volume/page pairs equal; all visible hadith numbers preserved. Original page counter says 21 narrations; this is not itself evidence for a 21st independent source block.
- All book-title and scholar strings checked for presence against original source; chapter strings checked against the original continuous body text. In `18Other.html` source block 5, chapter information spans TWO adjacent original header paragraphs; the joined structured chapter text consequently is not a single continuous original substring.
- Comparison method: independently re-fetched original body text, collapsed HTML-origin whitespace, compared **entire individual local narration strings** as exact contiguous Unicode substrings (not similarity scores), compared all numeric bibliography values character-for-character, and checked metadata. Editorial material embedded in narration strings is included in these checks.
- **Evidence limit:** This confirms text equality *after documented whitespace normalisation*, not raw source-byte equality, and does not certify a fully audited one-to-one character mapping for every original source header and navigational text node. An absolute claim of zero raw-character discrepancies requires a more granular source-node-to-field comparison. The current `[x]` marks predate that stricter level; do not treat this entry alone as proof that the full new mandatory gate is satisfied.


## Seerah batch 13 — mandatory paragraph, field and source-boundary re-verification (2026-10-27)

**Final result: PASS — all three pages, 31/31 independent original source sections.** This replaces the evidence limitation in the preliminary audit entry above; the preliminary report was not itself sufficient for approval.

Originals obtained freshly through Vercel Sandbox, using Python `urllib.request` with `User-Agent: Mozilla/5.0`, from the original `kingoflinks.net` `.htm` URLs; decoded as `windows-1256`. Corresponding `.html` files were re-fetched from the committed GitHub `main` ref **after** the corrections. The independent comparison operated on the original source HTML and the resulting committed HTML, not on the earlier audit or cached extracted narration snippets.

| Original → committed page | Original sections split at original `<hr>` boundaries | Local `hadith-block` | Final failures |
| --- | ---: | ---: | ---: |
| `Seerah/1Zahf/OTH/18Other.htm` → `Seerah/1Zahf/OTH/18Other.html` | 8 | 8 | 0 |
| `Seerah/2Mnafig12.htm` → `Seerah/2Mnafig12.html` | 3 | 3 | 0 |
| `Seerah/3Hawdh.htm` → `Seerah/3Hawdh.html` | 20 | 20 | 0 |

**Exact verification scope and procedure:** Each original source section, including its full narration and source-attached editorial text (including text nodes outside `<p>` elements), was reconstructed in DOM reading order, associated with its specific original bibliography paragraph, and compared character by character with the matching `hadith-text` in the same ordered committed `hadith-block`. Only HTML-origin whitespace/nonbreaking spaces and the leading bidirectional right-to-left format marker before some original numbered narrations were normalized. The original number-to-narration hyphens are now explicitly present in the committed HTML. Original source chapter/header paragraphs were also mapped individually against each block's `scholar-name`, `book-title` and `chapter-info`, permitting only documented cross-field source-header separator normalization. Each original bibliographic volume/page character value was matched with the corresponding committed `ref-value`, including the unusual original volume `0 8` (not silently changed to `8`). Original source order and all source boundaries match. Original heading text, heading parentheses, displayed narration counters, and top navigation labels were separately checked.

**Corrections committed:** Removed two repeated `أحمد بن حنبل - مسند الإمام أحمد بن حنبل` source headers from `hadith-text` in blocks 17 and 18 of `3Hawdh.html`, retaining their proper ownership in source metadata (commit `8d91f689f13289d7eb8cae22a57c6bf97812de51`). Restored original heading parentheses and the number-to-narration hyphen separator in all 28 numbered blocks (commits `c046d2d50e0c0a1de273772e105ad0000f4e518a`, `2a67d3d468ae71e6abd9ca74f839d79b4668e625`, `7157dda3d8917c45b1325d760e2955db0fc8d459`). Restored the original top navigation labels (commits `d95fa380be1efe7dd77fbe2546dbb9ccdd6b443f`, `6dd84b9b3f881926c4be7454b0e9a49a13724512`, `a08879bfbbb5d6660135cdd3cd28d46c4d40e483`).

**Final aftercheck:** independently re-fetched all three original pages and the final committed GitHub `main` pages; reran the source-split/field/paragraph/text/navigation/reference/heading comparison: `8/8 PASS`, `3/3 PASS`, `20/20 PASS`, with **zero remaining failures**. The `3Hawdh` original page reports `21` narrations but contains `20` distinct bibliographic source sections; both original counter and source boundaries are preserved. FrontPage bibliographic label typo `ا لجزء` is handled as an obvious display artifact, while its volume and page values are preserved. These are decoded DOM text comparisons with documented HTML whitespace/display normalization, not a claim of raw HTML source-byte identity.


## Seerah — batch 14: independent live-original verification (2026-10-27)

Verified against the actual original `.htm` pages at `kingoflinks.net`, fetched with Python `urllib.request` (Mozilla User-Agent), decoded as `windows-1256`, and compared with the reconstructed repository HTML before committing.

- `Seerah/4JO.html` ↔ `Seerah/4JO.htm`: 30 original bibliographic sources; 30 corresponding `hadith-block` elements, in source order.
- `Seerah/5Hwalt.html` ↔ `Seerah/5Hwalt.htm`: 24 original bibliographic sources; 24 corresponding `hadith-block` elements. Two original source boundaries occur without a standard two-blank-paragraph separator and were explicitly split at their distinct source headers (paragraph indexes 69 and 91, zero based).
- `Seerah/6Inhraf.html` ↔ `Seerah/6Inhraf.htm`: 10 original bibliographic sources; 10 corresponding `hadith-block` elements.

Full source-by-source comparisons were repeated after correcting the original-derived field ownership. Each source's complete narration/editorial paragraphs was compared as exact Unicode text after normalising HTML whitespace only; each source's full author/book/chapter header was reconstructed in the correct structural fields and checked against the original header; each volume and page value was checked individually; all blocks were checked in original order. The final independent check reported `4JO: 30/30 PASS`, `5Hwalt: 24/24 PASS`, `6Inhraf: 10/10 PASS`, with zero remaining paragraph, header, or reference mismatches.

The original page headings, narration counters, and visible original homepage navigation label have also been restored. Standard site design and existing CSS linkage are preserved. This is Unicode/DOM-level original-text verification, not raw HTML byte equality, since the original FrontPage markup is intentionally not reproduced.

Changes include correcting missing/truncated book titles, restoring source attribution and chapter ownership, restoring numbered narrations and missing narration passages, and preserving editorial text. Batch 14 was not permitted to advance until all three pages passed.



## Seerah — batch 15: original-source verification (2026-10-27)

- `Seerah/7LaYrown.html`: 11/11 independently identified original bibliographic source sections, in order; verified exact normalized Unicode paragraph text, full combined source headers, volume/page values, and source-field ownership. Two original source sections share a group that cannot be separated by two blank paragraphs; their boundary was explicitly restored at original paragraph index 38. PASS.
- `Seerah/8Ayat.html`: original is a Qur'an verse listing, not a hadith-block page. Replaced a near-empty local placeholder with all **148** nonempty original text paragraphs after the original four opening title/navigation/count paragraphs. Each paragraph's complete normalized Arabic text was compared, in its original order, against the reconstructed `quran-verse` paragraphs: 148/148 exact normalized-text matches. Preserved the original displayed verse count `عدد الآيات : ( 136 )` instead of changing it to the paragraph count; preserved the original page heading and top navigation labels. No independent hadith blocks are expected on this page.
- `Seerah/9Hodhyfa.html`: 10/10 original bibliographic source sections, each checked for full paragraph text, metadata/source division, reference volume/page, and source order. PASS.

All three corresponding `.htm` pages were freshly fetched from `kingoflinks.net` via Vercel Sandbox Python `urllib.request` with a Mozilla User-Agent and decoded correctly as `windows-1256`. The existing site CSS linkage and overall page-wrap/navigation styling are retained. Comparisons concern exact Unicode text after HTML-whitespace normalization rather than identical historical FrontPage source HTML bytes.


## Seerah — batch 16: original-source verification (2026-10-27)

The original `.htm` pages were freshly fetched directly from `kingoflinks.net` in a Vercel Sandbox with Python `urllib.request` and Mozilla User-Agent, then decoded as `windows-1256`. The corresponding `.html` pages were reconstructed without changing the site's existing `modern.css` dependency or general page layout.

- `Seerah/10Slook.html`: 13 distinct original bibliographic sources vs. 13 local `hadith-block` elements, original order and boundaries preserved. The original narration count is `14`, which is displayed unchanged and is not mistaken for a count of independently sourced blocks.
- `Seerah/11Ysalli.html`: 2/2 independently sourced blocks restored and checked.
- `Seerah/12Yalam.html`: 7/7 independently sourced blocks restored and checked.

For each of the 22 source blocks, all original narration/editorial paragraphs (including paragraph boundaries) were checked for exact equality of decoded Unicode text after HTML whitespace normalization; original complete source headers were checked against the concatenated structurally assigned `scholar-name`, `book-title`, and `chapter-info` fields; each volume and page value was checked against the `ref-value` fields; order and source boundaries matched. Hadith numbers were put in `hadith-number` without losing the original narration prefix, and the original headings and displayed counters were restored. Three missing scholar fields found by the final audit were corrected and independently rechecked. Final local results: `10Slook 13/13 PASS`, `11Ysalli 2/2 PASS`, `12Yalam 7/7 PASS`, with zero detected source text/header/reference mismatches.

These are comparisons of decoded DOM text with HTML whitespace normalization, not claims of identical historical FrontPage HTML bytes. Files are to be independently re-fetched from the committed `main` and matched against the verified working copies.


## Seerah — batch 17: live-original content, field ownership, and block verification (2026-10-27)

Original pages were freshly retrieved from `http://kingoflinks.net/Seerah/` through Vercel Sandbox Python `urllib.request` and decoded as `windows-1256`. Original source sections were identified by the bibliographic volume/page paragraphs and the original paragraph separators.

- `Seerah/13Ytboon.html` ↔ `13Ytboon.htm`: 4 original sources, 4 local `hadith-block` elements. Source fields and exact Arabic narration paragraphs reconstructed; author field of the fourth source (`ابن ماجه`) was restored on final review.
- `Seerah/14Yltqyan.html` ↔ `14Yltqyan.htm`: 2 original sources and 2 source blocks; preserved original Quran quotation and all reference data.
- `Seerah/15Sbab.html` ↔ `15Sbab.htm`: 2 original sources and 2 blocks; preserved original narration text and associated metadata.

Verification checks the complete original per-source decoded Arabic text in original order, paragraph boundaries, and combined scholarly source headers against `scholar-name`/`book-title`/`chapter-info`, and original page/volume numbers against `ref-value`, normalizing only HTML whitespace. The displayed original page headings and narration counts and the existing site `modern.css` linkage are retained. Original Microsoft FrontPage HTML source bytes are not claimed to be identical.


## Seerah — batch 18: original source, field, and block verification (2026-10-27)

All three current original `.htm` files were fetched directly from `http://kingoflinks.net/` using Vercel Sandbox Python `urllib.request` with a browser User-Agent and decoded as `windows-1256`. Corresponding `.html` files on GitHub `main` were corrected and independently re-fetched after committing. Comparisons check exact normalized Unicode paragraph content (normalizing only HTML whitespace, not changing wording or punctuation), the correct author/book/chapter/reference fields, and the source order/boundaries.

- `Seerah/16Shahadtain.html` ↔ `16Shahadtain.htm`: **2/2 original source blocks**. Both complete narrations exactly match original source text when the separately structured hadith numbers `392` and `67` are rejoined with ` - `. Restored original `حدثنا`, punctuation, references, original parenthesized title and narration count. Kept the documented unusual source spelling `م سند`. The first narration’s original chapter heading is in `chapter-info`, not `hadith-text`.
- `Seerah/17Mbayoon/1AbuAlGhadiah/1.html` ↔ `1.htm`: **25/25 distinct original bibliographic sources**, restoring the eight source blocks absent from the former 17-block local page. Original author/book/chapter lines, all references including `الهامش`, the original parenthesized page heading, the `( قاتل عمار )` internal heading, editorial markers, hadith-number fields, and 61 original source-text paragraphs are preserved in order. All 137 original nonempty paragraphs are accounted for across navigation, page heading/count, page-intro, source metadata, references and narration. Unusual original reference spacing `ا لجزء` is preserved.
- `Seerah/17Mbayoon/2AlBalawi/1.html` ↔ `1.htm`: **17/17 distinct original bibliographic sources**. The displayed original narration count is `22`, not the source block count. Original `1 - 2` section intro, page heading/counter, source metadata, reference numbers and 35 original source-text paragraphs are preserved. All 84 original nonempty paragraphs are accounted for.

A fresh independent post-commit source-by-source audit was run against the actual raw GitHub `main` HTML and the original freshly fetched `.htm` text. For all **44/44** blocks, the reconstructed author and book were checked against the original source header; chapter-info paragraphs and original in-header subdivisions were checked in original order; `ref-info` including volume, page ranges and marginal notes was checked for exact normalized text equality; and every `hadith-text` paragraph including individually structured numbers was checked for exact normalized Unicode equality with its original paragraph in the same source block. The original page headings, navigation, counters, standalone headings and original paragraph ordering were also checked. Results: **16Shahadtain 2/2 PASS; AbuAlGhadiah 25/25 PASS; AlBalawi 17/17 PASS**, with zero outstanding content/field/source-block mismatches in this audit. `modern.css` was not modified and the standard page wrappers remain.

Commits: `d2c6f787252e1930e169eb8a781b4f9b83149c1b` and `3843ce6344c3e6a27d199f77920f9301474c20ab` (Shahadtain); `63051411fe9af3ef0b284fdb8fbe466a0eae14cf` (AbuAlGhadiah); `c9882cbb04da3f7148313ab166e8dc3720229575` (AlBalawi); `2ddae2d06c2d7f12d22dfa15aab92e942f8174dd` (checklist 54/75).


## Seerah — batch 19: live-original Unicode, field ownership and block verification (2026-10-27)

Fetched each current original through Vercel Sandbox Python `urllib.request` directly from `http://kingoflinks.net/` and decoded as `windows-1256`. Original pages were mapped through `sitemap.xml`. A source reconstruction parsed the original `<p>` paragraphs and source boundaries using each bibliographic `الجزء / رقم الصفحة` line, treating consecutive blank original paragraphs as source delimiters. The complete original paragraph inventory was assigned to title, navigation, original count, intro, source fields, reference fields, and narration/editorial text, with no unassigned nonempty paragraphs. Structured hadith numbers preserve their original `N -` prefix on text rendering. Original unusual wording and punctuation were preserved, as were the shared site layout and `modern.css` link.

- `Seerah/17Mbayoon/2AlBalawi/2.html` ↔ `Seerah/17Mbayoon/2AlBalawi/2.htm`: **39/39 source blocks**; all 179 nonempty original paragraphs accounted for, including 75 narration/editorial paragraphs. The original displayed count `39` and structural intro `1 - 2` are retained.
- `Seerah/17Mbayoon/3AlJahJah/1.html` ↔ `Seerah/17Mbayoon/3AlJahJah/1.htm`: **2/2 source blocks**; all 14 original nonempty paragraphs accounted for, including four narration paragraphs. The original parenthesized heading and `1 - 2` intro no longer contaminate `scholar-name`.
- `Seerah/17Mbayoon/3AlJahJah/2.html` ↔ `Seerah/17Mbayoon/3AlJahJah/2.htm`: **13/13 source blocks**; all 67 original nonempty paragraphs accounted for, including 24 narration/editorial paragraphs. The original displayed count `20` is intentionally retained independently from the number of bibliographic sources.

**Independent post-commit audit**: Re-fetched the actual committed files from GitHub `main`. For each of all **54/54** source blocks, independently re-parsed the original source headers and compared the exact original author to `scholar-name`, the correct book title to `book-title`, all chapter segments to `chapter-info`, and the entire decoded reference paragraph (including its punctuation and numeric values) to `ref-info`; each original source's narration paragraphs were compared in original order and source ownership with rendered local `hadith-text`. Page headings, counters, and intro fields were checked as well. Every check passed with zero observed content, field ownership, or source block mismatches after normalizing only HTML whitespace. FrontPage source markup is not expected to match byte-for-byte.

HTML commits: `bca47998880763b36f57a5f309c5fcbe5343050b` (AlBalawi/2), `6e596dfbe1eb1173285495495f0b338fc48f4978` (AlJahJah/1), `58106ab02e4151cec1506d61bc9ac47011e7fb52` (AlJahJah/2). Checklist commit `7b51a49a4e453d615edc32c7cfb13aa37c975ba6`: **57/75** verified; next `Seerah/17Mbayoon/Main22.html`.


## Seerah — batch 20: original-source and menu verification (2026-10-27)

Source of truth: current original `kingoflinks.net` `.htm` pages matched with `sitemap.xml`, directly fetched using Vercel Sandbox Python `urllib.request` and correctly decoded as `windows-1256`. Complete meaningful Arabic text was preserved after normalizing only HTML whitespace in comparison; original source order, source metadata, reference strings, textual punctuation, numbers and editorial notes were checked. All three changed `.html` files were committed to GitHub `main` and independently fetched back for post-commit verification.

- `Seerah/17Mbayoon/Main22.html`: original menu page has **zero hadith blocks**, **three linked topics**, original link targets and labels, original explicit topic numbers **1, 3, 2** in the visual original table order, per-topic counters **25, 22, 61**, and total `عدد المصادر : ( 108 )`. Restored original heading `( هل رضي الله عن كل المبايعين تحت الشجرة ؟! )`, corrected navigation labels and preserved the shared menu-table styling. Post-commit independent comparison of all three menu targets, labels and counters PASS.
- `Seerah/18Yaref.html`: **8/8** separate original bibliographic source sections, all **32** nonempty original paragraphs accounted for in their appropriate page/source fields, including **9** complete narration/editorial paragraphs. The original title, displayed count, author and book attribution, chapter metadata, complete reference strings and hadith-number positions were reconstructed and independently rechecked from committed `main`. PASS.
- `Seerah/19Bsbsa.html`: **4/4** original source blocks, rather than three incomplete local blocks; all **22** nonempty original paragraphs accounted for, including **11** narration/editorial paragraphs. Original title, displayed narration count `6`, metadata, complete Arabic narration texts, hadith numbers and source boundaries were restored. Independent committed-`main` check PASS.

Both source pages underwent source-by-source field ownership checks: `scholar-name` equals the original author; `book-title` and `chapter-info` reconstitute the original full source header; `ref-info` equals the complete original reference paragraph; each structured `hadith-text` paragraph is exact Unicode text in its original source and order. Menu page verified separately, not treated as a hadith page. Original FrontPage markup is not expected to match byte-for-byte. No changes to `modern.css` were required.

HTML commits: `626cf47120d833476eb787f0ac4df452081524c2` (Main22), `71aa244d5aebd807ec8a1aa52c228871cdf0d5eb` (18Yaref), `7ba1bedecaefe12311d44bd76e97d6e1f6cdc11d` (19Bsbsa). Checklist commit: `6058294c7b35b953e249a0a380fc33fe8c026cf2`; **60/75** pages verified, next `Seerah/20Lho.html`.


## Seerah — batch 21: original source and paragraph verification (2026-10-28)

Fetched the current originals of `Seerah/20Lho.htm`, `Seerah/21Njoom.htm` and `Seerah/22Tarko.htm` directly via Vercel Sandbox Python `urllib.request` from `http://kingoflinks.net/`, based on `sitemap.xml`, and decoded as `windows-1256`. Complete decoded text, field ownership and per-source block boundaries were compared with reconstructed HTML files on GitHub `main`. Existing site layout, relative navigation and `modern.css` references were retained.

- `Seerah/20Lho.html`: **7/7** original source blocks; all **27** nonempty original paragraphs mapped and preserved, including **9** narration/editorial paragraphs. Original title, reported narration count `7`, book/chapter fields and references, including the `الحاشية` suffix, retained.
- `Seerah/21Njoom.html`: original page contains one separate opening source (the permanent committee's fatwa, including its question and answer) and **15** further bibliographic source sections. Former local page collapsed all of these into **one** block. Corrected to **16/16** original sources, preserving all **110** original nonempty paragraphs, including the fatwa's heading/question/answer and **58** narration/editorial paragraphs from the subsequent 15 sources. Original unusual words, titles, numerals, book metadata and exact reference strings retained, including volume/page ranges and source-specific subdivisions. Original display count `16` retained.
- `Seerah/22Tarko.html`: **2/2** original bibliographic sources; all **11** original nonempty paragraphs mapped and retained. Original heading, displayed count `2`, Quranic chapter headings and quotations, complete reference details and narration paragraphs retained.

**Independent aftercheck against actual committed `main` files:** Re-fetched all three files and verified exact normalized Unicode text and source order for **25/25** original source blocks; full original `scholar-name`, `book-title`, `chapter-info` and `ref-info` field attribution, body paragraph equality in every source, and page headings/narration counters. The opening nonstandard fatwa in `21Njoom` was separately verified with its own header, question and answer, rather than being misrepresented as a numeric `الجزء` source. Results: **7/7 PASS**, **16/16 PASS**, **2/2 PASS**. Whitespace normalization was limited to HTML rendering; no substantive content was omitted or rewritten.

HTML commits: `81c83fab0752e7998320a27bab362676447825a0` (20Lho), `56558a30c8a0f0aaa0dbc38688b4e9efd1c82b80` (21Njoom), `086ec2c4e94c74fc0893f06bc5a61ec2c12dbf41` (22Tarko). Checklist `846d42370f2e6a0955a2e9b2b1e86e27248866c2`: **63/75** pages verified; next `Seerah/23Tefatan.html`.


## Seerah — batch 22: live-original Unicode / source field / block audit (2026-10-28)

All three originals were identified through `sitemap.xml`, fetched from `http://kingoflinks.net/` using Vercel Sandbox Python `urllib.request` with normal browser User-Agent, and decoded as `windows-1256`. Source boundaries were reconstructed using original bibliographic reference paragraphs and the original paragraph separators, with chapter subdivisions and source-specific headings kept in correct source fields. The local `modern.css` linkage and standard layout were preserved.

- `Seerah/23Tefatan.html` ↔ `23Tefatan.htm`: **14/14 original source blocks**, all **69** nonempty original paragraphs accounted for. Original unusual heading `( الصحاب ة تتقاتل فيما بينها باليد والجريد والنعال )`, Quranic citations, source subdivisions, volume/page references, narration text and numbers retained.
- `Seerah/24Mkhnthon/1Heet.html` ↔ `1Heet.htm`: original **38/38** separate bibliographic sources restored from only 26 local blocks; all **203** nonempty original paragraphs preserved. Original `الصحابي : ( هيت )` and `مفهوم الصحابي` placed in page introductions, with source metadata and subsequent commentary in their correct block fields.
- `Seerah/24Mkhnthon/2Anjasha.html` ↔ `2Anjasha.htm`: **14/14** original source blocks restored from 13 local blocks, all **72** nonempty original paragraphs preserved. Original `الصحابي : ( أنجشة الأسود )` and `مفهوم الصحابي` remain separate page headings.

**Independent post-commit verification** fetched all three resulting HTML files from GitHub `main` after committing and re-parsed their source blocks. For each of the **66/66** original bibliographic sources, the decoded source author, book title, chapter subdivisions, complete reference text including original parenthesis spacing, and every narration/editorial paragraph were compared in exact original order. Page headings, original narration counters and page-intro fields were also verified. The first comparison used tag-to-space normalization, which falsely inserted spaces between adjacent inline reference spans on two references; a corrected tag-concatenating local comparison independently confirmed both references exactly matched the originals. All 66 source blocks passed; no outstanding content/field/block deviations were observed.

HTML commits: `e5502d77bf29b48da7d53749f97286cdd8d8c0a1` (23Tefatan), `b2555cf91111336e9754a377b60bf7f01a9ff9fe` (1Heet), `874f99df965bc038d25c8f0d8656be2d0948d1ff` (2Anjasha). Checklist: `418a68d6d2b82607a1cdcc8bab1a7bcd17cc13db` with Seerah **66/75**, next `Seerah/24Mkhnthon/3Mate.html`.


## Seerah — batch 23: original text, source ownership and block verification (2026-10-28)

Verified the three original `.htm` pages retrieved through `sitemap.xml` from `http://kingoflinks.net/` using Python `urllib.request` in Vercel Sandbox, decoded with `windows-1256`. Reconstructed the original source group boundaries at the original bibliographic reference paragraphs, including the unusual first reference spelling `ا لجزء`. All original nonempty paragraphs are assigned to original title, count, introductory headings, source headers, complete references, and narration text. Existing `modern.css` and standard page structure preserved.

- `Seerah/24Mkhnthon/3Mate.html`: **29/29** original source sections (formerly 20 local blocks), **132** original nonempty paragraphs. Original source heading `الصحابي : ( ماتع أو مانع أو ماثع )`, separate `مفهوم الصحابي`, entire chapter/ref subdivisions and textual paragraphs accounted for; original displayed narration count `28` retained separately from the number of sources.
- `Seerah/24Mkhnthon/4Hdem.html`: **9/9** original source blocks (formerly 8), all **45** nonempty original paragraphs preserved. Original `الصحابي : ( هدم أو هذم أو هرم )` and `مفهوم الصحابي` headings retained; full bibliographic source metadata preserved.
- `Seerah/24Mkhnthon/5Ana.html`: **8/8** original source blocks (formerly 7), all **43** nonempty original paragraphs preserved, including `الصحابي : ( أنه أو إنه )` and `مفهوم الصحابي`.

**Independent GitHub `main` aftercheck** re-fetched the actually committed HTML files, compared all **46/46** bibliographic source blocks to the corresponding original source sections and checked `scholar-name`, `book-title`, `chapter-info`, complete `ref-info` strings, and all source-owned `hadith-text` paragraphs in original order and exact decoded Unicode wording. Original page headings, displayed narration counters and pre-source headings were also matched. Every check PASS, with HTML whitespace normalized only for rendering. Original FrontPage markup is not required to match byte-for-byte.

HTML commits: `51ed8422edc0ee1f202372e78abedb95c84a19ef` (3Mate), `01587fe556d3bd800b137f54b30ccf03aaadefa1` (4Hdem), `d7d9fa3a60edfcfd9e9231bfbe26f353e908b3b2` (5Ana). Checklist `c9c9a1fd40126969c06f1c6f6920816a01160e06`: **69/75** complete, next `Seerah/24Mkhnthon/6Hnab.html`.


## Seerah — batch 24: original-source reconstruction and post-commit verification (2026-10-28)

Canonical originals resolved through `sitemap.xml` and fetched from `http://kingoflinks.net/Seerah/24Mkhnthon/` with Python `urllib.request` (ordinary browser User-Agent) in Vercel Sandbox, decoded as `windows-1256`. Original source headers and complete bibliographic reference paragraphs determine source boundaries. All original non-navigation paragraphs were mapped in source order, with original passage text, unusual spacing/spelling, source-specific numbers, note wording and `الحاشية` retained. The shared `../../modern.css` stylesheet and existing index navigation remain in use.

- `6Hnab.html`: **13 original bibliographic references / 13 `hadith-block` sources**, formerly 12. **58** original non-navigation paragraphs, including title and displayed count; **56/56** subsequent original text segments independently mapped and compared. Source-specific reference text including `ا لجزء` and `الحاشية : 1` retained.
- `7Twis.html`: **11/11 original bibliographic sources**, formerly 10 blocks. **51** original non-navigation paragraphs, **49/49** subsequent segments independently checked, including the Quranic text associated with the القرطبي source.
- `8Dlal.html`: **10 original bibliographic reference sections**, comprising **9 ordinary `hadith-block` sources plus 1 distinct footnote source** (ابن ابي الحديد). Former local markup had 8 `hadith-block` elements and a footnote area. **46** original non-navigation paragraphs, **44/44** subsequent text segments independently checked. The final `الهامش` section is not merged into an unrelated narration.

After HTML corrections, the committed versions were fetched independently from immutable GitHub commit-addressed raw URLs and each original non-navigation text segment after the title/count was matched to its unique `data-original-index` owner in the resulting HTML. Per-page results: `6Hnab` **0 mismatches / 56**, `7Twis` **0 / 49**, `8Dlal` **0 / 44** after whitespace rendering normalization only. Original standalone source headings and source reference boundaries are preserved. The first two original paragraphs are represented by the page title and displayed narration count rather than indexed source content. This is an original-text segment aftercheck, not merely a deployment comparison.

Final HTML commits: `6ea5a395b66d4157f1242c870ce6989075b18361` (6Hnab), `570c310f2af06bd3a4789f086f79e464b988a794` (7Twis), `dfebe3d04c150a81b71cfe8f3f3d8aa1fc7cfa72` (8Dlal).


## Seerah — batch 25: final 3 pages (2026-10-28)

Originals located in current sitemap: `Seerah/24Mkhnthon/9Other.htm`, `Seerah/24Mkhnthon/Main114.htm`, `Seerah/Main131.htm`. Fetched original HTTP content in Vercel Sandbox with browser User-Agent and decoded `windows-1256`. Retained shared `modern.css` and the existing standard 3-column menu structure.

- `9Other.html`: reconstructed **6/6** original bibliographic source sections from **5** prior local `hadith-block` elements. Original **28** non-navigation paragraph segments; 2 are title/count, and **26/26** remaining segments exactly mapped by `data-original-index` to the final committed HTML, whitespace rendering normalized, **zero unmatched segments**. `مفهوم الصحابي` is a page introduction, not an author. Editorial notes and narration numbering remain source-specific.
- `24Mkhnthon/Main114.html`: reconstructed **9** distinct original topic entries, instead of treating the split `3Mate.htm` anchor as two topics. Labels, order, counts and relative destinations individually transcribed from original menu; counts **38, 14, 28, 10, 8, 13, 11, 10, 6** total **138**. Original title and source total restored. Both return links use local HTML equivalents.
- `Main131.html`: reconstructed **24** original topics with original counts and ordering, sum **620**. Preserved original source-specific labels and the original unusual split spelling `ا لمخنثون`. The original section-link count is **137** while its subindex `Main114.htm` displays **138**; this original-source inconsistency is intentionally preserved rather than silently harmonized. Duplicate original anchors within a topic (the `11Ysalli` label, `Main114` split anchor) are represented by one full clickable topic link in the standardized menu.

Independent aftercheck fetched immutable GitHub commit files and the original 9Other text anew: **26/26** source-text segments exactly matched. Menu aftercheck verified 9 and 24 rows, the original total counts (138 and 620), internal link paths and the intentional splitting of historical HTML anchors. No new stylesheet was added.

HTML commits: `bbd2ee2dcb6664558f58728cf0a6e785fbaa3c22` (9Other), `14c4aca358259b2836d0f2a07824362eadef6d13` (Main114), `995fe75aa092de0a69cb39e25d320ff84fd87c09` (Main131).


## Tjseem — batch 1: OPEN, partial corrections only (2026-10-29)

Checklist selection after Seerah 75/75: `Tjseem/1ShabAmrad.html`, `Tjseem/2Atraf.html`, `Tjseem/3Hyah.html`. Original URLs are the matching `.htm` paths in project sitemap; original pages were fetched via HTTP from `kingoflinks.net` with a browser User-Agent and decoded using `windows-1256`. Current originals show narration totals 37, 37, and 26 respectively; **these narration totals are not independently established source-block counts**.

Original reference paragraphs containing `الجزء`: 33, 32, and 18. Local `hadith-block` counts: 37, 33, and 19. These differences must be resolved from actual source boundaries, not inferred from count totals. Preliminary exact-string checks after whitespace normalisation found unexplained mismatches in all three pages, and therefore **no page passes the three-level original-text verification gate**.

Documented partial HTML changes:
- `1ShabAmrad.html`: correctly separates Ibn Taymiyya's scholar name and `بيان تلبيس الجهمية في تأسيس بدعهم الكلامية`; moves `289 / 290` out of falsely assigned page number and retains it as an original hadith reference, preserves brackets around editorial extraction note; corrects metadata in following al-Haythami block. Commit `9f2324eeb5181ac5f67e29addbb8e2593d3a1b9e`.
- `2Atraf.html`: removes the page topic from the first block's `scholar-name`, correctly identifies al-Bukhari; corrects scholar/book/chapter ownership for the subsequent report and adds its number 4849. Commit `5211fefd5615dfb76f38018f3ae3b101d235daf5`.
- `3Hyah.html`: replaces first block's invalid scholar `>` and topic-as-book with al-Bukhari and `صحيح البخاري`; restores full opening narration as independently retrieved original paragraph and identifies hadith 6227. Commit `84be1bcfd7ea65974fa95e00b2945c073ce6a7a5`.

All three committed HTML files were re-fetched from GitHub `main` after updates and their corrected opening fields and unchanged local block counts were inspected. **This limited post-commit inspection is not a full character-by-character verification of all source segments.** The remaining local text, Quran details, source boundaries, hadith-number duplication and all per-block ownership must be independently verified and corrected. Do not mark these three pages `[x]` in `tjek.md`, and do not begin batch 2 until all three pass the full final committed-original comparison.


### Tjseem batch 1 — continued source comparison and number ownership cleanup (2026-10-29)

Re-fetched all three original `.htm` pages over HTTP with ordinary User-Agent in a fresh Vercel Sandbox, decoded as `cp1256`, and compared to fresh GitHub `main` HTML. The original paragraph checks still reported 17 longer original segments not matched as contiguous normalized local text in `1ShabAmrad`, 34 in `2Atraf`, and unresolved discrepancies in `3Hyah`. These figures are **triage**, not independently confirmed missing-source counts: cross-field splits and text alterations remain to be investigated.

Removed only exact duplicate numeric prefixes when an existing `hadith-number` immediately preceded a `hadith-text` paragraph beginning with the same number followed by a hyphen. This removes a duplicate displayed identifier without changing the remainder of the paragraph:
- `Tjseem/1ShabAmrad.html`: 16 redundant prefixes; HTML commit `f714e33e33c46699089988864d2e8a902bdd3f13`.
- `Tjseem/2Atraf.html`: 3 redundant prefixes; HTML commit `d59e78221271a71610bab9193813a35f56e5629b`.
- `Tjseem/3Hyah.html`: 11 redundant prefixes; HTML commit `c7144138c63a306ba618c33bf497a2d9d4bf7ec4`.

Post-commit GitHub `main` re-fetch verified **zero remaining instances of this precise duplicate-prefix pattern** and unchanged local block counts of 37 / 33 / 19. This check is narrow and **does not validate original-to-final content or source boundaries**. Batch 1 remains OPEN, with `tjek.md` unchanged and no authorisation to advance to batch 2.


### Tjseem batch 1 — further original-based book/chapter correction (2026-10-29)

Re-fetched original `Tjseem/3Hyah.htm` via Vercel Sandbox, decoded `cp1256`, and inspected the original al-Bukhari source headers alongside the latest `main` HTML. Corrected the misallocated `book-title` / `chapter-info` for the group of Bukhari reports containing the citation `{ وُجُوهٌ يَوْمَئِذٍ نَّاضِرَةٌ @ إِلَى رَبِّهَا نَاظِرَةٌ ( القيامة : 225 - 23 ) }`. **Preserved the original unusual `225` value** instead of silently changing it. HTML commit: `e4733db52c7439621ded61cdf2497ace62227d79`. Re-read resulting `main` file, confirming the changed fields. Other source metadata and narration text remain unverified. Batch 1 is still OPEN; no checklist ticks or advancement to batch 2.


### Tjseem batch 1 — original narration chain restoration in 2Atraf (2026-10-29)

Retrieved the original `Tjseem/2Atraf.htm` anew via HTTP / `cp1256` in Vercel Sandbox. Restored the full original opening transmission chains in hadiths `4849`, `4850`, and `4919`, from original narrative paragraphs, without replacing their subsequent local continuation paragraphs. Original chain restoration: HTML commit `f2e3619672049f46473981818b1506b4aa8b8555`; continuation for `4849` reinserted after noticing its loss during the narrow re-read: follow-up HTML commit `80a95bb4b8b0fd2498c1e7bbad01431ace9ddbbf`. Latest committed HTML was re-fetched from GitHub `main`; all three restored chains and the relevant continuations are present; local block count remains 33. **Neither those retained continuations nor all other source paragraphs have passed independent character-by-character comparison.** Batch 1 remains OPEN: do not check off pages or advance to batch 2.


### Tjseem batch 1 — continued correction of 3Hyah (2026-10-29)

Fetched original `Tjseem/3Hyah.htm` directly over HTTP with browser User-Agent in Vercel Sandbox and decoded `windows-1256`. Original paragraph text for Bukhari narrations 7434 and 7435 used to restore complete chains and wording in the corresponding two local blocks, preserving the separate `hadith-number` field. HTML commit `10fe88c786732523083894cca62befc3769c6fd9`. Latest GitHub `main` HTML re-read: both restored chains present, 19 local blocks unchanged. **Still not a full independent character-by-character aftercheck for this page or the three-page batch.** Do not mark checklist `[x]` and do not advance to batch 2.


### Tjseem batch 1 — further original narration restoration (2026-10-29)

Fetched `Tjseem/3Hyah.htm` directly over HTTP and decoded `windows-1256`. Reconstructed al-Bukhari report 7437 from the original page's original note and two consecutive narration paragraphs: retained the complete `[ النص طويل لذا استقطع منه موضع الشاهد ]` extraction note, restored full narration/continuation, assigned 7437 once to `hadith-number`, retained original bibliographic info and the separate source-block boundary. HTML commit `8ca90aebab55f5aacda0f84612421e7592b5d66e`; independent GitHub `main` re-fetch confirmed its new note/number and 19 local blocks. **No full page or batch source-to-commit verification has passed.** Tjseem batch 1 remains OPEN; `tjek.md` unchanged.


### Tjseem batch 1 — 1ShabAmrad original narrations 286, 287, 127 (2026-10-29)

Re-fetched `Tjseem/1ShabAmrad.htm` using Vercel Sandbox HTTP and browser User-Agent, decoded `windows-1256`. Replaced three truncated or altered opening hadith paragraphs using original source paragraph indices 24, 28, 31 for reports 286, 287, 127, keeping their existing separate block boundaries and numbers. Committed HTML as `ad56f5b86813c948993001a756f93cb10ebb0e97`; re-fetched GitHub `main` and verified the three report fields and chain text remain present, and local block count is 37. This narrow change is not a complete independent source-text verification. **Batch 1 remains OPEN, checklist unchanged, batch 2 prohibited until final full verification.**


### Tjseem batch 1 — 1ShabAmrad original quotation restoration and concurrent edit guard (2026-10-29)

The canonical original `Tjseem/1ShabAmrad.htm` was fetched again over HTTP and decoded `windows-1256`. The complete original paragraph beginning `- .... وفي هذا الخبر من رواية ابن أبي داود` (including its Quranic punctuation and bracing) was restored into the first Ibn Taymiyya source block. HTML commit `c63d9b1dbdb290d6def00f97bee5ef4e433f51cb`; independent post-commit GitHub read confirmed the opening, braces and the existing count of 37 local blocks. A broader attempted repair was **not** committed because the GitHub branch head moved between read and update (409 conflict). The newer version was re-read before applying this narrow source-backed update, so no intervening changes were overwritten. **Full three-page original-to-committed content, field and block-boundary verification still pending.** Keep the batch open and checklist unchanged.


### Tjseem batch 1 — Ibn Qutayba original paragraph correction (2026-10-29)

Fetched canonical `Tjseem/1ShabAmrad.htm` over HTTP using Vercel Sandbox and decoded as `windows-1256`. Restored the complete original paragraph beginning `- .... قالوا : ومما يدل على ذلك أيضا حديث` into the Ibn Qutayba / `تأويل مختلف الحديث` block, and restored the original brackets around `[ النص طويل لذا استقطع منه موضع الشاهد ]`. HTML commit `8ac32c69a370ad6c65b7a5ba8b16c4fa72a27099`. Re-fetched committed GitHub main HTML confirming the target text/note and 37 local blocks. This is a narrow verified correction, **not** full page character-level verification. All three pages in batch 1 remain unchecked pending complete content, field and source-boundary aftercheck; batch 2 must not start.


### Tjseem batch 1 — Haythami pair correction (2026-10-29)

Re-fetched the original `Tjseem/1ShabAmrad.htm` via Vercel Sandbox (windows-1256). Restored source narrations 11738 and 11745 in their respective al-Haythami blocks, corrected the second block book title `معجم الزوائد`, changed the mislabelled page `179` to hadith reference `179`, and separated report number 11745 into `hadith-number`. HTML commits: `4466ae742402b2cbca699aca45075f9029224fac`, `1ca2a7a50ca8b361cf98568de3da082d7e6f50cf`. Re-fetched the latest GitHub `main` HTML and verified both reports, second book title and unchanged 37 local blocks. **Full original-to-commit content, field and block structure verification remains incomplete.** Keep batch 1 open; do not check off in `tjek.md` or proceed to batch 2.


### Tjseem batch 1 — critical correction to Haythami field mapping (2026-10-29)

A post-commit check detected that a preceding incremental edit had accidentally placed report 11738 inside the Ibn Taymiyya block and duplicated narration numbers in the next two blocks. **Do not rely on the earlier audit statement for commit `4466ae74` as a final verification.** Re-fetched original `1ShabAmrad.htm` and rebuilt the three original opening text segments in their correct separate blocks: Ibn Taymiyya quote at original paragraph 8, al-Haythami 11738 at paragraph 11, and al-Haythami 11745 at paragraph 14. Restored the original editorial note in the first block and exactly one report identifier in each corresponding block. Final corrective HTML commit `cd74f6d792436e6e797789d26b4333246a4f58d9`; re-read `main` and checked the three specific source-text placements and 37 local blocks. Other page content has NOT undergone the required independent full original comparison. Batch 1 remains OPEN and `tjek.md` must stay unchanged.


### Tjseem batch 1 — Abu Yala metadata correction (2026-10-29)

Compared original `Tjseem/1ShabAmrad.htm` (windows-1256) source header `أبو يعلى ابن الفراء - ابطال التأويلات لأخبار الصفات - فصل ثان يتعلق بليلة الإسراء` with the reconstructed local entry, and corrected the wrongly assigned book title `طبقات الحنابلة` to original `ابطال التأويلات لأخبار الصفات`, retaining `فصل ثان يتعلق بليلة الإسراء` as chapter-info. Also restored original brackets for its source extraction note. Committed HTML `146caf4944c7cf304ca8e90f4122a72e5b39b195`, independently re-fetched `main` and confirmed metadata and 37 local source blocks. This is **not** complete text, ownership, and source-block verification for batch 1. Do not update `tjek.md` or move to batch 2.


### Tjseem batch 1 — three additional field/note corrections (2026-10-30)

Retrieved original `Tjseem/1ShabAmrad.htm` over HTTP in Vercel Sandbox and decoded `windows-1256`. Original source heading for Ibn al-Jawzi is `ابن الجوزي - العلل المتناهية في الأحاديث الواهية - كتاب التوحيد - باب في ذكر الصورة`. Corrected local block's misleading `صفة الصفوة` book title to `العلل المتناهية في الأحاديث الواهية`, with remaining chapter info in `chapter-info`. Restored original square brackets around editorial extraction notes for the two preceding Abu Yala sources. HTML commit `19a1204af5b36f1341884c7b0f58955a6fe4b438`; GitHub main re-fetch confirms exact corrected book label, both brackets and unchanged 37 local blocks. **Complete original passage, source boundary and field ownership review remains outstanding for all three batch-1 pages.** Checklist remains unchanged; batch 2 not authorised.


## Tjseem — batch 1: FINAL VERIFIED AND CLOSED (2026-10-30)

**Scope:** `Tjseem/1ShabAmrad.html`, `Tjseem/2Atraf.html`, `Tjseem/3Hyah.html`. All three corresponding original `.htm` URLs were verified in the current repository `sitemap.xml`. Originals fetched anew from `http://kingoflinks.net/` using browser User-Agent and decoded `windows-1256` (`cp1256`). The entire local HTML for all three pages was rebuilt from original source sections, including meaningful original text in legacy HTML nodes *outside* `<p>` tags. This final audit **supersedes all preceding provisional/open/incomplete notes for Tjseem batch 1**.

**Immutable post-commit original-source afterchecks:**

| Page | Original source groups vs. local hadith-blocks | Original reference fields checked | Meaningful original narrative segments checked | Discrepancies | Final HTML commit |
|---|---|---|---|---|---|
| `1ShabAmrad.html` | 37 / 37 | 37 / 37 | 75 / 75 | 0 | `3e866be2e7b9d95655101469ef75cb43aa7e9aa5` |
| `2Atraf.html` | 33 / 33 | 33 / 33 | 65 / 65 | 0 | `a353e0daa03fe5874a1bd755877b93af4b748e22` |
| `3Hyah.html` | 19 / 19 | 19 / 19 | 37 / 37 | 0 | `d278ff5e893b0ae0bc9d2c6f82a08cf66be52b12` |
| **Total** | **89 / 89** | **89 / 89** | **177 / 177** | **0** | |

After rebuilding, the original `.htm` was fetched again and compared to immutable GitHub HTML commits. Checks verified independent original source ordering through `data-original-source-start`, each `ref-info`, each original narrative segment including extra-paragraph legacy text in the corresponding `hadith-text` and `hadith-number`, and original editorial notes. Comparisons ignored only rendering-neutral whitespace/legacy directional characters. **No source content was invented or deliberately modernised.** Unusual original book spelling, punctuation, number ranges, `@`, `{ }`, original Quran citations (including the unusual `القيامة : 225 - 23`) and original reference wording were preserved.

**Independent field-ownership check:** All 89 original source heading/metadata groupings were compared token-by-token for Arabic words and numerals against local `scholar-name`, `book-title`, and `chapter-info`; **0 missing source metadata tokens**. Each of 89 blocks has exactly one `scholar-name`, `book-title`, `ref-info`, and `hadith-text`; HTML block counts **37 + 33 + 19 = 89** unchanged from documented original-source segmentation, with no mergers or splits. The printed original *narration counts* of 37, 37, and 26 are distinct from counts of bibliographic source sections (37, 33, 19); this distinction was preserved rather than fabricating blocks.

**Page/title checks:** The original topic headings and navigation text were restored on all three pages. The original Ibn Taymiyya introductory line `ابن تيمية يقر برواية الشاب الأمرد ويصححه` is explicitly preserved in the separate `page-intro` on `1ShabAmrad.html`. All pages retain the existing `../modern.css` link and site-wide styling. Each rebuilt source carries its original paragraph indices to enable future database migration and audits.

**Final GitHub main structural re-read:** Verified the full 37, 33, 19 counts respectively for `hadith-block`, `scholar-name`, `book-title`, `ref-info`, `hadith-text` and `data-original-source-start`, and verified each of three originals exists in the current sitemap. No errors.

**Decision: ALL THREE PAGES VERIFIED, batch 1 CLOSED.** The first three Tjseem checkboxes in `tjek.md` are authorised to be marked `[x]`; Tjseem status becomes **3/23**, leaving **20** pages. Next batch starts `Tjseem/4Yad.html` only in a subsequent explicitly continued batch, not as part of batch 1.


## Tjseem — batch 2: FINAL VERIFIED AND CLOSED (2026-10-30)

**Scope:** `Tjseem/4Yad.html`, `Tjseem/5Yora.html`, `Tjseem/6Ain.html`. The matching original `.htm` pages were fetched directly over HTTP from `kingoflinks.net`, identified from the current `sitemap.xml`, and decoded as `windows-1256` (`cp1256`). Every original source block was reconstructed from meaningful original HTML text, including text outside `<p>` elements and original bibliographic metadata. The final immutable GitHub commits were **independently re-fetched** and compared to newly fetched originals.

| Page | Original bibliographic sources / local hadith-blocks | Reference fields checked | Original meaningful content segments checked | Original/committed text and metadata discrepancies | Final HTML commit |
|---|---:|---:|---:|---:|---|
| `4Yad.html` | 29 / 29 | 29 / 29 | 57 / 57 | 0 | `d3453bbbdc4bf3eed8f0a68e5f819ec8f7ff0cf0` |
| `5Yora.html` | 15 / 15 | 15 / 15 | 52 / 52 | 0 | `2247be9fb7754d1d9f5c22e89de20072edc8c469` |
| `6Ain.html` | 6 / 6 | 6 / 6 | 7 / 7 | 0 | `22c2039b7c2ff03d26f82b230df4f976ee25afcb` |
| **TOTAL** | **50 / 50** | **50 / 50** | **116 / 116** | **0** | |

The source-block boundaries were checked using immutable `data-original-source-start` attributes against original document source indices. All source-specific reference text is preserved in its matching `ref-info` field, including original numeric formatting and page intervals. Each original source's meaningful content concatenation was checked directly against the corresponding committed `hadith-text`, including `hadith-number` content. Arabic metadata and original numerals from every source heading were independently checked against the corresponding `scholar-name`, `book-title`, and `chapter-info` fields. **No missing original metadata tokens.** Original source order and separate source-block boundaries were preserved, with no mergers or splits. Only rendering-neutral whitespace and legacy bidi marks were normalized during comparisons.

The original page topics and navigation spacing were restored. Original hadith text, Quran text, references, notes, symbols, `@`, braces, source grouping, and unusual spellings or figures were preserved without speculative corrections. Standalone original report identifiers `104`, `1130`, `1131`, and `1162` through `1170` in `4Yad.html` were explicitly assigned to `hadith-number`, without changing their narration text. All three pages retain the site's existing `../modern.css` design. All **50** source sections contain their own scholar, book, bibliographic reference and narrative fields.

**Decision: all three pages verified, Tjseem batch 2 CLOSED.** Update `tjek.md` to **6/23** and mark only the three batch-2 pages `[x]`. **17** Tjseem pages remain. Next batch begins with `Tjseem/7Arsh/1Ateet.html`, but it was not started during batch 2.


## Tjseem — batch 3: FINAL VERIFIED AND CLOSED (2026-10-30)

**Scope:** `Tjseem/7Arsh/1Ateet.html`, `Tjseem/7Arsh/2Hamalah.html`, `Tjseem/7Arsh/3Maa.html`. All matching original `.htm` URLs were confirmed in the current `sitemap.xml`. Originals were re-fetched via Vercel Sandbox directly from `http://kingoflinks.net/` and decoded as `windows-1256` (`cp1256`). Source headings, references, hadith content, notes and meaningful legacy text outside `<p>` were assigned to the correct source sections in original order.

**Important structural repairs:** `1Ateet.html` originally had only **2 local** `hadith-block` elements despite **23** distinct original bibliographic sources; all 23 were restored. `2Hamalah.html` originally had **17 local** blocks against **18** original sources; 18 restored. `3Maa.html` originally had **3 local** blocks against **7** original sources; all 7 restored. This count distinction reflects **source blocks**, not page-level printed counts of narrations. No original sources were merged or divided. Original unusual bibliographic spellings (including `القرآنسورة`) and source-number wording were retained.

| Page | Original sources / committed local blocks | Source ref fields checked | Meaningful original text segments checked | Post-commit original comparison discrepancies | Final HTML commit |
|---|---:|---:|---:|---:|---|
| `7Arsh/1Ateet.html` | 23 / 23 | 23 / 23 | 33 / 33 | 0 | `d9e483fd888ca88ac18080fe6d184450008eecb2` |
| `7Arsh/2Hamalah.html` | 18 / 18 | 18 / 18 | 20 / 20 | 0 | `6faca1acc87600f332bfb8beddfdd81c766e0f43` |
| `7Arsh/3Maa.html` | 7 / 7 | 7 / 7 | 11 / 11 | 0 | `3a9586950d2a25c8c207565461e28c2e0bb438fa` |
| **TOTAL** | **48 / 48** | **48 / 48** | **64 / 64** | **0** | |

**Independent immutable-commit original aftercheck:** Each source's original source-order index was checked against its `data-original-source-start`, all reference text compared against `ref-info`, all source-specific original meaningful text compared with the matching `hadith-text` including `hadith-number`, and original source-heading Arabic words and numerals independently compared with the `scholar-name`, `book-title`, and `chapter-info` fields. All three page topics were also checked against the original headings. Result: **0 textual omissions, reference mismatches, or missing metadata tokens** in those checks. Differences in whitespace and legacy bidirectional marks alone were normalized. Existing page layout and `../../modern.css` were preserved.

**Final GitHub main structural check:** Re-fetched each committed file; `hadith-block`, `scholar-name`, `book-title`, `ref-info`, `hadith-text` and original-source marker counts all match at **23**, **18** and **7** respectively. The source pages all appear in the current project sitemap.

**Decision:** Tjseem batch 3 **CLOSED**, three pages authorised for `[x]` in `tjek.md`, bringing the section to **9/23** pages verified, with **14 remaining**. Next batch begins at `Tjseem/7Arsh/4Arsh.html`; it has NOT been started here.


## Tjseem — batch 4: VERIFIED AND CLOSED (2026-10-30)

**Scope:** `Tjseem/7Arsh/4Arsh.html`, `Tjseem/7Arsh/5Shams.html`, and the index `Tjseem/7Arsh/Main94.html`. Confirmed all original corresponding `.htm` URLs exist in repository `sitemap.xml`, fetched the original pages directly from `http://kingoflinks.net/`, and decoded originals using `windows-1256`. Matched source content with committed immutable GitHub HTML, not merely earlier audits or local text. Original FrontPage layout artefacts were normalized without rewriting original meaningful text, and site-wide `../../modern.css` preserved.

**4Arsh:** Replaced one merged local `hadith-block` with **5 distinct original source blocks**, matching original order and `data-original-source-start` indices `4, 8, 11, 14, 17`. All **5 source references and 5 original meaningful hadith/quote segments** verified against immutable HTML commit `0181180b496c3161255f5593e04b6c2e3f6c3903`; no mismatches. Checked original headings, Arabic tokens and source numeral ownership against `scholar-name`, `book-title`, `chapter-info`; **0 missing source-heading tokens**. Original topic heading restored.

**5Shams:** Replaced one merged local block with **5 original source blocks**, source indices `4, 7, 11, 15, 18`, each with its own original `ref-info` and full narrative. All **5 source references and 5 original meaningful narration segments** independently matched with immutable HTML commit `6e22179bd1acd95f4a6573fe50a5b09f20182c12`; no mismatches. Original Quran quotation, chapter ownership, Arabic heading tokens and original topic heading checked; **0 missing metadata tokens**.

**Main94 index:** Compared the original `Main94.htm` (table with **5** source links) to immutable GitHub commit `27639f4f1074aa271ce11bdde2603057a7765419`. Original title and heading: `( روايات تدعي بأن لله عزوجل عرش ذو أطيط والعياذ بالله )`; original total `عدد المصادر : ( 59 )`. Verified all five topic labels, original individual source counts **23, 19, 7, 5, 5** and matching `.html` links for original `.htm` destinations, with **zero deviations**. Corrected both back-navigation labels and preserved valid reconstructed destinations `../../index-2.html` and `../Main133.html`. The page is an **index**, with 5 `menu-table` rows, **not** 5 hadith blocks.

**Final GitHub main reread:** Found exactly **5, 5, and 0** hadith blocks respectively, with matching scholar/book/ref/text fields on the two source pages, 5 menu rows on index, `../../modern.css` on all three, and sitemap membership confirmed. Original-source-block counts, text ownership and link/count associations pass. Only formatting-neutral whitespace and legacy bidi markers were normalized in comparisons.

**Decision:** Tjseem batch 4 **CLOSED**, authorize `[x]` for all three pages in `tjek.md`. Tjseem total after marking: **12/23** verified, **11 remaining**. Batch 5 begins at the next unchecked page `Tjseem/8Dar.html` and was not started in this batch.


## Tjseem — batch 5: VERIFIED AND CLOSED (2026-10-30)

**Scope:** `Tjseem/8Dar.html`, `Tjseem/9Ydhak.html`, `Tjseem/10Yhrwel.html`. Confirmed these are the first three unchecked Tjseem pages in `tjek.md`, and all original `.htm` URLs appear in the repository `sitemap.xml`. A fresh Vercel Sandbox downloaded the three current originals directly over HTTP 200 from `kingoflinks.net` (25,546 / 42,543 / 8,998 raw bytes respectively) and correctly decoded complete originals as `windows-1256`/`cp1256`. Verified against the committed, immutable GitHub HTML revisions, not older local text or audit records.

| Page | Original distinct source sections / final `hadith-block` | Complete original source-text sequences compared | Bibliographic reference fields checked | Last verified HTML commit |
|---|---:|---:|---:|---|
| `Tjseem/8Dar.html` | 5 / 5 | 5 / 5 | 5 / 5 | `1ca545fdc922ddbbb113e1379045470788c2bc8a` |
| `Tjseem/9Ydhak.html` | 18 / 18 | 18 / 18 | 18 / 18 | `b419b4efe32b46afe2b06bc6655d8e9ebae9ceb5` |
| `Tjseem/10Yhrwel.html` | 3 / 3 | 3 / 3 | 3 / 3 | `5acdbf6e62a6ae47c550acf3d3f8dda37d73c5cc` |
| **TOTAL** | **26 / 26** | **26 / 26** | **26 / 26** | |

**Corrections made:** `8Dar`: restored the original entire source-specific Arabic narrations, including the extended first and second narrations, original Quran headings and special punctuation, the two separately numbered 931/932 passages within the same al-Bayhaqi source, the original volume and page-range metadata, and corrected field ownership, source author/book/chapter assignments. The original page prints **6 narrations** but contains **5 distinct source headings**, now represented by 5 source blocks. `9Ydhak`: reconstructed all 18 original source headings, book/chapter assignments and entire Arabic source-specific narrations; corrected misplaced headings, incorrect book titles, and misplaced reference/narration numbers; original Quran and editorial passages preserved. `10Yhrwel`: restored two extensively truncated narrations in their entirety and corrected their metadata and hadith-number ownership; preserved the third narration and its reference. Corrected the back-navigation label and preserved sitewide `../modern.css` on all three.

**Independent post-commit comparison:** Re-fetched committed HTML from GitHub, extracted the original source texts using original-source boundaries (not limited to `<p>` elements), and compared each complete original source-specific text span with the matching committed `hadith-text`. All **26 of 26** text spans matched character-for-character after normalization of purely technical whitespace and legacy bidi formatting marks; hyphen separators after original hadith numbers were explicitly retained, and accidental duplicate numbers removed. Original source heading tokens, ordering, original references (volume, page and page ranges), and field allocation were checked independently for `8Dar` and `9Ydhak`. `10Yhrwel` full narratives, fields and all three original volume/page references matched its immutable commit. All 26 source blocks have their own `scholar-name`, `book-info`, `ref-info`, and `hadith-text` fields; no extra or missing source blocks. Page titles, printed narration counts and existing navigation/design were retained. **Remaining documented discrepancies: 0.**

**Decision:** Batch 5 CLOSED. Mark all three pages `[x]` in `tjek.md`; Tjseem advances to **15/23 verified**, **8 remaining**. Batch 6 has not been started.


## Tjseem — batch 6: IN PROGRESS (2026-10-30)

Checklist order confirmed: `Tjseem/11Ynzil.html`, `Tjseem/12Yqabel.html`, `Tjseem/13Haqow.html`; all three original `.htm` entries confirmed in `sitemap.xml`. Originals were downloaded directly with HTTP 200 from `kingoflinks.net` through Vercel Sandbox, decoded as Windows-1256: 7,744, 7,610 and 14,453 bytes respectively. Original independent source-heading counts: 3, 3 and 5. Their existing repository pages also contain 3, 3 and 5 `hadith-block`s; matching counts do not establish completeness or correct ownership. Current inspection identified misplaced author/topic headers and book/chapter metadata in all three.

`11Ynzil.html`: reconstructed source text and metadata committed in `8a6efa63c11a23e8a338c6dc0e2b377d849637e1`; immutable GitHub file re-fetched and verified to contain 3 blocks with `../modern.css`. Full independent character-level original-to-final segment comparison is NOT yet completed; do not mark verified. Candidate rebuilds for `12Yqabel.html` and `13Haqow.html` exist only in the Vercel Sandbox; GitHub `main` versions have NOT been updated or fully verified. Subsequent connector calls to transfer candidates were blocked, preventing safe completion. Do not claim this batch closed. All three checklist entries must remain `[ ]`; Tjseem checklist stays 15/23. Batch 7 must not start before full corrections, commits and afterchecks of these three files.


## Tjseem — batch 6: VERIFIED AND CLOSED (2026-10-30)

**Scope:** `Tjseem/11Ynzil.html`, `Tjseem/12Yqabel.html`, `Tjseem/13Haqow.html`. Confirmed the first three unchecked Tjseem pages in `tjek.md` and matched the three original `.htm` URLs to `sitemap.xml`. Fetched the current originals directly from `http://kingoflinks.net` (HTTP 200; 7,744 / 7,610 / 14,453 bytes), decoded as `cp1256`. The older nonpersistent Vercel Sandbox expired; re-fetched originals in a fresh sandbox rather than relying on previous candidates. Earlier in-progress note above is superseded by this final independently checked result.

| Page | Original sources / final committed `hadith-block` | Full original source-text spans matched | Volume/page reference fields matched | Final HTML commit |
|---|---:|---:|---:|---|
| `Tjseem/11Ynzil.html` | 3 / 3 | 3 / 3 | 3 / 3 | `8a6efa63c11a23e8a338c6dc0e2b377d849637e1` |
| `Tjseem/12Yqabel.html` | 3 / 3 | 3 / 3 | 3 / 3 | `8ae1ff5cc65b38103cadcd22a42d9eaf995a284c` |
| `Tjseem/13Haqow.html` | 5 / 5 | 5 / 5 | 5 / 5 | `d9e7421965e79598bdc1c38b51e04dd6696a8de0` |
| **TOTAL** | **11 / 11** | **11 / 11** | **11 / 11** | |

**Corrections:** Reconstructed all 11 original source-specific narration spans and source-specific bibliographic fields; separated source names from book and chapter metadata; preserved editorial omission notices, the Quranic verses and symbols in chapter headings, source ordering and original hadith numbers. Corrected the first-page navigation wording in `12Yqabel` and `13Haqow`, and original spelling `شخصيا` in the `12Yqabel` title. Kept both existing navigational destinations and `../modern.css` on all pages.

**Independent post-commit verification:** A separate Python/BeautifulSoup check downloaded each file using the **immutable GitHub commit SHA** rather than cached `main`, extracted original source sections from Windows-1256 originals (including text outside ordinary `p` blocks), mapped each span to the corresponding final `hadith-text`, and compared all 11 full Arabic narrative spans character-by-character after removing only technical whitespace and Unicode bidirectional formatting characters. All 11 matched; each associated original volume and page reference matched the proper `ref-value`; source counts and ordering were 3/3, 3/3 and 5/5. Final follow-up commits for the latter two pages were re-fetched and checked again. All blocks retain their `scholar-name`, `book-info`, `chapter-info`, `ref-info` and `hadith-text` field structure. Original page titles and navigation were reviewed and corrected where discrepant. **Unexplained narrative or volume/page-reference differences: 0.**

**Decision:** Batch 6 CLOSED; authorize `[x]` for these three pages. Tjseem advances to **18/23 verified (5 remaining)**. Batch 7 not started; next unchecked `Tjseem/14Amaa.html`.


## Tjseem — batch 7: VERIFIED AND CLOSED (2026-10-30)

**Scope:** `Tjseem/14Amaa.html`, `Tjseem/15LA.html`, `Tjseem/16Yala.html`. Confirmed the next three unchecked entries in `tjek.md`, their corresponding authoritative `.htm` pages in `sitemap.xml`, and fetched each original directly with HTTP 200 from `kingoflinks.net` (17,245 / 13,538 / 8,784 original bytes), correctly decoded as Windows-1256.

| Page | Original source sections / committed `hadith-block` | Full text spans matched | Bibliographic references checked | Final HTML commit |
|---|---:|---:|---:|---|
| `14Amaa.html` | 10 / 10 | 10 / 10 | 10 / 10 | `514f349b963a0330b8529855c42dbd1fbcd7dacf` |
| `15LA.html` | 4 / 4 | 4 / 4 | 4 / 4 | `a6bc5b9762aee0be4865a0c68a866e86014ef112` |
| `16Yala.html` | 3 / 3 | 3 / 3 | 3 / 3 | `e412e4462459716a7454bee89c7d14962c0f8683` |
| **TOTAL** | **17 / 17** | **17 / 17** | **17 / 17** | |

**Corrections:** Reconstructed all 17 independent original source boundaries, narrations, numbered reports, original source headings and bibliographic entries from the three original pages, preserving Quranic quotations, symbols, the multi-paragraph text of Ibn al-Jawzi in `15LA`, source ordering, editorial omission notices and volume/page page-range notation (including `313 / 314`, `180 > 182`, `209 / 210`). The two `16Yala` original footnote citations `هامش الصفحة رقم : ( 98 )` and `هامش الصفحة رقم : ( 130 )` remain in their respective `ref-info`, rather than being converted to ordinary volume/page data. A final correction separated `مسند الإمام أحمد بن حنبل` from `أول مسند المدنين (ر)` and `العظمة` from its separate chapter heading, ensuring accurate book/chapter field ownership.

**Independent final-commit verification:** In a fresh Vercel Sandbox, re-read the live Windows-1256 originals, extracted source text using exact original headings and bibliographic reference boundaries rather than only local `p` tags, and downloaded each immutable GitHub commit revision. Each of the **17 complete original source-specific narratives** matched the corresponding committed `hadith-text` character-for-character after normalization of purely technical whitespace and Unicode bidi formatting markers. All **17 original reference numeric sequences** matched the corresponding committed `ref-value` fields; original footnote references were retained in `ref-info`. Source count/order is **10/10, 4/4, 3/3**. Every block contains `scholar-name`, `book-title`, `chapter-info`, `ref-info`, `hadith-text`; existing navigation destinations `../index-2.html` and `Main133.html`, as well as `../modern.css`, were preserved. Final immutable-commit script reported **PASS 10/10, 4/4, 3/3**. No unexplained original-narration or reference mismatch remains.

**Decision:** Tjseem batch 7 CLOSED. Authorize checklist marking of all three pages. Tjseem advances to **21/23 verified, 2 remaining**. Batch 8 not started; next unchecked `Tjseem/17Ytaki.html`.


## Tjseem — batch 8: IN PROGRESS (2026-10-30; NOT CLOSED)

**Scope:** final two unchecked Tjseem pages `17Ytaki.html` and `Main133.html`, confirmed in current `tjek.md` and matched to `17Ytaki.htm` and `Main133.htm` in `sitemap.xml`. Downloaded current originals directly from `kingoflinks.net` (HTTP 200; 18,410 / 18,307 bytes), correctly decoded as Windows-1256.

**Main133:** Corrected local index to preserve all **17** original rows in original order, including each topic label, destination and exact printed count (for example first row 36, row 2 `3 7`, and row 16 printed ordinal `1 6`). Restored original index title/intro and `عدد المصادر : ( 2 81 )`, valid navigation and original concluding PDF book-download link and descriptive text. Final HTML commit: `2f2c07db2dbfe5b113e1179ac34eae6e3a57adc1`. Independent follow-up comparison re-fetched that immutable committed file and compared all **17/17** original ordinal, topic, printed count and link destinations directly against parsed Windows-1256 original; all matched. Original PDF link, intro, `../modern.css` verified. This is an **index**, not a set of hadith blocks.

**17Ytaki:** Original contains **8 distinct source headings**, with separately numbered narrations 181 and 182 inside the same second source block. Existing local HTML has 8 blocks, but full source-to-local text comparison identified material discrepancies, including duplicate hadith numbers and truncated source narration/notes. A full 8-source reconstruction was generated and tested locally in the Vercel Sandbox (original Arabic narration, sources, page refs and textual note spans). **Important: the reconstructed `17Ytaki.html` has NOT been successfully transferred and committed to GitHub**. Transfer attempts were blocked by tool safety checks. Therefore do not claim the final GitHub file matches the original. `17Ytaki.html` remains unverified and must be repaired and rechecked using immutable commit content before the batch can be closed.

**Decision:** Batch 8 remains OPEN, despite independently verified `Main133.html` index. Under the project rule forbidding advancing with incomplete batches, keep both entries unchecked `[ ]` in `tjek.md` until the remaining original-to-final verification and commit are completed. Tjseem stays at **21/23**; no next section started.


## Tjseem — batch 8: VERIFIED AND CLOSED (2026-10-30)

**Scope:** `Tjseem/17Ytaki.html` and `Tjseem/Main133.html`, the final two unchecked pages, directly matched to the source `.htm` pages in `sitemap.xml`. Both originals freshly downloaded from `kingoflinks.net` over HTTP 200 (18,410 / 18,307 bytes), decoded as `cp1256`. This entry supersedes the earlier batch 8 IN PROGRESS note.

**`17Ytaki.html`:** Final committed HTML `86d8bd3d1b502ed5065c4fb735e07e13e82720c8`. Reconstructed all **8 of 8** independent original source headings/blocks, preserving original full Arabic narrations, multi-numbered second source, editorial omission marker, original source author/book/chapter fields, source order, Quranic verses and original unusual bibliographic printed numerals (including `18 7`, `18 8 / 189`, and `18 9 / 1 90`; no silent invented correction). Independent Python/BeautifulSoup comparison against this **immutable final commit** extracted eight full narration spans by original source heading and `ref-info` boundaries and checked **8/8 complete spans character for character**, allowing solely formatting-neutral Unicode bidi markers and whitespace differences. Exact original numeric reference sequences matched final `ref-value` for **8/8 blocks**; no truncated or duplicated original narration content. `../modern.css` retained. Result: **8/8 PASS**.

**`Main133.html`:** Final committed HTML `2f2c07db2dbfe5b113e1179ac34eae6e3a57adc1`. This is an **index**, not a hadith source page. Original has **17 topic rows**, each with independent ordinal, topic label, printed source-count and target link. All **17/17** committed rows were independently checked against original `p` text and original link hrefs, including original printed `1 6` ordinal and printed source-count `2 81` intro; every row and link matched. Index heading/page intro, original concluding PDF download description and link, existing navigation, and `../modern.css` preserved.

**Decision:** Batch 8 fully CLOSED. The complete Tjseem section now has **23/23 checked pages**. No next section was started during this batch. Both previously unchecked checklist entries can be marked `[x]`.


## Fatima — original-link inventory and checklist expansion (2026-10-30)

**Scope and method:** Read current `Guide1.md`, `handoff.md`, `AUDIT.md`, `tjek.md`, and `sitemap.xml` from GitHub `main`. Retrieved original `http://www.kingoflinks.net/Fatima/Main123.htm` (HTTP 200, 14,880 bytes) and the original linked index pages `10Yghdab/Main63.htm` (12,340 bytes), `13Harq/Main14.htm` (14,015 bytes), `15Wajedah/Main64.htm`, and `16LamTothen/Main65.htm` through a Vercel Sandbox. Decoded original HTML using `windows-1256` (`cp1256`). Recorded original anchor href destinations, excluding return links to the home page and to `Main123.htm`. A transient HTTP 412 on certain requests was worked around by fresh URL query parameters; successful fetches returned HTTP 200.

**Discovery:** Original `Main123.htm` links to 19 numbered topics; four of these are nested indexes. Nested topic source-link counts: `10Yghdab/Main63.htm` **19**, `13Harq/Main14.htm` **20**, `15Wajedah/Main64.htm` **16**, `16LamTothen/Main65.htm` **10**. The full linked inventory is thus **1 main index + 19 numbered top-level topics (including four nested index pages) + 65 child source pages = 85 unique HTML pages**. Checklist order follows topic numerals and subordinate source numerals rather than the old index's two-column table DOM interleaving.

**Cross-check:** Original project `sitemap.xml` lists only `Fatima/Main123.htm`, `Fatima/18Shiah.htm`, and `Fatima/19Qtal.htm` under the direct Fatima path. GitHub `main` recursive tree also contained only three Fatima files (`Main123.html`, `18Shiah.html`, `19Qtal.html`) at inventory time. The other **82** documented destinations were missing from the repository and the old 0/3 checklist. This is a sitemap/repository *coverage gap*, not proof that the original pages are absent.

**Checklist mutation:** `tjek.md` Fatima section expanded from **0/3** to **0/85**, with one unchecked `[ ]` entry per documented original topic or source and no duplicate destination; main index placed first as explicitly required. Checklist commit: `cc2efe216ba876c82535376ac17d895f59a25979`.

**Verification gate:** This is **link-inventory verification only**, NOT complete page-content verification. No newly listed page was fabricated, verified, marked `[x]`, or committed as HTML by the inventory step. Before marking any Fatima page complete, retrieve and character-compare its individual original page against final committed HTML for content, field ownership and source-block structure; reconstruct missing repository files. Begin with `Fatima/Main123.html`; do not progress while its verification or the current batch is incomplete.


## Fatima — Main123.html original-to-final verification (2026-10-30)

**Original:** `http://www.kingoflinks.net/Fatima/Main123.htm`, HTTP 200, 14,880 bytes, decoded using Windows-1256 (`cp1256`). **Final HTML commit:** `108ad184b79f2ac36dc2cd5e6ab74c76015812c8`.

**Corrections:** Replaced incomplete Main123 skeleton (only topics 18 and 19, wrong generic title and source counts) with the original title `فاطمة الزهراء (ع) أم أبيها`, full source-attributed introductory narration (the quotation attributed to Aisha and its al-Qarmani bibliographic context), the displayed total `عدد المصادر : ( 432 )`, and all 19 original topic rows in numeric order. Preserved each original printed ordinal, text, and source count, including original spaced values `1 0`, `2 0`, `1 9` and exact emphatic punctuation. Retained shared `modern.css`, navigation and the existing semantic `menu-table` layout. The introduction is an index's opening source narration and stays in `page-intro`, not an invented `hadith-block`.

**Independent aftercheck:** Re-fetched source and immutable final commit in Vercel Sandbox. Compared **57/57 original topic table cells** (19 ordinals + 19 topics + 19 printed count strings) exactly against the 57 final cells after HTML tag/entity and formatting whitespace normalization: **PASS**. Checked the intro against the complete original intro cell, original title and aggregate count: **PASS**. Normalized the original absolute/relative URLs to local HTML paths and checked all **19/19 topic link targets and original link order**: **PASS**. Original two-column FrontPage table is normalized to the standard accessible single menu table, while the numeric topic order and content are maintained. Verified GitHub final committed content and production `https://kingoflinks.vercel.app/Fatima/Main123.html` (HTTP 200 with 19 rows), plus live `modern.css` (HTTP 200).

**Scope and caveat:** This certifies only the **Main123 index content and links**, not any destination page. At inventory time 82 Fatima destination HTML pages were absent from GitHub, and links to those destinations cannot work until they are reconstructed. No original source blocks belonging to a separate topic page were merged into this index. Main123 has 19 index entries, not 19 hadith blocks. Its checked state does not certify the other 84 pages.

**Decision:** `Fatima/Main123.html` verified against original, final commit and deployed page; eligible for `[x]`. Fatima section advances to **1/85**, with 84 unchecked pages. Next page `Fatima/1Bedhah.html` is not started in this audit.


## Fatima — 1Bedhah.html initial original inspection (2026-10-30; OPEN)

Original `http://www.kingoflinks.net/Fatima/1Bedhah.htm` retrieved through Vercel Sandbox (HTTP 200, 68,154 bytes) and decoded as `cp1256`. Heading: `( فاطمة (ع) بضعة مني )`; displayed count: `عدد الروايات : ( 39 )`. Original raw document includes 38 `<hr>` separators and extensive multi-paragraph source quotations, hadith numbers and bibliographic data; 38 separator tags are NOT yet established as 38 independently verified source blocks. At opening, GitHub repository did not contain `Fatima/1Bedhah.html` (confirmed in previous recursive tree), so there is no final HTML to certify. Original text has not yet been mapped fully to `scholar-name`, `book-title`, `chapter-info`, `ref-info`, `hadith-number`, `hadith-text`, and notes. No fabricated file or checklist checkbox is warranted. **Keep this page unchecked and the current batch OPEN pending full reconstruction and independent post-commit character verification.**


## Fatima — 1Bedhah structural inspection continued (2026-10-30; STILL OPEN)

Re-fetched original `http://www.kingoflinks.net/Fatima/1Bedhah.htm` (HTTP 200; 68,154 bytes; correctly decoded as Windows-1256) in a fresh Vercel Sandbox. Parsing the original HTML on actual `<hr>` boundaries yields **39 source sections separated by 38 `<hr>` tags** (the first section shares the document's header/nav). This reconciles the printed `عدد الروايات : ( 39 )` with source boundaries, rather than mistakenly assuming 38 blocks.

Representative first sections: #1 `صحيح البخاري` / hadith `3510`; #2 `صحيح البخاري` / `3556`; #3 `صحيح مسلم` / `2449`; #4 `صحيح مسلم` / `2449`. The repeated `2449` belongs to **two distinct source sections** and must not be deduplicated. Later independent sections include `أحمد بن حنبل`, `صحيح الترمذي`, `الحاكم النيسابوري`, `ابن أبي عاصم`, `الطبراني`, `النسائي`, and further sources. Individual sections contain bibliographic paragraphs, sometimes a separate book and chapter paragraph, numeric references, and narration. There are original odd splits such as `كتا ب` and `ا لجزء`; follow the project's narrowly qualified obvious-spacing-typo rule and document only unambiguous corrections.

**Completion gate:** Source boundary count is now established, but complete paragraph-by-paragraph extraction, field-ownership classification, Arabic content preservation, creation of `Fatima/1Bedhah.html`, and comparison against immutable final committed HTML remain incomplete. No HTML file or `[x]` checklist marking is warranted. Remain at Fatima **1/85**.


## Fatima — 1Bedhah 39-block reconstruction committed, review OPEN (2026-10-30)

**Original:** `http://www.kingoflinks.net/Fatima/1Bedhah.htm`, HTTP 200, 68,154 bytes, Windows-1256. Original source boundaries verified as 39 source sections separated by 38 `<hr>` tags. **New HTML commit:** `c4461b689c63847428c177a261ae016776786f15` created `Fatima/1Bedhah.html` on `main`.

A structured 39-block reconstruction now exists using `hadith-block` with `scholar-name`, `book-title`, `chapter-info`, `ref-info`, `hadith-number` (when printed), `hadith-text`, and separate editorial/analytical notes. Some original reports have no prefixed hadith number, and none was invented. The 4 source paragraphs explicitly marking `[ النص طويل لذا استقطع منه موضع الشاهد ]` are represented as `editorial-note`. Original unusual spacing may remain and requires source-specific decision before certification.

**Post-commit independent retrieval:** Fetched the immutable GitHub committed HTML and source original in the Vercel Sandbox. Source blocks **39/39**; source-section narration text (with a leading printed number split into `hadith-number`) compared **39/39 exactly** after Unicode bidi control and technical whitespace normalization; **27** explicit hadith number fields, **12** sources with no standalone prefix; 4 editorial notes and 1 analysis-note. Original `( فاطمة (ع) بضعة مني )` title, printed `عدد الروايات : ( 39 )`, and navigation to home/Main123 confirmed. A first metadata scan detected no missing first-header word pieces, but a complete independent character-by-character verification of **all separate metadata paragraphs, field ownership, original notes and technical HTML text nodes** has NOT yet been completed. The historical source names and chapter ownership require further review to confirm their exact boundaries.

**Decision:** Keep `Fatima/1Bedhah.html` **unchecked** and the current batch OPEN, despite the completed reconstruction and passing narration comparison. No further Fatima page may be started until the outstanding bibliographic/field ownership audit and final committed comparison are complete.


## Fatima — 1Bedhah.html final independent verification (2026-11-02; CLOSED)

**Authority:** `http://www.kingoflinks.net/Fatima/1Bedhah.htm` fetched successfully from the actual site and decoded as Windows-1256; the final `Fatima/1Bedhah.html` on GitHub `main` (original HTML creation commit `c4461b689c63847428c177a261ae016776786f15`) independently re-fetched. Source HTML 68,154 bytes. Decomposed into **39 source sections separated by 38 original HR tags**, with the first source after the document's header. The original displayed title `( فاطمة (ع) بضعة مني )` and count `عدد الروايات : ( 39 )` are present.

**Field-by-field audit:** For each of 39 separate original sections, extracted the source's original paragraph texts and compared against final `scholar-name`, `book-title`, `chapter-info`, `ref-info`, `hadith-number`, `hadith-text`, `editorial-note` and `analysis-note`. Rebuilt first bibliographic source header from its original author/book/chapter pieces and matched **39/39**; checked each remaining original bibliographic, editorial and analysis paragraph within its respective field, **0 unexplained mismatches**; matched original explicit hadith-number prefixes **27/27**, preserving 12 originally unnumbered source narrations without fabricated numbers; original full narration text after removing the separately owned number matched **39/39 character-for-character** allowing solely HTML entity, technical spacing and Unicode bidi control differences. All 4 explicit editorial truncation notices remain `editorial-note`; 1 source grading remains `analysis-note`. Checked for content outside the original paragraph elements after stripping presentation/head markup: only original return-navigation labels, both present in the rebuilt navigation. No original source blocks were combined or reordered.

**Production aftercheck:** `https://kingoflinks.vercel.app/Fatima/1Bedhah.html` returned HTTP 200 with 26,812 UTF-8 characters and 39 `hadith-block` items; `https://kingoflinks.vercel.app/modern.css` HTTP 200. Final GitHub `main` source also has 39 blocks. Original spelling/spacing in source fields was preserved where not needed for technical rendering; no uncertain bibliographic data invented. The site index links to this page, and the page returns to the index.

**Decision:** Three gates verified: 39/39 source-content matching, correct ownership of original bibliographic/hadith/notes fields, and 39/39 separate blocks in source order. This supersedes earlier OPEN audit entries. Authorize `Fatima/1Bedhah.html` `[x]` and update section status to **2/85**. Next unchecked `Fatima/2Mudgah.html` has not been started in this batch.


## Methodology addendum — section coverage and per-page completion gate (2026-11-02)

In addition to the existing audits, **every newly entered section** needs an independently sourced link inventory: original `Main*.htm`, every reachable nested index, all unique topic and child destinations, original topic order, cross-check against `sitemap.xml`, repository file list and `tjek.md`, missing-page count, total update and checklist commit verification. Treat missing sitemap records as explicit coverage gaps, not evidence that original pages do not exist. Do not alter the sitemap solely from reconstructed or assumed data.

**Page-level audit template (fill per page):**
- Original URL, HTTP result, original encoding/byte size and actual textual extraction method (including nested/non-`<p>` text).
- Original source sections and original meaningful text segments; matching final `hadith-block` or index row count and ordering.
- Final committed file path and immutable commit SHA; counts of fully compared original segments, complete narration comparisons and bibliographic source/header/ref/hadith-number/footnote/editorial/analysis owner comparisons.
- Document source grouping, any identical hadith numbers in independent blocks, genuinely unnumbered narrations, and any notes. Explain each allowed typo/format normalization; unexplained mismatches are failures.
- Original index label, printed numeral, link text and href comparison when relevant; distinguish logical topic order from original two-column table DOM traversal.
- Final GitHub re-fetch, production HTML/CSS/navigation check, final PASS/OPEN status, `tjek.md` checkbox and audit/checklist commit SHAs.

**Status nomenclature:** `RECONSTRUCTED` is not `VERIFIED`; `VERIFIED` against actual original is not by itself evidence of `PUBLISHED` production. Never mark a page `[x]` unless the complete original-to-final three-gate test and applicable production aftercheck passed. Don't advance with any open page in the current batch.

**Observed Fatima evidence:** Original `Main123.htm` yielded 85 unique section pages (1 index + 19 numbered topics, of which four are nested indexes, + 65 children); sitemap and repository initially listed only 3 Fatima files. Original `1Bedhah.htm` had 38 HR delimiters but 39 separate sources, two independently cited `2449` reports, four editorial omission notices, 27 explicitly numbered narration prefixes and 12 without such a prefix. The concrete original page audits remain in their preceding dated entries; this is an additive reusable rule set.


## Fatima — 2Mudgah.html original-to-committed verification (2026-11-02; CLOSED)

**Original authority:** `http://www.kingoflinks.net/Fatima/2Mudgah.htm` fetched directly using Python urllib in the existing Vercel Sandbox: HTTP 200, 10,112 original bytes, decoded as Windows-1256. The original displays `( فاطمة (ع) مضغة مني )`, printed source count 5, and four HR dividers delimiting five independent source sections. The file did not previously exist on GitHub `main`; reconstructed and committed as `Fatima/2Mudgah.html` with HTML creation commit `0228d8505288473246e64be71f98aa34a85df682`.

**Source boundaries and ownership:** Five separate `hadith-block` articles preserve original source order: النسائي (8467), النسائي (8468), البيهقي (13395), ابن عساكر (unnumbered narration), محمد بيومي (unnumbered narration). Original printed `7436 - مسور بن مخرمة ...` is Ibn Asakir's biographical/chapter heading, retained in `chapter-info` and not invented as a hadith number. The original unnumbered dash-prefix narrative lines in the last two sources are retained in `hadith-text`. Scholar names, titles, original chapter wording and bibliographic volume/page information occupy separate correct fields. No sources have been merged or split; no unsupported hadith IDs were inserted.

**Immutable source aftercheck:** Independently fetched the newly committed `main` file (Git blob `144d0c38d60cb81ffd5805434ae6011aff9cbd59`) and re-extracted all original source paragraphs from the actual Windows-1256 HTML. Checks all PASS: original page title, five source blocks/order, five scholar fields, five book titles, four original chapter-information fields (the last source has none), five complete reference strings, three printed hadith-number fields exactly `8467, 8468, 13395`, and **5/5 complete narration strings**, character-for-character after only technical whitespace collapsing. The narration lengths in the final HTML are respectively 162, 184, 389, 690, and 459 Unicode characters. Original navigation is mapped to `../index-2.html` and `Main123.html`; shared `../modern.css` is linked. No original editorial or analysis note appears as a separately identified section in this source. The displayed count remains five.

**Decision:** Three gates PASS (source content, ownership, block boundaries); newly committed file can be checked `[x]`. Fatima advances from 2/85 to **3/85**, leaving 82 unchecked. The next unchecked item in the authoritative `tjek.md` order is `Fatima/3Shjanah.html`. No subsequent Fatima page was started by this verification.


## Fatima — 3Shjanah.html source inspection (2026-11-02; OPEN)

Original `http://www.kingoflinks.net/Fatima/3Shjanah.htm` fetched directly in Vercel Sandbox (HTTP 200; 16,320 bytes; Windows-1256). Original title `( فاطمة (ع) شجنة مني )`, printed count eight, seven HR boundaries separating eight distinct source sections. GitHub `main` did not contain `Fatima/3Shjanah.html` when inspected. Eight source sections and their distinctive printed numbers, in order: أحمد بن حنبل (1347), ابن حجر العسقلاني (3951), الحاكم النيسابوري (4787), الهيثمي (15203), ابن أبي عاصم (2956), الطبراني (30), الطبراني (1014), المناوي (unnumbered narration). Original source 4 places number `15203` in a separate paragraph while its narration is a direct font text node, so simple paragraph-only extraction would omit text. Original source 8 includes editorial note `[ النص طويل لذا استقطع منه موضع الشاهد ]` before its unnumbered narration and uses book title `اتحاف السائل لما لفاطمة من المناقب`. Some bibliographical wording has distinctive source spaces and should not be silently corrected. A sandbox session expired without snapshot and the follow-on attempt to create the reconstructed GitHub page was blocked by a tool safety check. Therefore **NO verified HTML creation commit, NO final character-level aftercheck, and NO checklist mark** exist for this page. Keep OPEN; next action is to transfer the complete eight-source reconstruction, independently verify the committed fields and all original text, check production, then mark only if clean. Fatima status remains **3/85**.


## Fatima — 3Shjanah.html final aftercheck (2026-11-02; CLOSED)

**Original:** `http://www.kingoflinks.net/Fatima/3Shjanah.htm` retrieved directly through Vercel Sandbox (HTTP 200, 16,320 bytes, Windows-1256), heading `( فاطمة (ع) شجنة مني )`, count 8, seven HR separators yielding **eight independent source sections**. File initially absent from GitHub. Initial creation `6369361a40bec43477abfafe3627fc7fbe094817` was demonstrably truncated (only one block) and never approved. Fully repaired HTML commit `a6526008fe36a3e7e0f851769d32a8f338c7700d` contains all eight blocks; final Git blob `28ed758021169715d97c4d82b6f2a2f6137c64c4` independently re-fetched from `main`.

**Exact source order and numbering:** أحمد بن حنبل 1347; ابن حجر العسقلاني 3951; الحاكم النيسابوري 4787; الهيثمي 15203; ابن أبي عاصم 2956; الطبراني 30; الطبراني 1014; المناوي unnumbered. The original `15203` is separate from its direct-font narration text and was recovered in full. The final `المناوي` block retains the separate original editorial omission note `[ النص طويل لذا استقطع منه موضع الشاهد ]`. The original unusual `ا لمطالب`, `ا لآحاد`, `با ب`, and `ا لجزء` printed forms are preserved, and no hadith number was invented for المناوي.

**Independent source-to-final verification:** Eight fresh Vercel Sandbox extractions of the original complete HR-delimited textual sections were independently compared to concatenated committed GitHub `scholar-name`, `book-title`, `chapter-info`, `ref-info`, `hadith-number` (where printed), `editorial-note` (where printed), and `hadith-text`, in sequence. **8/8 complete source sections PASS** character-for-character after normalization of whitespace and Unicode bidi formatting controls only. Eight distinct blocks, 8/8 scholars/books/chapters/references, all seven original printed narration numbers, full narration lengths 499/251/338/464/222/550/235/124, and one standalone editorial note PASS. No lost source or shifted field content. Standard navigation and `../modern.css` used.

**Production:** `https://kingoflinks.vercel.app/Fatima/3Shjanah.html` HTTP 200 (9,084 bytes, 8 source-block markers); `https://kingoflinks.vercel.app/modern.css` HTTP 200 (15,877 bytes). **Decision:** source content, field ownership, block boundaries, committed-file re-read, and production gates PASS. Mark page `[x]`, advance Fatima to **4/85**, 81 remaining. Next unchecked page `Fatima/4Seddiqah.html`; not started.


## Fatima — 4Seddiqah.html full source-to-final verification (2026-11-02; CLOSED)

**Source:** `http://www.kingoflinks.net/Fatima/4Seddiqah.htm` fetched with Python urllib (HTTP 200; 18,638 raw bytes; `windows-1256`/cp1256). Original title `( فاطمة صدّيقة )`; printed count 9; eight `<hr>` separators delimit nine independent source sections. The local `Fatima/4Seddiqah.html` was missing before reconstruction. Reconstructed file committed on GitHub `main` as `19f3885001a5924793891b1c816f29815806ae8e`; Git blob `8238e3508e0cdd4dd5264e3a11a8f26035ebfbda`, independently re-fetched for aftercheck.

**Original source order:** الحاكم النيسابوري (4810), الهيثمي (15193), الذهبي (unnumbered), أبو يعلى الموصلي (4700), الطبراني (2721), ابن حجر العسقلاني (3957), الأصبهاني (unnumbered), الصالحي الشامي (unnumbered), الزرندي الحنفي (unnumbered). Nine separate `hadith-block`s, five original printed hadith numbers (4810/15193/4700/2721/3957), eight chapter fields, nine distinct scholar/book/ref fields, and three separate original editorial omission notes `[ النص طويل لذا استقطع منه موضع الشاهد ]`. Original unusual spellings and spacing such as `ا لمعجم`, `ا لمطالب`, `ف اطمة`, `ا لجزء` preserved where printed. The ninth source has no chapter field rather than an invented one.

**Independent post-commit verification:** Compared all nine complete original HR-delimited source strings (including non-paragraph text nodes) to the concatenation of source-specific committed `scholar-name`, `book-title`, `chapter-info`, `ref-info`, `hadith-number`, `editorial-note`, and `hadith-text` in original sequence; **9/9 PASS** character-for-character after whitespace and Unicode bidirectional formatting-control normalization only. Original source string lengths were 546, 372, 303, 309, 338, 408, 383, 551, and 714; reconstructed narration lengths 399, 239, 160, 211, 230, 225, 260, 211, and 559. No missing original source, reference, note or narration observed. Standard return navigation and `../modern.css` preserved.

**Production aftercheck:** `https://kingoflinks.vercel.app/Fatima/4Seddiqah.html` HTTP 200, 9,419 bytes with nine `hadith-block` markers; `https://kingoflinks.vercel.app/modern.css` HTTP 200, 15,877 bytes.

**Decision:** Original content, metadata ownership, separate block boundaries, final GitHub blob and deployed output all PASS. Eligible to mark `Fatima/4Seddiqah.html` `[x]`. Fatima advances **4/85 → 5/85** with 80 remaining; next unchecked `Fatima/5Syedah.html` not started.


## Fatima — 5Syedah.html full original verification (2026-11-02; CLOSED)

**Original:** `http://www.kingoflinks.net/Fatima/5Syedah.htm` fetched using Python urllib through Vercel Sandbox, HTTP 200, 27,098 raw bytes decoded as Windows-1256. Page title `فاطمة الزهراء (ع) سيدة النساء`; nine original `<hr>` separator elements delimiting **ten separate independent sources**. GitHub page was initially absent and reconstructed in `Fatima/5Syedah.html` by commit `8996dedb0595c4c326c855a34f18f7f2db2cadbf`, final Git blob `8e138fc9baeba746f966b9dedde46342b7e5741f`.

**Source order/number:** صحيح البخاري 3426; صحيح البخاري 5928; صحيح مسلم 2450; صحيح مسلم 2450 (different original section, kept separately); أحمد بن حنبل 11347; أحمد بن حنبل 22818; أحمد بن حنبل 25874; الترمذي 3781; الترمذي 3893; ابن ماجه 1621. Retain original spellings and separators including `با ب` and `قا ل`. Original field separation verified for 10 scholar and book titles, 7 chapter values, 10 bibliographic references, 10 hadith numbers, 10 full narrations; no editorial omission note requiring a separate note field identified. All distinct HR sources map to distinct `hadith-block` elements, in the original order.

**Independent re-fetch and exact aftercheck:** Re-read the final HTML from GitHub `main` (blob SHA above), independently re-read all ten original complete sections from stored Windows-1256 source, and reconstructed each original source string from committed metadata and narration fields. **10/10 complete source strings pass character-for-character comparison** after technical whitespace and bidi formatting-control removal only. Original section text lengths 791, 1163, 1230, 1123, 373, 978, 976, 913, 650, 1034. Original separate Muslim `2450` blocks were not combined. Standard return navigation and `../modern.css` retained.

**Production aftercheck:** `https://kingoflinks.vercel.app/Fatima/5Syedah.html` HTTP 200, 19,410 bytes, ten source-block markers; `https://kingoflinks.vercel.app/modern.css` HTTP 200, 15,877 bytes.

**Decision:** content, field ownership, source boundaries, committed blob, and live HTML/CSS PASS; mark `Fatima/5Syedah.html` `[x]`. Fatima **5/85 → 6/85**; 79 remaining. Next unchecked page `Fatima/6Ahab.html`; not started.


## Fatima — 6Ahab.html (2026-11-02; OPEN)

Original `http://www.kingoflinks.net/Fatima/6Ahab.htm` fetched HTTP 200, 31,177 bytes, decoded Windows-1256. Original heading `( فاطمة (ع) أحب النساء للنبي (ص) )`; 13 HR boundaries, **14 independent original source sections**. Sections in order: الترمذي (3868, 3874), الحاكم النيسابوري (4784, 4788, 4789, 4798), الهيثمي (15194, 15195, 15196), الطبراني (1008, 7262), الطحاوي (5308), ابن كثير (unnumbered), المناوي (unnumbered). Separate editorial omission notes in final two source sections. Original bibliographic odd spelling and wording are preserved by reconstruction script. Original المناوي section has three separate narration paragraphs within ONE source boundary. All 14 source fields and narrations were parsed from original into a complete candidate HTML file in the Vercel sandbox at `/tmp/6Ahab.html` (17,810 UTF-8 bytes). However, repeated connector safety blocks interrupted transfer of that file into GitHub. **No GitHub HTML creation commit and no independent committed-file aftercheck exist for this page. It remains OPEN and must not be marked [x].** Next task: securely transfer complete candidate from original/sandbox into GitHub, independently compare 14 full source strings/ownership/notes to committed final file, check production, then update checklist. Fatima remains 6/85.


## Fatima/6Ahab.html — CLOSED 2026-11-02

Final HTML commit `9efd091e7835ec632927991733ca2c1b38ee4c7e`; blob `b02e38f91ff504e99d85a7c0012febe42db5c9b7` (17,810 bytes). Original `http://www.kingoflinks.net/Fatima/6Ahab.htm` is HTTP 200, Windows-1256, 31,177 bytes, 13 separators, 14 independent sources. All 14 committed source sections exactly match independently extracted original source text after whitespace and bidi control normalization (length plus position-sensitive Unicode checksum). All 14 scholar/book/chapter/reference owners, 12 printed narration numbers, two unnumbered narratives, and two editorial notes verified. Both last-source editorial excerpts and the three paragraphs within final source preserved. Production HTML HTTP 200 with 14 blocks, shared CSS HTTP 200. Previous OPEN entry superseded. Final decision PASS; checklist Fatima 7/85, 78 remain; next 7Tsbeehah not started.


## Fatima/7Tsbeehah.html — CLOSED 2026-11-05

**Original:** `http://www.kingoflinks.net/Fatima/7Tsbeehah.htm` fetched directly with Python urllib through Vercel Sandbox (HTTP 200; 24,415 bytes; Windows-1256 correctly decoded). Original heading `( تسبيحة الزهراء (ع) )`. Original printed count `عدد الروايات : ( 11 )` is retained unchanged. Nine actual `<hr>` separators delimit **ten** independent original source sections; the printed 11 is not used to invent an extra source. Text outside normal `<p>` elements, including source headers, was included.

**Original source order and hadith numbers:** صحيح البخاري 2945; صحيح البخاري 5959; الحاكم النيسابوري 4777; ابن حبان 6921; ابن أبي شيبة 29267; النسائي 9904; الطبراني 802; الطبراني 222; أبو يعلى الموصلي 6587; المناوي unnumbered. The original `115` appearing in the أبو يعلى الموصلي chapter description remains chapter information, not a second hadith number. The original المناوي source's `[ النص طويل لذا استقطع منه موضع الشاهد ]` remains in its own `editorial-note`; its narration is unnumbered. Preserve original unusual `ا لجزء`, `نو ع آخر`, parentheses and book/chapter wording. All ten source narratives remain in ten separate `hadith-block` elements.

**Final HTML:** `Fatima/7Tsbeehah.html` created on GitHub `main` in commit `044b94614c3b4efc6aa98dba56a998331eb3d4b2`. Independent fresh HTTP retrieval of committed GitHub raw file returned 200, **16,887 UTF-8 bytes** and SHA-256 `991032ac0b564eafaf5dd3c8e98b95f92ed6414866bd7818f3003c14f7fb3feb`. The aftercheck compared every committed `scholar-name`, `book-title`, `chapter-info`, `ref-info`, `hadith-number` (when printed), `editorial-note` (when printed), and entire `hadith-text` to its corresponding independently extracted Windows-1256 original source in exact sequence. **10/10 source sections PASS**: no mismatched field values, no unexplained unassigned source text (only source whitespace, technical RTL controls and original metadata hyphen separators remain outside the mapped field contents), no lost source and no additional invented number. Narration lengths in source order: **564/586/547/575/459/539/753/981/724/984** characters, preserving original wording and directional control characters within text. The original printed source count 11 is explicitly a source/section-count discrepancy, not grounds for merging or splitting the ten source boundaries.

**Production aftercheck:** `https://kingoflinks.vercel.app/Fatima/7Tsbeehah.html` HTTP 200, 16,887 bytes, 10 `hadith-block` elements, all nine source narration numbers present; `../modern.css` is linked correctly and `https://kingoflinks.vercel.app/modern.css` HTTP 200, 15,877 bytes. Existing navigation and common project design preserved.

**Decision: PASS, CLOSED.** All original text fragments and field ownership, order, block count, committed raw HTML and deployed HTML/CSS verified. Mark `Fatima/7Tsbeehah.html` `[x]` in `tjek.md`, moving Fatima from **7/85** to **8/85** (77 remain). Next unchecked page `Fatima/8Mkanatoha.html` is NOT started.


## Fatima/8Mkanatoha.html — CLOSED (2026-11-05)
Original Windows-1256 source http://www.kingoflinks.net/Fatima/8Mkanatoha.htm: HTTP 200, 37,069 bytes, 21 HR separators and 22 sources. Original heading مقام فاطمة الزهراء (ع) في الآخرة and printed count ( 2 2 ) retained. GitHub HTML commit 6f1f30019acd1c946570e7d56fc09608a8a55811; 22 source blocks, 17 hadith numbers, 5 unnumbered المناوي entries with 5 separate original editorial notes. All scholar/book/chapter/reference/number/narration/note fields compared in order to each original source, 22/22 PASS, no unassigned meaningful text. Original unusual page references and Arabic content preserved. Committed raw HTML and Vercel production HTML HTTP 200, 23,909 bytes, identical SHA256 4a65ab75481ee81bfeb6acefeec1d99cb13b1d84dd8c246271d4b35154334193. CSS HTTP 200 (15,877 bytes). Original Fatima/Main123.htm link verified. PASS; mark [x] and advance to 9/85. Next 9Zwaj not started.

## Abdulmtalib — 10.html, 11.html, Main117.html — CLOSED (2026-12-08)

Batch selected as the first three unchecked HTML pages in current `tjek.md` order. Originals fetched directly from `http://kingoflinks.net/Abdulmtalib/10.htm` (HTTP 200, 38,904 bytes), `11.htm` (HTTP 200, 42,701 bytes) and `Main117.htm` (HTTP 200, 9,155 bytes) with Python `urllib.request`, decoded as Windows-1256. All three repository pages were rebuilt from the original paragraph inventory; no original text was rewritten, shortened or invented. HTML commit `98c645f6a21a53f1d1e4b52dd537ad13e7f78b58` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Abdulmtalib/10.html`:** 14 original HR-delimited sources vs. 14 `hadith-block` elements in original order. Verified 14/14 scholar/book/chapter headers, 14/14 volume/page references, 62/62 narration paragraphs and 12 editorial omission notes. Restored previously missing field content: the Quran heading `قوله تعالى : { وَأَرْسَلَ عَلَيْهِمْ طَيْرًا أَبَابِيلَ @ تَرْمِيهِم بِحِجَارَةٍ مِّن سِجِّيلٍ }` in block 2 `chapter-info`, the full `باب : فضائل الحج والطواف...` chapter lines in block 5, and `سورة الفيل` in block 13 chapter. Hadith number `2037` appears once in `hadith-number`. Two legacy zero-width-joiner word splits were joined as rendering artifacts (`يم‍ * نع` → `يمنع`, `وكع‍ * بتنا` → `وكعبتنا`); all other original wording, punctuation and unusual values preserved.

**`Abdulmtalib/11.html`:** 14 original bibliographic sources (by `الجزء` reference paragraphs) vs. 14 `hadith-block` elements; the 21 original `<hr>` separators also delimit evidence headings and analyses and are not source counts. Verified 14/14 headers/references, 22/22 narration paragraphs, 7 editorial notes, 8 `analysis-note` sections with their original numbered points, and 7 evidence headings placed as `page-intro` (evidences 1, 2, 4, 5, 6, 7, 8; the original prints no `الدليل الثالث` heading, and none was invented). Restored hadith numbers `11247` and `150` to `hadith-number` (9 numbered sources, 5 originally unnumbered kept unnumbered), the missing evidence 6/7 headings, and the full chapter lines for blocks 3, 10 and 14. Block 14 scholar recorded as `المحب الطبري` for book `ذخائر العقبى في مناقب ذوي القربى` per the confirmed disambiguation rule in §6b/§12 of this audit (original header shorthand `الطبري`). Block 9 preserves the original printed reference `الجزء : ( 1 ) - رقم الصفحة : ( 8495 )` and separate hadith number `8495`.

**`Abdulmtalib/Main117.html`:** Index verified as a menu page: 11/11 original rows matched for ordinal, topic label, `.html` destination and per-topic source count (5, 16, 8, 17, 20, 11, 6, 13, 15, 14, 8), original total `عدد المصادر : ( 133 )` restored, and navigation label restored to the original `العودة لصفحة البداية`. Standard three-column `menu-table` with `count-badge` retained.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership and source-block boundaries): **PASS, zero unexplained mismatches** beyond documented whitespace rendering normalization and the two ZWJ joins above. Production `https://kingoflinks.vercel.app/Abdulmtalib/10.html`, `11.html` and `Main117.html` returned HTTP 200 with SHA-256 prefixes identical to the committed files (`f3a2bedf2114`, `9eeda65d257d`, `f38ce8723b32`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Abdulmtalib advances to **12/12**. Next unchecked pages in `tjek.md` order are the Fatima pages beginning with `Fatima/9Zwaj.html`; not started in this batch.

## Fatima — 9Zwaj.html, 10Yghdab/Main63.html, 10Yghdab/1BM.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/9Zwaj.htm` (HTTP 200, 41,663 bytes), `Fatima/10Yghdab/Main63.htm` (HTTP 200, 12,340 bytes) and `Fatima/10Yghdab/1BM.htm` (HTTP 200, 9,350 bytes). Coverage follows the section-wide Fatima discovery already recorded in `tjek.md` (85 pages from `Main123.htm` links); `Fatima/Main123.htm` rows 9 and 10 confirm `9Zwaj` (23) and `10Yghdab/Main63` (74). HTML commit `d7791a23b21932805610c67039e2b9b73a3c04d6` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/9Zwaj.html` (زواج النور من النور):** Original printed count `عدد الروايات : ( 23 )` retained. The original has 18 `<hr>` sections containing 23 numbered narrations; the grouped `كنز العمال` sections (pages 604–606) were split by printed hadith number into separate blocks with the identical header/reference repeated, giving 23 `hadith-block` elements in original order (4689, 4700, 14595, 14669, 2675, 4046, 10305, 11153, 11154, 1020, 6540, 4962, 1615, 32891, 32922, 32923, 32924, 32925, 32926, 32927, 32928, 32929, 1693). Verified 23/23 scholar/book/chapter headers, volume/page references and narration texts against the original segment text, including headers that the original places outside `<p>` elements (الهيثمي, الآجري, المتقي الهندي, المناوي) and the truncated original chapter `باب : العين - باب` preserved as printed. Two editorial omission notes (14595, 1693) wrapped as `editorial-note`. Original book titles preserved as printed (e.g. الطبراني `المعجم الكبير` at volume 3).

**`Fatima/10Yghdab/Main63.html` (إغضاب وأذية الزهراء (ع)):** Nested index verified as a menu page. The original two-column FrontPage table interleaves links in DOM order; rows were restored to logical topic order 1–19 (1BM, 2AA, 3Trmedhi, 4Hakim, 5IbnAbiAsim, 6IbnShaheen, 7Nsaei, 8Tabarani, 9Byhaqi, 10IbnHajar, 11Isbahani, 12Mnawi, 13Muttaqi, 14Tabari, 15Shami, 16Dhahabi, 17Byoomi, 18Qndoozi, 19Other). Verified 19/19 labels, `.html` destinations and counts (4, 2, 2, 3, 3, 2, 2, 5, 2, 2, 7, 4, 5, 2, 2, 2, 4, 7, 14) against the original links; counts sum to the printed total `عدد المصادر : ( 74 )`. Heading `فاطمة بضعة مني فمن أغضبها أغضبني`, three-column `menu-table` with `count-badge`, and original navigation labels (`العودة لصفحة البداية`, `العودة لفهرس المواضيع`) retained.

**`Fatima/10Yghdab/1BM.html`:** Original printed count `عدد الروايات : ( 4 )` retained; 4 `<hr>` sources vs. 4 blocks (صحيح البخاري 3510, صحيح البخاري 3556, صحيح مسلم 2449, صحيح مسلم 2449 — the repeated Muslim number kept as two separate original sources). Verified 4/4 headers (including `كتاب فضائل الصحابة` lines placed outside `<p>` elements), references (4/21, 4/219, 7/140 / 141, 7/141) and narration texts. Navigation restored to the original labels (`العودة لصفحة البداية`, `العودة لفهرس الرواة`) with `../../modern.css`.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, menu labels/counts/order): **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/9Zwaj.html` (29,195 bytes, 23 blocks), `Fatima/10Yghdab/Main63.html` (4,385 bytes, 19 rows) and `Fatima/10Yghdab/1BM.html` (4,572 bytes, 4 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `7ef60b03a172`, `8b96c7029191`, `31e3bb74202b`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **9/85 → 12/85**. Next unchecked pages in `tjek.md` order: `Fatima/10Yghdab/2AA.html`, `3Trmedhi.html`, `4Hakim.html`; not started in this batch.

## Fatima — 10Yghdab/2AA.html, 3Trmedhi.html, 4Hakim.html — CLOSED (2026-12-08)

Workflow note: on 2026-12-08 Hassan authorized continuous batch processing in `tjek.md` order without per-batch confirmation; batches now proceed back-to-back and stop only on blockers or decisions needing his choice.

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/10Yghdab/2AA.htm` (HTTP 200, 5,496 bytes), `3Trmedhi.htm` (HTTP 200, 6,411 bytes) and `4Hakim.htm` (HTTP 200, 8,714 bytes). Counts and topics cross-checked against `Main63` rows 2–4 (2, 2, 3). HTML commit `dd8a2ff76b8768f2f95a009f6ad4c2aaa0a38fb7` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/10Yghdab/2AA.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 `<hr>` sources vs. 2 blocks. Block 1: أحمد بن حنبل, `مسند الإمام أحمد بن حنبل`, chapter `أول مسند المدنيين (ر) - حديث عبد الله ابن الزبير بن العوام (ر)`, 4/5, hadith 15691. Block 2: الألباني, `كتب تخريج الحديث النبوي الشريف`, 1/199, unnumbered as printed; the original grading line `نوع الحديث : صـحـيـح` placed in `analysis-note` (per the verified `Fatima/1Bedhah.html` precedent) and the narration taken from after the original `نص الحديث :` label, preserving every word and the original order.

**`Fatima/10Yghdab/3Trmedhi.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 `<hr>` sources vs. 2 blocks (صحيح الترمذي, `كتاب المناقب`, `باب : ماجاء في فضل فاطمة (ر)`; 5/359 hadith 3867, 5/360 hadith 3869), including أبو عيسى's closing grading words inside the second narration text as printed.

**`Fatima/10Yghdab/4Hakim.html`:** Original printed count `عدد الروايات : ( 3 )` retained; 3 `<hr>` sources vs. 3 blocks (الحاكم النيسابوري, `المستدرك على الصحيحين`, `كتاب معرفة الصحابة (ر)` chapters `غضوا أبصاركم عن فاطمة حتى تمر` 3/154 hadith 4783, `دعاء دفع الفقر وأداء الدين` 3/158 hadith 4801, `منع النبي عليا عن نكاح بنت أبي جهل` 3/159 hadith 4805).

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order): **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/10Yghdab/2AA.html` (2,518 bytes, 2 blocks), `3Trmedhi.html` (3,467 bytes, 2 blocks) and `4Hakim.html` (4,466 bytes, 3 blocks) returned HTTP 200 byte-identical to the committed files after a short deploy lag (SHA-256 prefixes `60460007eb35`, `af75210106a8`, `b98374a549d6`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **12/85 → 15/85**. Next unchecked pages in `tjek.md` order: `Fatima/10Yghdab/5IbnAbiAsim.html`, `6IbnShaheen.html`, `7Nsaei.html`.

## Fatima — 10Yghdab/5IbnAbiAsim.html, 6IbnShaheen.html, 7Nsaei.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/10Yghdab/5IbnAbiAsim.htm` (HTTP 200, 6,540 bytes), `6IbnShaheen.htm` (HTTP 200, 5,627 bytes) and `7Nsaei.htm` (HTTP 200, 5,240 bytes). Counts and topics cross-checked against `Main63` rows 5–7 (3, 2, 2). HTML commit `176a2b5cd13ccc3eeb2d6ca509b7e00bda30828a` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/10Yghdab/5IbnAbiAsim.html`:** Original printed count `عدد الروايات : ( 3 )` retained; 3 blocks (ابن أبي عاصم, `الآحاد والمثاني`, chapter `النساء - فاطمة ابنة رسول الله (ص)`; hadith 2954 at 5/361, 2955 at 5/361, 2959 at 5/363).

**`Fatima/10Yghdab/6IbnShaheen.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks (ابن شاهين, `فضائل فاطمة بنت رسول الله (ص)`, chapter `إنما فاطمة بضعة مني يؤذيني ما آذاها وينصبني ما أنصبها`; hadith 19 at 1/36, 21 at 1/37).

**`Fatima/10Yghdab/7Nsaei.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks (النسائي, `السنن الكبرى`, chapter `كتاب المناقب مناقب فاطمة بنت رسول الله (ص) رضي الله عنها`; hadith 8312 at 7/394, 8313 at 7/394). The second narration text ends without a full stop exactly as printed in the original and was preserved unchanged. No editorial or analysis notes occur in these three originals.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order): **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/10Yghdab/5IbnAbiAsim.html` (3,180 bytes, 3 blocks), `6IbnShaheen.html` (2,627 bytes, 2 blocks) and `7Nsaei.html` (2,205 bytes, 2 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `aea8a6ecbaa6`, `50be1a310b2a`, `5bf207c19136`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **15/85 → 18/85**. Next unchecked pages in `tjek.md` order: `Fatima/10Yghdab/8Tabarani.html`, `9Byhaqi.html`, `10IbnHajar.html`.

## Fatima — 10Yghdab/8Tabarani.html, 9Byhaqi.html, 10IbnHajar.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/10Yghdab/8Tabarani.htm` (HTTP 200, 10,344 bytes), `9Byhaqi.htm` (HTTP 200, 8,607 bytes) and `10IbnHajar.htm` (HTTP 200, 5,892 bytes). Counts and topics cross-checked against `Main63` rows 8–10 (5, 2, 2). HTML commit `2fe54e977cf7090ca80b84c68bec944c6b3e481c` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/10Yghdab/8Tabarani.html`:** Original printed count `عدد الروايات : ( 5 )` retained; 5 blocks, الطبراني with `المعجم الكبير` as printed in the original throughout (the printed title wins over the volume rule, including at volume 1): hadith 182 at 1/108 (chapter `العشرة نسبة علي بن أبي طالب (ر) ... - وما أسند علي بن أبي طالب (ر)`), 1001 at 22/401, and 1010, 1011, 1012 at 22/404 (chapter `مسند النساء - بنات رسول الله (ص) ذكر سن فاطمة (ر) ووفاتها ومن أخبارها ومناقبها وكنيتها - ومن مناقب فاطمة (ر)`).

**`Fatima/10Yghdab/9Byhaqi.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, البيهقي, `السنن الكبرى`: hadith 13395 at 7/102 (`كتاب النكاح … باب : الأنساب كلها منقطعة يوم القيامة إلا نسبه`) and 20862 at 10/340 (`كتاب الشهادات … باب : من قال : لا تجوز شهادة الوالد لولده ، والولد لوالديه`).

**`Fatima/10Yghdab/10IbnHajar.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks. Block 1: `فتح الباري شرح صحيح البخاري`, chapter `كتاب فضائل الصحابة - باب : مناقب فاطمة (ع)`, 7/82, unnumbered as printed, with `[ النص طويل لذا استقطع منه موضع الشاهد ]` as `editorial-note`. Block 2: `الإصابة في تمييز الصحابة`, 8/266; the entry number 11587 placed in `hadith-number` per the الإصابة precedent, and the entry heading `فاطمة الزهراء` preserved in chapter-info (`كتاب النساء - حرف : الفاء - القسم الأول - فاطمة الزهراء`).

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order): **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/10Yghdab/8Tabarani.html` (5,548 bytes, 5 blocks), `9Byhaqi.html` (3,202 bytes, 2 blocks) and `10IbnHajar.html` (2,279 bytes, 2 blocks) returned HTTP 200 byte-identical to the committed files after a short deploy lag (SHA-256 prefixes `b04b93a40c50`, `66c1f04a0387`, `83982ed9467a`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **18/85 → 21/85**. Next unchecked pages in `tjek.md` order: `Fatima/10Yghdab/11Isbahani.html`, `12Mnawi.html`, `13Muttaqi.html`.

## Fatima — 10Yghdab/11Isbahani.html, 12Mnawi.html, 13Muttaqi.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/10Yghdab/11Isbahani.htm` (HTTP 200, 14,688 bytes), `12Mnawi.htm` (HTTP 200, 10,538 bytes) and `13Muttaqi.htm` (HTTP 200, 6,834 bytes). Counts and topics cross-checked against `Main63` rows 11–13 (7, 4, 5). HTML commit `f5ef3095736043329efc0bc970a48ffba2e4392d` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/10Yghdab/11Isbahani.html`:** Original printed count `عدد الروايات : ( 7 )` retained; 7 blocks, الأصبهاني. Blocks 1–2: `حلية الأولياء وطبقات الأصفياء` at 2/40 and 3/206, unnumbered as printed. Block 3: `مجلس من أمالي الأصبهاني` at 1/47, unnumbered, with the majlis heading `فاطمة بضعة مني يؤذيني ما آذاها ، ويغضبني ما أغضبها متفق عليه من حديث عمرو ، ورواه الزهري` in chapter-info. Block 4: `فضائل الخلفاء الراشدين`, chapter `الفضيلة الخامسة`, hadith 141 at 1/124. Blocks 5–7: `معرفة الصحابة`, hadith 355 at 1/93, 7321 at 6/3185 and 7330 at 6/3188, with the original chapter ellipsis `...` preserved as printed.

**`Fatima/10Yghdab/12Mnawi.html`:** Original printed count `عدد الروايات : ( 4 )` retained; 4 blocks, المناوي, `اتحاف السائل بما لفاطمة من المناقب والفضائل`, all with editorial-note and unnumbered as printed: `الباب الثالث : في فضائلها` with الحديث الأول at 1/57, الحديث الثاني at 1/58, and الحديث الرابع twice (1/58 / 59 and 1/59) — the duplicated "الرابع" preserved exactly as printed. The subheading `الحكم فيمن يسبها` in block 1 preserved inside hadith-text as part of the continuous book excerpt.

**`Fatima/10Yghdab/13Muttaqi.html`:** Original printed count `عدد الروايات : ( 5 )` retained; 5 blocks, المتقي الهندي, `كنز العمال في سنن الأقوال والأفعال`: hadith 34222 at 12/108, 34237 and 34238 both at 12/111 (grouped section split by printed number with header/ref repeated), 34244 at 12/112, 37728 at 13/674.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order): **PASS, zero unexplained mismatches** beyond whitespace rendering normalization (unnumbered texts keep their original leading "- " per the `Fatima/1Bedhah.html` precedent). Production `https://kingoflinks.vercel.app/Fatima/10Yghdab/11Isbahani.html` (8,618 bytes, 7 blocks), `12Mnawi.html` (4,509 bytes, 4 blocks) and `13Muttaqi.html` (3,008 bytes, 5 blocks) returned HTTP 200 byte-identical to the committed files after a short deploy lag (SHA-256 prefixes `5dff279f6ad8`, `ce6a5b09ea60`, `c86e2362471a`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **21/85 → 24/85**. Next unchecked pages in `tjek.md` order: `Fatima/10Yghdab/14Tabari.html`, `15Shami.html`, `16Dhahabi.html`.

## Fatima — 10Yghdab/14Tabari.html, 15Shami.html, 16Dhahabi.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/10Yghdab/14Tabari.htm` (HTTP 200, 6,033 bytes), `15Shami.htm` (HTTP 200, 6,526 bytes) and `16Dhahabi.htm` (HTTP 200, 6,396 bytes). Counts and topics cross-checked against `Main63` rows 14–16 (2, 2, 2). HTML commit `a2d05684ff7d3b4402949101401ee26056bb79b9` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/10Yghdab/14Tabari.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both with `editorial-note` and unnumbered as printed. The original header shorthand `الطبري` was resolved to scholar `المحب الطبري` for the book `ذخائر العقبى في مناقب ذوي القربى` per the confirmed disambiguation rule. Chapters: `ذكر ما جاء أنه (ص) كان إذا سافر كان آخر عهده بفاطمة وإذا قدم أول ما يدخل عليها` (1/37) and `ذكر ما جاء أن الله عز وجل يغضب لغضبها ويرضى لرضاها` (1/39).

**`Fatima/10Yghdab/15Shami.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both with `editorial-note` and unnumbered as printed. الصالحي الشامي, `سبل الهدى والرشاد في سيرة خير العباد`: block 1 at 11/44 (`جماع أبواب : بعض فضائل آل رسول الله (ص) … الباب التاسع : في بعض مناقب السيدة فاطمة بنت رسول الله (ص) الرابع : في أن الله تبارك وتعالى يرضى لرضاها ، ويغضب لغضبها`), block 2 at 11/444 (`جماع أبواب : بعض ما يجب على الأنام من حقوقه (ع) الباب العاشر : من بره وتوقيره (ص) بر آله وذريته وزوجاته ومواليه`).

**`Fatima/10Yghdab/16Dhahabi.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both with `editorial-note`. الذهبي, `ميزان الاعتدال في نقد الرجال`. The original prints each narrator-entry number twice (in the header and again at the start of the entry text); per the entry-number precedent each number was placed once in `hadith-number` and removed from the text prefix, with the letter and entry heading preserved in chapter-info: entry 2002 at 1/535 (`حرف : الحاء - الحسين بن زيد بن علي بن الحسين بن علي العلوي ...`, header ellipsis preserved as printed) and entry 4560 at 2/492 (`حرف : العين - عبد الله بن محمد بن سالم القزاز المفلوج`). The original's printed wording `يغضب لنضبك` in entry 2002 was preserved unchanged.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order): **PASS, zero unexplained mismatches** beyond whitespace rendering normalization and the documented `المحب الطبري` disambiguation. Production `https://kingoflinks.vercel.app/Fatima/10Yghdab/14Tabari.html` (2,547 bytes, 2 blocks), `15Shami.html` (2,757 bytes, 2 blocks) and `16Dhahabi.html` (3,032 bytes, 2 blocks) returned HTTP 200 byte-identical to the committed files after a short deploy lag (SHA-256 prefixes `7b3dbd307cd7`, `be864d58c575`, `ea0a711de803`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **24/85 → 27/85**. Next unchecked pages in `tjek.md` order: `Fatima/10Yghdab/17Byoomi.html`, `18Qndoozi.html`, `19Other.html`.

## Fatima — 10Yghdab/17Byoomi.html, 18Qndoozi.html, 19Other.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/10Yghdab/17Byoomi.htm` (HTTP 200, 5,311 bytes), `18Qndoozi.htm` (HTTP 200, 6,081 bytes) and `19Other.htm` (HTTP 200, 27,307 bytes). Counts and topics cross-checked against `Main63` rows 17–19 (4, 7, 14). HTML commit `18631fc840c26970aefb4e26b6b6c3570682b62a` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`). This batch completes the `10Yghdab` sub-section (Main63 + 1BM–19Other).

**`Fatima/10Yghdab/17Byoomi.html`:** Original printed count `عدد الروايات : ( 4 )` retained; 4 blocks, محمد بيومي, `السيدة فاطمة (ع)`, ref 1/(17 - 105 - 162). The original's single section holds four excerpts marked `- ....`; they were split at the markers into four blocks with the identical header/ref/editorial-note repeated, each excerpt being truncated in the original. The `- ....` prefixes preserved; block 1 reads `ابن سعد` and block 4 `ابن سعيد`, both as printed.

**`Fatima/10Yghdab/18Qndoozi.html`:** Original printed count `عدد الروايات : ( 7 )` retained; 7 blocks, القندوزي الحنفي, `ينابيع المودة لذوي القربى`, ref 2/(52 / 57 / 73 / 79 / 97 / 132 / 464) repeated unchanged in each block. Seven numbered entries split by printed number in original order: 18, 32, 33, 87, 243, 375, 293 (375 before 293 as printed).

**`Fatima/10Yghdab/19Other.html`:** Original printed count `عدد الروايات : ( 14 )` retained; 14 blocks from 14 `<hr>` sections, each with its own header: الهيثمي 15204 (9/203), ابن أبي شيبة 32269 (6/388), أبو يعلى الموصلي 220 (1/190), الآجري 1611 (5/2122), البزار 2193 (6/150), إبراهيم الحربي unnumbered (2/792), ابن قانع unnumbered (3/110), أبو عوانة 4233 (3/70), السيوطي 5833 (4/421, scholar as printed), العجلوني 1831 (2/101), ابن الأثير with entry number 7183 in `hadith-number` and heading `فاطمة بنت رسول الله (ص)` in chapter-info (7/216), ابن عدي with header entry number 481 in `hadith-number` and `الحسين بن زيد بن علي كوفي` in chapter-info (3/217, editorial-note), ابن عساكر unnumbered (3/156, editorial-note), الزرندي الحنفي unnumbered (1/176 / 177, editorial-note; the section's two `- ....` parts kept in one block because the printed count 14 matches the 14 sections).

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order): **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/10Yghdab/17Byoomi.html` (3,219 bytes, 4 blocks), `18Qndoozi.html` (4,668 bytes, 7 blocks) and `19Other.html` (15,043 bytes, 14 blocks) returned HTTP 200 byte-identical to the committed files after a short deploy lag (SHA-256 prefixes `39e2b7a90601`, `97dea6d888da`, `bef46d500322`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **27/85 → 30/85** and the `10Yghdab` sub-section is complete. Next unchecked pages in `tjek.md` order: `Fatima/11Fadak.html`, `Fatima/12Erthoha.html` and the following page.

## Fatima — 11Fadak.html, 12Erthoha.html, 13Harq/Main14.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/11Fadak.htm` (HTTP 200, 52,711 bytes), `Fatima/12Erthoha.htm` (HTTP 200, 32,523 bytes) and `Fatima/13Harq/Main14.htm` (HTTP 200, 14,015 bytes). Counts cross-checked against `Fatima/Main123.htm` rows 11–13 (33, 13, 20). HTML commit `da9754652827ae37d30a5b61c38acb0de371e0cd` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/11Fadak.html` (فدك):** Original printed count `عدد الروايات : ( 33 )` retained; 33 blocks from 21 `<hr>` sections. Numbered: 3705 (15/192), 1075 (2/334), 1409 (2/534), 12736 (6/491), 8696 (3/767), ابن عدي entry 1347 (6/324, chapter `علي بن عابس الأسدي كوفي`), الحسكاني 467 (1/438), 468+469 (1/439), 471 (1/440), 472 (1/441), 473 twice (1/442, repeated number kept as two sources), 608 (1/570), القندوزي 18+19 (1/138 / 359). Unnumbered excerpts split at the original's markers with header/ref/editorial-note repeated: الشوكاني 2, الدر المنثور 2, the الحسكاني 1/443 section 4 (فضائل فاطمة / الثعلبي / ابن عباس via السيوطي / علي بن طاووس), محمد بيومي 4; لباب النقول, الآلوسي, الرازي and الحسكاني 1/444 one each. Quran quotations `{…}` with ( الإسراء : 26 ) preserved character-for-character.

**`Fatima/12Erthoha.html` (غضب الزهراء (ع) على الشيخين):** Original printed count `عدد الروايات : ( 13 )` retained unchanged; 14 blocks from 14 sections — the original's printed count differs from its section count, and both facts are preserved with no invented numbers. Numbers: 2203 (3/68), 3810 (5/25), 3998 (5/82), 6346 (8/3), 1551 (5/26), 1757 (5/151 / 152), 1759 (5/153 / 154), 2314 (7/75 / 76), ابن حجر `فتح الباري` unnumbered (5/11), 26 (1/6), 2968 (2/23), ابن حزم unnumbered (8/506), 14097 (5/622 / 623), 18768 (7/239 > 241, the `>` preserved as printed).

**`Fatima/13Harq/Main14.html` (روايات الشروع في كبس وحرق دار الزهراء (ع)):** Nested index verified as a menu page; printed total `عدد المصادر : ( 20 )` retained, 20 rows in logical order 1–20 restored from the original's three-column DOM, labels and `.html` destinations verified against the original links. The sub-section's page list matches `tjek.md` exactly (1IbnAbiShaibah … 20Sharestani, no discrepancies). The original prints no per-row counts; each topic page itself prints count 1 (verified on 1IbnAbiShaibah, 8Hafedh, 10AlMUttaqi, 20Sharestani), so each row carries count-badge 1 and the badges sum to the printed total 20. Navigation labels `العودة لصفحة البداية` and `العودة لقائمة المواضيع` retained.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, menu labels/counts/order): **PASS, zero unexplained mismatches** beyond whitespace/bidi-control normalization, including a full-coverage check that concatenated block texts reproduce each original section exactly. Production `https://kingoflinks.vercel.app/Fatima/11Fadak.html` (36,318 bytes, 33 blocks), `Fatima/12Erthoha.html` (23,524 bytes, 14 blocks) and `Fatima/13Harq/Main14.html` (4,720 bytes, 20 rows) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `3c0cc079153a`, `96b995130666`, `a660a1382527`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **30/85 → 33/85**. Next unchecked pages in `tjek.md` order: `Fatima/13Harq/1IbnAbiShaibah.html`, `2AlTabari.html`, `3AlBladhari.html`.

## Fatima — 13Harq/1IbnAbiShaibah.html, 2AlTabari.html, 3AlBladhari.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/13Harq/1IbnAbiShaibah.htm` (HTTP 200, 49,794 bytes), `2AlTabari.htm` (HTTP 200, 51,107 bytes) and `3AlBladhari.htm` (HTTP 200, 39,675 bytes). Each page prints count 1, cross-checked against `Main14` rows 1–3. HTML commit `cfe7df439f91bc7b4b355e07a4523815140da724` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

Page structure (all three): the single narration under the original heading `الرواية ( صحيحة السند )`, then `تعريف المؤلف` author entries, then narrator (`تعريف رجال السند` / `التعريف برجال السند`) entries grouped by narrator. Section and narrator headings are `page-intro` elements before the entries they introduce; the `إسطوانه موسوعة الحديث الشريف لشركة صخر` CD summaries are standalone `analysis-note` elements; every rijal entry is a full `hadith-block` with its own scholar/book/chapter/ref/number ownership. Entry numbers printed in a header and repeated at the text start were placed once in `hadith-number` with the entry heading in chapter-info (e.g. ميزان الاعتدال 4549, سير أعلام النبلاء 74 and 153, الإصابة 131/449, أسد الغابة 120, لسان الميزان 344, ميزان الاعتدال 1466, سير أعلام النبلاء 96, ميزان الاعتدال 5921, التاريخ الكبير 1685). Page ranges printed with `>` (e.g. `38 > 40`, `100 > 102`, `346 > 348`) preserved as printed. Unnumbered entries keep their original leading `- `.

**`Fatima/13Harq/1IbnAbiShaibah.html`:** 23 original sections → 19 blocks, 7 page-intros, 4 CD analysis-notes. Narration: ابن أبي شيبة, `الكتاب المصنف في الأحاديث والآثار`, `كتاب المغازي - ما جاء في خلافة أبي بكر وسيرته`, 8/571, hadith 4. Author entry: الذهبي ميزان الاعتدال 4549 (2/490). Narrator entries for محمد بن بشر (تهذيب التهذيب 90 at 9/73 / 74; تقريب التهذيب 5756 at 1/469; الجرح والتعديل 1167 at 7/210 / 211; الطبقات الكبرى unnumbered at 6/394; معرفة الثقات 1574 at 2/232; تذكرة الحفاظ 302 at 1/235 with editorial-note; سير أعلام النبلاء 74 at 9/265 / 266 with editorial-note; الكاشف 4742 at 2/159), عبيد الله بن عمر (تهذيب التهذيب 71 at 7/38 > 40, editorial-note), زيد بن أسلم (تهذيب التهذيب 728 at 3/395 > 397, editorial-note; تقريب التهذيب 2117 at 1/222; سير أعلام النبلاء 153 at 5/316, editorial-note) and أسلم العدوي (تهذيب التهذيب 501 at 1/266, editorial-note; تقريب التهذيب 406 at 1/104; الإصابة 131 at 1/215 and 449 at 1/338; أسد الغابة 120 at 1/94, editorial-note).

**`Fatima/13Harq/2AlTabari.html`:** 24 original sections → 20 blocks, 7 page-intros, 4 CD analysis-notes. Narration: الطبري, `تاريخ الطبري`, `سنه احدى عشره ذكر الاخبار الوارده باليوم الذى توفى فيه رسول الله ومبلغ سنه يوم وفاته`, 3/202, editorial-note, unnumbered. Author entry: ابن حجر العسقلاني لسان الميزان 344 (5/100 > 102, editorial-note). Narrator entries for ابن حميد (تهذيب التهذيب 181 at 9/127 / 128, editorial-note; لسان الميزان 5741 at 7/492; الأعلام unnumbered at 6/110 / 111), جرير بن عبدالحميد (تقريب التهذيب 916 at 1/139; تهذيب التهذيب 116 at 2/75 > 77; خلاصة تذهيب تهذيب الكمال unnumbered at 1/61; الجرح والتعديل 2080 at 2/505 > 507; تاريخ أسماء الثقات 173 at 1/56; تذكرة الحفاظ 257 at 1/199; ميزان الاعتدال 1466 at 1/394 > 396 — editorial-notes as printed), المغيرة بن مقسم الضبي (تهذيب التهذيب 482 at 10/269 > 271, editorial-note) and زياد بن كليب (تهذيب التهذيب 698 at 2/382, editorial-note; تقريب التهذيب 2096 at 1/220 with scholar printed as ابن حجر; ميزان الاعتدال 2959 at 2/92, editorial-note; الثقات 7948 at 6/327; الجرح والتعديل 2449 at 3/542; مشاهير علماء الأمصار 1307 at 1/261 with scholar printed as ابن حيان; الكاشف 1705 at 1/412 with book printed as `الكاشف في معرفة من له رواية في كتب الستة`).

**`Fatima/13Harq/3AlBladhari.html`:** 13 original sections → 13 blocks, 7 page-intros, 1 standalone analysis-note. Narration: البلاذري, `أنساب الأشراف`, `القول في السيرة النبوية الشريفة - أمر السقيفة`, 1/586, hadith 1184, editorial-note. Author entries: لسان الميزان 982 (1/322 / 323), تذكرة الحفاظ 860 (3/72 / 73), سير أعلام النبلاء 96 (13/162), البداية والنهاية unnumbered (11/65) — editorial-notes as printed. Narrator entries for المدائني (لسان الميزان 689 at 4/253 / 254; ميزان الاعتدال 5921 at 3/153; سير أعلام النبلاء 1650 at 8/446 / 447; تاريخ الإسلام 291 at 5/638 — editorial-notes as printed), مسلمة بن محارب (التاريخ الكبير 1685 at 7/387; الضعفاء الصغير unnumbered at 1/5 / 6 with editorial-note — the site author's parenthetical before the entry kept as a standalone analysis-note and his closing `تعليقي الشخصي` passage kept as an analysis-note inside the block after the quoted text), سليمان بن طرخان (تهذيب التهذيب 341 at 4/201 / 202, editorial-note) and ابن عون (تهذيب التهذيب 600 at 5/346 > 348, editorial-note; the narrator heading's parenthetical preserved in the page-intro).

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files with full segment coverage (every original section accounted for as intro/analysis/block; header tokens, refs, numbers, editorial flags and reconstructed contents compared): **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/13Harq/1IbnAbiShaibah.html` (23,281 bytes, 19 blocks), `2AlTabari.html` (29,580 bytes, 20 blocks) and `3AlBladhari.html` (26,537 bytes, 13 blocks) returned HTTP 200 byte-identical to the committed files after a short deploy lag (SHA-256 prefixes `760bf37b5cfe`, `fce756f81980`, `8ee2c50ae79`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **33/85 → 36/85**. Next unchecked pages in `tjek.md` order: `Fatima/13Harq/4AlSyooti.html`, `5IbnQutaibah.html`, `6IbnAbdRbbah.html`.

## Fatima — 13Harq/4AlSyooti.html, 5IbnQutaibah.html, 6IbnAbdRbbah.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/13Harq/4AlSyooti.htm` (HTTP 200, 5,007 bytes), `5IbnQutaibah.htm` (HTTP 200, 9,188 bytes) and `6IbnAbdRbbah.htm` (HTTP 200, 4,654 bytes). Each page prints count 1, cross-checked against `Main14` rows 4–6. HTML commit `947b2ae1ff305e0b8f1dd49184bda39c9e7af69c` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/13Harq/4AlSyooti.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — السيوطي, `مسند فاطمة الزهراء (ر)`, 1/20, editorial-note, hadith 31. The original's PDF download link (`لتنزيل نسخة من الكتاب بصيغة PDF`) omitted per the standing rule to skip PDFs; no source content affected.

**`Fatima/13Harq/5IbnQutaibah.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 2 blocks + 1 page-intro. Block 1: ابن قتيبه الدينوري (as printed), `الإمامة والسياسة`, chapter `كيف كانت بيعة علي بن أبي طالب (ع) ؟`, ref printed without the dash (`الجزء : ( 1 ) رقم الصفحة : ( 10 / 11 )`) preserved unchanged, editorial-note, unnumbered with leading "- ....". Page-intro: `تعريف بالمؤلف`. Block 2: الزركلي, `الأعلام`, chapter `حرف : العين - عب - ابن قتيبة`, 4/137 (also printed without the dash), unnumbered.

**`Fatima/13Harq/6IbnAbdRbbah.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — ابن عبد ربه الأندلسي, `العقد الفريد`, chapter `كتاب العسجدة الثانية في الخلفاء وتواريخهم وأيامهم أبي بكر الصديق (ر) - الذين تخلفوا عن بيعة أبي بكر`, 5/31, editorial-note, unnumbered with leading "- ....".

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/13Harq/4AlSyooti.html` (1,992 bytes, 1 block), `5IbnQutaibah.html` (6,286 bytes, 2 blocks + 1 intro) and `6IbnAbdRbbah.html` (1,925 bytes, 1 block) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `3d8f1660dedd`, `cc54a89f945d`, `32abf753c0f0`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **36/85 → 39/85**. Next unchecked pages in `tjek.md` order: `Fatima/13Harq/7IbnAbdelber.html`, `8Hafedh.html`, `9Abelfedaa.html`.

## Fatima — 13Harq/7IbnAbdelber.html, 8Hafedh.html, 9Abelfedaa.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/13Harq/7IbnAbdelber.htm` (HTTP 200, 4,547 bytes), `8Hafedh.htm` (HTTP 200, 5,238 bytes) and `9Abelfedaa.htm` (HTTP 200, 4,532 bytes). Each page prints count 1, cross-checked against `Main14` rows 7–9. HTML commit `dc380bd9f281ab19c4024b07fafb463e529c7162` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/13Harq/7IbnAbdelber.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — ابن عبد البر, `الاستيعاب في معرفة الأصحاب`, chapter `تتمة حرف العين باب عبدالله - عبد الله بن أبى قحافة ، أبو بكر الصديق (ر)`, 3/975, editorial-note; the header entry number 1633 placed once in `hadith-number` per the entry-number precedent. The text keeps its leading "- ....".

**`Fatima/13Harq/8Hafedh.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — محمد حافظ إبراهيم, `القضيدة العمرية` (as printed), chapter `ديوان حافظ إبراهيم`, 1/82, editorial-note, unnumbered. The poem's tatweel fillers (e.g. `وقــــولــة لعـــلي ...`) preserved character-for-character.

**`Fatima/13Harq/9Abelfedaa.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — أبو الفداء, `المختصر في أخبار البشر`, chapter `الفصل السادس : التاريخ الإسلامي - أخبار أبي بكر الصديق وخلافته`, 1/156, editorial-note, unnumbered; the text's printed trailing "...." preserved.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order): **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/13Harq/7IbnAbdelber.html` (2,317 bytes, 1 block), `8Hafedh.html` (1,514 bytes, 1 block) and `9Abelfedaa.html` (1,874 bytes, 1 block) returned HTTP 200 byte-identical to the committed files after a short deploy lag (SHA-256 prefixes `38576ff1e295`, `ef720ab0724a`, `aaa75b92e036`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **39/85 → 42/85**. Next unchecked pages in `tjek.md` order: `Fatima/13Harq/10AlMUttaqi.html`, `11AlMasoodi.html`, `12AlEskafi.html`.

## Fatima — 13Harq/10AlMUttaqi.html, 11AlMasoodi.html, 12AlEskafi.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/13Harq/10AlMUttaqi.htm` (HTTP 200, 17,721 bytes), `11AlMasoodi.htm` (HTTP 200, 7,555 bytes) and `12AlEskafi.htm` (HTTP 200, 5,308 bytes). Each page prints count 1, cross-checked against `Main14` rows 10–12. HTML commit `65a7114b88679eba4d0b1e09c504ca734e79592e` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/13Harq/10AlMUttaqi.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 7 original sections → 6 blocks, 3 page-intros, 1 standalone analysis-note. Narration under intro `الرواية ( صحيحة السند )`: المتقي الهندي, `كنز العمال في سنن الأقوال والأفعال`, 5/(651 / 652), hadith 14138. Narrator section under intros `ترجمة أسلم` and `أسلم العدوي`: ابن حجر العسقلاني `تهذيب التهذيب` 501 (1/266, editorial-note), `تقريب التهذيب` 406 (1/104, chapter `حرف : الألف - ذكر من اسمه أسد إلى آخر من اسمه إسماعيل` with the dash as printed on this page), `الإصابة في تمييز الصحابة` 131 (1/215, editorial-note) and 449 (1/215), ابن الأثير `أسد الغابة في معرفة الصحابة` 120 (1/94, editorial-note); entry numbers printed in header and repeated at text start placed once in `hadith-number` with the entry heading in chapter-info. Closing `إسطوانه موسوعة الحديث الشريف` summary as standalone analysis-note.

**`Fatima/13Harq/11AlMasoodi.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — المسعودي, `إثبات الوصية للإمام علي بن أبي طالب (ع)`, chapter `في الحوادث التي اعقبت وفاة النبي (ص)`, 1/(145 / 146), editorial-note, unnumbered with leading "- ...." preserved.

**`Fatima/13Harq/12AlEskafi.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — أبو جعفر الاسكافي, `المعيار والموازنة في فضائل الإمام علي (ع)`, chapter `ذكر صفحة من صفحات صبره ، وتحمله عن حاسديه ومعانديه وعدم تعرضه لهم`, 1/232, editorial-note, unnumbered with leading "- ...."; the printed footnote `الهامش : ( 1 )` preserved inside the narration text.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/13Harq/10AlMUttaqi.html` (8,004 bytes, 6 blocks), `11AlMasoodi.html` (4,101 bytes, 1 block) and `12AlEskafi.html` (2,449 bytes, 1 block) returned HTTP 200 byte-identical to the committed files after a short deploy lag (SHA-256 prefixes `69158e599fda`, `518a48da0a77`, `1144cb272cb1`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **42/85 → 45/85**. Next unchecked pages in `tjek.md` order: `Fatima/13Harq/13AlYaqoobi.html`, `14AlNAweeri.html`, `15Kahalah.html`.

## Fatima — 13Harq/13AlYaqoobi.html, 14AlNAweeri.html, 15Kahalah.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/13Harq/13AlYaqoobi.htm` (HTTP 200, 4,793 bytes), `14AlNAweeri.htm` (HTTP 200, 7,557 bytes) and `15Kahalah.htm` (HTTP 200, 4,575 bytes). Each page prints count 1, cross-checked against `Main14` rows 13–15. HTML commit `eeca0576cad4a1aaba334451ed5229ff9251b08b` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/13Harq/13AlYaqoobi.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — أحمد اليعقوبي, `تاريخ اليعقوبي`, chapter `خبر سقيفة بني ساعدة وبيعة أبي بكر`, 2/11, editorial-note, unnumbered; the text keeps its leading "- ....".

**`Fatima/13Harq/14AlNAweeri.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 2 blocks + 1 page-intro. Block 1: النويري, `نهاية الأرب في فنون الأدب`, long chapter (`تتمة الفن الخامس : في التاريخ … ذكر بيعة أبي بكر الصديق رضى الله عنه وخبر السقفية …`), 19/40, editorial-note, unnumbered with "- ....". Page-intro: `تعريف المؤلف` (as printed). Block 2: الزركلي, `الأعلام`, chapter `حرف : الألف - اح - النويري - ( 677 - 733 هـ = 1278 - 1333 م )`, 1/(165 / 166), unnumbered.

**`Fatima/13Harq/15Kahalah.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — عمر رضا كحالة, `أعلام النساء في عالمي العرب والإسلام`, chapter `فاطمة بنت محمد بن عبد الله بن عبد المطلب (ع)`, 4/114, editorial-note, unnumbered with "- ....".

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/13Harq/13AlYaqoobi.html` (2,555 bytes, 1 block), `14AlNAweeri.html` (4,309 bytes, 2 blocks + 1 intro) and `15Kahalah.html` (2,086 bytes, 1 block) returned HTTP 200 byte-identical to the committed files after a short deploy lag (SHA-256 prefixes `2c2c9bbe616a`, `32371688fb80`, `39769e23abbf`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **45/85 → 48/85**. Next unchecked pages in `tjek.md` order: `Fatima/13Harq/16IbnAbiElHadeed.html`, `17AlSfadi.html`, `18AlDhlawi.html`.

## Fatima — 13Harq/16IbnAbiElHadeed.html, 17AlSfadi.html, 18AlDhlawi.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/13Harq/16IbnAbiElHadeed.htm` (HTTP 200, 5,984 bytes), `17AlSfadi.htm` (HTTP 200, 4,303 bytes) and `18AlDhlawi.htm` (HTTP 200, 6,382 bytes). Cross-checked against `Main14` rows 16–18. HTML commit `cb2718648758884ca5c8e16e84e1413a2f655d42` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/13Harq/16IbnAbiElHadeed.html`:** The page itself prints count `عدد الروايات : ( 2 )`, retained as printed (the page's own printed count wins over the Main14 badge 1); 2 blocks — ابن أبي الحديد, `شرح نهج البلاغة`: block 1 chapter `حديث السقيفة` at 2/45, block 2 chapter `الفصل الثالث : في أن فدك هل صح كونها نحلة رسول الله ص لفاطمة ع أم لا` at 16/271, both editorial-note, unnumbered with leading "- ....".

**`Fatima/13Harq/17AlSfadi.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — الصفدي, `الوافي بالوفيات`, chapter `النظام المعتزلي`, ref `الجزء : ( 6 ) - رقم الصفحة : ( 12 > 15 )` with the `>` preserved as printed, editorial-note, unnumbered.

**`Fatima/13Harq/18AlDhlawi.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block + 1 page-intro + 1 standalone analysis-note. Block: شاه ولي الله الدهلوي, `إزالة الخفاء عن خلافة الخلفاء`, chapter `المقدمة : الثانية - الفصل : السادس`, ref printed without the colon (`الجزء ( 4 ) - رقم الصفحة : ( 97 )`) preserved unchanged, editorial-note, unnumbered. Page-intro: `ترجمة صاحب الكتاب الدهلوي شاه ولي الله`; the author biography (أحمد بن عبد الرحيم … (1114 - 1176 هـ) …) placed as a standalone analysis-note per the CD-summary precedent, since that section has no book/ref header.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/13Harq/16IbnAbiElHadeed.html` (3,293 bytes, 2 blocks), `17AlSfadi.html` (1,745 bytes, 1 block) and `18AlDhlawi.html` (3,696 bytes, 1 block + 1 intro + 1 analysis-note) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `0b30959447b0`, `4a67e9dd146e`, `6e6e16bda8d4`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **48/85 → 51/85**. Next unchecked pages in `tjek.md` order: `Fatima/13Harq/19Hsham.html`, `Fatima/13Harq/20Sharestani.html`, `Fatima/14Iqtham.html`.

## Fatima — 13Harq/19Hsham.html, 20Sharestani.html, 14Iqtham.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/13Harq/19Hsham.htm` (HTTP 200, 7,896 bytes), `20Sharestani.htm` (HTTP 200, 4,989 bytes) and `Fatima/14Iqtham.htm` (HTTP 200, 16,695 bytes). Cross-checked against `Main14` rows 19–20 (1, 1) and `Main123` row 14 (7). HTML commit `d5be3c8ff0b68df7717ea58478d53f9258b9f586` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`). This batch completes the `13Harq` sub-section (Main14 + 20/20 topic pages).

**`Fatima/13Harq/19Hsham.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — هشام بن عمار, `حديث هشام بن عمار`, 1/221, hadith 47; the long narration text preserved character-for-character (ending `...وكان أهل المدينة يلحدون.`).

**`Fatima/13Harq/20Sharestani.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block + 1 page-intro (`استنكار الشهرستاني من اعتقاد النظامية بهجوم عمر على دار الزهراء عليها السلام`) — الشهرستاني, `الملل والنحل`, chapter `الباب الأول : المسلمون - الفصل الأول : المعتزلة - النظامية`, 1/(53 > 57) with the `>` preserved, editorial-note, hadith 3.

**`Fatima/14Iqtham.html` (اقتحام القوم دار الزهراء (ع) واسقاط جنينها):** Original printed count `عدد الروايات : ( 7 )` retained; 7 blocks + 4 page-intros. The heading `تهمة ابن دارام هي : بأنه رافضي موالي لمحمد وآل محمد عليهم السلام` stands as page-intro before each of the first three blocks, exactly as repeated in the original: ابن حجر العسقلاني `لسان الميزان` 824 (1/268, editorial), الذهبي `سير أعلام النبلاء` unnumbered (15/578, editorial), الذهبي `ميزان الاعتدال في نقد الرجال` 552 (1/139, editorial). Then page-intro `استنكار الشهرستاني...` + الشهرستاني `الملل والنحل` 3 (1/(53 > 57), editorial; the text's trailing `....` preserved as printed on this page), الصفدي `الوافي بالوفيات` unnumbered (6/(12 > 15), editorial), ابن أبي الحديد `شرح نهج البلاغة` unnumbered (6/49, editorial), الكنجي الشافعي `كفاية الطالب في مناقب علي بن أبي طالب (ع)` unnumbered (1/413, editorial).

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, intro/block order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/13Harq/19Hsham.html` (7,541 bytes, 1 block), `20Sharestani.html` (2,186 bytes, 1 block + 1 intro) and `Fatima/14Iqtham.html` (8,323 bytes, 7 blocks + 4 intros) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `265668d046d3`, `75396a445fa6`, `0c02a68259db`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **51/85 → 54/85** and the `13Harq` sub-section is complete. Next unchecked pages in `tjek.md` order: `Fatima/15Wajedah/Main64.html`, `Fatima/15Wajedah/1Bkhari.html`, `Fatima/15Wajedah/2MI.html`.

## Fatima — 15Wajedah/Main64.html, 1Bkhari.html, 2MI.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/15Wajedah/Main64.htm` (HTTP 200, 10,951 bytes), `1Bkhari.htm` (HTTP 200, 8,490 bytes) and `2MI.htm` (HTTP 200, 9,642 bytes). Cross-checked against `Main123` row 15 and Main64 rows 1–2. HTML commit `d7fce4a1dad218b035e41a9f1e0c340dbe6b4c55` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/15Wajedah/Main64.html` (توفيت الزهراء (ع) وهي واجدة وساخطة على الشيخين بعد إن منعوها ارثها):** Nested index verified as a menu page; printed total `عدد المصادر : ( 42 )` retained, 16 rows in logical order 1–16 restored from the original's two-column DOM (1Bkhari 3, 2MI 3, 3Trmedhee 2, 4Tabarani 1, 5Byhaqi 3, 6IbnHaban 1, 7IbnKatheer 2, 8IbnSaad 2, 9Dinoori 2, 10Muttaqi 2, 11Nameeri 2, 12Byoomi 9, 13Snaani 1, 14IbnAbielHadeed 3, 15Shami 2, 16Other 4; counts sum to the printed total 42). The sub-section's page list matches `tjek.md` exactly (Main64 + 1Bkhari…16Other, no discrepancies). Navigation labels `العودة لصفحة البداية` and `العودة لفهرس المواضيع` retained.

**`Fatima/15Wajedah/1Bkhari.html`:** Original printed count `عدد الروايات : ( 3 )` retained; 3 blocks — صحيح البخارى (as printed in block 1) `كتاب فرض الخمس`, `باب : أداء الخمس من الدين`, 4/42, hadith 2926; صحيح البخاري `كتاب المغازي`, `باب : غزوة خيبر`, 5/82 / 83, editorial-note, 3998; صحيح البخاري `كتاب الفرائض`, `باب : قول النبي (ص) لا نورث وماتركناه صدقة`, 8/3, 6346.

**`Fatima/15Wajedah/2MI.html`:** Original printed count `عدد الروايات : ( 3 )` retained; 3 blocks — صحيح مسلم `كتاب الجهاد والسير`, `باب : قول النبي (ص) لا نورث ما تركنا فهو صدقة`, 5/153 / 154, editorial-note, 1759; أحمد بن حنبل `مسند الإمام أحمد بن حنبل`, chapter `مسند العشرة المبشرين بالجنة - مسند الخلفاء الراشدين مسند أبي بكر الصديق (ر)`, 1/6 / 7, hadith 26; same chapter, 1/9 / 10, hadith 56.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, menu labels/counts/order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/15Wajedah/Main64.html` (3,963 bytes, 16 rows), `1Bkhari.html` (6,748 bytes, 3 blocks) and `2MI.html` (7,478 bytes, 3 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `3041d9a2fef6`, `c4f2a5bef5d5`, `29b65f679b2e`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **54/85 → 57/85**. Next unchecked pages in `tjek.md` order: `Fatima/15Wajedah/3Trmedhee.html`, `4Tabarani.html`, `5Byhaqi.html`.

## Fatima — 15Wajedah/3Trmedhee.html, 4Tabarani.html, 5Byhaqi.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/15Wajedah/3Trmedhee.htm` (HTTP 200, 5,839 bytes), `4Tabarani.htm` (HTTP 200, 5,534 bytes) and `5Byhaqi.htm` (HTTP 200, 9,535 bytes). Counts cross-checked against `Main64` rows 3–5 (2, 1, 3). HTML commit `ecb9f757d683780987ae51bc61bde6d331b94887` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/15Wajedah/3Trmedhee.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks — الترمذي `سنن الترمذي`, chapter `كتاب السير عن رسول الله (ص) - باب : ما جاء في تركة رسول الله (ص)`, 3/210, hadith 1609; الترمذي `علل الترمذي الكبير`, chapter `أبواب السير - ما جاء في تركة النبي (ص)`, 1/265, hadith 484. Title `توفيت الزهراء (ع)…` as printed on this page.

**`Fatima/15Wajedah/4Tabarani.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — الطبراني, `مسند الشاميين` (printed book title preserved), chapter `ما انتهى إلينا من مسند مرزوق بن أبي الهذيل شعيب ، عن الزهري ، عن عروة بن الزبير`, 4/198, hadith 3097. Title `توفت الزهراء (ع)…` as printed.

**`Fatima/15Wajedah/5Byhaqi.html`:** Original printed count `عدد الروايات : ( 3 )` retained; 3 blocks — البيهقي, `السنن الكبرى`, chapter `كتاب قسم الفيء والغنيمة باب : بيان مصرف أربعة أخماس الفيء بعد رسول الله (ص) وأنها تجعل حيث كان رسول الله (ص) يجعل فضول غلات تلك الأموال مما فيه صلاح الإسلام وأهله ، وأنها لم تكن موروثة عنه`; hadith 12732 (6/489), 12733 (6/490), 12734 (6/490). No editorial notes occur in these three originals.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/15Wajedah/3Trmedhee.html` (3,896 bytes, 2 blocks), `4Tabarani.html` (4,946 bytes, 1 block) and `5Byhaqi.html` (8,449 bytes, 3 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `4c73337f2137`, `cdcaa16687a3`, `ac593e2d8768`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **57/85 → 60/85**. Next unchecked pages in `tjek.md` order: `Fatima/15Wajedah/6IbnHaban.html`, `7IbnKatheer.html`, `8IbnSaad.html`.

## Fatima — 15Wajedah/6IbnHaban.html, 7IbnKatheer.html, 8IbnSaad.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/15Wajedah/6IbnHaban.htm` (HTTP 200, 5,570 bytes), `7IbnKatheer.htm` (HTTP 200, 8,594 bytes) and `8IbnSaad.htm` (HTTP 200, 5,015 bytes). Counts cross-checked against `Main64` rows 6–8 (1, 2, 2). HTML commit `06215e2d9112047b3f6022448b68310bc10c574f` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/15Wajedah/6IbnHaban.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — ابن حبان, `صحيح ابن حبان`, chapter `كتاب التاريخ - باب : مرض النبي (ص) ذكر خبر قد يوهم غير المتبحر في صناعة العلم أنه مضاد`, 14/573, hadith 6607.

**`Fatima/15Wajedah/7IbnKatheer.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both unnumbered with editorial-note — ابن كثير, `البداية والنهاية`, chapter `سنة احدى عشرة من الهجرة باب : بيان أن النبي (ص) لم يترك شيئا يورث عنه باب : بيان أنه عليه الصلاة والسلام ، قال لا نورث`, 8/185; ابن كثير, `السيرة النبوية`, chapter `باب : بيان أنه عليه السلام قال : لا نورث`, 4/567. The excerpt texts keep the printed `- ....` prefixes.

**`Fatima/15Wajedah/8IbnSaad.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks — ابن سعد, `الطبقات الكبرى`, chapter `تتمة : السيرة النبوية الشريفة القول في وفاة النبي (ص) - ذكر ميراث رسول الله (ص) وما ترك`, 2/240, unnumbered; ابن سعد, `الطبقات الكبرى`, chapter `ذكر ما بايع عليه رسول الله (ص) النساء ذكر بنات رسول الله (ص) - فاطمة بنت رسول الله (ص)`, 8/23, entry number 4097 (printed in the header, placed in `hadith-number` with the entry heading in chapter-info).

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment and header coverage: **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/15Wajedah/6IbnHaban.html` (5,102 bytes, 1 block), `7IbnKatheer.html` (6,160 bytes, 2 blocks) and `8IbnSaad.html` (3,423 bytes, 2 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `14b1bd48bdcc`, `1f5ec3f5af95`, `852acfe03d18`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **60/85 → 63/85**. Next unchecked pages in `tjek.md` order: `Fatima/15Wajedah/9Dinoori.html`, `10Muttaqi.html`, `11Nameeri.html`.

## Fatima — 15Wajedah/9Dinoori.html, 10Muttaqi.html, 11Nameeri.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/15Wajedah/9Dinoori.htm` (HTTP 200, 7,432 bytes), `10Muttaqi.htm` (HTTP 200, 5,273 bytes) and `11Nameeri.htm` (HTTP 200, 5,305 bytes). Counts cross-checked against `Main64` rows 9–11 (2, 2, 2). HTML commit `01c3652c05b0655b35af427209bb713a655464c9` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/15Wajedah/9Dinoori.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both unnumbered with editorial-note — ابن قتيبه الدينوري, `الإمامة والسياسة`, 1/31 with the edition marker `تحقيق الشيري` preserved in ref-info; same book, 1/20 with `تحقيق الزيني`. The two printed text variants preserved separately (including `فقال : أرأيتكما` vs `فقالت : أرأيتكما` and the original's `مني سخطه` in block 2). Title carries `إرثها` as printed, heading `ارثها`.

**`Fatima/15Wajedah/10Muttaqi.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks — المتقي الهندي, `كنز العمال في سنن الأقوال والأفعال`, 5/604, editorial-note, hadith 14069 (the original's `أبن بكر` preserved); 7/242, hadith 18769.

**`Fatima/15Wajedah/11Nameeri.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both unnumbered — ابن شبة النميري, `تاريخ المدينة`, chapter `ذكر فاطمة والعباس وعلي (ر) ، وطلب ميراثهم من تركة النبي (ص)`, 1/196 and 1/197; the texts keep the printed `- حدثنا` prefixes.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace rendering normalization. Production `https://kingoflinks.vercel.app/Fatima/15Wajedah/9Dinoori.html` (5,766 bytes, 2 blocks), `10Muttaqi.html` (3,095 bytes, 2 blocks) and `11Nameeri.html` (3,691 bytes, 2 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `10a31e97af0f`, `e991dbedfe7a`, `0968ee5570b1`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **63/85 → 66/85**. Next unchecked pages in `tjek.md` order: `Fatima/15Wajedah/12Byoomi.html`, `13Snaani.html`, `14IbnAbielHadeed.html`.

## Fatima — 15Wajedah/12Byoomi.html, 13Snaani.html, 14IbnAbielHadeed.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/15Wajedah/12Byoomi.htm` (HTTP 200, 12,068 bytes), `13Snaani.htm` (HTTP 200, 5,157 bytes) and `14IbnAbielHadeed.htm` (HTTP 200, 7,247 bytes). Counts cross-checked against `Main64` rows 12–14 (9, 1, 3). HTML commit `2566f8d62d7fdd211446741ef7544e0aedcc39e3` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/15Wajedah/12Byoomi.html`:** Original printed count `عدد الروايات : ( 9 )` retained; 9 blocks, all محمد بيومي, `السيدة فاطمة الزهراء (ع)`, unnumbered — 1/139 (no editorial-note); 1/145 with editorial-note; 1/146 with editorial-note, the section split at its `- ....` markers into 2 blocks; 1/(141 > 146) with editorial-note and `>` preserved, the section split into 5 blocks (أخرج مسلم… / عن عروة عائشة… / عن عائشة، أن فاطمة والعباس… / وروى البخاري أيضا… / فقالت: نشدتكما…). The original's spellings preserved (including `لا نوروث`, `سالت`, `أزيع`).

**`Fatima/15Wajedah/13Snaani.html`:** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — الصنعاني, `المصنف`, chapter `كتاب المغازي - خصومة علي والعباس (ع)`, ref-info preserved as printed `الجزء : ( 5 ) - رقم الحديث : ( 471 )`, hadith-number 9774 (from the text start `9774 - عبد الرزاق…`, the prefix removed from the text). Title carries `إرثها`, heading `ارثها`, as printed.

**`Fatima/15Wajedah/14IbnAbielHadeed.html`:** Original printed count `عدد الروايات : ( 3 )` retained; 3 blocks — ابن أبي الحديد, `شرح نهج البلاغة`: (6، 16)/(50، 217) with editorial-note (the section's two `- ....` parts kept in one block, because the printed count 3 matches the three `<hr>` sections — precedent: الزرندي الحنفي in `19Other`); 6/46 with editorial-note; 16/218 without editorial-note, the text keeping the printed `- قال أبو بكر…` prefix.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace rendering normalization (full body token coverage: 925 / 509 / 514 tokens). Production `https://kingoflinks.vercel.app/Fatima/15Wajedah/12Byoomi.html` (10,621 bytes, 9 blocks), `13Snaani.html` (4,530 bytes, 1 block) and `14IbnAbielHadeed.html` (4,973 bytes, 3 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `b9567254c50e`, `23cfadb33ba8`, `7404ca297aed`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **66/85 → 69/85**. Next unchecked pages in `tjek.md` order: `Fatima/15Wajedah/15Shami.html`, `16Other.html`, `Fatima/16LamTothen/Main65.html`.

## Fatima — 15Wajedah/15Shami.html, 16Other.html, 16LamTothen/Main65.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/15Wajedah/15Shami.htm` (HTTP 200, 7,233 bytes), `16Other.htm` (HTTP 200, 10,499 bytes) and `Fatima/16LamTothen/Main65.htm` (HTTP 200, 8,814 bytes). Counts cross-checked against `Main64` rows 15–16 (2, 4) and `Main123` row 16. HTML commit `8f1862c4cd72dd196ff2f25776855a6e22b17845` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`). This batch completes the `15Wajedah` sub-section (Main64 + 16/16 topic pages).

**`Fatima/15Wajedah/15Shami.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks — الصالحي الشامي, `سبل الهدى والرشاد في سيرة خير العباد`, chapter `جماع أبواب : غسله وتكفينه ، والصلاة عليه ، ودفنه ، وموضع قبره والاستسقاء به وفضل ما بينه وبين المنبر ، وفضل مسجده وحياته في قبره ، وعرض أعمال أمته عليه وحكم تركته زاده الله فضلا وشرفا لديه الباب الرابع عشر : في حكم تركته (ص)وما خلف` (the four printed chapter parts joined with spaces, precedent `10Yghdab/15Shami`), 12/369 and 12/371, both with editorial-note, unnumbered.

**`Fatima/15Wajedah/16Other.html`:** Original printed count `عدد الروايات : ( 4 )` retained; 4 blocks — الطحاوي `شرح مشكل الآثار`, chapter `باب : بيان مشكل ما روي عن رسول الله عليه السلام في أفضل بناته من هي منهن`, 1/137, hadith 143 (the `143 -` prefix moved to hadith-number); الطبري `تاريخ الطبري`, chapter `سنه احدى عشره حوادث السنة الحادية العشرة بعد وفاة رسول الله (ص) - حديث السقيفة` (the separator dash between book title and chapter part normalized away, precedent `13Harq/2AlTabari`), 3/208, editorial-note; الزيعلي (as printed) `نصب الراية في تخريج أحاديث الهداية`, chapter `كتاب الصلاة - فصل : في الدفن`, 2/306, editorial-note; البكري `عمر بن الخطاب`, 1/88, editorial-note. Title carries `إرثها`, heading `ارثها`, as printed.

**`Fatima/16LamTothen/Main65.html` (توفيت الزهراء (ع) ولم تؤذن للشيخين بالصلاة عليها):** Nested index verified as a menu page; printed total `عدد المصادر : ( 44 )` retained, 10 rows in logical order 1–10 restored from the original's two-column DOM (1BM 2, 2Byhaqi 4, 3IbnAbiAsim 3, 4IbnAbiShybah 3, 5IbnHebban 3, 6Tabarani 2, 7IbnSaad 8, 8Nameeri 2, 9Snaani 3, 10Other 14; counts sum to the printed total 44). The sub-section's page list matches `tjek.md` exactly (Main65 + 1BM…10Other = 11 pages, no discrepancies). Note: `Main123` row 16 uses the label `مانعة الشيخين بالصلاة عليها` while Main65's own title is `ولم تؤذن للشيخين بالصلاة عليها` — both preserved as printed on their own pages. Navigation labels `العودة لصفحة البداية` and `العودة لفهرس المواضيع` retained.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, menu labels/counts/order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace rendering normalization and the documented separator normalization. Production `https://kingoflinks.vercel.app/Fatima/15Wajedah/15Shami.html` (3,319 bytes, 2 blocks), `16Other.html` (7,203 bytes, 4 blocks) and `Fatima/16LamTothen/Main65.html` (2,780 bytes, 10 rows) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `6132f48b5a64`, `39fea8097651`, `f27eb2c333e2`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **69/85 → 72/85** and the `15Wajedah` sub-section is complete. Next unchecked pages in `tjek.md` order: `Fatima/16LamTothen/1BM.html`, `2Byhaqi.html`, `3IbnAbiAsim.html`.

## Fatima — 16LamTothen/1BM.html, 2Byhaqi.html, 3IbnAbiAsim.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/16LamTothen/1BM.htm` (HTTP 200, 8,163 bytes), `2Byhaqi.htm` (HTTP 200, 12,644 bytes) and `3IbnAbiAsim.htm` (HTTP 200, 6,910 bytes). Counts cross-checked against `Main65` rows 1–3 (2, 4, 3). HTML commit `9d9e517e607b66b9935636fa8039c098267b8ad5` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/16LamTothen/1BM.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks — صحيح البخاري `كتاب المغازي`, `باب : غزوة خيبر`, 5/(82 / 83), editorial-note, hadith 3998 (this page's longer text ends `...ولم يؤذن بها أبا بكر وصلى عليها ....`); صحيح مسلم `كتاب الجهاد والسير`, `باب : قول النبي (ص) لا نورث ما تركنا فهو صدقة`, 5/(153 / 154), editorial-note, 1759.

**`Fatima/16LamTothen/2Byhaqi.html`:** Original printed count `عدد الروايات : ( 4 )` retained; 4 blocks — البيهقي `معرفة السنن والآثار`, chapter `كتاب الجنائز - باب : وقت الصلاة على الجنائز`, 5/287, hadith 7565; `السنن الكبرى`, `كتاب الجنائز - جماع أبواب : من أولى بالصلاة على الميت باب : من قال الوالي أحق بالصلاة على الميت من الولي`, 4/46, 6897; `السنن الكبرى`, `كتاب الجنائز - جماع أبواب : وقت الصلاة على الجنائز باب : الصلاة على الجنائز ودفن الموتى أي ساعة شاء من ليل أو نهار`, 4/50, 6911; `السنن الكبرى`, `كتاب قسم الفيء والغنيمة باب : بيان مصرف أربعة أخماس الفيء بعد رسول الله (ص) وأنها تجعل حيث كان رسول الله (ص) يجعل فضول غلات تلك الأموال مما فيه صلاح الإسلام وأهله ، وأنها لم تكن موروثة عنه`, 6/489, 12732.

**`Fatima/16LamTothen/3IbnAbiAsim.html`:** Original printed count `عدد الروايات : ( 3 )` retained; 3 blocks — ابن أبي عاصم, `الآحاد والمثاني`, chapter `النساء فاطمة ابنة رسول الله (ص) ، أم الحسن والحسين زوجة علي بن أبي طالب رضوان الله عليهم`, all 5/355: hadith 2936, 2937, 2939.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment and header coverage: **PASS, zero unexplained mismatches** beyond whitespace rendering normalization and the documented separator-dash normalization between book title and chapter, which the originals print inconsistently (full body token coverage: 407 / 815 / 233 tokens excluding separators). Production `https://kingoflinks.vercel.app/Fatima/16LamTothen/1BM.html` (4,841 bytes, 2 blocks), `2Byhaqi.html` (7,642 bytes, 4 blocks) and `3IbnAbiAsim.html` (2,967 bytes, 3 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `c919e21ad8b7`, `7450003e3b64`, `af6115b0a2f4`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **72/85 → 75/85**. Next unchecked pages in `tjek.md` order: `Fatima/16LamTothen/4IbnAbiShybah.html`, `5IbnHebban.html`, `6Tabarani.html`.

## Fatima — 16LamTothen/4IbnAbiShybah.html, 5IbnHebban.html, 6Tabarani.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/16LamTothen/4IbnAbiShybah.htm` (HTTP 200, 6,005 bytes), `5IbnHebban.htm` (HTTP 200, 10,604 bytes) and `6Tabarani.htm` (HTTP 200, 6,815 bytes). Counts cross-checked against `Main65` rows 4–6 (3, 3, 2). HTML commit `734aaed7389275b81acefa78146d64a8308cd3c5` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/16LamTothen/4IbnAbiShybah.html`:** Original printed count `عدد الروايات : ( 3 )` retained; 3 blocks — ابن أبي شيبة, `الكتاب المصنف في الأحاديث والآثار`, chapter `كتاب الجنائز - ما جاء في الدفن بالليل`, 3/31, hadith 11826 (the original's `حسن بن محمد` without ال preserved) and 11827; chapter `كتاب التأريخ - باب : الكنى`, 7/25, 33938 (here `الحسن بن محمد`).

**`Fatima/16LamTothen/5IbnHebban.html`:** Original printed count `عدد الروايات : ( 3 )` retained; 3 blocks — ابن حبان, `الثقات`, chapter `أسماء الصحابة ونقصد منهم من روى عنه الأخبار - باب : الغين`, 3/(334 / 335), editorial-note, entry number 1092 (the diacritic in `أبِيها` preserved); `صحيح ابن حبان`, chapter `كتاب السير باب : الغنائم وقسمتها - ذكر السبب الذي من أجله كان يحبس المصطفى (ص) خمس خمسه وخمس الغنائم جميعا`, 11/152, 4823; `صحيح ابن حبان`, chapter `كتاب التاريخ باب : مرض النبي (ص) - ذكر خبر قد يوهم غير المتبحر في صناعة العلم أنه مضاد لخبر زر الذي ذكرناه`, 14/573, 6607.

**`Fatima/16LamTothen/6Tabarani.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks — الطبراني, `مسند الشاميين` (printed book title preserved), chapter `ما انتهى إلينا من مسند مرزوق بن أبي الهذيل شعيب ، عن الزهري ، عن عروة بن الزبير`, 4/198, editorial-note, 3097 (the text ends `وصلى عليها علي ....` as printed); `المعجم الكبير`, chapter `مسند النساء بنات رسول الله (ص) - ذكر سن فاطمة (ر) ووفاتها ومن أخبارها ومناقبها وكنيتها`, 22/398, 989.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace rendering normalization and the documented separator-dash normalization between book title and chapter and the number-prefix dash (full body token coverage: 137 / 1,131 / 304 tokens). Production `https://kingoflinks.vercel.app/Fatima/16LamTothen/4IbnAbiShybah.html` (2,451 bytes, 3 blocks), `5IbnHebban.html` (10,095 bytes, 3 blocks) and `6Tabarani.html` (3,535 bytes, 2 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `08a911ff5d9d`, `e2605eb74518`, `7b66f5f2da21`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **75/85 → 78/85**. Next unchecked pages in `tjek.md` order: `Fatima/16LamTothen/7IbnSaad.html`, `8Nameeri.html`, `9Snaani.html`.

## Fatima — 16LamTothen/7IbnSaad.html, 8Nameeri.html, 9Snaani.html — CLOSED (2026-12-08)

All three files were absent from the repository and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/16LamTothen/7IbnSaad.htm` (HTTP 200, 12,124 bytes), `8Nameeri.htm` (HTTP 200, 6,197 bytes) and `9Snaani.htm` (HTTP 200, 8,199 bytes). Counts cross-checked against `Main65` rows 7–9 (8, 2, 3). HTML commit `28eb416162c9f87ad873ec72b0a5d8dcb29f0121` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Fatima/16LamTothen/7IbnSaad.html`:** Original printed count `عدد الروايات : ( 8 )` retained; 8 blocks, all ابن سعد, `الطبقات الكبرى`, chapter `الطبقة السادسة فاطمة بنت رسول الله (ص) وأمها خديجة بنت خويلد ...` (the printed `...` preserved), unnumbered with `- أخبرنا` prefixes — 8/29 (blocks 1–6) and 8/30 (blocks 7–8); block 8 is the long text with `متى دفنتم فاطمة` and the grave description in زاوية دار عقيل. The original's diacritic `الزهرِي` in block 3 preserved.

**`Fatima/16LamTothen/8Nameeri.html`:** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both ابن شبة النميري, `تاريخ المدينة`, unnumbered — chapter `متوفى فاطمة بنت رسول الله (ص) رضي الله عنها`, 1/110; chapter `ذكر فاطمة والعباس وعلي (ر) ، وطلب ميراثهم من تركة النبي (ص)`, 1/196.

**`Fatima/16LamTothen/9Snaani.html`:** Original printed count `عدد الروايات : ( 3 )` retained; 3 blocks — الصنعاني, `المصنف`: `كتاب الجنائز - باب : الدفن بالليل`, 3/521, hadith 6554 (the original's `حسن بن محمد` without ال preserved); `كتاب الجنائز - باب الدفن بالليل` (without colon, as printed), 3/521, 6556; `كتاب المغازي - خصومة علي والعباس`, 5/471, 9774 (the long mīrāth text).

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace rendering normalization and the documented separator-dash normalization between book title and chapter (full body token coverage: 521 / 267 / 570 tokens). Production `https://kingoflinks.vercel.app/Fatima/16LamTothen/7IbnSaad.html` (6,305 bytes, 8 blocks), `8Nameeri.html` (3,079 bytes, 2 blocks) and `9Snaani.html` (5,670 bytes, 3 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `e33635f091f2`, `5aa6ec498f72`, `585839229ff1`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **78/85 → 81/85**. Next unchecked pages in `tjek.md` order: `Fatima/16LamTothen/10Other.html`, `Fatima/17Ykshef.html`, `Fatima/18Shiah.html`.

## Fatima — 16LamTothen/10Other.html, 17Ykshef.html, 18Shiah.html — CLOSED (2026-12-08)

`10Other.html` and `17Ykshef.html` were absent from the repository; `18Shiah.html` existed only as a corrupted legacy conversion (one `div` block plus loose paragraphs with lost text) and was reconstructed in full. All three were rebuilt from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/16LamTothen/10Other.htm` (HTTP 200, 34,732 bytes), `Fatima/17Ykshef.htm` (HTTP 200, 45,254 bytes) and `Fatima/18Shiah.htm` (HTTP 200, 42,250 bytes). Counts cross-checked against `Main65` row 10 (14) and `Main123` rows 17–18 (17, 24). HTML commit `33956877ada7c807dfdd311daa88ee49f9b72d7a` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`). This batch completes the `16LamTothen` sub-section (Main65 + 10/10 topic pages).

**`Fatima/16LamTothen/10Other.html`:** Original printed count `عدد الروايات : ( 14 )` retained; 14 blocks — ابن حجر العسقلاني `فتح الباري شرح صحيح البخاري` 7/378 editorial; الحاكم النيسابوري `المستدرك على الصحيحين` 3/162 hadith 4707; الهيثمي `مجمع الزوائد ومنبع الفوائد` 9/211 15226; ابن كثير `السيرة النبوية` 4/567 editorial; الطحاوي `شرح مشكل الآثار` 1/137 143; الأصبهاني `معرفة الصحابة` 6/3192 7338; ابن المنذر `الأوسط في السنن والإجماع والاختلاف` 5/460 3215; الأصبهاني `حلية الأولياء وطبقات الأصفياء` 2/42 unnumbered; المسعودي `التنبيه والاشراف` 1/250 editorial; أبو عوانة `مستخرج أبي عوانة` 4/251 editorial 6679; المروزي `مسند أبي بكر` 1/87 editorial 38; الزيعلى (as printed) `نصب الراية في تخريج أحاديث الهداية`, chapter `كتاب الصلاة - فصل في الدفن` (without colon, as printed), 2/306 editorial; الطبري `تاريخ الطبري` 3/208 editorial; ابن أبي الحديد `شرح نهج البلاغة` (6، 16)/(46، 218) editorial, the section's two `- ....` parts kept in one block because the printed count 14 matches the fourteen `<hr>` sections.

**`Fatima/17Ykshef.html` (إعتراف أبو بكر بكشف دار الزهراء (ع)):** Original printed count `عدد الروايات : ( 17 )` retained; 17 blocks — ابن تيمية `منهاج السنة النبوية في نقض كلام الشيعة القدرية` 8/291 editorial; ابن حجر العسقلاني `لسان الميزان` 4/189 editorial; الذهبي `سير أعلام النبلاء` 28/17 editorial; الذهبي `ميزان الاعتدال في نقد الرجال` 3/109 editorial, entry 5763; الهيثمي `مجمع الزوائد ومنبع الفوائد` 5/202 9030; الطبراني `المعجم الكبير` (printed title) 1/62 43; الطبري `تاريخ الطبري` 3/430 editorial; ابن زنجويه `الأموال` 1/301 467; العقيلي `الضعفاء الكبير` 3/419 editorial, entry 1461 (printed in the header and repeated at the text start, kept once in `hadith-number`); القاسم بن سلام `كتاب الأموال` 1/174 editorial 353; ابن عبد ربه `العقد الفريد` 5/(20 / 21) editorial; المتقي الهندي `كنز العمال في سنن الأقوال والأفعال` 5/(631 / 362) editorial 14113 (the reversed page pair preserved as printed); المسعودي `مروج الذهب ومعادن الجوهر` 1/290 editorial; ابن عساكر `تاريخ دمشق` 30/418 editorial, entry 3398; اليعقوبي `تاريخ اليعقوبي` 2/137 editorial; ابن أبي الحديد `شرح نهج البلاغة` 6/51 editorial (two `- ....` parts in one block) and 20/24 editorial.

**`Fatima/18Shiah.html` (روايات هجوم الدار والحرق والضرب والاسقاط عند الشيعة):** Original printed count `عدد الروايات : ( 24 )` retained; 24 blocks — الكليني `الكافي` 1/459; الشيخ الصدوق `الأمالي` 174/178 and 197/208; المجلسي `بحار الأنوار` 22/477, 28/309, 43/233, 95/354, 98/44; المفيد `الاختصاص` 185; الكفعمي `المصباح` 552; الطبرسي `الاحتجاج` 1/414; الطبري ( الشيعي ) `دلائل الإمامة` 103, 134, 400; جعفر بن قولويه `كامل الزيارات` 541/830 and 547/840; السيد ابن طاووس `اقبال الأعمال` 3/166; الخصيبي `الهداية الكبرى` 179, 407, 418 (the Quran citation `{ وَإِذَا الْمَوْءُودَةُ سُئِلَتْ @ بِأَيِّ ذَنبٍ قُتِلَتْ ( التكوير : 8 / 9 ) }` preserved in the 418 block); سليم بن قيس `في كتابه` 223, 224, 427; الفضل بن شاذان القمي `الفضائل` 141. Where the original ref prints `رقم الحديث`, the value is also placed in `hadith-number` with the ref preserved unchanged (precedent `Fatima/1Bedhah.html` block 39).

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace/bidi rendering normalization and the documented separator-dash normalization between header parts (text token coverage: 1,338 / 2,580 / 2,889 tokens). Production `https://kingoflinks.vercel.app/Fatima/16LamTothen/10Other.html` (17,781 bytes, 14 blocks), `Fatima/17Ykshef.html` (29,773 bytes, 17 blocks) and `Fatima/18Shiah.html` (30,377 bytes, 24 blocks) returned HTTP 200 byte-identical to the committed files after a short deploy lag (SHA-256 prefixes `065c7dbe8053`, `78351292cf19`, `2be2c21f344c`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **81/85 → 84/85** and the `16LamTothen` sub-section is complete. Next unchecked pages in `tjek.md` order: `Fatima/19Qtal.html`, `RAG/1Ftawi.html`, `RAG/2Ardh.html`.

## Fatima 19Qtal.html, RAG 1Ftawi.html, 2Ardh.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Fatima/19Qtal.htm` (HTTP 200, 53,711 bytes), `RAG/1Ftawi.htm` (HTTP 200, 72,003 bytes), `RAG/2Ardh.htm` (HTTP 200, 21,227 bytes) and the RAG index `RAG/Main25.htm` (HTTP 200, 9,600 bytes). Counts cross-checked against `Main123` row 19 (15) and `Main25` rows 1–2 (56, 2). The RAG section's page list matches `tjek.md` exactly (Main25 + 1Ftawi…10Brdzbah = 11 pages; the Main25 printed total `( 1 1 1 )` = 111 equals the row-count sum 56+2+6+2+2+2+2+26+5+8, no discrepancies). HTML commit `3e902db7fbd9bc020b292e09ee83e10165ec96bd` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`). This batch completes the Fatima section (85/85).

**`Fatima/19Qtal.html` (هل دافع الامام علي (ع) عن الزهراء (ع) ؟!):** Original printed count `عدد الروايات : ( 15 )` retained; 15 blocks + 1 page-intro (`دفاع علي (ع) عن سليلة النبوة :` before block 1) — سليم بن قيس `كتاب سليم بن قيس` 150/151 with `تحقيق محمد باقر الأنصاري` in ref-info (scholar name extracted from the book title); الطبرسي `الاحتجاج` 1/127; المجلسي `بحار الأنوار` 28/268 and 29/127; الحويزي `تفسير نور الثقلين` 4/188; التبريزي الأنصاري `اللمعة البيضاء` p. 796 (three `- ....` parts kept in one block, because the printed count 15 matches the 15 `<hr>` sections) and p. 861 (two parts in one block); الشيخ جعفر النقدي `الأنوار العلوية` p. 312 (two parts in one block); السيد علي عاشور `النص على أمير المؤمنين (ع)` (00)/251 with `00` preserved; الشيخ علي الكوراني `جواهر التاريخ` 1/105; الشيخ أبو الحسن المرندي `مجمع النورين` p. 97; الميرزا حسين النوري الطبرسي `نفس الرحمن في فضائل سلمان` p. 482; الشيخ عباس القمي `بيت الأحزان` p. 109; عبدالزهرا مهدي `الهجوم علي بيت فاطمة (ع)` p. 230; السيد جعفر مرتضى `مأساة الزهراء (ع)` 2/154. All 15 with editorial-note, unnumbered.

**`RAG/1Ftawi.html` (فتاوي جنسية غريبة):** Original printed count `عدد الروايات : ( 5 6 )` retained with its spaced-numeral quirk; 53 blocks + 1 page-intro (`التناقض بين قول الله وقول أبا حنيفة وقال بعض الناس : يقصد بها ( أباحنيفة ) وفقا لشراح البخاري`) — صحيح البخاري `كتاب الحيل` 6968/6970 (9/25) and 6971 (9/26), each with the hadith plus its `وقال بعض الناس` commentary in the same excerpt (53 blocks + 3 commentaries = the printed 56; the blocks follow the excerpt structure and the printed count is retained); ابن حزم `المحلى بالآثار` 12/185 (2 blocks), 12/196 (7), 12/200 (2), 12/404 (1+12), 12/417 (1); السرخسي `المبسوط` 9/58, 9/75, 9/85; الصنعاني `المصنف` 13593, 13594 (7/391); النووي `المجموع شرح المهذب - تكملة محمد نجيب المطيعي` 20/25 (3); الجزيري `الفقه على المذاهب الأربعة` 4/63, 5/58, 5/81, 5/87, 5/88, 5/92; ابن قدامه `المغني` 8/80 (2), 9/80 (2); الحصفكي `الدر المختار...` 1/182 (2); ابن قيم الجوزية `بدائع الفوائد` 4/(96 / 97) (2); الطحاوي `شرح معاني الآثار` 4883, 4885 (3/149); الكاساني `بدائع الصنائع...` 7/35. Editorial notes on all except the Bukhari and الصنعاني blocks.

**`RAG/2Ardh.html` (هل الأرض كروية وتدور حول الشمس ؟!):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks — الشيخ عبدالعزيز بن باز, chapter `فتوى : في تحريم القول بدوران الكرة الأرضية` (the fatwa heading split into scholar-name + chapter-info, all tokens preserved once; the text keeps the printed `- بسم الله...` prefix and all Quran quotations `{...}`/`@` with sura/verse refs); ابن عثيمين, chapter `فتوى : بأن الشمس هي التي تدور على الأرض` (the السؤال/الجواب structure preserved in the text). No book/ref lines occur in the originals.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full per-segment token coverage: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the documented separator-dash normalization between header parts, the repeated header/editorial tokens in split segments counted once as in the originals, the bottom navigation repeated in the 19Qtal/1Ftawi originals, and the 1Ftawi printed-count quirk `( 5 6 )`. Production `https://kingoflinks.vercel.app/Fatima/19Qtal.html` (48,804 bytes, 15 blocks + 1 intro), `RAG/1Ftawi.html` (51,933 bytes, 53 blocks + 1 intro) and `RAG/2Ardh.html` (14,340 bytes, 2 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `3d6d859995e8`, `8053a1ec7163`, `ec1bb28a9ca8`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Fatima advances **84/85 → 85/85 (section complete)** and RAG advances **0/11 → 2/11**. Next unchecked pages in `tjek.md` order: `RAG/3Aysha.html`, `RAG/4Gharaeb.html`, `RAG/5Ibrahim.html`.

## RAG — 3Aysha.html, 4Gharaeb.html, 5Ibrahim.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/RAG/3Aysha.htm` (HTTP 200, 14,145 bytes), `4Gharaeb.htm` (HTTP 200, 7,471 bytes) and `5Ibrahim.htm` (HTTP 200, 5,756 bytes). Counts cross-checked against `Main25` rows 3–5 (6, 2, 2). HTML commit `610020f38d121a742a450574e3a62819f23f54f8` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`RAG/3Aysha.html` (عائشة تزين جاريتها وتصطاد بها شباب قريش):** Original printed count `عدد الروايات : ( 6 )` retained; 6 blocks + 1 page-intro placed before the count as in the original (`قبل كل شيئ : نعتقد نحن الشيعة بأن هذه الروايات ساقطة وموضوعة بحق السيدة عائشة زوج النبي (ص)`) — ابن أبي شيبة `الكتاب المصنف في الأحاديث والآثار`, `كتاب النكاح - ما قالوا في الجارية تشوف ويطاف بها`, 4/49, hadith 17664; same book, `كتاب البيوع والأقضية - في تزيين السلعة`, 4/484, 22351; الحربي `غريب الحديث`, `غريب ما روى الموالي عن النبي (ص) - الحديث الثالث - باب : شف`, 2/812, unnumbered (`- حدثنا` preserved); ابن الأثير `النهاية في غريب الحديث والأثر`, `حرف : الشين - باب : الشين مع الواو - شوف`, 2/509, editorial-note; ابن منظور `لسان العرب`, `ف - فصل : الشين المعجمة`, 9/185, editorial-note; الزبيدي `تاج العروس من جواهر القاموس`, `ش و ف`, 23/534, editorial-note (the closing `....` preserved).

**`RAG/4Gharaeb.html` (جبريل يشق صدر النبي ويخرج قلبه):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks — صحيح البخاري `كتاب التوحيد`, chapter `باب قوله : { وَكَلَّمَ اللَّهُ مُوسَىٰ تَكْلِيمًا ( النساء : 164 ) }` (the Quran heading in chapter-info), 9/149, editorial-note, 7517; صحيح مسلم `كتاب الإيمان`, `الإسراء برسول الله (ص) إلى السماوات`, 1/147, editorial-note, 162. The page's own title without `(ص)` preserved (the Main25 label carries `(ص)`).

**`RAG/5Ibrahim.html` (الختان بالقدوم):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks — صحيح البخاري `كتاب الاستئذان`, `باب : الختان بعد الكبر ونتف الإبط`, 8/66, 6298; صحيح مسلم `كتاب الفضائل`, `باب : من فضائل إبراهيم الخليل (ص)`, 4/1839, 2370. No editorial notes.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization and the separator dashes at the scholar|book and book|chapter field boundaries (chapter-internal dashes preserved; token coverage 433 / 321 / 152). Production `https://kingoflinks.vercel.app/RAG/3Aysha.html` (5,442 bytes, 6 blocks + 1 intro), `4Gharaeb.html` (4,116 bytes, 2 blocks) and `5Ibrahim.html` (2,312 bytes, 2 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `b74198d95b74`, `01883da45bf4`, `21f0f7810a66`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; RAG advances **2/11 → 5/11**. Next unchecked pages in `tjek.md` order: `RAG/6Moosa.html`, `RAG/7Waleed.html`, `RAG/8Zbeeba.html`.

## RAG — 6Moosa.html, 7Waleed.html, 8Zbeeba.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/RAG/6Moosa.htm` (HTTP 200, 6,936 bytes), `7Waleed.htm` (HTTP 200, 9,459 bytes) and `8Zbeeba.htm` (HTTP 200, 47,702 bytes). Counts cross-checked against `Main25` rows 6–8 (2, 2, 26). HTML commit `3eb42e727b805731869fc6ae7cbfdf944abcf0fa` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`RAG/6Moosa.html` (موسى (ع) يغتسل عريانا):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks — صحيح البخاري `كتاب الغسل`, `باب : من اغتسل عريانا وحده في الخلوة ومن تستر فالتستر أفضل`, 1/64, hadith 278 (the Bukhari text's `(ص)` preserved as printed); صحيح مسلم `كتاب الحيض`, `باب : جواز الاغتسال عريانا في الخلوة`, 1/267, 75.

**`RAG/7Waleed.html` (هل الوليد بن عقبة قتل يوم بدر ؟!):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks + the الخلاصة section preserved as a closing page-intro after the blocks — صحيح البخاري `كتاب الوضوء`, `باب : إذا ألقي على ظهر المصلي قذر أو جيفة لم تفسد عليه صلاته`, 1/57, 240; صحيح مسلم `كتاب الجهاد والسير`, `باب : ما لقي النبي (ص) من أذى المشركين والمنافقين`, 3/1418, 1794 (including `الوليد بن عقبة غلط في هذا الحديث`).

**`RAG/8Zbeeba.html` (قصة الزبيبة):** Original printed count `عدد الروايات : ( 26 )` retained; 26 blocks + 8 page-intros (معاني الزب في اللغة العربية; الروايات السنية; الروايات الشيعية + the explanatory line about كتاب النوادر; منقول من كتاب النوادر للراوندي ×4 before the last four blocks, exactly as repeated in the original) — ابن عساكر `تاريخ دمشق` entry 1886 (16/106, editorial); الفراهيدي `كتاب العين` 7/(352 / 353) editorial (footnote numbers ( 14 )–( 17 ) preserved in the text); الجوهري `الصحاح` 1/141 editorial (`فصل ك الزاي` as printed); ابن منظور `لسان العرب` 1/445 editorial; الزبيدي `تاج العروس` 3/4 editorial; ابن تيمية `محموعة فتاوي ابن تيمية` (spelling as printed) 21/522 editorial; الهيثمي `مجمع الزوائد` 15108 (9/186); الطبراني `المعجم الكبير` (printed title) 2658 (3/51) and 12615 (12/85); البيهقي `السنن الكبرى` 651 (1/215); ابن أبي الدنيا `النفقة على العيال` 210 (1/375) and 211 (1/376); الزيعلي `نصب الراية` 1/412 editorial; ابن حجر `الإصابة` entry 1217 (1/611, editorial); ابن حجر `التلخيص الحبير` 169 (1/352, editorial, the number printed after the editorial marker placed in hadith-number); النووي `المجموع شرح المهذب` 2/42 editorial; المحب الطبري `ذخائر العقبى` (01)/127 editorial (`01` preserved; scholar resolved per the AUDIT rule, the original prints الطبري); ابن عدي `الكامل` entry 1589 (7/175, editorial); الصالحي الشامي `سبل الهدى والرشاد` 7/117 and 11/72, both editorial; ابن عساكر `ترجمة الامام الحسن (ع)` p. 106 editorial (the many `- ورواه...` parts kept in one block, because the printed count 26 matches the 26 `<hr>` segments); قطب الدين الراوندي `كتاب النوادر` p. 193; الميرزا النوري `مستدرك الوسائل` 1/236; العلامة المجلسي `بحار الأنوار` 75 (43/317) and 20 (77/224); الشيخ البحراني `العوالم` 5 (p. 43).

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the bottom navigation in the 8Zbeeba original, and the المحب الطبري resolution (token coverage 257 / 538 / 1,829). Production `https://kingoflinks.vercel.app/RAG/6Moosa.html` (3,370 bytes, 2 blocks), `7Waleed.html` (5,830 bytes, 2 blocks + 1 intro) and `8Zbeeba.html` (24,792 bytes, 26 blocks + 8 intros) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `968745206341`, `b2df8a7e4463`, `06dd75dfa1b5`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; RAG advances **5/11 → 8/11**. Next unchecked pages in `tjek.md` order: `RAG/9Haml.html`, `RAG/10Brdzbah.html`, `RAG/Main25.html`.

## RAG — 9Haml.html, 10Brdzbah.html, Main25.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/RAG/9Haml.htm` (HTTP 200, 16,488 bytes), `10Brdzbah.htm` (HTTP 200, 16,031 bytes) and `Main25.htm` (HTTP 200, 9,600 bytes). Counts cross-checked against `Main25` rows 9–10 (5, 8). HTML commit `5b1461c559c0c2f9e9cf11dc389caa1ef5b7174c` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`RAG/9Haml.html` (من عجائب الحمل والولادة):** Original printed count `عدد الروايات : ( 5 )` retained; 5 blocks (1+3+1) — ابن كثير `تفسير ابن كثير`, `تفسير سورة الرعد : 8 تفسير قوله تعالى : { اللَّهُ يَعْلَمُ مَا تَحْمِلُ كُلُّ أُنْثَىٰ وَمَا تَغِيضُ الْأَرْحَامُ وَمَا تَزْدَادُ }`, 3/436, editorial-note (the two `- ....` parts kept in one block, because the printed count 5 matches 1+3+1; splitting would give 6); الطبري `تفسير الطبري`, `تفسير سورة الرعد : 8 القول في تأويل قوله تعالى : { ... }`, 16/363, editorial-note, hadith 20187, 20191, 20199 (split by printed number); القرطبي `تفسير القرطبي`, `الجامع لأحكام القرآن - سورة الرعد : 8 قوله تعالى الله : { ... }` (`الله` preserved as printed), 9/251, editorial-note.

**`RAG/10Brdzbah.html` (البخاري فارسي مجوسي الأصل):** Original printed count `عدد الروايات : ( 8 )` retained; 8 blocks, all editorial-note — ابن حجر العسقلاني `فتح الباري شرح صحيح البخاري` 1/477 (chapter truncated as printed); ابن حجر العسقلاني `تغليق التعليق على صحيح البخاري` 5/384; الذهبي `سير أعلام النبلاء` 12/(391 / 392); الذهبي `تاريخ الإسلام ووفيات المشاهير والأعلام` 19/242, entry 401; العباد `الإمام البخاري وكتابه الجامع الصحيح` 1/31; ابن عدي `الكامل في ضعفاء الرجال` 1/227; الخطيب البغدادي `تاريخ بغداد` 2/6, entry 424; الحموي `معجم البلدان` 1/355.

**`RAG/Main25.html` (روايات عجيبة وغريبة):** Menu page, printed total `عدد المصادر : ( 1 1 1 )` retained with its spacing quirk (the digits sit in separate spans in the original; precedent 1Ftawi's `( 5 6 )`); 10 rows in logical order 1–10 restored from the original's two-column DOM (1Ftawi 56, 2Ardh 2, 3Aysha 6, 4Gharaeb 2, 5Ibrahim 2, 6Moosa 2, 7Waleed 2 — label `هل الوليد ابن عقية قتل يوم بدر ؟!` with `؟!` as in the cell, 8Zbeeba 26, 9Haml 5, 10Brdzbah 8; sum 111 = printed total, and every badge count matches its topic page's printed count).

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization and the separator dashes at field boundaries (token coverage 1,072 / 568; Main25 10/10 rows + total). Production `https://kingoflinks.vercel.app/RAG/9Haml.html` (12,255 bytes, 5 blocks), `10Brdzbah.html` (8,482 bytes, 8 blocks) and `Main25.html` (2,775 bytes, 10 rows) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `65ab2c0c8ca7`, `e5d09ab1f55e`, `705a9d212361`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; RAG advances **8/11 → 11/11 (section complete)**. Next unchecked pages in `tjek.md` order: `Aqydatona/1Wodooa.html`, `Aqydatona/2Adhaan.html`, `Aqydatona/3Slat.html`.

## Aqydatona — 1Wodooa.html, 2Adhaan.html, 3Slat.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/1Wodooa.htm` (HTTP 200, 48,900 bytes), `2Adhaan.htm` (HTTP 200, 37,659 bytes) and `3Slat.htm` (HTTP 200, 30,041 bytes). Counts cross-checked against `Main43` rows 1–3 (21, 9, 5); the section page list was verified against the Main43 index tree (183 pages, printed total 1,379). The dead nav link `13.htm` (404 on the original, present on 1Wodooa and 2Adhaan) points to `Main43.html` in the reconstruction, per precedent. HTML commit `9b8b3dd33b015ffa1d1371a758083f0f8175e367` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Aqydatona/1Wodooa.html` (وضوء النبي (ص)):** Original printed count `عدد الروايات : ( 21 )` retained; 21 blocks (the legacy file was missing block 182, now restored) — صحيح البخاري `كتاب اللباس` 7/37, hadith 5462; أحمد بن حنبل `مسند الامام أحمد بن حنبل` 417 (1/58), 489 (1/68), 739 (1/96), 919 (1/114); ابن ماجه `سنن ابن ماجه` 458/460 (1/156); السيوطي `الدر المنثور في التفسير بالمأثور` 3/(28 / 29) editorial; القرطبي `تفسير القرطبي` 6/56 editorial; ابن كثير `تفسير ابن كثير` 3/52 editorial; الشوكاني `تفسير فتح القدير` 1/358 editorial (all four with `- ....` parts kept in one block, because the printed count 21 matches the 21 `<hr>` segments); ابن أبي شيبة `الكتاب المصنف في الأحاديث والآثار` 56 (1/16), 180/182/183 (1/25), 184 (1/26); الصنعاني `المصنف` 56 (1/19); الطبراني `المعجم الكبير` (printed title) 3413 (3/280); الطبري `جامع البيان عن تأويل آي القرآن` 8/195 ×2 unnumbered (`- ذكر...`/`- حدثنا...` preserved); النووي `المجموع شرح المهذب` 1/418 editorial.

**`Aqydatona/2Adhaan.html` (حي على خير العمل):** Original printed count `عدد الروايات : ( 9 )` retained; 10 blocks — the first `<hr>` segment holds two numbered narrations (1 and 3), split by printed number with header/ref repeated, so the block count is 10 against the printed 9 (precedent 12Erthoha: printed count retained, blocks follow the structure) — ابن أبي شيبة `الكتاب المصنف في الأحاديث والآثار` 1 and 3 (1/244); البيهقي `السنن الكبرى` 1919/1920/1921 (1/424); الصنعاني `المصنف` 1797 (1/464); ابن حزم `المحلى بالآثار` 2/194 editorial; ابن حزم `الإحكام في أصول الأحكام` 4/212 editorial; الزيعلي `نصب الراية في تخريج أحاديث الهداية` 1/291 editorial; المتقي الهندي `كنز العمال في سنن الأقوال والأفعال` 23174 (8/342).

**`Aqydatona/3Slat.html` (صفة صلاة النبي وأهل البيت (ع)):** Original printed count `عدد الروايات : ( 5 )` retained; 5 blocks — الشيخ الكليني `الكافي` 3/(311 / 312), hadith 8; السيد الهادي النجفي `موسوعة أحاديث أهل البيت (ع)` 9/(22 / 23), 10752 (the second printed number `16 -` preserved in the text); المحقق البحراني `الحدائق النظرة` 8/(2 / 3) unnumbered (the chapter heading `الباب الثاني...` preserved in the continuous book excerpt); الشيخ الطوسي `تهذيب الأحكام` 2/(81 / 82), 301 (`* 69 -` preserved in the text); السيد البروجردي `جامع احاديث الشيعة` 5/(13 / 14), 2255 (`( 2 ) يب 157 ... كا 85` preserved in the text). Page markers `‹ صفحة N ›` and printed footnotes `‹ هامش ص N ›` preserved in the texts.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including a sharpened ordered-sequence check: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the outer title parentheses, number extraction after a page marker on 3Slat, and the bottom navigation in the 1Wodooa/3Slat originals (token coverage 1,914 / 677 / 2,360). Production `https://kingoflinks.vercel.app/Aqydatona/1Wodooa.html` (23,092 bytes, 21 blocks), `2Adhaan.html` (9,354 bytes, 10 blocks) and `3Slat.html` (23,175 bytes, 5 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `350abcf2cf98`, `34cfb4b5fc49`, `5034c2c388bd`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **0/183 → 3/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/4Sjood/1Amamah.html`, `Aqydatona/4Sjood/2Itqa.html`, `Aqydatona/4Sjood/3Jbha.html`.

## Aqydatona 4Sjood — 1Amamah.html, 2Itqa.html, 3Jbha.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/4Sjood/1Amamah.htm` (HTTP 200, 18,454 bytes), `2Itqa.htm` (HTTP 200, 19,643 bytes) and `3Jbha.htm` (HTTP 200, 15,903 bytes). The sub-index `Main23.htm` (HTTP 200, 8,354 bytes) was verified: exactly the 10 topic pages tjek.md lists (1Amamah, 2Itqa, 3Jbha, 4Joelat, 5Khumra, 6Shkwna, 7Tbreed, 8Tswiah, 9Ttreeb, 10Bdaa), row counts 10+10+7+9+8+5+6+6+4+1 summing to the printed total 66 — none missing, none extra. HTML commit `f0c78b7fb34735f7a40a676caa55bc10f93f1040` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Aqydatona/4Sjood/1Amamah.html` (هل يجوز السجود على العمامة ؟!):** Original printed count `عدد الروايات : ( 10 )` retained; 10 blocks — البخاري `التاريخ الكبير`, `المحمدون - محمد بن عبادة`, 1/175, entry 531 (printed in the header and repeated at the text start, placed once in hadith-number per precedent); ابن حزم `المحلى بالآثار` 2/297 editorial (the four `- ....` parts kept in one block, because the printed count 10 matches the 10 `<hr>` segments); النووي `المجموع شرح المهذب` 3/424 with `- الحاشية : 3` in ref-info, editorial; ابن سعد `الطبقات الكبرى` 1/352 unnumbered; البيهقي `السنن الكبرى` 2660 (2/152); الصنعاني `المصنف` 1570 (1/401, `عبد الله بن عمر نافع` preserved as printed); ابن أبي شيبة 2755 (1/240); ابن المنذر `الأوسط في السنن والإجماع والاختلاف` 1460 and 1462 (3/179); المناوي `فيض القدير شرح الجامع الصغير` 6719 (5/142).

**`Aqydatona/4Sjood/2Itqa.html` (اتقاء ضرر الأرض في الصلاة — the page's own title preserved; the Main23 label `اتقاء الطين أثناء الصلاة` differs):** Original printed count `عدد الروايات : ( 10 )` retained; 10 blocks — أحمد بن حنبل 2381 (1/265); ابن حجر العسقلاني `المطالب العالية بزوائد المسانيد الثمانية` 507 (4/149); النووي `المجموع شرح المهذب` 3/401 with `- الحاشية : 6`, editorial; الشوكاني `نيل الأوطار شرح منتقى الأخبار` 2/302 with `- الحاشية : 1`, editorial, hadith 755 (the number printed after the editorial marker placed in hadith-number, including the following `- الحديث أخرج...` commentary in the same block); أبو يعلى الموصلي 2470 (4/355); البيهقي 2675 (2/155); ابن خزيمة `صحيح ابن خزيمة` 676 (1/336, chapter `باب ( ك ) اباحة...` as printed); ابن شبة النميري `تاريخ المدينة` 1/67 unnumbered; ابن قانع `معجم الصحابة` 1/129 unnumbered (the chapter's `...` preserved); الشاشي `المسند` 1195 (3/128).

**`Aqydatona/4Sjood/3Jbha.html` (الماء والطين على جبهة النبي (ص) بعد الصلاة — the page's own title preserved; the Main23 label `آثار الماء والطين على وجه النبي (ص)` differs):** Original printed count `عدد الروايات : ( 7 )` retained; 7 blocks — صحيح البخاري, chapter `أبواب : صلاة الجماعة والإمامة باب : هل يصلي الامام بمن حضر...`, 638 (1/163); صحيح مسلم `كتاب الصيام` 1168 (3/173); أحمد بن حنبل 10650 (3/7); أبو داود السجستاني 1382 (1/312); مالك بن أنس `موطأ مالك` 701 (1/319); النسائي 1095 (2/209); البيهقي `السنن الكبرى` 2/149 editorial, hadith 2651.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including the ordered-sequence check: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the outer title parentheses, and the bottom navigation in the originals (token coverage 744 / 765 / 760; Main23 re-verified PASS). Production `https://kingoflinks.vercel.app/Aqydatona/4Sjood/1Amamah.html` (10,088 bytes, 10 blocks), `2Itqa.html` (9,966 bytes, 10 blocks) and `3Jbha.html` (9,434 bytes, 7 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `a990ca611ba6`, `3c89917d336f`, `d585e813d6df`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **3/183 → 6/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/4Sjood/4Joelat.html`, `Aqydatona/4Sjood/5Khumra.html`, `Aqydatona/4Sjood/6Shkwna.html`.

## Aqydatona 4Sjood — 4Joelat.html, 5Khumra.html, 6Shkwna.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions (5Khumra had a broken scholar/book split) and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/4Sjood/4Joelat.htm` (HTTP 200, 16,151 bytes), `5Khumra.htm` (HTTP 200, 17,013 bytes) and `6Shkwna.htm` (HTTP 200, 11,310 bytes). Counts cross-checked against `Main23` rows 4–6 (9, 8, 5); the Main23 labels match the pages' own titles. No images/PDF links on the originals. HTML commit `ace2b3421c36d30bdacf7e9aeb655e8b577d7fc5` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Aqydatona/4Sjood/4Joelat.html` (جعلت لي الأرض مسجدا وطهورا):** Original printed count `عدد الروايات : ( 9 )` retained; 9 blocks — صحيح البخاري `كتاب الصلاة`, `أبواب : استقبال القبلة باب : قول النبي (ص) : جعلت لي الأرض مسجدا وطهورا`, 1/86, hadith 427; الصنعاني `المصنف`, `كتاب الصلاة - باب : الصلاة على الخمرة ، والبسط`, 1553/1554 (1/397) and 4559 (2/582); الطبراني `المعجم الكبير` (printed title at volume 9 — the printed title wins), `باب : العين - باب` (truncated as printed), 9263/9264 (9/255); ابن أبي شيبة `الكتاب المصنف في الأحاديث والآثار`, `كتاب الصلوات - كتاب صلاة التطوع والإمامة وأبواب متفرقة من كان يحمل في السفينة شيئا يسجد عليه`, 6603/6604/6605 (2/72).

**`Aqydatona/4Sjood/5Khumra.html` (السجود على الخمرة والحصير):** Original printed count `عدد الروايات : ( 8 )` retained; 8 blocks + 1 page-intro after the count, as in the original (`يقول مسلم : والخُمرة هي السجادة الصغيرة مقدار ما يسجد عليها.` — the diacritic preserved) — صحيح البخاري `كتاب الصلاة - باب : الصلاة على الخمرة` 374 (1/101); صحيح مسلم `كتاب الحيض` 298 (1/169); أحمد بن حنبل `مسند الامام أحمد بن حنبل` 2934 (1/320); الترمذي `سنن الترمذي` 134 (1/90); الدارمي `سنن الدارمي` 1373 (1/319); ابن ماجه `سنن ابن ماجه` 632 (1/208); أبو داود السجستاني `سنن أبي داود` 261 (1/66, chapter `باب : في الحائض تناول في المسجد` as printed); النسائي `سنن النسائي` 738 (2/59).

**`Aqydatona/4Sjood/6Shkwna.html` (شكاية المسلمين للنبي (ص) من شدة الحر):** Original printed count `عدد الروايات : ( 5 )` retained; 5 blocks — صحيح البخاري `كتاب مواقيت الصلاة - باب : الابراد بالظهر في شدة الحر` 510 (1/135); ابن حجر العسقلاني `فتح الباري شرح صحيح البخاري` 2/13 editorial, unnumbered (`- قوله : ( فأبردوا ) : ....` preserved); صحيح مسلم `كتاب المساجد ومواضع الصلاة` 619 (2/109); أحمد بن حنبل `مسند الامام أحمد بن حنبل` 20547 (5/108); البيهقي `السنن الكبرى` 2065 (1/644). The original has no bottom navigation (unlike the other two).

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including the ordered-sequence check: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the outer title parentheses, and the bottom navigation in the 4Joelat/5Khumra originals (token coverage 571 / 627 / 462). Production `https://kingoflinks.vercel.app/Aqydatona/4Sjood/4Joelat.html` (7,203 bytes, 9 blocks), `5Khumra.html` (7,177 bytes, 8 blocks + 1 intro) and `6Shkwna.html` (5,243 bytes, 5 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `e90bba1f970c`, `daacedf5eb0a`, `9aa32e90a17c`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **6/183 → 9/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/4Sjood/7Tbreed.html`, `Aqydatona/4Sjood/8Tswiah.html`, `Aqydatona/4Sjood/9Ttreeb.html`.

## Aqydatona 4Sjood — 7Tbreed.html, 8Tswiah.html, 9Ttreeb.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/4Sjood/7Tbreed.htm` (HTTP 200, 11,825 bytes), `8Tswiah.htm` (HTTP 200, 11,785 bytes) and `9Ttreeb.htm` (HTTP 200, 9,460 bytes). Counts cross-checked against `Main23` rows 7–9 (6, 6, 4); Main23 re-verified PASS (10 pages, total 66). No images/PDF links/bottom navigation on the originals. HTML commit `3866e28ce218895a9d904ed2a44e1806467ac55d` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Aqydatona/4Sjood/7Tbreed.html` (تبريد الحصى للسجود عليه):** Original printed count `عدد الروايات : ( 6 )` retained; 6 blocks — أحمد بن حنبل `مسند الامام أحمد بن حنبل`, `باقي مسند المكثرين - مسند جابر ابن عبد الله (ر)`, 14098 (3/327); أبو داود السجستاني `سنن أبي داود`, `كتاب الصلاة - باب : في وقت صلاة الظهر`, 399 (1/100); النسائي `سنن النسائي`, `كتاب التطبيق - باب : تبريد الحصى للسجود عليه`, 1081 (2/204); الحاكم النيسابوري `المستدرك على الصحيحين`, `كتاب الصلاة - أول كتاب الصلاة - وقت صلاة العشاء`, 727 (1/195); البيهقي `السنن الكبرى`, `كتاب الصلاة ذكر : جماع أبواب الأذان والاقامة - باب : ما روي في التعجيل بها في شدة الحر`, 2067 (1/644); ابن أبي شيبة `الكتاب المصنف في الأحاديث والآثار`, `كتاب الصلوات - من كان يصلي الظهر إذا زالت الشمس ولا يبرد بها`, 3275 (1/286).

**`Aqydatona/4Sjood/8Tswiah.html` (مسح وتسوية الرمل والحصى — the page's own title preserved; the Main23 label adds `للصلاة`):** Original printed count `عدد الروايات : ( 6 )` retained; 6 blocks — صحيح البخاري, chapter `أبواب : صلاة الجماعة والإمامة باب : هل يصلي الامام بمن حضر وهل يخطب يوم الجمعة في المطر` (no book-title, precedent 3Jbha), 638 (1/163); أحمد بن حنبل `مسند الامام أحمد بن حنبل`, `باقي مسند المكثرين - مسند جابر ابن عبد الله الأنصاري (ر)`, 13792 (3/300); الترمذي `سنن الترمذي`, `كتاب الصلاة صفة الصلاة - باب : ما جاء في كراهية مسح الحصى في الصلاة`, 380 (1/235); أبو دادو السجستاني (spelling as printed) `سنن أبي داود`, `كتاب الصلاة - باب : في حصى المسجد`, 458 (1/113); مالك بن أنس `موطأ مالك`, `كتاب قصر الصلاة في السفر - باب : مسح الحصباء في الصلاة`, 373 (1/157); النسائي `سنن النسائي`, `كتاب التطبيق - باب : موضع البصر في التشهد`, 1160 (2/237).

**`Aqydatona/4Sjood/9Ttreeb.html` (ترب وجهك):** Original printed count `عدد الروايات : ( 4 )` retained; 4 blocks — أحمد بن حنبل `مسند الامام أحمد بن حنبل`, `باقي مسند الأنصار - حديث أم سلمة زوج النبي (ص)`, 26032 (6/301) and 26204 (6/323); الترمذي `سنن الترمذي`, `كتاب الصلاة باب : ما جاء في كراهية النفخ في الصلاة`, 1/236, editorial-note, 381 (the closing `....` preserved); الحاكم النيسابوري `المستدرك على الصحيحين`, `كتاب الإمامة وصلاة الجماعة - وضع اليدين ونصب القدمين في الصلاة`, 1039 (1/271).

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including the ordered-sequence check: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, and the outer title parentheses (token coverage 566 / 539 / 382). Production `https://kingoflinks.vercel.app/Aqydatona/4Sjood/7Tbreed.html` (6,116 bytes, 6 blocks), `8Tswiah.html` (5,929 bytes, 6 blocks) and `9Ttreeb.html` (4,257 bytes, 4 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `f34e1e6ceb9a`, `94667e91608f`, `a5d265a3bec3`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **9/183 → 12/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/4Sjood/10Bdaa.html`, `Aqydatona/4Sjood/Main23.html`, `Aqydatona/5Basmalah.html`.

## Aqydatona 4Sjood — 10Bdaa.html, Main23.html, 5Basmalah.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/4Sjood/10Bdaa.htm` (HTTP 200, 6,193 bytes), `Aqydatona/4Sjood/Main23.htm` (HTTP 200, 8,354 bytes) and `Aqydatona/5Basmalah.htm` (HTTP 200, 71,377 bytes). Section index `Main43.htm` (HTTP 200, 13,534 bytes) cross-checked: 5Basmalah count 17, printed total 1,379. HTML commit `2c4b94b32e746697059dec4e7a09ea369c376bcf` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Aqydatona/4Sjood/10Bdaa.html` (هل السجود على السجادة بدعة ؟!):** Original printed count `عدد الروايات : ( 1 )` retained; 1 block — ابن تيمية, `الفقه`, chapter `الصلاة - باب : شروط الصلاة مسألة الصلاة على سجادة في المسجد`, ref `الجزء : ( 22 ) - رقم الصفحة : ( 163 / 164 ) - الحاشية : 1`, unnumbered fatwa text with `- وسئل ، عمن يبسط سجادة فى الجامع...` and the internal `- وقد روى :` section preserved.

**`Aqydatona/4Sjood/Main23.html` (السجود على التربة):** Menu page, printed total `عدد المصادر : ( 66 )`; 10 rows in logical order 1–10 restored from the original's two-column DOM (1Amamah 10, 2Itqa `1 0` — the separated digits preserved as printed, 3Jbha 7, 4Joelat 9, 5Khumra 8, 6Shkwna 5, 7Tbreed 6, 8Tswiah 6, 9Ttreeb 4, 10Bdaa 1; sum 66 = printed total). The index labels preserved exactly as printed, including where they differ from the pages' own titles (2Itqa, 3Jbha, 8Tswiah). Nav: `العودة لصفحة البداية`→`../../index-2.html` + `العودة لقائمة المواضيع`→`../Main43.html`.

**`Aqydatona/5Basmalah.html` (البسملة):** Original printed count `عدد الروايات : ( 17 )` retained; 17 blocks from 12 `<hr>` segments — الحاكم النيسابوري `المستدرك على الصحيحين` 778 (1/208, chapter `ومن كتاب الإمامة وصلاة الجماعة كان إذا دخل في الصلاة ، يقول اللهم إني أعوذ بك من الشيطان الرجيم وهمزه ونفخه ونفثه`), 883 (1/232), 884/886/887 (1/233); السيوطي `الاتقان في علوم القرآن` 1/(266 > 268) editorial (the 12 internal citations kept in one block as one continuous excerpt); الشوكاني `نيل الأوطار شرح منتقى الأخبار` 2/232 `- الحاشية : 1` editorial, split into 2 excerpts; 2/232 `- الحاشية : 2` editorial, split into 2; 2/(233 > 239) `- الحاشية : 3` editorial, split into 3 (the proofs before 688 as one continuous commentary block, hadith 688, the following الدارقطني excerpt on أم سلمة); next chapter 2/(241 > 243) `- الحاشية : 1` editorial, hadith 691 and 692; الدارقطني `سنن الدارقطني` 1182 (2/80); ابن عبد البر `الانصاف` 1/284 unnumbered (`- ما ذكره الشافعي` preserved). Quran quotations `{ بِسْمِ اللهِ الرَّحْمَنِ الرَّحِيمِ }`, `@` markers and sura/verse refs preserved.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including the ordered-sequence check: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the outer title parentheses, the bottom navigation in the 5Basmalah original, repeated header/editorial tokens in split segments counted once as in the originals, and the white spacer dots `..` under 5Basmalah's title (a presentation artifact, `color:#FFFFFF`) (token coverage 258 / 3,111; Main23 10/10 rows + total). Production `https://kingoflinks.vercel.app/Aqydatona/4Sjood/10Bdaa.html` (3,004 bytes, 1 block), `Main23.html` (2,855 bytes, 10 rows) and `https://kingoflinks.vercel.app/Aqydatona/5Basmalah.html` (32,747 bytes, 17 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `950a8f2f4bda`, `bebe7bd75e66`, `89a11b05fcfc`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **12/183 → 15/183**; the 4Sjood sub-folder is complete **11/11**. Next unchecked pages in `tjek.md` order: `Aqydatona/6Qnoot.html`, `Aqydatona/7Jamei.html`, `Aqydatona/8ZQ/1MI.html`.

## Aqydatona — 6Qnoot.html, 7Jamei.html, 8ZQ/1MI.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/6Qnoot.htm` (HTTP 200, 21,083 bytes), `7Jamei.htm` (HTTP 200, 26,323 bytes) and `Aqydatona/8ZQ/1MI.htm` (HTTP 200, 5,762 bytes). Counts cross-checked against `Main43` (6Qnoot 10, 7Jamei 14; section total 1,379) and the 8ZQ sub-index `Main18.htm` (HTTP 200, 19,293 bytes), verified: exactly the 25 topic pages tjek.md lists, row counts 2+4+2+2+11+2+2+2+4+16+15+5+2+2+16+13+10+11+3+2+2+4+21+12+2 summing to the printed total 167 — none missing, none extra. HTML commit `992ef4ccbdd73333c70a9f0754a8f8941aac0d60` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Aqydatona/6Qnoot.html` (هل كان النبي (ص) يقنت في الصلاة ؟):** Original printed count `عدد الروايات : ( 10 )` retained; 10 blocks — الهيثمي `مجمع الزوائد ومنبع الفوائد`, `كتاب الصلاة - باب : القنوت`, 2829 and 2830 (2/138), 2836 (2/139); ابن حزم `المحلى بالآثار`, `الأعمال المستحبة في الصلاة وليست فرضا مسألة : والقنوت فعل حسن بعد الرفع من الركوع في آخر ركعة من كل صلاة فرض`, 3/54, editorial-note, 459; الدارقطني `سنن الدارقطني`, `كتاب الوتر - باب : صفة القنوت وبيان موضعه`, 1687 (2/367); الطبري `تهذيب الآثار وتفصيل الثابت عن رسول الله من الأخبار`, `ذكر من قال ذلك أو فعله - مسند عبد الله بن عباس ذكر من قال ذلك أو فعله من السلف`, 614 (1/359); البيهقي `السنن الكبرى`, `كتاب الصلاة جماع أبواب : صفة الصلاة - باب : القنوت في الصلوات عند نزول نازلة`, 3092 (2/283); الطبراني `المعجم الأوسط`, `باب : الياء - من اسمه يعقوب`, 9450 (9/173); السيوطي `الدر المنثور في التفسير بالمأثور`, `سورة البقرة : 238`, 1/(733 / 734), editorial-note, unnumbered; الصالحي الشامي `سبل الهدى والرشاد في سيرة خير العباد`, `جماع أبواب : سيرته (ص) في الطهارة للصلاة - جماع أبواب : سيرته (ص) في صلاة الفرائض الباب العاشر : في صفة صلاة رسول الله (ص) الثامن عشر : في قنوته - وفيه ثلاثة أنواع - الثالث : في قنوته (ص) في الصلوات المكتوبة`, 8/141, editorial-note, unnumbered.

**`Aqydatona/7Jamei.html` (الجمع بين الصلاتين):** Original printed count `عدد الروايات : ( 14 )` retained; 14 blocks — صحيح البخاري `كتاب مواقيت الصلاة`, `باب : وقت العصر`, 524 (1/138); صحيح البخاري `كتاب مواقيت الصلاة`, `باب : وقت المغرب`, 537 (1/140); صحيح مسلم `كتاب صلاة المسافرين وقصرها`, `باب : الجمع بين الصلاتين في الحضر`, ten separate blocks: 705 (2/151) ×3, 706 (2/(151 / 152)), 706 (2/152), 705 (2/152) ×4, 705 (2/153) — the number 705 repeated 8× as separate sources exactly as in the original, and block 10's text `أن رسول الله (ص) بالمدينة سبعا وثمانيا الظهر والعصر والمغرب والعشاء` preserved without `صلى` as printed; أحمد بن حنبل `مسند الامام أحمد بن حنبل`, `ومن مسند بني هاشم - بداية مسند عبد الله بن العباس (ر)`, 1954 (1/223); مالك بن أنس `موطأ مالك`, `كتاب قصر الصلاة في السفر - الجمع بين الصلاتين في الحضر والسفر`, 332 (1/145). No editorial notes.

**`Aqydatona/8ZQ/1MI.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks — صحيح مسلم `كتاب الجنائز`, `باب : استاذان النبي (ص) ربه عز وجل في زيارة قبر أمه`, 976 (3/65); ابن ماجه `سنن ابن ماجه`, `كتاب الجنائز - باب : ما جاء في زيارة قبور المشركين`, 1572 (1/501). The nav label `العودة لفهرس الرواة` (→ `Main18.html`) preserved as printed, distinct from the topic pages' `العودة لفهرس المواضيع`.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including the ordered-sequence check: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the outer title parentheses, and the bottom navigation in the originals (token coverage 923 / 1,245 / 187; Main18 re-verified PASS, 25/25 rows + total 167). Production `https://kingoflinks.vercel.app/Aqydatona/6Qnoot.html` (10,209 bytes, 10 blocks), `7Jamei.html` (13,190 bytes, 14 blocks) and `8ZQ/1MI.html` (2,417 bytes, 2 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `502a18db692c`, `249a6a864573`, `a895df0808d5`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **15/183 → 18/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/8ZQ/2IbnHnbal.html`, `Aqydatona/8ZQ/3AbiDawood.html`, `Aqydatona/8ZQ/4Darqtni.html`.

## Aqydatona 8ZQ — 2IbnHnbal.html, 3AbiDawood.html, 4Darqtni.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` (browser User-Agent; the server answers 412 without one) and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/8ZQ/2IbnHnbal.htm` (HTTP 200, 8,225 bytes), `3AbiDawood.htm` (HTTP 200, 5,343 bytes) and `4Darqtni.htm` (HTTP 200, 5,719 bytes). Counts cross-checked against `Main18` rows 2–4 (4, 2, 2); Main18 re-verified PASS (25 pages, total 167). No PDF links or images on the originals. HTML commit `a3e2f4f4b6f880592aa2df818a1e9154895b9cd7` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Aqydatona/8ZQ/2IbnHnbal.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 4 )` retained; 4 blocks, all أحمد بن حنبل `مسند الامام أحمد بن حنبل` — `باقي مسند المكثرين - مسند أبي هريرة (ر)`, 9395 (2/441) and 10434 (2/527); `مسند أبي سعيد الخدري (ر)`, 10936 (3/38); `باقي مسند الأنصار - حديث أبي أيوب الأنصاري (ر)`, 23074 (5/422). Printed quirks preserved: `فبكى وبكى` (block 1), `الا` without hamza and `رد الله عز وجل علي روحي` (block 2), `فاقبل` and `ولم آت الحجر` (block 4). The headers of blocks 1/2/4 carry no dash between book and chapter in the original while block 3 does; the field split was verified on token order in both cases.

**`Aqydatona/8ZQ/3AbiDawood.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both أبو داود السجستاني `سنن أبي داود` — `كتاب المناسك - باب : زيارة القبور`, 2041 (1/453); `كتاب الجنائز - باب : في زيارة القبور`, 3234 (2/87). Printed quirks preserved: the full name `أبو صخر حميد بن زياد` in the text and the closing `حتى أرد عليه` without `السلام` (block 1); `استأذنت ربي تعالى على أن أستغفر لها`, `فاستأذنت أن أزور قبرها` and `تذكر بالموت` (block 2).

**`Aqydatona/8ZQ/4Darqtni.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both الدارقطني `سنن الدارقطني`, `كتاب الحج - باب : المواقيت` — 2693 (3/333) and 2695 (3/334). Printed quirks preserved: `قال رسول الله (ص) من حج` without a colon after `(ص)` (block 1); the numbering jumps 2693 → 2695 (2694 does not occur in the original and was not invented); block 2 begins `ثنا`.

No editorial notes, analysis notes or page-intros on any of the three pages; segment count = block count = printed count on all three (4/2/2), no splits or merges. The nav label `العودة لفهرس الرواة` (→ `Main18.html`) preserved as printed.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including the ordered-sequence check and exact field asserts for scholar/book/chapter/ref/number/text: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, and the outer title parentheses (these originals have no bottom navigation) (token coverage 350 / 167 / 138; Main18 re-verified PASS, 25/25 rows + total 167). Production `https://kingoflinks.vercel.app/Aqydatona/8ZQ/2IbnHnbal.html` (4,131 bytes, 4 blocks), `3AbiDawood.html` (2,277 bytes, 2 blocks) and `4Darqtni.html` (2,035 bytes, 2 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `d087bc37da83`, `50ec980ebae4`, `c9b5e1e5b212`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **18/183 → 21/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/8ZQ/5Hakim.html`, `Aqydatona/8ZQ/6Hythami.html`, `Aqydatona/8ZQ/7IbnHajar.html`.

## Aqydatona 8ZQ — 5Hakim.html, 6Hythami.html, 7IbnHajar.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` (browser User-Agent; the server answers 412 without one) and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/8ZQ/5Hakim.htm` (HTTP 200, 24,082 bytes), `6Hythami.htm` (HTTP 200, 6,406 bytes) and `7IbnHajar.htm` (HTTP 200, 5,399 bytes). Counts cross-checked against `Main18` rows 5–7 (11, 2, 2); Main18 re-verified PASS (25 pages, total 167). No PDF links or images on the originals (5Hakim also has bottom navigation). HTML commit `6674894680ee2109cfa41de73a736da750864c94` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Aqydatona/8ZQ/5Hakim.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 11 )` retained; 11 blocks, all الحاكم النيسابوري `المستدرك على الصحيحين` — `كتاب الجنائز - الرخصة في زيارة القبور`, 1425 (1/374) and 1426 (1/375); `كتاب الجنائز - زيارة النبي (ص) قبر أمه`, 1429 (1/375), 1430 (1/(375 / 376)), 1431 (1/376), 1432 (1/376) and 1434 (1/376); `كتاب الجنائز - الحزين في ظل الله`, 1435 (1/377); `كتاب الجنائز - كانت فاطمة (ر) تزور قبر عمها`, 1436 (1/377); `كتاب المغازي والسرايا - شهادة عمرو بن قيس ودخوله الجنة ولم يصل صلاة`, 4375 (3/28); `كتاب الفتن والملاحم - ذكر فتنة يهرم فيها الكبير ويربو فيها الصغير`, 8618 (4/515). Printed quirks preserved: the numbers 1427, 1428 and 1433 do not occur in the original (jumps 1426→1429, 1432→1434) and were not invented; the number 1436 is printed as `1436-` without a space and placed in hadith-number; spellings such as `الكتابيين` and `املاء` retained.

**`Aqydatona/8ZQ/6Hythami.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both الهيثمي `مجمع الزوائد ومنبع الفوائد` — `كتاب الحج - باب : وضع الوجه على قبر سيدنا رسول الله (ص)`, 5845 (4/2); `كتاب الخلافة - باب : ولاية المناصب غير أهلها`, 9252 (5/245), editorial-note. The two blocks tell the same narration (مروان at the grave) with variants, both preserved without merging: block 1 `عن أبي داود بن أبي صالح` / `ولم أر الحجر` / `مايصنع`, block 2 `عن داود بن أبي صالح` / `ولم آت الحجر` / `ما يصنع`; block 2's text ends `.... ا` with the visible trailing `ا` preserved as printed.

**`Aqydatona/8ZQ/7IbnHajar.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both ابن حجر العسقلاني `المطالب العالية بزوائد المسانيد الثمانية`, `كتاب الحج` — 1322 (7/155), text beginning `وقال أبو داود الطيالسي`; 1323 (7/158), text beginning `وقال أبي يعلى` as printed. The book title's rendering split (`- ا` + `لمطالب…` in separate spans) joined to `المطالب` via the `separator=''` join under the documented rule.

No analysis notes or page-intros on any of the three pages; editorial-note only on 6Hythami block 2. Segment count = block count = printed count on all three (11/2/2), no splits or merges. The nav label `العودة لفهرس الرواة` (→ `Main18.html`) preserved as printed.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including exact normalized character comparison of texts, the ordered-sequence check, and exact field asserts for scholar/book/chapter/ref/number/editorial: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries (including `1436-`), the outer title parentheses, the bottom navigation in the 5Hakim original, and two white spacer dots (`color:#FFFFFF`, 5Hakim block 4 and 6Hythami block 2 before the editorial note) omitted as presentation artifacts per the 5Basmalah precedent (token coverage 1,359 / 220 / 143; Main18 re-verified PASS, 25/25 rows + total 167). Production `https://kingoflinks.vercel.app/Aqydatona/8ZQ/5Hakim.html` (13,831 bytes, 11 blocks), `6Hythami.html` (2,824 bytes, 2 blocks) and `7IbnHajar.html` (2,142 bytes, 2 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `974edc70f217`, `9f1890bf0dde`, `d0e24d705255`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **21/183 → 24/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/8ZQ/8Isbahani.html`, `Aqydatona/8ZQ/9AlMuttaqi.html`, `Aqydatona/8ZQ/10Byhaqi.html`.

## Aqydatona 8ZQ — 8Isbahani.html, 9AlMuttaqi.html, 10Byhaqi.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` (browser User-Agent; the server answers 412 without one) and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/8ZQ/8Isbahani.htm` (HTTP 200, 6,048 bytes), `9AlMuttaqi.htm` (HTTP 200, 6,993 bytes) and `10Byhaqi.htm` (HTTP 200, 29,477 bytes). Counts cross-checked against `Main18` rows 8–10 (2, 4, 16); Main18 re-verified PASS (25 pages, total 167). No PDF links, images or white spacer dots (`#FFFFFF`) on the originals (10Byhaqi also has bottom navigation). HTML commit `caef14ed6caf362036963ad43b6a5d8f86d32af6` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Aqydatona/8ZQ/8Isbahani.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both unnumbered, الأصبهاني `تاريخ أصبهان = أخبار أصبهان` (the `=` in the book title preserved as printed) — `باب : الميم - محمد بن أحمد بن سليمان أبو العباس الهروي`, 2/190, text beginning `- حدثنا`; `باب : الاياء - يعقوب بن اسحاق بن ابراهيم بن محمد بن جميل`, 2/332, text beginning `- أخبرني`. Printed quirks preserved: the dash prefixes in the texts; block 2's isnad `يعقوب إسحاق بن ابراهيم بن جميل` without `بن` after يعقوب; `الاياء` as printed.

**`Aqydatona/8ZQ/9AlMuttaqi.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 4 )` retained; 4 blocks from 3 `<hr>` segments, all المتقي الهندي `كنز العمال في سنن الأقوال والأفعال` with no chapter-info (the original has no chapter heading) — 12368 (5/135); 35516 (12/443), editorial-note, the text's opening `مسند زيد بن الخطاب :` preserved in hadith-text; 42582 (15/651); 42583 (15/651). Segment 3 holds the two numbered narrations `42582 - من حج فزار قبري بعد وفاتي كان كمن زارني في حياتي.` and `42583 - من زار قبري وجبت له شفاعتي.` in one segment; per the grouped-entry precedent (2Adhaan, 9Zwaj, 13Muttaqi) it is split into two blocks with header/ref repeated, so the block count 4 equals the printed count. The legacy file had only 3 blocks and had placed texts in chapter-info; both fixed.

**`Aqydatona/8ZQ/10Byhaqi.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 16 )` retained; 16 blocks, all البيهقي across five books — `حياة الآنبياء في قبورهم`, chapter `ما من أحد يسلم علي إلا رد الله إلي روحي حتى أرد عليه السلام وإنما أراد ...`, 15 (1/96); `دلائل النبوة ومعرفة أحوال صاحب الشريعة`, chapter `جماع أبواب : غزوة أحد - باب : ذكر التاريخ لوقعة أحد - باب قول الله عز وجل : ( وَلاَ تَحْسَبَنَّ الَّذِينَ قُتِلُواْ فِي سَبِيلِ اللهِ أَمْوَاتًا بَلْ أَحْيَاء عِندَ رَبِّهِمْ يُرْزَقُونَ ) ( آل عمران : 169 )`, unnumbered (3/309), text beginning `- أخبرنا`; `السنن الصغير`, chapter `كتاب المناسك باب : اتيان المدينة وزيارة قبر النبي (ص) والصلاة في مسجده ومسجد قباء وزيارة قبور الشهداء`, 1769 (2/210) and 1771 (2/211); `شعب الإيمان`, chapter `تعظيم النبي (ص) وإجلاله وتوقيره (ص)`, 1479 (3/139), and chapter `فضل : الحج والعمرة`, 3857 (6/48), 3859 (6/50), 3860 (6/50) and 3861 (6/50); `السنن الكبرى`, chapter `كتاب الجنائز جماع أبواب : البكاء على الميت - باب : زيارة القبور`, 7193 and 7194 (4/128), chapter `كتاب الجنائز جماع أبواب : البكاء على الميت - باب : ما ورد في دخولهن في عموم قوله فزوروها`, 7208 (4/131) (text ending `... كان أبرأ لدينهن وبالله التوفيق.`), chapter `كتاب الحج جماع ابواب : الهدي - باب : زيارة قبر النبي (ص)`, 10270 (5/402), chapter `جماع ابواب الهدي كتاب الحج - باب : زيارة قبر النبي (ص)`, 10271 (5/402), and chapter `كتاب الحج جماع ابواب : الهدي - باب : زيارة قبر النبي (ص)`, 10272 (5/403) and 10274 (5/403), editorial-note, text ending `....`. Printed quirks preserved: the spelling `الآنبياء` in block 1's book title; block 2's Quran quotation in parenthesis form `( ... ) ( آل عمران : 169 )` with full diacritics as printed (not `{}` form); `ابواب` without hamza in blocks 13–16 and block 14's reversed chapter order, each form kept on its own block; the number 10273 does not occur in the original (jump 10272→10274) and was not invented.

No analysis notes or page-intros on any of the three pages; editorial-note only on 9AlMuttaqi block 2 and 10Byhaqi block 16. Apart from the 9AlMuttaqi split, segment count = block count on all pages, no other splits or merges. The nav label `العودة لفهرس الرواة` (→ `Main18.html`) preserved as printed.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including exact normalized character comparison of texts, the ordered-sequence check, and exact field asserts for scholar/book/chapter/ref/number/editorial: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the outer title parentheses, the bottom navigation in the 10Byhaqi original, and the repeated header/ref in the 9AlMuttaqi split counted once as in the original (token coverage 209 / 176 / 1,962; Main18 re-verified PASS, 25/25 rows + total 167). Production `https://kingoflinks.vercel.app/Aqydatona/8ZQ/8Isbahani.html` (2,490 bytes, 2 blocks), `9AlMuttaqi.html` (2,982 bytes, 4 blocks) and `10Byhaqi.html` (19,091 bytes, 16 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `7d4c2406c709`, `18b64633486f`, `6bb7f8e7de0b`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **24/183 → 27/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/8ZQ/11Syooti.html`, `Aqydatona/8ZQ/12Tabarani.html`, `Aqydatona/8ZQ/13IbnQdama.html`.

## Aqydatona 8ZQ — 11Syooti.html, 12Tabarani.html, 13IbnQdama.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` (browser User-Agent; the server answers 412 without one) and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/8ZQ/11Syooti.htm` (HTTP 200, 11,904 bytes), `12Tabarani.htm` (HTTP 200, 8,922 bytes) and `13IbnQdama.htm` (HTTP 200, 12,429 bytes). Counts cross-checked against `Main18` rows 11–13 (15, 5, 2); Main18 re-verified PASS (25 pages, total 167). No PDF links, images, bottom navigation or white spacer dots (`#FFFFFF`) on the originals. HTML commit `bf6c2a29b92fb6025c87440a45fae988e50b857d` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Aqydatona/8ZQ/11Syooti.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 15 )` retained; 15 blocks from a single bibliographic segment (the original has no `<hr>` at all), all السيوطي `الدر المنثور في التفسير بالمأثور`, chapter `تفسير سورة البقرة : 203 تفسير قوله تعالى : {فَمَن تَعَجَّلَ فِي يَوْمَيْنِ فَلاَ إِثْمَ عَلَيْهِ وَمَن تَأَخَّرَ فَلا إِثْمَ عَلَيْهِ }`, ref 1/(471 / 474), all editorial-note, all unnumbered. The excerpt's 15 narrations, each introduced by the marker `- .... وأخرج…`, are split into 15 blocks with header/ref/editorial-note repeated and the `- ....` marker preserved in each text, per the Fadak precedent (Fatima/11Fadak, الدر المنثور 2), so the block count 15 equals the printed count: سعيد بن منصور et al. from ابن عمر (`من حج فزار قبري بعد وفاتي`); الحكيم الترمذي et al. from ابن عمر (`من زار قبري وجبت له شفاعتي`); الطبراني from ابن عمر (`من جاءني زائرا لم تنزعه حاجة`); الطيالسي والبيهقي from عمر (`من زار قبري كنت له شفيعا أو شهيدا`); البيهقي from حاطب (`من زارني بعد موتي فكأنما زارني في حياتي`); ابن أبي الدنيا والبيهقي from أنس (`من زارني بالمدينة محتسبا`); البيهقي from أبو هريرة (`ما من عبد يسلم علي عند قبري`); البيهقي from أبو هريرة (`ما من مسلم يسلم علي الا رد الله علي روحي`); البيهقي from ابن عمر (`كان يأتي القبر فيسلم`); البيهقي from محمد بن المنكدر (`رأيت جابرا وهو يبكي عند قبر رسول الله (ص)`); ابن أبي الدنيا والبيهقي from منيب بن عبد الله (`رأيت أنس بن مالك أتى قبر النبي (ص)`); ابن أبي الدنيا والبيهقي from سليمان بن سحيم (`رأيت النبي (ص) في النوم`, with `اتفقه سلامهم` as printed); البيهقي from حاتم بن مروان (`كان عمر ابن عبد العزيز يوجه بالبريد`); ابن أبي الدنيا والبيهقي from أبو فديك (verse `{إِنَّ اللهَ وَمَلائِكَتَهُ يُصَلُّونَ عَلَى النَّبِيِّ… ( الأحزاب : 56 ) }`); البيهقي from أبو حرب الهلالي (verse `{وَلَوْ أَنَّهُمْ إِذ ظَّلَمُواْ… ( النساء : 64 ) }` and the poem `يا خير من دفنت في الترب أعظمه` with its `*` separators). The legacy file had only 1 block with merged chapter/text and a missing editorial-note; both fixed. Quran braces in the chapter (space before `}`) and texts preserved with full diacritics as printed.

**`Aqydatona/8ZQ/12Tabarani.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 5 )` retained; 5 blocks, all الطبراني with printed book titles preserved — `المعجم الأوسط`, `باب : الألف - من اسمه أحمد`, 287 (1/94) (`الليث بن بنت الليث بن أبي سليم` as printed); `المعجم الأوسط`, `باب : الباء - من اسمه بكر`, 3092 (3/262); `المعجم الأوسط`, `باب : الجيم - من اسمه جعفر`, 3376 (3/351); `المعجم الأوسط`, `باب : العين - من اسمه عبدان`, 4546 (5/16) (`لا تعمله حاجة` as printed); `المعجم الكبير`, `باب : العين - مجاهد ، عن ابن عمر`, 13497 (12/406) (volume 12 — the printed title wins). No editorial notes.

**`Aqydatona/8ZQ/13IbnQdama.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both ابن قدامه (spelling as printed), both editorial-note — `المغني`, chapter `كتاب الحج - باب : الفدية وجزاء الصيد مسألة : ما لزم من الدماء لا يجزئ فيه إلا الجذع من الضأن والثني من غيره فصل : زيارة قبر النبي (ص)`, 2748 (3/297), text beginning `فصل : ويستحب زيارة قبر النبي (ص)…` (its two `- ....` parts kept in one block, because the printed count 2 matches the 2 segments); `الشرح الكبير على متن المقنع`, chapter `كتاب المناسك وليس على أهل سقاية الحاج ولا الرعاة مبيت بمنى فإن غربت الشمس وهم بمنى لزم الرعاة المبيت دون أهل السقاية`, unnumbered (3/494), text beginning `- مسألة : فإذا فرغ من الحج…`. Printed variants preserved between the blocks: `يارسول الله` and `ياخير من دفنت بالقاع` (block 1) against `يا خير…` and `فطاب من طيبهن البان والأكم` (block 2); `متسغفرا` (block 2) against `مستغفرا` (block 1); `قال : وإذا حج…` (block 2) against `وإذا حج…` without قال (block 1); the Quran quotation `{وَلَوْ أَنَّهُمْ… ( النساء : 64 ) }` in both texts.

No analysis notes or page-intros on any of the three pages; editorial-note on all 15 Syooti blocks (repeated at the split) and both IbnQdama blocks, none on Tabarani. Apart from the 11Syooti split, segment count = block count on all pages, no other splits or merges. The nav label `العودة لفهرس الرواة` (→ `Main18.html`) preserved as printed.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including exact normalized character comparison of texts, the ordered-sequence check, and exact field asserts for scholar/book/chapter/ref/number/editorial: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the outer title parentheses, and the repeated header/ref/editorial in the 11Syooti split counted once as in the original (token coverage 703 / 446 / 582; Main18 re-verified PASS, 25/25 rows + total 167). Production `https://kingoflinks.vercel.app/Aqydatona/8ZQ/11Syooti.html` (16,494 bytes, 15 blocks), `12Tabarani.html` (4,821 bytes, 5 blocks) and `13IbnQdama.html` (5,941 bytes, 2 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `8ea9eeb56cef`, `e31ef0c2dc5a`, `37397f9ab05d`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **27/183 → 30/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/8ZQ/14Fakhani.html`, `Aqydatona/8ZQ/15AlDmshqi.html`, `Aqydatona/8ZQ/16AlShami.html`.

## Aqydatona 8ZQ — 14Fakhani.html, 15AlDmshqi.html, 16AlShami.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` (browser User-Agent; the server answers 412 without one) and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/8ZQ/14Fakhani.htm` (HTTP 200, 5,783 bytes), `15AlDmshqi.htm` (HTTP 200, 16,653 bytes) and `16AlShami.htm` (HTTP 200, 22,202 bytes). Counts cross-checked against `Main18` rows 14–16 (2, 16, 13); Main18 re-verified PASS (25 pages, total 167). No PDF links, images or white spacer dots (`#FFFFFF`) on the originals (15AlDmshqi and 16AlShami also have bottom navigation). HTML commit `d6a2e23cd48f3c07ee6cd3a5be67f228922c2a51` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Aqydatona/8ZQ/14Fakhani.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both الفاكهي `أخبار مكة في قديم الدهر وحديثه` — chapter `ذكر ائتناف العمل بعد الحج ، وفضل ذلك وتفسيره`, 949 (1/435) (`حدثني أبو القاسم بن سعيد… من حج فزار قبري بعد وفاتي`); chapter `ومنها مسجد عند شعب علي بن أبي طالب (ر)`, 2377 (4/33) (`حدثنا محمد بن سليمان… قبر أمي… فلم ير باكيا أكثر من ذلك اليوم`). Printed quirks preserved: `قالا : ، ثنا` (comma after the colon, block 2), the spelling `علىه`, `اسماعيل` without hamza, `جذم قبر`.

**`Aqydatona/8ZQ/15AlDmshqi.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 16 )` retained; 16 blocks from 4 segments (split 1+6+4+5), all الحصني الدمشقي `دفع الشبه عن الرسول (ص)`, no chapter-info (the original has no chapter heading), all editorial-note, all unnumbered, texts beginning `- ....` — segment 1 (1/141), block 1: `ومدح قوما… {إِنَّ الَّذِينَ يَغُضُّونَ… ( الحجرات : 3 ) }…` with the أبو جعفر/مالك dialogue (`يا أبا عبد الله`); segment 2 (1/(191 / 192)), blocks 2–7: `من حج فزار قبري بعد وفاتي… رواه الدارقطني`; `رواه الحافظ بن عدي ( الكامل ) بزيادة… وصحبني`; `وذكر البيهقي… ابن عساكر من حديث ابن عمر… زاد السهمي ( وصحبني )`; `رواه ابن الجوزي… من حج البيت ولم يزرني فقد جفاني`; `من زار قبري أو زارني كنت له شفيعا أو شهيدا` (الطيالسي، `امام الأئمة ابن خزيمة`); `وروي بزيادة، الطيالسي: سوار بن ميمون أبو الفرج العبدي… في الامنين`; segment 3 (1/193), blocks 8–11: `من حج حجة الإسلام وزار قبري وغزا غزوة وصلى في بيت المقدس` (أبو الفتح الأزدي); `من زارني محتسبا كنت له شفيعا أو شهيدا`; `وفي رواية: من زارني محتسبا إلى المدينة كان في جواري…` (أنس، ابن الجوزي in `مثير الغرام الساكن`); `من زارني ميتا فكأنما زارني حيا… فليس له عذر`; segment 4 (1/194), blocks 12–16: `عن ابن عباس: من زارني في مماتي… خرجه العقيلي`; `عن علي (ع): من زار قبري بعد موتي… الحسن بن يحيى بن جعفر ( أخبار المدينة )`; `رواه ابن النجار ( الدرة اليتيمة )، من لم يزرني فقد جفاني`; `من جاءني زائرا لا تحمله حاجة إلا زيارتي`; `وفي رواية: من جاءني زائرا لم تنزعه حاجة… الطبراني ( معجمه الكبير )… السكن ( الصحاح المأثورة عن رسول الله (ص) )`. Printed quirks preserved: `امام الأئمة` and `الامنين` without hamza; `بن عدي` against `ابن الجوزي`/`ابن عساكر`; the spaced Quran braces `{ إِنَّ… ( الحجرات : 3 ) }` as printed; the ZWJ character in `المسمى ب‍` (block 16).

**`Aqydatona/8ZQ/16AlShami.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 13 )` retained; 13 blocks from 6 segments (split 1+1+8+1+1+1), all الصالحي الشامي `سبل الهدى والرشاد في سيرة خير العباد`, all editorial-note, all unnumbered — segment 1 (11/439), block 1: chapter with three printed lines kept together (`جماع أبواب : بعض ما يجب على الأنام من حقوقه (ع)` + `الباب السابع : في وجوب تعظيم أمره وتوقيره وبره، وبعض ما ورد عن السلف في ذلك` + `الباب الثامن : في كون حرمته (ص) - بعد موته وتوقيره وتعظيمه لازما كما كان في حال حياته`), text `{لا تَجْعَلُوا دُعَاء الرَّسُولِ… ( النور : 63 )}…` with أبو جعفر/مالك (`يا أبا عبيد الله… وأدعوا… فانه تقبل به شفاعتك لنفسك`), النساء: 64 in three partial quotations, ending `....`; segment 2 (12/375), block 2: chapter `جماع أبواب : زيارته (ص) بعد موته وفضلها - الباب الأول : في فضل زيارته (ص)`, `قال القاضي عياض في ( الشفاء )`; segment 3 (12/376), blocks 3–10 (same chapter): ابن أبي الدنيا والبيهقي from أنس; الدارقطني from ابن عمر (`من زار قبري وجبت له شفاعتي`); أبو داود الطيالسي، سوار بن ميمون أبو الجراح العبدي, from عمر; الدارقطني via هارون بن أبي قزعة from حاطب; الطبراني from ابن عمر (`قال : رسول الله (ص)` without a second قال); الدارقطني via another route (`من حج فزار قبري فذكره، ورواه أيضا الطبراني بهذا اللفظ`); the same opening plus `وروى العقيلي عن ابن عباس… شهيدا أو شفيعا`; أبو الفتوح سعيد بن محمد (`حزبه`) from أبو هريرة (`من زارني بعد موتي كمن زارني وأنا حي`); segment 4 (12/(376 / 377)), block 11: يحيى بن الحسن الحسيني وابن عساكر from علي (ر) (`… فقد جافاني`); segment 5 (12/379), block 12: `عن ابن عمر أيضا… من جاءني زائرا يعمله حاجة إلا زيارتي… الطبراني في الأوسط… وصححه`; segment 6 (12/395), block 13: chapter `جماع أبواب : زيارته (ص) بعد موته وفضلها - الباب الرابع : في آداب زيارته (ص) - فصل`, `ومدح قوما {إِنَّ الَّذِينَ يَغُضُّونَ… ( الحجرات : 3 )} الآية…` with النساء: 64 in full and أيوب السختياني (`بكى حتى أرحمه`, here `يا أبا عبد الله`). Printed quirks preserved: `يعمله حاجة` (block 12; the الطبراني original has `تعمله`), `جافاني` (block 11) against `جفاني` elsewhere, `أدعوا` with alif, `يا أبا عبيد الله` (block 1) against `يا أبا عبد الله` (block 13), and the two near-identical blocks 8/9 both kept as printed. The preanalysis had noted two chapter lines in segment 1; the fresh original has three lines (including the جماع أبواب line) — all three kept together as printed.

No analysis notes or page-intros on any of the three pages; editorial-note on all 15AlDmshqi and 16AlShami blocks (repeated at the splits), none on 14Fakhani. The 15AlDmshqi and 16AlShami segments each hold several `- ....` sub-entries under one header/ref; per the grouped-entry precedent (11Syooti, 9AlMuttaqi, 2Adhaan) they are split into blocks with header/ref/editorial-note repeated and the `- ....` marker preserved in each text, so the block counts 16 and 13 equal the printed counts (groupings 1+6+4+5 and 1+1+8+1+1+1 confirmed against the fresh originals). 14Fakhani: 2 segments = 2 blocks, no split. The nav label `العودة لفهرس الرواة` (→ `Main18.html`) preserved as printed.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including exact normalized character comparison of texts (each segment reconstructed character-by-character from the fields and compared with the segment text), the ordered-sequence check, and exact field asserts for scholar/book/chapter/ref/number/editorial: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the outer title parentheses, the bottom navigation in the 15AlDmshqi/16AlShami originals, and the repeated header/ref/editorial in the splits counted once as in the originals (token coverage 231 / 812 / 1,065; Main18 re-verified PASS, 25/25 rows + total 167). An independent cross-check also passed: each of the 31 block texts matches exactly one original `<p>` paragraph (2/2, 16/16, 13/13) and no original paragraph is unaccounted for. Production `https://kingoflinks.vercel.app/Aqydatona/8ZQ/14Fakhani.html` (2,682 bytes, 2 blocks), `15AlDmshqi.html` (12,661 bytes, 16 blocks) and `16AlShami.html` (14,605 bytes, 13 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `de0c346eddf4`, `81e7055551bf`, `7874be7879b3`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **30/183 → 33/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/8ZQ/17Mhmood.html`, `Aqydatona/8ZQ/18Khateeb.html`, `Aqydatona/8ZQ/19Dhabi.html`.

## Aqydatona 8ZQ — 17Mhmood.html, 18Khateeb.html, 19Dhabi.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` (browser User-Agent; the server answers 412 without one) and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/8ZQ/17Mhmood.htm` (HTTP 200, 12,394 bytes), `18Khateeb.htm` (HTTP 200, 20,786 bytes) and `19Dhabi.htm` (HTTP 200, 10,329 bytes). Counts cross-checked against `Main18` rows 17–19 (10, 11, 3); Main18 re-verified PASS (25 pages, total 167). No PDF links, images or white spacer dots (`#FFFFFF`) on the originals (18Khateeb also has bottom navigation). HTML commit `14872f654687f4979196b28bf5572e1f92c59a19` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Aqydatona/8ZQ/17Mhmood.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 10 )` retained; 11 blocks (10 narration blocks + 1 analysis block) from 3 segments, all محمود سعيد ممدوح `رفع المنارة`, no chapter-info, all editorial-note, all unnumbered, texts beginning `- ....` — segment 1 (1/54), blocks 1–4: `وقال محقق مذهب الحنابلة أبو محمد بن قدامه المقدسي: ويستحب زيارة قبر النبي (ص)… من حج فزار قبري بعد وفاتي فكأنما زارني في حياتي`; `وفى رواية: من زار قبري وجبت له شفاعتي`; `رواه باللفظ الأول سعيد، ثنا حفص بن سليمان… وقال أحمد في رواية عبد الله، عن يزيد ابن قسيط، عن أبي هريرة: ما من أحد يسلم علي عند قبري إلا رد الله علي روحي`; `ويروي، عن العتبي… الأعرابي {وَلَوْ أَنَّهُمْ إِذ ظَّلَمُواْ… ( النساء : 64 )}` with the poem `يا خير من دفنت بالقاع أعظمه`; segment 2 (1/55), blocks 5–10: `مسألة: فإذا فرغ من الحج استحب زيارة قبر النبي (ص) وقبر صاحبيه (ر)… من حج فزار قبري بعد وفاتي`; `وفى رواية: من زار قبري وجبت له شفاعتي، رواه باللفظ الأول سعيد`; `وقال أحمد في رواية عبد الله، عن يزيد بن قسيط… ما من أحد يسلم علي عند قبري إلا رد الله علي روحي`; `ثم ذكر قصة العتبي التى تقدمت ( الشرح الكبير : 3 / 494 )، وقال الشيخ منصور البهوتى في كشاف القناع: فصل… من حج فزار قبري بعد وفاتي`; `وفى رواية: من زار قبري وجبت له شفاعتي، رواه باللفظ الأول سعيد`; `تنبيه: قال ابن نصر الله: لازم استحباب زيارة قبره (ص) استحباب شد الرحال اليها… ( 2 / 514 - 515 )`; segment 3 (1/56), block 11 (analysis): `- .... أما من رغب في معرفة الدليل فانهم استدلوا على مطلوبهم بالكتاب والسنة والاجماع: أولا: الدليل من الكتاب: قال الله تبارك وتعالي: {وَلَوْ أَنَّهُمْ إِذ ظَّلَمُواْ أَنفُسَهُمْ جَاؤُوكَ فَاسْتَغْفَرُواْ اللهَ وَاسْتَغْفَرَ لَهُمُ الرَّسُولُ لَوَجَدُواْ اللهَ تَوَّابًا رَّحِيمًا ( النساء : 64 )} وهذه الآية تشمل حالتي الحياة وبعد الانتقال… كما في ارشاد الفحول.` Segments 1+2 hold the 10 narration sub-entries (4+6) and are split per the grouped-entry precedent (15AlDmshqi, 16AlShami, 11Syooti). Segment 3 has its own header/ref/editorial-note but its content is the author's argumentation, not a narration; per the Fatima/13Harq precedent (the printed count counts narrations only, and extra sections with their own bibliographic header are rendered as their own blocks while headerless sections become standalone analysis-notes), the Abdulmtalib/11 precedent (analysis sections kept separate from narration blocks), and Guide1's analysis-note rules (a source author's assessments/argumentation belong in analysis-note, attached to the same source block in the same logical position, never moved to the previous/next source), segment 3 is rendered as its own block (`data-source-order="11"`) with scholar/book/ref/editorial fields and the argument text in analysis-note (no hadith-text), in original position, with the printed count 10 unchanged; its 112 tokens (including header/ref/editorial) are fully covered by the verification. Printed quirks preserved: `فال : قال رسول الله` (block 1); the spelling `وفى`; `يزيد ابن قسيط` (segment 1) against `يزيد بن قسيط` (segment 2); `البهوتى`, `التى`; the internal refs `( الشرح الكبير : 3 / 494 )` and `( 2 / 514 - 515 )` in the texts; the poem's `*` separators and `بالقاع`; segment 3's `فانهم`, `الاجماع`, `تعالي`, `ارشاد الفحول`.

**`Aqydatona/8ZQ/18Khateeb.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 11 )` retained; 11 blocks from 5 segments (split 2+4+3+1+1), all الخطيب البغدادي `تاريخ بغداد` — segment 1 (1/(132 / 133)), blocks 1–2, chapter `مقدمة المصنف باب : ما ذكر في مقابر بغداد المخصوصة بالعلماء والزهاد`: `أخبرنا: القاضي أبو محمد الحسن بن الحسين بن محمد بن رامين الاستراباذي… ما همني أمر فقصدت قبر موسى بن جعفر فتوسلت به الا سهل الله تعالى لي ما أحب`; `أخبرنا: أبو عبد الرحمن إسماعيل بن أحمد الحيري الضرير… قبور أربعة من أولياء الله` (الامام أحمد بن حنبل، ومعروف الكرخي، وبشر الحافي، ومنصور بن عمار); segment 2 (1/134), blocks 3–6, same chapter: `حدثني الحسن بن أبي طالب… أبو يوسف بن بختان: لما مات أحمد بن حنبل رأى رجل… كان على كل قبر قنديلا`; `أخبرنا: أبو الفرج الحسين بن علي بن عبيد الله الطناجيري… دفن في مقبرتنا بشر بن الحارث فكسي أهل المقبرة حلتين`; `أخبرنا: إسماعيل بن أحمد الحيري… إبراهيم الحربي: قبر معروف الترياق المجرب`; `أخبرني أبو إسحاق إبراهيم بن عمر البرمكي… قبر معروف الكرخي مجرب لقضاء الحوائج {قُلْ هُوَ اللهُ أَحَدٌ ( الإخلاص : 1 )}`; segment 3 (1/(135 / 136)), blocks 7–9, same chapter: `حدثنا: أبو عبد الله محمد بن علي بن عبد الله الصوري… ابن المحاملي: أعرف قبر معروف الكرخي منذ سبعين سنة ما قصده مهموم الا فرج الله همه` with مقبرة الخيزران/قبر أبي حنيفة; `أخبرنا: القاضي أبو عبد الله الحسين بن علي بن محمد الصيمري… الشافعي: إني لأتبرك بأبي حنيفة وأجيء إلى قبره في كل يوم` with مقبرة عبد الله بن مالك (المالكية), باب البردان and قبر النذور; `حدثني: القاضي أبو القاسم علي بن المحسن التنوخي… بحضرة عضد الدولة… مشهد النذور/قبر عبيد الله بن محمد بن عمر`; segment 4 (12/67), block 10: chapter `تتمة : باب العين - علي بن محمد بن بشار ، الزاهد أبو الحسن`, 6462, editorial-note (`حدثني: هلال بن المحسن: مات أبو الحسن بن بشار الزاهد… وقبره إلى الآن ظاهر معروف يتبرك الناس بزيارته`); segment 5 (14/427), block 11: chapter `باب : الكنى - أبو علي بن بيان`, 7787, editorial-note (`من أهل دير العاقول كان عابدا زاهدا يتبرك أهل بلده بزيارة قبره`). Segments 1–3 are split at the original's own `- أخبرنا/أخبرني/حدثني/حدثنا` markers (9 entries) per the grouped-entry precedent. The numbers 6462/7787 stand both in the original's header and at the text start; per the 13Harq precedent each number is placed once in hadith-number with the entry heading in chapter-info, and the text begins `....` after the number separator. Printed quirks preserved: `الاستراباذي`; the `الا` spellings (الا سهل / الا فرج); the abbreviations `نا`/`أنبأنا`/`نبأنا` as printed; `إيش قصتك`; `امام أصحاب الرأي`; `تريد الخروج` and `طيرته` (block 9); `التحمي` (block 10); the Quran braces `{قُلْ هُوَ اللهُ أَحَدٌ ( الإخلاص : 1 )}`.

**`Aqydatona/8ZQ/19Dhabi.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 3 )` retained; 3 blocks, all الذهبي `سير أعلام النبلاء`, no editorial notes, all unnumbered — `الطبقة الحادية والعشرون - الصابئ` (16/518): `صالح بن أحمد * ابن محمد بن أحمد بن صالح… أبو الفضل بن الكوملاذي التميمي الأحنفي الهمذاني السمسار… ويستجاب الدعاء عند قبره`; `الطبقة الثانية والعشرون - ابن لال` (17/(75 / 76)): `ابن لال: الشيخ الامام الفقيه… والدعاء عند قبره مستجاب… قلت: والدعاء مستجاب عند قبور الأنبياء والأولياء`; `الطبقة الثالثة والعشرون - الأردستاني` (17/428): `الأردستاني: الامام الحافظ الجوال… وحدث عنه ب‍ الصحيح… يزور قبره ويدعو الا استجاب الله له… ب‍ صحيح البخاري عبد الغفار بن طاهر بهمذان`. Printed quirks preserved: the `الامام` spellings; the `*` separator in block 1; `يزيد ابن العباس`, `قاسم ابن ابراهيم`; the ZWJ character in `ب‍ الصحيح` and `ب‍ صحيح البخاري` (block 3); `الا استجاب`; `بهمذان`, `النهرديري`, `الأسفاطي`.

No page-intros on any of the three pages; editorial-note on all 17Mhmood blocks (including the analysis block) and 18Khateeb blocks 10–11, none on 19Dhabi. The only analysis-note is 17Mhmood block 11. Apart from the splits and the analysis block, segment count = block count; no merges. The nav label `العودة لفهرس الرواة` (→ `Main18.html`) preserved as printed.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including exact normalized character comparison of texts (each segment reconstructed character-by-character from the fields), the ordered-sequence check, and exact field asserts for scholar/book/chapter/ref/number/editorial/analysis: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the outer title parentheses, the bottom navigation in the 18Khateeb original, the header numbers 6462/7787 placed once, and the repeated header/ref/editorial in the splits counted once as in the originals (token coverage 630 / 1,377 / 763; Main18 re-verified PASS, 25/25 rows + total 167). An independent cross-check also passed: all 25 entries (11/11/3) match the originals' `<p>` paragraphs (concatenated where the original splits one entry over several `<p>`, including 17Mhmood block 4's centered poem lines), and every original paragraph is accounted for against a field (header fragments such as the standalone `6462 - علي بن محمد بن بشار…` paragraph are covered by hadith-number + chapter-info). Production `https://kingoflinks.vercel.app/Aqydatona/8ZQ/17Mhmood.html` (9,381 bytes, 11 blocks = 10 narrations + 1 analysis, source-count 10), `18Khateeb.html` (15,350 bytes, 11 blocks) and `19Dhabi.html` (7,299 bytes, 3 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `14388c6f96c2`, `88bb2a0b0164`, `be902f990dd3`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **33/183 → 36/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/8ZQ/20Dhlan.html`, `Aqydatona/8ZQ/21Bkheet.html`, `Aqydatona/8ZQ/22Nbhani.html`.

## Aqydatona 8ZQ — 20Dhlan.html, 21Bkheet.html, 22Nbhani.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` (browser User-Agent; the server answers 412 without one) and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/8ZQ/20Dhlan.htm` (HTTP 200, 10,850 bytes), `21Bkheet.htm` (HTTP 200, 11,948 bytes) and `22Nbhani.htm` (HTTP 200, 21,193 bytes). Counts cross-checked against `Main18` rows 20–22 (2, 2, 4); Main18 re-verified PASS (25 pages, total 167). No PDF links, images or white spacer dots (`#FFFFFF`) on the originals (22Nbhani also has bottom navigation). HTML commit `098e7ecab519ba92b4be7e5b4123d2f968da9103` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`).

**`Aqydatona/8ZQ/20Dhlan.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both أحمد زيني دحلان `الدرر السنية في الرد على الوهابية`, no chapter-info, both editorial-note, both unnumbered, texts beginning `- ....` — 1/(9 / 10): `وإلى هذا التوسل أشار الإمام مالك (ر) للخليفة المنصور… ولم تصرف وجهك عنه وهو وسيلتك ووسيلة أبيك آدم… {وَلَوْ أَنَّهُمْ إِذ ظَّلَمُواْ… ( النساء : 64 )}… ذكره القاضي عياض في الشفاء… والعلامة ابن حجر العسقلاني في الجوهر المنظم… فنسبة الكراهة إلى الإمام مالك مردودة`; 1/(22 / 23): `قال العلامة المحقق الكمال بن الهمام: إن استقبال القبر الشريف أفضل من استقبال القبلة… وقد تقدم قول الإمام مالك للخليفة المنصور… قال العلامة الزرقاني في شرح المواهب: كتب المالكية طافحة باستحباب الدعاء عند القبر… ليكون المرجح عند الحنابلة، موافقا لما عليه أهل المذاهب`. Printed quirks preserved: the `الامام` spellings; `اسنادها`; block 2's text ends `…موافقا لما عليه أهل المذاهب` as printed (excerpt cut off).

**`Aqydatona/8ZQ/21Bkheet.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks, both الشيخ محمد بخيت الحنفي `تطهير الفؤاد من دنس الإعتقاد`, no chapter-info, both editorial-note, both unnumbered, texts beginning `- ....` — 1/(57 / 58): `وقد روى القاضي عياض في الشفاء… ناظر أبو جعفر أمير المؤمنين مالكا في مسجد رسول الله (ص)… {لا تَرْفَعُوا أَصْوَاتَكُمْ فَوْقَ صَوْتِ النَّبِيِّ ( الحجرات : 2 )}… {وَلَوْ أَنَّهُمْ إِذ ظَّلَمُواْ أَنفُسَهُمْ جَاؤُوكَ فَاسْتَغْفَرُواْ اللهَ ( النساء : 64 )}… وقال القاضي عياض: قال ابن حبيب: وتقول إذا دخلت مسجد الرسول: بسم الله…` (النساء: 64 as a partial quotation as printed); 1/(127 / 128): `وقد صرح أصحابنا بأنه يأتي القبر الكريم فيستدبر القبلة ويستقبل جدار القبر… ويقول حكاية العتبي… ولا أعتقد أن أحدا من العلماء كره ذلك ومن ادعى ذلك فليثبته.`, followed in the same segment by a second `- ....` part: `وقوله: إن الحكاية عن مالك مكذوبة فقد قدمنا أن هذه الحكاية رواها القاضي عياض… فهذا نص عن مالك من طريق أجل أصحابه وهو عبد الله ابن وهب… صريح في أنه يستقبل عند الدعاء القبر لا القبلة.` The two `- ....` parts are kept in one block, because the printed count 2 matches the 2 segments (multi-part precedent). Printed name variants preserved block by block — block 1: `أحمد بن بقي`, `أحمد بن عمر بن دلهات`, `علي بن فهر`, `عبد الله بن السائب`, `يعقوب ابن اسحاق`, `فيشفعه الله تعالى`; block 2: `أحمد بن تقي الحاكم`, `أحمد بن عمرو بن دلهاث`, `علي بن بهز`, `أبو الحسن عبد الله ابن المنتاب`, `فيشفعك الله تعالى`; also `يسلم عى عمر` (block 2).

**`Aqydatona/8ZQ/22Nbhani.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 4 )` retained; 4 blocks, all الشيخ يوسف النبهاني `شواهد الحق في الاستغاثة بسيد الخلق`, no chapter-info, all editorial-note, all unnumbered, texts beginning `- ....` — 1/156: `وإلى هذا التوسل أشار الإمام مالك رحمه الله تعالى للخليفة الثاني من بني العباس، وهو المنصور جد الخلفاء العباسيين… ذكره القاضي عياض في الشفاء وساقه بإسناد صحيح… والعلامة ابن حجر العسقلاني في ( تحفة الزوار، والجوهر المنظم )… ونسب له كراهية`; 1/162: `قال في الجوهر المنظم: ويستدل لاستقبال القبر أيضا بأنا متفقون على أنه (ص) حي في قبره يعلم بزائره… قال العلامة الزرقاني في شرح المواهب: إن كتب المالكية طافحة… وأما ما ذكره الآلوسي في تفسيره… وفي المواهب اللدنية للامام القسطلاني: وقف أعرابي على…`; 1/185: `وقال أيضا في موضع آخر من شرح الشفاء: روى القاضي عياض بسنده إلى ابن حميد أحد رواة مالك… {لا تَرْفَعُوا أَصْوَاتَكُمْ ( الحجرات : 2 )}… بل استقبله واستشفع به فيشفعه الله`; 1/187: `وقال الزرقاني أيضا في موضع آخر من شرح المواهب عند قول القسطلاني فيها: وقد روى أن مالكا لما سأله أبو جعفر المنصور العباسي… لكن رأيت منسوبا للشيخ تقي الدين بن تيمية في منسكه إن هذه الحكاية كذب على مالك… قال الزرقاني في شرحه عند قول ابن تيمية: إن هذه الحكاية كذب على مالك: هذا تهور عجيب… وقال عند قول ابن تيمية: إن الوقوف عند القبر بدعة… نفيه ....`. Printed quirks preserved: `كيفية المذاهب` (block 2, where 20Dhlan has `كبقية المذاهب`); `لم ينقله عن الامام أحمد من أهل مذهبه` (block 2) as printed; the `الامام` spellings; block 4's text ends `نفيه ....`; Quran braces with spaces and full diacritics as printed on all pages.

No analysis notes or page-intros on any of the three pages. No splits or merges: segment count = block count on all three pages (21Bkheet block 2's internal `- ....` part preserved in the same block). The nav label `العودة لفهرس الرواة` (→ `Main18.html`) preserved as printed.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including exact normalized character comparison of texts (each segment reconstructed character-by-character from the fields), the ordered-sequence check, and exact field asserts for scholar/book/chapter/ref/number/editorial: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the outer title parentheses, and the bottom navigation in the 22Nbhani original (token coverage 549 / 733 / 1,240; Main18 re-verified PASS, 25/25 rows + total 167). An independent cross-check also passed: all 8 block texts match the originals' `<p>` paragraphs (concatenated where the original splits one entry over several `<p>`), and the only unaccounted paragraphs are the scholar-name paragraphs, which are covered by the scholar-name field. Production `https://kingoflinks.vercel.app/Aqydatona/8ZQ/20Dhlan.html` (6,115 bytes, 2 blocks), `21Bkheet.html` (7,057 bytes, 2 blocks) and `22Nbhani.html` (12,131 bytes, 4 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `6d52e93b4ebc`, `ead25a287a31`, `f2b578bb8aa4`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **36/183 → 39/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/8ZQ/23Other.html`, `Aqydatona/8ZQ/24ZQ.html`, `Aqydatona/8ZQ/25Redha.html`.

## Aqydatona 8ZQ — 23Other.html, 24ZQ.html, 25Redha.html — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` (browser User-Agent; the server answers 412 without one) and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/8ZQ/23Other.htm` (HTTP 200, 45,123 bytes), `24ZQ.htm` (HTTP 200, 88,225 bytes) and `25Redha.htm` (HTTP 200, 7,506 bytes). Counts cross-checked against `Main18` rows 23–25 (21, 12, 2); Main18 re-verified PASS (25 pages, total 167). No PDF links, images or white spacer dots (`#FFFFFF`) on the originals (23Other and 24ZQ also have bottom navigation; 25Redha top nav only). HTML commit `4008b228cefb589cecf14baaf256e869d937f9ff` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`). These are the last three 8ZQ topic pages; only the `Main18` index remains in the subsection.

**`Aqydatona/8ZQ/23Other.html` (زيارة القبور):** Original printed count `عدد الروايات : ( 21 )` retained; 21 blocks, each with its own author/book (Main18 label بقية المصادر) — القاضي عياض `الشفا بتعرف حقوق المصطفى`, chapter `القسم الثاني : فيما يجب على الأنام من حقوقه (ص) الباب الثالث : في تعظيم أمره ووجوب توقيره وبره - الفصل الثالث : حرمته وتوقيره (ص)`, unnumbered (2/401), editorial-note; الشوكاني `نيل الأوطار شرح منتقى الأخبار`, chapter `كتاب الجنائز - أبواب : الدفن وأحكام القبور باب : استحباب زيارة القبور للرجال دون النساء وما يقال عند دخولها`, 1522 (4/133), editorial-note; الألباني `أحكام الجنائز`, chapter `التعزية - زيارة القبور`, unnumbered (1/187); المفضل الجندي `فضائل المدينة`, chapter `باب : ذكر مسجد النبي (ص) ومنبره وقبره وما جاء فيه`, 52 (1/39); الدولابي `الكنى والأسماء`, chapter `من كنيته أبو عبد الرحمن أبو عبد الرحمن السلمي عبد الله بن حبيب ....`, 1483 (2/846); ابن أبي شيبة `الكتاب المصنف في الأحاديث والآثار`, chapter `كتاب الجنائز - من رخص في زيارة القبور`, 11808 (3/29); ابن المقرئ `المعجم`, chapter `باب : الألف`, 158 (1/80); ابن راهويه `مسند إسحاق بن راهويه`, chapter `ما يروي عن محمد بن قيس وغيره عن أبي هريرة`, unnumbered (1/452); ابن شاهين `ناسخ الحديث ومنسوخه`, chapter `كتاب جامع - باب : في زيارة النبي (ص) قبر أمه حديث آخر`, 652 (1/487); تمام الدمشقي `الفوائد`, chapter the hadith sentence `ما من رجل يمر بقبر رجل كان يعرفه في الدنيا ، فيسلم عليه إلا عرفه ورد عليه` as printed, 139 (1/63); الطيالسي `مسند أبي داود الطيالسي`, chapter `أحاديث عمر بن الخطاب بن نفيل بن عبد العزى ... - الأفراد عن عمر`, 65 (1/66); المقريزي `إمتاع الأسماع بما للنبي من الأحوال والأموال والحفدة والمتاع`, chapter `ذكر ما جاء في زيارة قبر النبي (ص) وما ظهر من قبره ، مما هو من أعلام نبوته ، وفضيلة من زاره ، وسلم عليه ، وكيف يسلم ويدعو`, unnumbered (14/617), editorial-note; عبدالكريم الرافعي `التدوين في أخبار قزوين`, chapter `الفصل الرابع : في ذكر نواحيها وأوديتها وقنيها ومساجدها ومقابرها`, unnumbered (1/56 / 57), editorial-note; ابن عساكر `تاريخ دمشق`, chapter `حرف : الميم - مروان بن الحكم بن أبي العاص بن امية بن عبد شمس بن عبد مناف ابو عبد`, 7312 (57/249), editorial-note (the number stands in the header `حرف : الميم 7312 - مروان…` and is placed once in hadith-number with the heading in chapter-info, per the 18Khateeb/13Harq precedent); ابن عدي `الكامل في ضعفاء الرجال`, chapter `يحيى بن اليمان العجلي الكوفي`, 2137 (9/93) (number in the header `- 2137 - يحيى…`, text unnumbered `- حدثنا`; same precedent); المحب الطبري `ذخائر العقبى في مناقب ذوي القربى`, chapter `القسم الثاني : في ذكر مناقب القرابة على وجه التفصيل - ذكر زيارته (ص) قبر امه`, unnumbered (1/258), editorial-note (scholar field resolved to المحب الطبري per AUDIT §6b/handoff rule; the header's الطبري preserved in the verification); أبي حامد بن مرزوق `التوسل بالنبي`, unnumbered (1/154), editorial-note, no chapter; حاج مالك بن الشيخ داود `الحقائق الإسلامية في الرد على الوهابية`, unnumbered (1/24), editorial-note, no chapter; شاه فضل رسول قادري `سيف الجبار`, unnumbered (1/7), no chapter; محمد عاشق الحبيبي `سيوف الله الآجلة وعذاب الله المجدي`, unnumbered (1/68), no chapter; السيد محمد الكثيري `السلفية بين أهل السنة والامامية`, unnumbered (1/478), no chapter. Editorial-notes on blocks 1, 2, 12, 13, 14, 16, 17, 18. Printed quirks preserved: `الشفا بتعرف حقوق المصطفى` (block 1, as printed); the `....` in block 5's chapter; block 10's chapter being a hadith sentence; `امية`/`ابو عبد` without hamza (block 14); block 16's `قبر امه`; the `الامامية` spelling in block 21's book title.

**`Aqydatona/8ZQ/24ZQ.html` (مجمل أحاديث وروايات زيارة القبور):** Original printed count `عدد الروايات : ( 12 )` retained (same label as the other pages); 12 blocks from 12 segments, a summary page with a special structure: 12 numbered narrations `( 1 )`–`( 12 )`, each followed by its own printed source list. Field mapping per Guide1's field rules (§572/§602/§603; no AUDIT precedent for a comparable summary page was found, and the mapping is unambiguous because the original has no per-narration scholar/book header — the source list is the bibliographic data): segment 0's introduction (`- أما الروايات الواردة فى زيارة القبور فهي كثيرة … وإليك تلك الأحاديث :`) is rendered as one page-intro before block 1, verbatim including the leading dash as printed; one hadith-block per numbered narration with the ordinal `( 1 )`–`( 12 )` in hadith-number in printed parenthesis form, the narration text including all `- وفي رواية :` variants in hadith-text, and the full source list verbatim and in order in ref-info — the label (`المصادر :` or `المصدر :` as printed per segment) as the first line, then one source per line, including embedded assessments (e.g. block 9: `رواته عن آخرهم ثقات ، وقال : هذا حديث صحيح الاسناد.`). No scholar-name/book-title/chapter-info fields on the 24ZQ blocks (no fields invented; the legacy file's `scholar-name="المصادر :"` with mixed refs and missing narration texts was removed by rebuilding cleanly from the original; the legacy file was not used as ground truth on this page). No editorial-notes or analysis-notes. Source lines per block: (1) 33, (2) 35, (3) 73, (4) 8, (5) 29, (6) 41, (7) 14, (8) 12, (9) 8, (10) 1, (11) 2, (12) 6 — 262 source lines in all, every one preserved verbatim in order (verified by exact partition of each source list plus the paragraph cross-check). Labels: `المصادر :` on blocks 1–6 and 8; `المصدر :` on blocks 7, 9, 10, 11, 12 — as printed. Printed numbering quirk preserved: in block ( 3 )'s source list, `76 - ابن الأثير - النهاية في غريب الحديث والأثر` stands at position 56 (after 55, before 57) — the printed numbering kept unchanged, not corrected. Spellings `قبرى`/`فى`/`لايعلم` in introduction and texts and `الييهقي`/`السنن الكبري` (block 9) preserved as printed.

**`Aqydatona/8ZQ/25Redha.html` (زيارة علماء السنة لمقام الامام الرضا (ع)):** Original printed count `عدد الروايات : ( 2 )` retained; 2 blocks — ابن حبان `الثقات`, chapter `وممن روى عن أتباع التابعين باب : العين - الامام علي بن موسى الرضا (ع)`, 14411 (8/456); ابن حجر العسقلاني `تهذيب التهذيب`, chapter `تابع : حرف : العين من اسمه علي - الامام علي بن موسى الرضا (ع)`, 627 (7/387 / 388), editorial-note, text beginning `ق - علي بن موسى…` after the number separator. Main18's label `زيارة علماء السنة لضريح الامام الرضا (ع) للحاجة` is preserved on the index page; both title forms kept as printed on their own pages. Printed quirks preserved: the `لمقام` title form against Main18's `لضريح … للحاجة`; the `الامام` spellings; block 2's `ق -` prefix in the text.

No analysis notes on any of the three pages; page-intro only on 24ZQ. No splits or merges beyond 24ZQ's introduction as page-intro: segment count = block count on all pages. The nav label `العودة لفهرس الرواة` (→ `Main18.html`) preserved as printed.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including exact normalized character comparison of texts (each segment reconstructed character-by-character from the fields and compared with the segment text), the ordered-sequence check, and exact field asserts for scholar/book/chapter/ref/number/editorial/intro — for 24ZQ additionally an exact line-by-line assert of every source list: **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries (including the ordinal dash after `( N )` on 24ZQ and the number dashes on 23Other/25Redha), the outer title parentheses, the bottom navigation in the 23Other/24ZQ originals, the header numbers 7312/2137 placed once, and the المحب الطبري resolution on 23Other block 16 (token coverage 3,118 / 6,926 / 447; Main18 re-verified PASS, 25/25 rows + total 167). An independent cross-check also passed: 23Other — all 21 block texts match the original's `<p>` paragraphs (concatenated where the original splits one entry) and all remaining paragraphs are accounted for against the header/ref/editorial fields; 24ZQ — every segment matches paragraph by paragraph exactly (introduction paragraph = page-intro, `( N )` paragraph = hadith-number, narration paragraphs (14/1/10/1/1/1/1/1/1/1/1/1) = hadith-text, label paragraph = the source list's label, and all 262 source paragraphs = the ref-info lines in order); 25Redha — 2/2. Production `https://kingoflinks.vercel.app/Aqydatona/8ZQ/23Other.html` (29,586 bytes, 21 blocks), `24ZQ.html` (44,041 bytes, 12 blocks + 1 page-intro) and `25Redha.html` (4,757 bytes, 2 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `b044f8b91af1`, `c6146c55a72c`, `2c8b1fd7c663`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **39/183 → 42/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/8ZQ/Main18.html`, `Aqydatona/9Tbarrok/1Araq.html`, `Aqydatona/9Tbarrok/2Shar.html`.

## Aqydatona 8ZQ Main18 + 9Tbarrok 1Araq, 2Shar — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` (browser User-Agent; the server answers 412 without one) and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/8ZQ/Main18.htm` (HTTP 200, 19,293 bytes), `http://kingoflinks.net/Aqydatona/9Tbarrok/1Araq.htm` (HTTP 200, 44,939 bytes) and `2Shar.htm` (HTTP 200, 68,792 bytes). Main18 re-verified PASS (25 topics, total 167); the 9Tbarrok index Main16 re-verified PASS ahead of the subsection (12 topics, total 261; rows 1–2 = 21/40 match the pages' printed counts; labels التبرك بعرق النبي (ص), التبرك بشعر النبي (ص), التبرك ببصاق ونخامة النبي (ص), التبرك بلباس النبي (ص), التبرك بموضع الجسد الشريف للنبي (ص), التبرك بفضلة وضوء النبي (ص), التبرك بسهم النبي (ص), التبرك بمنبر النبي (ص), التبرك بضريح النبي (ص), التبرك بموضع صلاة النبي (ص), التبرك بشرب بول النبي (ص) للتداوي, باب عام في التبرك). No PDF links or images on the originals. HTML commits `81b883b8c92026b168619fadcccf0db0c0573a41` and the fix `1903582bea4057806d8bac3a2d0559976b9f7a30` (removes a doubled separator dash `- -` in the chapters of 2Shar's five header-number blocks) on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`). With Main18 the 8ZQ subsection is complete (26/26 including the index).

**`Aqydatona/8ZQ/Main18.html` (menu/index, زيارة القبور):** Printed total `عدد المصادر : ( 167 )` retained; 25 topics rebuilt in logical number order 1–25 in the established menu structure (page-wrap, page-nav, page-title, source-count, menu-container/menu-table with 3 columns ت / الموضوع / المصادر and count-badge, per the `Aqydatona/4Sjood/Main23.html` precedent). The original's two-column table interleaves the DOM order (1, 14, 2, 15, …); rebuilt in logical order per the Fatima Main63 precedent. Topics 24/25 have double anchors in the original HTML (link text split: label + `( 12 )` / `( 2 )` as a separate anchor); merged into one topic each — 25 topics in all, confirmed by the numbering 1–25 in the original's number cells. Nav: العودة لصفحة البداية → `../../index-2.html`, العودة لفهرس المواضيع → `../Main43.html` (original labels preserved; targets per the Main23 precedent; the index page uses لفهرس المواضيع where the topic pages use لفهرس الرواة). Topics (number · label · badge · file): 1 في كتب مسلم وابن ماجه · 2 · 1MI.html; 2 في كتب أحمد ابن حنبل · 4 · 2IbnHnbal.html; 3 في كتب أبو داود السجستاني · 2 · 3AbiDawood.html; 4 في كتب الدارقطني · 2 · 4Darqtni.html; 5 في كتب الحاكم النيسابوري · 11 · 5Hakim.html; 6 في كتب الهيثمي · 2 · 6Hythami.html; 7 في كتب ابن حجر العسقلاني · 2 · 7IbnHajar.html; 8 في كتب الأصبهاني · 2 · 8Isbahani.html; 9 في كتب المتقي الهندي · 4 · 9AlMuttaqi.html; 10 في كتب البيهقي · 16 · 10Byhaqi.html; 11 في كتب السيوطي · 15 · 11Syooti.html; 12 في كتب الطبراني · 5 · 12Tabarani.html; 13 في كتب ابن قدامه · 2 · 13IbnQdama.html; 14 في كتب الفاكهي · 2 · 14Fakhani.html; 15 في كتب الدمشقي · 1 6 · 15AlDmshqi.html; 16 في كتب الصالحي الشامي · 1 3 · 16AlShami.html; 17 في كتب محمود سعيد · 10 · 17Mhmood.html; 18 في كتب الخطيب البغدادي · 11 · 18Khateeb.html; 19 في كتب الذهبي · 3 · 19Dhabi.html; 20 في كتب أحمد زيني دحلان · 2 · 20Dhlan.html; 21 في كتب محمد بخيت الحنفي · 2 · 21Bkheet.html; 22 في كتب يوسف النبهاني · 4 · 22Nbhani.html; 23 في بقية المصادر · 21 · 23Other.html; 24 مجمل أحاديث زيارة القبور مع المصادر · 12 · 24ZQ.html; 25 زيارة علماء السنة لضريح الامام الرضا (ع) للحاجة · 2 · 25Redha.html. Badges `1 6`/`1 3` (topics 15/16) preserved with the original's split-digit rendering per the Main23 precedent (`1 0`). Sum = 167 = printed total; all link targets verified against the rebuilt topic pages in the same folder. The scrambled legacy Main18 (27 rows, wrong counts, title "Main18") was replaced in full.

**`Aqydatona/9Tbarrok/1Araq.html` (التبرك بعرق النبي (ص)):** Original printed count `عدد الروايات : ( 21 )` retained; 21 blocks, nav العودة لصفحة البداية + العودة لفهرس المواضيع → Main16.html (top and bottom in the original) — صحيح البخاري `كتاب الاستاذان`, chapter `باب : من زار قوما ، فقال عندهم`, 5925 (7/140); ابن حجر العسقلاني `فتح الباري شرح صحيح البخاري`, chapter `كتاب الأدب - باب : من زار قوما ، فقال عندهم`, unnumbered (11/59), editorial-note; صحيح مسلم `كتاب الفضائل`, chapter `باب : طيب عرق النبي (ص) والتبرك به`, 2331 (7/81), 2331 (7/81 / 82) (repeated printed number, own block), 2332 (7/82); النووي `شرح مسلم`, chapter `كتاب الفضائل - باب : طيب عرق النبي (ص) والتبرك به`, unnumbered (15/87, footnote 1), editorial-note; أحمد بن حنبل `مسند الامام أحمد بن حنبل`, chapter `باقي مسند المكثرين - مسند أنس بن مالك (ر)`, 11589 (3/103), 11988 (3/136), 12897 (3/221), 13010 (3/231), and chapter `باقي مسند الأنصار - حديث أم سليم (ر)`, 26576 (6/377); ابن كثير `البداية والنهاية`, chapter `سنة احدى عشرة من الهجرة - فصل ايراد ما بقي علينا من متعلقات السيرة الشريفة كتاب الشمائل - صفة قوامه عليه الصلاة والسلام وطيب رائحته`, unnumbered (8/426 > 429), editorial-note (text beginning `- وقال الامام أحمد : حدثنا : حجين بن المثنى…`, several excerpts in one block); الشوكاني `نيل الأوطار شرح منتقى الأخبار`, chapter `كتاب الطهارة - أبواب : تطهير النجاسة وذكر ما نص عليه منها باب : في أن الآدمي المسلم لا ينجس بالموت ولا شعره وأجزاؤه بالانفصال`, 46 (1/78), editorial-note (number after the editorial marker); البيهقي `دلائل النبوة ومعرفة أحوال صاحب الشريعة`, chapter `جماع : ذكر الأبواب والتراجم التي اشتمل عليها كتاب دلائل النبوة ومعرفة أحوال صاحب الشريعة محمد بن عبد الله خير البرية ورسول رب العزة (ص) جماع أبواب : صفة رسول الله (ص) باب : طيب رائحة رسول الله (ص) وبرودة يده ولينها في يد من مسها، وصفة عرقه`, unnumbered (1/257), text beginning `- أخبرنا`; البيهقي `شعب الإيمان`, chapter `حب النبي (ص) - فصل : في خلق رسول الله (ص) وخلقه`, 1361 (3/23); الكسي `المنتخب من مسند عبد بن حميد`, chapter `مسند أنس بن مالك`, 1268 (1/378), editorial-note; الطبراني `المعجم الكبير`, chapter `باب : الألف - سن أنس بن مالك ، ووفاته (ر)`, 715 (1/249), and chapter `مسند النساء باب : من يعرف من النساء بالكنى لمن لم ينته إلينا أسماؤهن ممن لهن صحبة أم سليم بنت ملحان الأنصارية ، أم أنس بن مالك من أخبارها خبر أم سليم في عرق رسول الله (ص)`, 289 and 290 (25/119); ابن عساكر `تاريخ دمشق`, chapter `حرف : الألف - أنس بن مالك بن النضر بن ضمضم بن زيد ابن حرام بن جندب بن عامر ...`, 829 (9/358 / 359), editorial-note (the number stands in the header `حرف : الألف 829 - أنس…` and is placed once in hadith-number with the heading in chapter-info, per the 18Khateeb/13Harq precedent); الزرندي الحنفي `نظم درر السمطين في فضائل المصطفى والمرتضى والبتول والسبطين`, no chapter, unnumbered (1/57 / 58), editorial-note (header without a dash between scholar and book as printed; two `- ....` parts kept in one block, because the printed count 21 matches the segment count). Editorial-notes on blocks 2, 6, 12, 13, 16, 20, 21 (7). Printed quirks preserved: `كتاب الاستاذان` (block 1, as printed); the page ref `( 426 > 429 )` with `>` (block 12); the repeated number 2331 (blocks 3–4); the `الامام` spellings; block 17's `سن أنس بن مالك` as printed.

**`Aqydatona/9Tbarrok/2Shar.html` (التبرك بشعر النبي (ص)):** Original printed count `عدد الروايات : ( 40 )` retained; 40 blocks, nav العودة لصفحة البداية + العودة لفهرس المواضيع → Main16.html (top and bottom) — صحيح البخاري `كتاب الوضوء`, chapter `باب : الماء الذي يغسل به شعر الانسان`, 168 (1/51); `كتاب اللباس`, chapter `باب : ما يذكر في الشيب`, 5557 (7/57); `كتاب الاستئذان`, chapter `باب : من زار قوما ، فقال عندهم`, 5925 (7/140); صحيح مسلم `كتاب الحج`, chapter `باب : بيان أن السنة يوم النحر أن يرمي ، ثم ينحر ، ثم يحلق`, 1305 (4/82) twice (repeated printed number, own blocks); `كتاب الفضائل`, chapter `باب : قرب النبي (ص) من الناس وتبركهم به`, 2325 (7/80); أحمد بن حنبل `مسند الامام أحمد بن حنبل`, chapter `باقي مسند المكثرين - مسند أنس بن مالك (ر)`, 11992 (3/137), 12074 (3/146), and chapter `أول مسند المدنيين (ر) - حديث عبد الله بن زيد بن عبد ربه صاحب الأذان ، عن النبي (ص)`, 16039 (4/42); أحمد بن حنبل `العلل ومعرفة الرجال`, chapter `مقدمة التحقيق - ترجمة الامام أحمد بن محمد بن حنبل`, unnumbered (1/73), editorial-note; ابن حجر العسقلاني `فتح الباري شرح صحيح البخاري`, chapter `كتاب فضائل الصحابة - باب : مناقب خالد بن الوليد (ر)`, unnumbered (7/79), editorial-note, and chapter `كتاب اللباس - باب : ما يذكر في الشيب`, unnumbered (10/298), editorial-note; ابن حجر العسقلاني `الإصابة في تمييز الصحابة`, chapter `حرف : الألف - القسم الأول - باب : الألف بعدها نون - أنس بن مالك`, 277 (1/276), editorial-note (number in the header `- 277 - أنس…`, placed once in hadith-number per the 13Harq precedent), and chapter `حرف : الخاء المعجمة القسم الأول - الخاء بعدها الألف - ذكر من اسمه خالد - خالد بن الوليد`, 2206 (2/217) (number in the header, same precedent; text beginning `- وقال سعيد بن منصور`); ابن حجر العسقلاني `تلخيص الحبير في تخريج أحاديث الرافعي الكبير`, chapter `كتاب الحج - باب : دخول مكة ، وبقية أعمال الحج إلى آخرها`, 1055 (2/555), editorial-note; الشوكاني `نيل الأوطار شرح منتقى الأخبار`, chapter `كتاب الطهارة - أبواب : تطهير النجاسة وذكر ما نص عليه منها باب : في أن الآدمي المسلم لا ينجس بالموت ولا شعره وأجزاؤه بالانفصال`, 45 (1/78), editorial-note, and chapter `كتاب المناسك أبواب دخول مكة وما يتعلق به - باب : النحر والحلاق والتقصير وما يباح عندهما`, 2017 (5/83, footnote 1), editorial-note; القرطبي `تفسير القرطبي`, chapter `الجامع لأحكام القرآن - سورة الفتح : 27 قوله تعالى : ( لَقَدْ صَدَقَ اللهُ رَسُولَهُ الرُّؤْيَا بِالْحَقِّ لَتَدْخُلُنَّ الْمَسْجِدَ الْحَرَامَ إِن شَاء اللهُ آمِنِينَ )`, unnumbered (16/264), editorial-note (Quran quotation in parenthesis form with full diacritics as printed); ابن كثير `البداية والنهاية`, chapter `سنة عشر من الهجرة النبوية - حجة الوداع في سنة عشر صفة حلقه رأسه الكريم عليه من ربه أفضل الصلاة والتسليم`, unnumbered (7/618), editorial-note, and chapter `سنة احدى وأربعين ومائتين من توفي من الأعيان فى سنة احدى وأربعين ومائتين محنة أبي عبد الله أحمد بن حنبل`, unnumbered (14/402), editorial-note; ابن كثير `تفسير القرآن العظيم`, chapter `تفسير سورة الفتح : 25 تفسير قوله تعالى : ( هُمُ الَّذِينَ كَفَرُوا وَصَدُّوكُمْ عَنِ الْمَسْجِدِ الْحَرَامِ وَالْهَدْيَ مَعْكُوفًا )`, unnumbered (7/348), editorial-note; الذهبي `سير أعلام النبلاء`, chapter `الطبقة السادسة عشرة - أبو جعفر الترمذي`, unnumbered (13/546), editorial-note; البيهقي `السنن الكبرى`, chapter `كتاب الطهارة - جماع أبواب : الأواني - باب : في شعر النبي (ص)`, 91 (1/39); chapter `كتاب الحج - جماع أبواب : دخول مكة - باب : البداية بالشق الأيمن`, 9400 (5/168); chapter `كتاب النكاح جماع أبواب : ما خص به رسول الله (ص) دون غيره مما أبيح له وحظر على غيره باب : قسم شعره بين أصحابه`, 13410 (7/107) and 13411 (7/108); chapter `كتاب القسم والنشوز - باب : ما جاء في خضاب الرجال`, 14817 (7/506); الطبراني `المعجم الكبير`, chapter `باب : الخاء خالد بن الوليد المخزومي ، يكنى أبا سليمان وهو خالد بن الوليد بن المغيرة ...`, 3804 (1/104); chapter `باب : الفاء - من اسمه فضل - معن بن حميد ، عن فضالة`, 820 (18/317); chapter `مسند النساء أزواج رسول الله (ص) - أم سلمة واسمها هند بنت أبي أمية بن حذيفة ... عثمان بن عبد الله بن موهب ، عن أم سلمة`, 764 (23/332); ابن راهويه `مسند إسحاق بن راهويه`, chapter `ما يروي عن أهل الكوفة الشعبي ، ومقسم ، وشقيق وابن القبطية وغيرهم ، عن أم سلمة ، عن رسول الله (ص)`, unnumbered (4/141), text beginning `- أخبرنا`; ابن سعد `الطبقات الكبرى`, chapter `السيرة النبوية الشريفة - ذكر من قال خضب رسول الله (ص)`, unnumbered (1/336); chapter `تتمة : السيرة النبوية الشريفة - القول في وفاة النبي (ص) - حجة الوداع`, unnumbered (2/139); chapter `الطبقة الثالثة من أهل المدينة من التابعين - عمر بن عبد العزيز`, 995 (5/318) (number in the header, 13Harq precedent); chapter `تسمية من نزل البصرة من أصحاب رسول الله (ص) ومن كان بها بعدهم من التابعين وأهل العلم والفقه السابقين الأولين - أنس بن مالك بن النضر بن ضمضم`, 2837 (7/19) (number in the header, same precedent); ابن شبه النميري `تاريخ المدينة`, chapter `ما روي في خضاب النبي (ص)`, unnumbered (2/618) twice; الكسي `المنتخب من مسند عبد بن حميد`, chapter `مسند أنس بن مالك (ر)`, 1271 (2/269); ابن الأثير `أسد الغابة في معرفة الصحابة`, chapter `حرف : الخاء - باب : الخاء والألف - خالد بن الوليد بن المغيرة`, 1399 (2/140), editorial-note (number in the header, same precedent); الألباني `تمام المنة في التعليق على فقه السنة`, no chapter, unnumbered (1/74), editorial-note. Editorial-notes on blocks 10, 11, 12, 13, 15, 16, 17, 18, 19, 20, 21, 22, 39, 40 (14). White spacer dots: 3 `COLOR="#FFFFFF"` occurrences in the original — two are font wrappers around the count digit in the header (no dot text), one is an actual white `.` before block 17's header; all treated as presentation artifacts per the 5Basmalah rule (the dot omitted, documented here). Printed quirks preserved: the repeated number 1305 (blocks 4–5); Quran quotations in parenthesis form in blocks 18/21; `الانسان` without hamza (block 1); the `فى` spelling (block 20); `...` truncations in chapters (blocks 28/30) as printed.

No analysis notes or page-intros on the topic pages. No splits or merges: segment count = block count on both pages. The topic-page nav label `العودة لفهرس المواضيع` (→ `Main16.html`) preserved as printed.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including exact normalized character comparison of texts (each segment reconstructed character-by-character from the fields), the ordered-sequence check, and exact field asserts for scholar/book/chapter/ref/number/editorial; Main18: 25 topics, labels+counts verbatim, sum 167, all link targets verified; Main16 PASS (12 topics, total 261): **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the outer title parentheses, the bottom navigation in the originals, the header numbers (829; 277/2206/995/2837/1399) placed once with a single separator dash in the chapter, the white spacer dot before 2Shar block 17 omitted, and Main18's two-column DOM order rebuilt in logical order 1–25 with the double anchors on topics 24/25 merged (token coverage 1Araq 3,263, 2Shar 4,340). An independent cross-check also passed: Main18 — all 28 original paragraphs accounted for against heading/total/numbers/labels/nav; 1Araq — 21/21 block texts match the original's `<p>` paragraphs (concatenated where the original splits one entry); 2Shar — 40/40. Production `https://kingoflinks.vercel.app/Aqydatona/8ZQ/Main18.html` (5,573 bytes, 25 menu rows, total 167), `Aqydatona/9Tbarrok/1Araq.html` (29,730 bytes, 21 blocks) and `2Shar.html` (42,198 bytes, 40 blocks) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `b78b015a7b9b`, `a29cff4db0e3`, `4943a144b290`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **42/183 → 45/183**; the 8ZQ subsection is complete (26/26 including the index). Next unchecked pages in `tjek.md` order: `Aqydatona/9Tbarrok/3Bosaq.html`, `Aqydatona/9Tbarrok/4Lbas.html`, `Aqydatona/9Tbarrok/5Jsad.html`.

## Aqydatona 9Tbarrok 3Bosaq, 4Lbas, 5Jsad — CLOSED (2026-12-08)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` (browser User-Agent; the server answers 412 without one) and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/9Tbarrok/3Bosaq.htm` (HTTP 200, 70,287 bytes), `4Lbas.htm` (HTTP 200, 31,840 bytes) and `5Jsad.htm` (HTTP 200, 47,154 bytes). The 9Tbarrok index Main16 re-verified PASS (12 topics, total 261; rows 3–5 = 39/15/19 match the pages' printed counts; labels ببصاق ونخامة, بلباس, بموضع الجسد الشريف). No PDF links or images on the originals. HTML commit `aff9dc500097c217fd199b84b85f10a8abe5a4af` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`). Topic-page nav on all three pages: العودة لصفحة البداية + العودة لفهرس المواضيع → `Main16.html` (top and bottom in the originals).

**Count divergences (printed count retained, blocks follow the sources):** 3Bosaq printed 39 but has exactly 38 `<hr>` segments, each with one header and one ref — no segment holds two headers/refs, so no split is justified; the segments with several `- ....` excerpts (incl. block 9 ابن كثير `البداية والنهاية` 6/232 and block 31 الصالحي الشامي 5/45) are overlapping excerpts of the same Hudaybiyyah narration from the same source/page and are kept in one block per the multi-excerpt precedent; printed 39 retained in source-count (the legacy file also has 38 blocks). 5Jsad printed 19 but has 21 segments, each an independent source with its own header/ref; printed 19 retained (the legacy file also has 21 blocks). The verify script asserts for both pages: printed count retained + blocks = source segments (instead of blocks = printed count).

**`Aqydatona/9Tbarrok/3Bosaq.html` (التبرك ببصاق النبي (ص)):** Original printed count `عدد الروايات : ( 39 )` retained; 38 blocks — صحيح البخاري `كتاب الوضوء`, chapter `باب : البزاق والمخاط ونحوه في الثوب`, unnumbered (1/66); صحيح مسلم `كتاب الجهاد والسير`, chapter `باب : غزوة ذي قرد وغيرها`, 1807 (5/189 / 190), editorial-note; أحمد بن حنبل `مسند الامام أحمد بن حنبل`, chapter `مسند العشرة المبشرين بالجنة - مسند أبي إسحاق سعد بن أبي وقاص (ر)`, 1611 (1/185); ابن حجر العسقلاني `الإصابة في تمييز الصحابة`, chapter `الدواعي والعوامل التي توافرت في الصحابة حتى استظهروا القرآن والحديث النبوي الشريف وثبتوا فيهما أولا : عوامل حفظ الصحابة للكتاب والسنة - العامل التاسع`, unnumbered (1/38), editorial-note; الهيثمي `مجمع الزوائد ومنبع الفوائد`, chapter `كتاب التفسير - باب : سورة البقرة`, 10876 (6/322); ابن قدامه `المغني`, chapter `كتاب الصلاة - باب : الصلاة بالنجاسة وغير ذلك مسألة : ما خرج من الانسان أو البهيمة التي لا يؤكل لحمها من بول أوغيره فصل : الخارج من غير السبيلين`, 988 (1/414), editorial-note; الشوكاني `نيل إلأوطار`, chapter `كتاب الطهارة أبواب : المياه - باب : طهارة الماء المتوضأ به`, 4 (1/33), editorial-note, and chapter `كتاب الجهاد والسير - باب : الدعوة قبل القتال`, 3284 (7/274), editorial-note; ابن كثير `البداية والنهاية`, chapter `سنة ست من الهجرة النبوية - غزوة الحديبية - سياق البخاري لعمرة الحديبية`, unnumbered (6/232), editorial-note; chapter `سنة سبع من الهجرة النبوية - غزوة خيبر - وقتها`, unnumbered (6/261), editorial-note; chapter `سنة احدى عشرة من الهجرة فصل : ايراد ما بقي علينا من متعلقات السيرة الشريفة كتاب دلائل النبوة - الدلائل الحسية - فصل : في المعجزات الأرضية`, unnumbered (8/613), editorial-note; ابن كثير `تفسير القرآن العظيم`, chapter `تفسير سورة الفتح : 25 - تفسير قوله تعالى : { هُمُ الَّذِينَ كَفَرُوا وَصَدُّوكُمْ عَنِ الْمَسْجِدِ الْحَرَامِ وَالْهَدْيَ مَعْكُوفًا }`, unnumbered (7/352), editorial-note; ابن كثير `السيرة النبوية`, chapter `ذكر سياق البخاري لعمرة الحديبية`, unnumbered (3/332) and (3/351), editorial-notes; الطبراني `المعجم الكبير`, chapter `باب : السين - عبد الله بن جعفر بن نجيح المدني ، عن أبي حازم`, 5818 (6/152), editorial-note, and chapter `باب : الميم - حمزة بن أبي أسيد ، عن أبيه`, 585 (19/263), editorial-note; الصنعاني `المصنف`, chapter `كتاب المغازي - غزوة الحديبية`, 9720 (5/330), editorial-note; البيهقي `السنن الكبرى`, chapter `كتاب السير - جماع أبواب : السير باب : دعاء من لم تبلغه الدعوة من المشركين وجوبا ودعاء من بلغته نظرا`, 18230 (9/180), editorial-note; ابن أبي شيبة `الكتاب المصنف في الأحاديث والآثار`, chapter `كتاب الفضائل - فضائل علي بن أبي طالب (ر)`, 32096 (6/369); ابن راهويه `مسند إسحاق بن راهويه`, chapter `ما يروى ، عن أبي حازم سلمان الأشجعي ، عن أبي هريرة (ر) عن النبي (ص)`, 219 (1/253); النسائي `السنن الكبرى`, chapter `كتاب المناقب - فضائل علي (ر)`, 8093 and 8095 (7/311); أبو يعلى الموصلي `مسند أبي يعلى`, chapter `مسند علي بن أبي طالب (ر)`, 354 (1/291); ابن حبان `صحيح ابن حبان`, chapter `كتاب السير - باب : الموادعة ، والمهادنة ذكر ما يستحب للامام استعمال المهادنة بينه وبين أعداء الله إذا …` (full chapter verbatim in the file, character-verified), 4872 (11/216), editorial-note, and chapter `كتاب اخباره (ص) عن مناقب الصحابة ، رجالهم ذكر اثبات محبة علي بن أبي طالب (ر)`, 6933 (15/379); الطبري `جامع البيان عن تأويل آي القرآن`, chapter `سورة الفتح : 25 القول في تأويل قوله تعالى : { هُمُ الَّذِينَ كَفَرُوا وَصَدُّوكُمْ عَنِ الْمَسْجِدِ الْحَرَامِ وَالْهَدْيَ مَعْكُوفًا }`, unnumbered (21/296), editorial-note; المتقي الهندي `كنز العمال في سنن الأقوال والأفعال`, no chapter, 36393 (13/123); النسائي `خصائص أمير المؤمنين علي بن أبي طالب (ر)`, chapter `ذكر خصائص أمير المؤمنين علي بن أبي طالب (ر) وذكر صلاته قبل الناس وأنه أول من صلى من هذه الأمة`, 17 (1/42), editorial-note; الصالحي الشامي `سبل الهدى والرشاد في سيرة خير العباد`, chapter `جماع أبواب : صفة جسده الشريف (ص) الباب الثامن : في صفة فمه (ص) وأسنانه وطيب ريقه وبعض الآيات فيه`, unnumbered (2/32), editorial-note; chapter `تتمة : جماع أبواب المغازي التي غزا فيها رسول الله (ص) بنفسه الكريمة الباب الثاني والعشرون : في غزوة الحديبية ذكر قدوم بديل بن ورقاء الخزاعي ورسل قريش على رسول الله (ص)`, unnumbered (5/44) and (5/45), editorial-notes; chapter `جماع أبواب : معجزاته (ص) وأثر يده الشريفة وريقه الطيب غير ما تقدم الباب الرابع : في تبرك أصحابه (ر) بكل شيء منه (ص) أو اتصل به ومحافظتهم على ذلك كله واغتباطهم به وتعظيمهم له (ص)`, unnumbered (10/37), editorial-note; ابن قدامه `الشرح الكبير على متن المقنع`, chapter `باب : الطهارة - مسألة : وإن وجده فيها بطلت وعنه لا تبطل`, unnumbered (1/307), editorial-note; النووي `رياض الصالحين من كلام سيد المرسلين`, chapter `* - باب : في الدلالة على خيروالدعاء إلى هدى أو ضلال`, 175 (1/91), editorial-note (the text continues `3 - ....` after the number); الألباني `إرواء الغليل في تخريج أحاديث منار السبيل`, chapter `كتاب الطهارة الأحاديث من 8 - 26 - 20 : فى حديث صلح الحديبية : وإذا توضأ كادوا يقتتلون على وضوئه`, unnumbered (1/56), editorial-note; ابن عساكر `تاريخ دمشق`, chapter `حرف : العين - علي بن أحمد بن عبد الرحمن`, 4774 (41/219), editorial-note (number in the header and repeated at the text start, placed once in hadith-number per the 13Harq precedent), and chapter `حرف : الميم - مروان بن الحكم بن أبي العاص بن امية`, 7312 (57/227 / 228), editorial-note (same precedent); الخوارزمي `المناقب`, no chapter, 203 (1/170). Editorial-notes on 27 blocks (2, 4, 6–18, 24, 26, 28–37). Printed quirks preserved: `نيل إلأوطار` as printed (blocks 7–8); `ابن قدامه` as printed (blocks 6, 33; the same form as the closed 13IbnQdama); `خيروالدعاء` run together as printed and the chapter opening `* -` (block 34); Quran quotations with `{ }` and full diacritics in chapters (blocks 12, 26); the `فى` spelling (block 35); `أوغيره` (block 6).

**`Aqydatona/9Tbarrok/4Lbas.html` (التبرك بلباس النبي (ص)):** Original printed count `عدد الروايات : ( 15 )` retained; 15 blocks — صحيح مسلم `كتاب اللباس والزينة`, chapter `باب : تحريم استعمال اناء الذهب والفضة على الرجال والنساء`, 2069 (6/140 / 141); أحمد بن حنبل `مسند الامام أحمد بن حنبل`, chapter `باقي مسند الأنصار - حديث أسماء بنت أبي بكر (ر)`, 26402 (6/347 / 348); ابن حجر العسقلاني `الإصابة في تمييز الصحابة`, chapter `كتاب النساء - حرف : الفاء - القسم الأول - فاطمة بنت أسد بن هاشم`, 11588 (8/269) (number in the header and repeated at the text start, placed once per the 13Harq precedent); الشوكاني `نيل الأوطار شرح منتقى الأخبار`, chapter `كتاب اللباس - باب : اباحة يسير ذلك كالعلم والرقعة`, 552 (2/102, footnote 1), editorial-note; الذهبي `سير أعلام النبلاء`, chapter `الصحابة رضوان الله عليهم - فاطمة بنت أسد (ر)`, unnumbered (2/118), editorial-note; الهيثمي `مجمع الزوائد ومنبع الفوائد`, chapter `كتاب المناقب - باب : مناقب فاطمة بنت أسد أم علي بن أبي طالب (ر)`, 15400 (9/256), editorial-note; أبو عوانة `مستخرج أبي عوانة`, chapter `كتاب الحدود بيان اباحة لبس الثوب ، الذي فيه العلم من الحرير ، والثوب المكفوف بالديباج`, 8511 (5/230); الطبراني `المعجم الكبير`, chapter `مسند النساء باب : الألف - عبد الله مولى أسماء ، عن أسماء`, 264 (24/98); البيهقي `السنن الكبرى`, chapter `كتاب صلاة الخوف باب : الرخصة في العلم وما يكون في نسجه قز وقطن أو كتان وكان القطن الغالب`, 6084 (3/383); ابن راهويه `مسند إسحاق بن راهويه`, chapter `ما يروي عن أسماء بنت أبي بكر الصديق عن رسول الله (ص)`, 2248 (5/133), editorial-note; ابن سعد `الطبقات الكبرى`, chapter `ذكر لباس رسول الله (ص) - وما روي في البياض`, unnumbered (1/351), text beginning `- أخبرنا`; المتقي الهندي `كنز العمال في سنن الأقوال والأفعال`, no chapter, 34424 (12/147); ابن الأثير `أسد الغابة في معرفة الصحابة`, chapter `كتاب النساء - حرف : الفاء - 7176 - فاطمة بنت أسد`, 2339 (7/212) — two different printed numbers: 7176 is the entry locator in the header and is preserved in chapter-info as printed; 2339 is the narration number at the text start and stands in hadith-number; each number appears exactly once in its owner field; الصالحي الشامي `سبل الهدى والرشاد في سيرة خير العباد`, chapter `جماع أبواب : سيرته (ص) في لباسه وذكر ملبوساته الباب السادس : في لبسه (ص) الجبة - الثاني : في لبسه (ص) الجبة غير الرومية`, unnumbered (7/297), editorial-note; ابن أبي الحديد `شرح نهج البلاغة`, no chapter, unnumbered (1/14), editorial-note. Editorial-notes on blocks 4, 5, 6, 10, 14, 15 (6). The footnote marker `- الحاشية : 1` (block 4) is placed in ref-info per Guide1's ref-completeness rule. Printed quirks preserved: `اناء` without hamza (block 1); `اباحة` (blocks 4, 7); `عشره`/`الحادى` in the text (block 15).

**`Aqydatona/9Tbarrok/5Jsad.html` (التبرك بموضع الجسد الشريف للنبي (ص)):** Original printed count `عدد الروايات : ( 19 )` retained; 21 blocks — صحيح مسلم `كتاب الفضائل`, chapter `باب : قرب النبي (ع) من الناس وتبركهم به`, 2324 (7/79); النووي `شرح مسلم`, chapter `كتاب الفضائل - باب : قرب النبي (ع) من الناس وتبركهم به`, unnumbered (15/82, footnote 1), editorial-note; أحمد بن حنبل `مسند الامام أحمد بن حنبل`, chapter `أول مسند البصريين - بقية حديث حنظلة بن حذيم (ر)`, 20142 (5/68) (the text's continuation stands outside `<p>` in the original and is captured by the segment extraction); ابن حجر العسقلاني `الإصابة في تمييز الصحابة`, chapter `ذكر بقية : حرف الحاء - تتمة القسم الأول - الحاء بعدها النون - حنظلة بن حذيم بن حنيفة التميمي`, 1860 (2/115), editorial-note (header number repeated at the text start, placed once); الهيثمي `مجمع الزوائد ومنبع الفوائد`, chapter `كتاب الوصايا - باب : فيمن حاف في وصيته`, 7082 (4/210); chapter `كتاب الأدب - باب : قبلة اليد`, 12798 and 12799 (8/42); chapter `كتاب المناقب - باب : ما جاء في حنظلة بن حذيم (ر)`, 16140 (9/408); البيهقي `شعب الإيمان`, chapter `حب النبي (ص) - فصل : في خلق رسول الله (ص) وخلقه`, unnumbered (3/24), text beginning `- قال ثابت`; البيهقي `دلائل النبوة`, chapter `جماع أبواب : صفة رسول الله (ص) باب : ذكر أخبار رويت في شمائله وأخلاقه`, unnumbered (1/331), text beginning `- أخبرنا`; الطبراني `المعجم الأوسط`, chapter `باب : الألف - باب : من اسمه إبراهيم`, 2896 (3/191) (the printed book title الأوسط matches the الطبراني volume rule for volume 3); الطبراني `المعجم الكبير`, chapter `باب : الواو - يحيى بن الحارث الذماري ، عن واثلة`, 226 (22/94); ابن سعد `الطبقات الكبرى`, chapter `تسمية من نزل البصرة من أصحاب رسول الله (ص) ومن كان بها بعدهم من التابعين وأهل العلم والفقه - السابقين الأولين - حذيم بن حنيفة التميمي`, 2930 (7/50 / 51), editorial-note (header number repeated at the text start, placed once); الكسي `المنتخب من مسند عبد بن حميد`, chapter `مسند أنس بن مالك (ر)`, 1272 (2/269); المتقي الهندي `كنز العمال في سنن الأقوال والأفعال`, no chapter, 36998 (13/357 / 358); ابن عساكر `تاريخ دمشق`, chapter `حرف : الميم - مروان أبو عبد الملك الذماري القارئ يلقب مزنة`, 7338 (57/364), editorial-note (same precedent), and chapter `باب : الياء - يحيى بن الحارث أبو عمرو ويقال : أبو عمر الذماري المقرئ`, 8119 (64/107), editorial-note (same precedent); الصالحي الشامي `سبل الهدى والرشاد في سيرة خير العباد`, chapter `جماع أبواب : معجزاته (ص) وأثر يده الشريفة وريقه الطيب غير ما تقدم الباب الثاني : في بركة يده الشريفة (ص) في نبات الشعر والشعر الذي لم ينبت`, unnumbered (10/34), editorial-note; chapter `جماع أبواب : معجزاته (ص) وأثر يده الشريفة وريقه الطيب غير ما تقدم الباب الرابع : في تبرك أصحابه (ر) بكل شيء منه (ص) أو اتصل به ومحافظتهم على ذلك كله واغتباطهم به وتعظيمهم له (ص)`, unnumbered (10/38), editorial-note; chapter `جماع أبواب : معجزاته (ص) باجابة دعواته لأقوام بأشياء فحصلت لهم الباب الرابع والأربعون : في اجابة دعائه (ص) لحنظلة بن حذيم (ر)`, unnumbered (10/214), editorial-note; المزي `تهذيب الكمال في أسماء الرجال`, chapter `باب : الحاء من اسمه حنظلة - حنظلة بن حذيم بن حنيفة المالكي جد الذيال بن عبيد`, 1557 (7/434). Editorial-notes on blocks 2, 4, 13, 16, 17, 18, 19, 20 (8). The footnote marker `- الحاشية : 1` (block 2) is placed in ref-info per Guide1 (the volume reference belongs to ref-info; the marker is preserved, not deleted). White spacer dot: none — the only `#FFFFFF` occurrence is a `background-color` span around real text `(ص) ، قال` in block 12; nothing was omitted (the preanalysis's assumption of a spacer dot is thereby corrected). Printed quirks preserved: `(ع)` in chapters (blocks 1–2); `الابل` without hamza (block 3); `باجابة`/`اجابة` (block 20); `جذيم` in the text (block 18) against `حذيم` in the header.

No analysis notes or page-intros on the three pages. No splits or merges: segment count = block count on all three pages (the 3Bosaq/5Jsad divergences are between the printed count and the segment count, not between segments and blocks).

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including exact normalized character comparison of texts (each segment reconstructed character-by-character from the fields), the ordered-sequence check, and exact field asserts for scholar/book/chapter/ref/number/editorial, with the printed-count-retained asserts for 3Bosaq/5Jsad; Main16 PASS (12 topics, total 261): **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the outer title parentheses, the top and bottom navigation in the originals, the header numbers (4774/7312; 11588; 1860/2930/7338/8119) placed once with a single separator dash in the chapter, and the footnote markers `- الحاشية : 1` moved to ref-info (token coverage 3Bosaq 4,528, 4Lbas 2,115, 5Jsad 3,754). An independent cross-check also passed: 3Bosaq 38/38, 4Lbas 15/15, 5Jsad 21/21 block texts match the original's paragraphs in DOM order (the cross-check also accounts for loose text outside `<p>`, which 5Jsad block 3 has; all header/ref paragraphs accounted). Production `https://kingoflinks.vercel.app/Aqydatona/9Tbarrok/3Bosaq.html` (44,115 bytes, 38 blocks, source-count 39), `4Lbas.html` (20,439 bytes, 15 blocks, source-count 15) and `5Jsad.html` (34,130 bytes, 21 blocks, source-count 19) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `66da30e26f31`, `50c00b6a0cab`, `e44e1bb70fd5`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **45/183 → 48/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/9Tbarrok/6Wdoo.html`, `Aqydatona/9Tbarrok/7Saham.html`, `Aqydatona/9Tbarrok/8Mnbar.html`.

## Aqydatona 9Tbarrok 6Wdoo, 7Saham, 8Mnbar — CLOSED (2026-12-09)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` (browser User-Agent; the server answers 412 without one) and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/9Tbarrok/6Wdoo.htm` (HTTP 200, 44,185 bytes), `7Saham.htm` (HTTP 200, 37,774 bytes) and `8Mnbar.htm` (HTTP 200, 33,280 bytes). The 9Tbarrok index Main16 re-verified PASS (12 topics, total 261, the rows summing to 261; row 6 = ( 21 ), row 7 = ( 18 ), row 8 = ( 16 )). No PDF links or images on the originals. HTML commit `214cc8a256dd6c2f8d9002e0076c557feeed11e0` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`). Topic-page nav on all three pages: العودة لصفحة البداية + العودة لفهرس المواضيع → `Main16.html` (top and bottom in the originals).

**6Wdoo index divergence (preserved as printed):** Main16 prints ( 21 ) for topic 6, while the 6Wdoo page itself prints ( 20 ) and has exactly 20 source segments = 20 blocks. Both numbers are preserved where they stand: the page keeps 20, Main16 keeps row 21 and total 261 (same principle as the known title/label divergences between index and page). The verify asserts page-printed 20 + 20 blocks and Main16 row 21/total 261 unchanged; the divergence is noted here for both pages.

**`Aqydatona/9Tbarrok/6Wdoo.html` (التبرك بفضلة وضوء النبي (ص)):** Original printed count `عدد الروايات : ( 20 )` retained; 20 blocks — صحيح البخاري `كتاب الوضوء`, chapter `باب : التماس الوضوء إذا حانت الصلاة`, 167 (1/50); chapter `باب : استعمال فضل وضوء الناس`, 185 and 186 (1/55); chapter `باب : صب النبي (ص) وضوءه على المغمي عليه`, 191 (1/56 / 57); صحيح مسلم `كتاب الفضائل`, chapter `باب : من معجزات النبي (ص)`, 2279 (7/59); أحمد بن حنبل `مسند الامام أحمد بن حنبل`, chapter `باقي مسند المكثرين - مسند أنس بن مالك (ر)`, 11939 (3/132); الترمذي `سنن الترمذي`, chapter `كتاب المناقب باب : في آيات اثبات نبوة النبي (ص) وما قد خصه الله عز وجل به`, 3631 (5/256 / 257); الإمام مالك `موطأ مالك`, chapter `كتاب الطهارة - باب : جامع الوضوء`, 64 (1/32); النسائي `سنن النسائي`, chapter `كتاب الطهارة - الوضوء من الاناء`, 76 (1/60), and chapter `كتاب المساجد - اتخاذ البيع مساجد`, 701 (1/101); الشوكاني `نيل الأوطار شرح منتقى الأخبار`, chapter `كتاب الطهارة - أبواب : المياه - باب : طهورية ماء البحر وغيرها`, 2 (1/31), editorial-note (number after the editorial marker); ابن كثير `البداية والنهاية`, chapter `سنة احدى عشرة من الهجرة فصل : ايراد ما بقي علينا من متعلقات السيرة الشريفة كتاب دلائل النبوة - الدلائل الحسية - فصل : في المعجزات الأرضية`, unnumbered (8/604), editorial-note; الإمام الشافعي `مسند الشافعي`, chapter `باب : ما خرج من كتاب الوضوء`, unnumbered (1/15), text beginning `- أخبرنا`; الطبراني `المعجم الكبير`, chapter `باب : الميم - عروة ابن الزبير ، عن المسور بن مخرمة`, 13 (20/9), editorial-note; الصنعاني `المصنف`, chapter `كتاب المغازي - غزوة الحديبية`, 9720 (5/330), editorial-note; البيهقي `السنن الكبرى`, chapter `كتاب الطهارة جماع أبواب : الغسل من الجنابة - باب : لا وقت فيما يتطهر به المتوضئ والمغتسل`, 922 (1/297); الطبري `جامع البيان عن تأويل آي القرآن`, chapter `سورة الفتح : 25 القول في تأويل قوله تعالى : { هُمُ الَّذِينَ كَفَرُوا وَصَدُّوكُمْ عَنِ الْمَسْجِدِ الْحَرَامِ وَالْهَدْيَ مَعْكُوفًا }`, unnumbered (21/296), editorial-note (Quran quotation with `{ }` and full diacritics; the diacritics' combining order in the committed file is the original's own codepoints); الطبري `تاريخ الطبري`, chapter `القول في السيرة النبوية - سنه ست من الهجره ذكر الخبر عن عمره النبي (ص) التي صده المشركون فيها عن البيت ، وهي قصه الحديبية`, unnumbered (2/627), editorial-note (two `- ....` parts in one block, because the printed count 20 matches the segment count); ابن حبان `صحيح ابن حبان`, chapter `كتاب السير - باب : الموادعة ، والمهادنة ذكر ما يستحب للامام استعمال المهادنة بينه وبين أعداء الله إذا`, 4872 (11/216), editorial-note (chapter truncated with إذا as printed); السيوطي `الدر المنثور في التفسير بالمأثور`, chapter `سورة الفتح`, unnumbered (7/529), editorial-note (two `- ....` parts in one block). Editorial-notes on blocks 11, 12, 14, 15, 17, 18, 19, 20 (8). Printed quirks preserved: `الاناء` without hamza (blocks 1, 6, 8, 9, 11); `قتيبه` (block 9); `سنه`/`الهجره`/`عمره`/`قصه` (block 18); `يتخنم` (block 20).

**`Aqydatona/9Tbarrok/7Saham.html` (التبرك بسهم النبي (ص)):** Original printed count `عدد الروايات : ( 18 )` retained; 18 blocks — صحيح البخاري `كتاب الشروط`, chapter `باب : الشروط في الجهاد والمصالحة مع أهل الحرب وكتابة الشروط`, 2583 (3/178), editorial-note; أحمد بن حنبل `مسند الامام أحمد بن حنبل`, chapter `أول مسند الكوفيين - حديث المسور بن مخرمة ومروان بن الحكم (ر)`, 18449 (4/328), editorial-note; ابن كثير `البداية والنهاية`, chapter `سنة احدى عشرة من الهجرة فصل : ايراد ما بقي علينا من متعلقات السيرة الشريفة كتاب دلائل النبوة - الدلائل الحسية - فصل في المعجزات الأرضية`, unnumbered (8/613) (no editorial marker; text beginning `- ....`); ابن كثير `تفسير ابن كثير`, chapter `تفسير القرآن العظيم - تفسير سورة الفتح تفسير قوله تعالى : { هُمُ الَّذِينَ كَفَرُوا وَصَدُّوكُمْ عَنِ الْمَسْجِدِ الْحَرَامِ وَالْهَدْيَ مَعْكُوفًا }`, unnumbered (7/347), editorial-note — the header prints both title forms (`ابن كثير - تفسير ابن كثير - تفسير القرآن العظيم - تفسير سورة الفتح…`); the field split follows the header's own dash structure: the first title form in book-title, the rest of the heading chain kept together in chapter-info as printed (same principle as "multiple chapter lines in one header stay together"); all printed tokens preserved in printed order; الصنعاني `المصنف`, chapter `كتاب المغازي - غزوة الحديبية`, 9720 (5/330), editorial-note; البيهقي `السنن الكبرى`, chapter `كتاب الجزية جماع أبواب : الشرائط التي يأخذها الامام على أهل الذمة ، وما يكون منهم نقضا للعهد باب : المهادنة على النظر للمسلمين`, 18807 (9/366), editorial-note; ابن أبي شيبة `الكتاب المصنف في الأحاديث والآثار`, chapter `كتاب المغازي - غزوة الحديبية`, 36855 (7/387), editorial-note; ابن حبان `صحيح ابن حبان`, chapter `كتاب السير - باب : الموادعة ، والمهادنة ذكر ما يستحب للامام استعمال المهادنة بينه وبين أعداء الله إذا`, 4872 (11/216), editorial-note; الطبراني `المعجم الكبير`, chapter `باب : الميم عروة ابن الزبير ، عن المسور بن مخرمة`, 13 (20/9), editorial-note; ابن كثير `السيرة النبوية`, chapter `ذكر سياق البخاري لعمرة الحديبية`, unnumbered (3/330), editorial-note; السيوطي `الدر المنثور في التفسير بالمأثور`, chapter `سورة الفتح`, unnumbered (7/528), editorial-note (text ending `....`); المتقي الهندي `كنز العمال في سنن الأقوال والأفعال`, no chapter, 30154 (10/490) (text beginning and ending with `....`); الألباني `إرواء الغليل في تخريج أحاديث منار السبيل`, chapter `كتاب الطهارة - الأحاديث من 8 - 26 فى حديث صلح الحديبية : وإذا توضأ كادوا يقتتلون على وضوئه`, unnumbered (1/55), editorial-note; ابن عساكر `تاريخ دمشق`, chapter `حرف : الميم - مروان بن الحكم بن أبي العاص بن امية بن عبد شمس بن عبد مناف ...`, 7312 (57/226), editorial-note (number in the header `حرف : الميم 7312 - مروان…` and repeated at the text start, placed once in hadith-number per the 13Harq precedent); الطبري `تاريخ الطبري`, chapter `القول في السيرة النبوية - سنه ست من الهجره ذكر الخبر عن عمره النبي (ص) التي صده المشركون فيها عن البيت ، وهي قصه الحديبية`, unnumbered (2/625), editorial-note; الصالحي الشامي `سبل الهدى والرشاد في سيرة خير العباد`, chapter `تتمة : جماع أبواب المغازي التي غزا فيها رسول الله (ص) بنفسه الكريمة الباب الثاني والعشرون : في غزوة الحديبية ذكر نزول رسول الله (ص) بالحديبية وما وقع في ذلك من الآيات`, unnumbered (5/40), editorial-note; chapter `جماع أبواب آلات حربه (ص) الباب الخامس : في أتراسه وجعبته وسهامه (ص) كان له ثلاثة أتراس`, unnumbered (7/370), editorial-note; chapter `جماع أبواب : معجزاته (ص) في المياه وعذوبة ما كان منها مالحا الباب الأول : في نبع الماء الطهور من بين أصابعه (ص)`, unnumbered (9/449), editorial-note. Editorial-notes on 16 blocks (all except 3 and 12). Printed quirks preserved: the `يتربض`/`يتربص`/`تربضا`/`تربصا` variants as printed (blocks 11, 15, 17, 18); `فى` (block 13); `انكم` without hamza (block 4); the `...` truncation in the chapter (block 14).

**`Aqydatona/9Tbarrok/8Mnbar.html` (التبرك بمنبر النبي (ص)):** Original printed count `عدد الروايات : ( 16 )` retained; 16 blocks. The legacy file (only 1 block) was replaced in full from the original — ابن تيمية `مجموع فتاوي ابن تيمية`, chapter `العقيدة كتاب توحيد الألوهية - رسالة في التوسل والوسيلة الحكاية المكذوبة على مالك في الاستشفاع بالقبر`, unnumbered (1/230), editorial-note — the excerpt text (beginning `- .... وقال نافع`) stays in its block as hadith-text as printed; it is a source segment with its own header/ref/editorial marker, not a standalone argument section without a narration, so no separate analysis block (same treatment as the فتح الباري commentary blocks on 1Araq/2Shar); ابن حجر العسقلاني `فتح الباري شرح صحيح البخاري`, chapter `كتاب الحج - باب : من لم يستلم الا الركنين اليمانيين`, unnumbered (3/380), editorial-note (text beginning `- ( فائدة أخرى ) : استنبط…`, commentary text preserved in the block as printed); أحمد بن حنبل `العلل ومعرفة الرجال`, chapter `الجزء الخامس من كتاب العلل ومعرفة الرجال`, 3243 (2/492) — the word الجزء occurs twice in the segment (the chapter text + the ref marker); one source, one block (segment detection uses the ref pattern and does not double-count); الحاكم النيسابوري `المستدرك على الصحيحين`, chapter `كتاب العلم - كان أبو هريرة يقوم يوم الجمعة إلى جانب المنبر فيحدث`, 374 (1/108); الذهبي `سير أعلام النبلاء`, chapter `الطبقة السابعة - مالك الامام - مولده ونسبه`, unnumbered (8/54), editorial-note, and chapter `الطبقة الثانية عشر - أحمد بن حنبل - نسبه ومولده`, unnumbered (11/212), editorial-note; الشوكاني `نيل الأوطار شرح منتقى الأخبار`, chapter `كتاب المناسك - باب : دخول مكة وما يتعلق بها باب : ما جاء في استلام الحجر الأسود وتقبيله وما يقال حينئذ`, 1959 (5/51, footnote 1), editorial-note (number after the editorial marker; the footnote marker placed in ref-info per Guide1); ابن أبي شيبة `المصنف`, chapter `كتاب الحج - إذا قدم مكة لم ينزل المنزل الذي هاجر منه`, 2553 (4/557) (text beginning `في مس منبر النبي (ص) ، حدثنا…` after the number, preserved as printed); القاضي عياض `الشفا بتعريف حقوق المصطفى`, chapter `القسم الثاني - فيما يجب على الأنام من حقوقه (ص) الباب الرابع : في حكم الصلاة عليه والتسليم وفرض ذلك وفضيلته (ص) الفصل التاسع : في حكم زيارة قبره (ص) وفضيلة من زاره وسلم عليه وكيف يسلم ويدعو`, unnumbered (2/445), editorial-note (three `- ....` parts in one block); محمد الأزهري `شرح الزرقاني على موطأ مالك`, chapter `كتاب الحج - باب : تقبيل الركن الأسود في الاستلام`, unnumbered (0/458), editorial-note (volume 0 as printed); ابن سعد `الطبقات الكبرى`, chapter `السيرة النبوية الشريفة - ذكر منبر رسول الله (ص)`, unnumbered (1/195 / 196) twice (the first text beginning `- أخبرنا`); ابن عساكر `اتحاف الزائر وإطراف المقيم للسائر في زيارة النبي (ص)`, chapter `فصل : ثم يأتي المنبر الشريف ويقف عنده`, unnumbered (1/79), editorial-note; ابن عساكر `تاريخ دمشق`, chapter `حرف : الميم - محمد بن ابراهيم بن الحارث بن خالد بن صخر بن ...`, 6033 (51/192 / 193) — number in the header (`حرف : الميم 6033 - محمد…`), not repeated at the text start (text beginning `- أنبأنا`), placed once in hadith-number (13Harq precedent); السمهودي `وفاء الوفاء بأخبار دار المصطفى`, chapter `الباب الثامن : في زيارة النبي (ص) الفصل الرابع : في آداب الزيارة والمجاورة ، وهي كثيرة`, unnumbered (4/218) (no editorial marker; text beginning `- .... قال ابن حجر العسقلاني`); الصالحي الشامي `سبل الهدى والرشاد في سيرة خير العباد`, chapter `جماع أبواب : زيارته (ص) بعد موته وفضلها - الباب الرابع : في آداب زيارته (ص) - فصل`, unnumbered (12/398) (two `- ....` parts in one block). Editorial-notes on blocks 1, 2, 5, 6, 7, 9, 10, 13 (8). White spacer dots: none — the 5 `#FFFFFF` occurrences are background spans around real text (ص); nothing was omitted. Printed quirks preserved: `جسوا` (block 1) against `حسوا` (block 9); `القرعا` (block 8); `أنظر إلى ابن عمر` (block 11); `عزوجل` run together (block 3); `السوآلات` (block 16); `يعتنا` (block 15); `الشرفيتين` (block 13).

No analysis notes or page-intros on the three pages. No splits or merges: segment count = block count on all three pages.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including exact normalized character comparison of texts (each segment reconstructed character-by-character from the fields), the ordered-sequence check, and exact field asserts for scholar/book/chapter/ref/number/editorial; 6Wdoo: page-printed 20 + 20 blocks; Main16 PASS (12 topics, total 261, row 6 = 21): **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the outer title parentheses, the top and bottom navigation in the originals, the header numbers (7312; 6033) placed once with a single separator dash in the chapter, the footnote marker `- الحاشية : 1` moved to ref-info, and comparison under NFC normalization of the diacritics' combining order (the files carry the original's own codepoints — the chapter texts are derived directly from the originals' header substrings) (token coverage 6Wdoo 2,381, 7Saham 2,047, 8Mnbar 1,770). An independent cross-check also passed: 6Wdoo 20/20, 7Saham 18/18, 8Mnbar 16/16 block texts match the original's paragraphs in DOM order (lxml-itertext extraction, an independent code path; the header numbers 7312/6033 accounted as one extra occurrence in the original). Production `https://kingoflinks.vercel.app/Aqydatona/9Tbarrok/6Wdoo.html` (23,770 bytes, 20 blocks, source-count 20), `7Saham.html` (21,317 bytes, 18 blocks, source-count 18) and `8Mnbar.html` (18,266 bytes, 16 blocks, source-count 16) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `d030a3ea6a84`, `ca1eea0db5cf`, `16803f89c643`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **48/183 → 51/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/9Tbarrok/9Qbr.html`, `Aqydatona/9Tbarrok/10Moqe.html`, `Aqydatona/9Tbarrok/11bwl.html`.

## Aqydatona 9Tbarrok 9Qbr, 10Moqe, 11bwl — CLOSED (2026-12-09)

All three files existed only as legacy conversions and were reconstructed in full from the originals, fetched directly with Python `urllib.request` (browser User-Agent; the server answers 412 without one) and decoded as Windows-1256: `http://kingoflinks.net/Aqydatona/9Tbarrok/9Qbr.htm` (HTTP 200, 35,171 bytes), `10Moqe.htm` (HTTP 200, 13,827 bytes) and `11bwl.htm` (HTTP 200, 38,190 bytes). The 9Tbarrok index Main16 re-verified PASS (12 topics, total 261, the rows summing to 261; row 9 = ( 16 ), row 10 = ( 5 ), row 11 = ( 17 ); labels التبرك بضريح النبي (ص), التبرك بموضع صلاة النبي (ص), التبرك بشرب بول النبي (ص) للتداوي). No PDF links or images on the originals. HTML commit `199ca49599a7de3eae3becd9b437a626cc7a633e` on `main` (backup branch `backup-2026-12-08` untouched at `00a0088`); the first push attempt expired waiting for approval and nothing was pushed, the push was re-run and approved. Topic-page nav on all three pages: العودة لصفحة البداية + العودة لفهرس المواضيع → `Main16.html` (top and bottom in the originals, except 10Moqe where the original has top nav only).

**`Aqydatona/9Tbarrok/9Qbr.html` (التبرك بضريح النبي (ص)):** Original printed count `عدد الروايات : ( 16 )` retained; 16 blocks. The legacy file (only 1 block) was replaced in full from the original — أحمد بن حنبل `مسند الامام أحمد بن حنبل`, chapter `باقي مسند الأنصار - حديث أبي أيوب الأنصاري (ر)`, 23074 (5/422); أحمد بن حنبل `العلل ومعرفة الرجال`, chapter `الجزء الخامس : من كتاب العلل ومعرفة الرجال`, 3243 (2/492) — the word الجزء occurs twice in the segment (the chapter text + the ref marker); one source, one block (text beginning `.... سألته` after the number, as printed); الحاكم النيسابوري `المستدرك على الصحيحين`, chapter `كتاب الفتن والملاحم - ذكر فتنة يهرم فيها الكبير ويربو فيها الصغير`, 8618 (4/515); ابن حجر العسقلاني `فتح الباري شرح صحيح البخاري`, chapter `كتاب الحج - باب : من لم يستلم الا الركنين اليمانيين`, unnumbered (3/380), editorial-note (text beginning `- ( فائدة أخرى ) : استنبط…`, commentary text preserved in the block as printed); الشوكاني `نيل الأوطار شرح منتقى الأخبار`, chapter `كتاب المناسك - باب : دخول مكة وما يتعلق بها باب : طواف القدوم والرمل والاضطباع فيه`, 1959 (5/51), editorial-note (number after the editorial marker); العيني `عمدة القاري شرح صحيح البخاري`, no chapter, unnumbered (9/241), editorial-note; الهيثمي `مجمع الزوائد ومنبع الفوائد`, chapter `كتاب الحج - باب : وضع الوجه على قبر سيدنا رسول الله (ص)`, 5845 (4/2), and chapter `كتاب الخلافة - باب : ولاية المناصب غير أهلها`, 9252 (5/245), editorial-note; الذهبي `سير أعلام النبلاء`, chapter `الطبقة الثانية - الحسن`, unnumbered (4/484), editorial-note; الذهبي `معجم الشيوخ الكبير للذهبي`, chapter `حرف : الألف - الأحمدون أحمد بن عبد المنعم بن أحمد المعمر ركن الدين أبو العباس القزويني الطاوسي الصوفي`, unnumbered (1/73), editorial-note; الصالحي الشامي `سبل الهدى والرشاد في سيرة خير العباد`, chapter `جماع أبواب : زيارته (ص) بعد موته وفضلها الباب الرابع : في آداب زيارته (ص) - فصل`, unnumbered (12/398), editorial-note; ابن مفلح `المقصد الأرشد في ذكر أصحاب الامام أحمد`, chapter `حرف : الميم - من اسمه محمد`, 866 (2/342), editorial-note (number after the editorial marker); السمهودي `وفاء الوفاء بأخبار دار المصطفى`, chapter `الباب الثامن : في زيارة النبي (ص) - الفصل الرابع : في آداب الزيارة والمجاورة ، وهي كثيرة`, unnumbered (4/218), editorial-note; ابن عساكر `تاريخ دمشق`, chapter `حرف : الميم - مروان بن الحكم بن أبي العاص بن امية بن عبد شمس ...`, 7312 (57/249), editorial-note — number in the header (`حرف : الميم 7312 - مروان…`), not repeated at the text start, placed once in hadith-number (13Harq precedent); the text preserves the `( (ص) )` double parenthesis as printed; حسن بن علي السقاف `البشارة والاتحاف`, no chapter, unnumbered (1/54) (the text cites `( سير اعلام النبلاء ) 4 / 484 )` with the unbalanced parenthesis as printed); محمود سعيد ممدوح `رفع المنارة`, no chapter, unnumbered (1/190) — the text cites أحمد `( 5 / 422 )` and الحاكم `( 4 / 515 )` inside the text; the citations stay in the text, the block's own ref is (1/190). Editorial-notes on blocks 4, 5, 6, 8, 9, 10, 11, 12, 13, 14 (10). White spacer characters: 8 `color="#FFFFFF"` elements (6×`.` + 2×`>` via `&gt;`) — all are spacer characters (segment starts on blocks 2, 4, 9, 11, 16; one before the editorial marker on block 8; one before `- ....` and one before the bottom nav on block 16); none surrounds real text, all omitted and documented here per the 5Basmalah rule. Printed quirks preserved: `عزوجل` run together (block 2); `لايشرع` (block 9); `مايصنع` run together (block 7); `ثنا : كل عبد الملك` (block 16) as printed.

**`Aqydatona/9Tbarrok/10Moqe.html` (التبرك بموضع صلاة النبي (ص)):** Original printed count `عدد الروايات : ( 5 )` retained; 5 blocks — صحيح البخاري `كتاب الصلاة`, chapter `أبواب استقبال الثقبلة - باب : المساجد في البيوت`, 415 (1/109 / 110), editorial-note (number after the editorial marker; الثقبلة preserved as printed); صحيح البخاري `كتاب الأطعمة`, chapter `باب : الخزيرة`, 5086 (6/202); أحمد بن حنبل `مسند الامام أحمد بن حنبل`, chapter `أول مسند المدنيين (ر) - حديث عتبان بن مالك (ر)`, 16047 (4/44), editorial-note (number after the editorial marker); ابن ماجه `سنن ابن ماجه`, chapter `كتاب المساجد والجماعات - باب : المساجد في الدور`, 754 (1/249); النسائي `سنن النسائي`, chapter `كتاب الإمامة - الجماعة للنافلة`, 844 (2/105). Editorial-notes on blocks 1 and 3 (2). White spacer dots: 3 (segment starts on blocks 2, 3, 5), omitted per the established rule. Printed quirks preserved: `الثقبلة` (block 1); `مجة مجها` (block 4); `السيول لتحول` (block 5) as printed.

**`Aqydatona/9Tbarrok/11bwl.html` (التبرك ببول النبي (ص) للتداوي):** Original printed count `عدد الروايات : ( 17 )` retained; 17 blocks. The page title التبرك ببول النبي (ص) للتداوي against the index's التبرك بشرب بول النبي (ص) للتداوي — each form preserved as printed — الحاكم النيسابوري `المستدرك على الصحيحين`, chapter `كتاب معرفة الصحابة (ر) - شرب أم أيمن بول النبي وأثره`, 6996 (4/63); الشوكاني (no book title printed), chapter `كتاب الطهارة - أبواب : أحكام التخلي - باب : البول في الأواني للحاجة`, unnumbered (1/114, footnote `- الحاشية رقم : 1`), editorial-note — the header prints only `الشوكاني - كتاب الطهارة - أبواب : أحكام التخلي - باب : البول في الأواني للحاجة`; no book title is printed, so book-title is omitted (no title invented) and the whole heading chain stands together in chapter-info as printed; the footnote marker `- الحاشية رقم : 1` placed in ref-info per Guide1 with its wording preserved; القاضي عياض `الشفا بتعريف حقوق المصطفى`, chapter `القسم الأول : في تعظيم العلي الأعلى لقدر هذا النبي المصطفى (ص) قولا وفعلا الباب الثاني : في تكميل الله تعالى له المحاسن خلقا وخلقا وقرانه جميع الفضائل الدينية والدنيوية فيه نسقا - الفصل الثالث نظافته (ص)`, unnumbered (1/155), editorial-note; ابن كثير `البداية والنهاية`, chapter `سنة احدى عشرة من الهجرة - إماؤه عليه الصلاة والسلام`, unnumbered (8/286), editorial-note; ابن كثير `السيرة النبوية`, chapter `باب : ذكر عبيده عليه السلام وإمائه وذكر خدمه وكتابه وأمنائه`, unnumbered (4/643 / 644), editorial-note; الأصبهاني `معرفة الصحابة`, chapter `النساء - سائر الصحابيات (ر) - باب : الياء - بركة الحيشية`, unnumbered (6/3277), editorial-note (الحيشية in the header against الحبشية in the text, both as printed); الطبراني `المعجم الكبير`, chapter `مسند النساء باب : من يعرف من النساء بالكنى لمن لم ينته إلينا أسماؤهن ممن لهن صحبة ... أم أيمن أم أسامة بن زيد مولاة رسول الله (ص) ...`, 230 (25/89); المتقي الهندي `كنز العمال في سنن الأقوال والأفعال`, no chapter, 32256 (11/478); ابن الأثير `أسد الغابة في معرفة الصحابة`, chapter `كتاب النساء - حرف : الباء - بركة الحبشية`, 6770 (7/35), and chapter `الكنى من النساء الصحابيات - أم أيمن مولاة رسول الله (ص)`, 7371 (7/290) — number in the header and repeated at the text start, placed once in hadith-number (13Harq precedent); ابن حجر العسقلاني `الإصابة في تمييز الصحابة`, chapter `كتاب النساء - حرف : الباء الموحدة - القسم الأول - بركة الحبشية`, 10922 (8/47) — same precedent; العيني `عمدة القاري شرح صحيح البخاري`, chapter `كتاب الوضوء - باب : الماء الذي يغسل به شعر الانسان`, unnumbered (3/35), editorial-note; الحلبي `السيرة الحلبية`, chapter `باب : ذكر مغازيه (ص) - غزوة أحد`, unnumbered (2/319), editorial-note; الشربيني `مغني المحتاج إلى معرفة معاني ألفاظ المنهاج`, chapter `كتاب الطهارة - باب : النجاسة`, unnumbered (1/233), editorial-note; الطبري `المنتخب من ذيل المذيل`, no chapter, unnumbered (1/112) (text beginning `- أم أيمن مولاة رسول الله (ص) : حدثني…` as printed; فليح العنزي in the text against نبيح elsewhere, preserved); المقريزي `إمتاع الأسماع بما للنبي من الأحوال والأموال والحفدة والمتاع`, chapter `فصل : في ذكر القدح الّذي كان يوضع تحت السرير ليبول فيه`, unnumbered (7/111 > 113), editorial-note (the page ref with `>` preserved as printed); الصالحي الشامي `سبل الهدى والرشاد في سيرة خير العباد`, chapter `جماع أبواب : معجزاته (ص) وأثر يده الشريفة وريقه الطيب غير ما تقدم الباب الرابع : في تبرك أصحابه (ر) بكل شيء منه (ص) أو اتصل به ومحافظتهم على ذلك كله واغتباطهم به وتعظيمهم له (ص)`, unnumbered (10/40), editorial-note. Editorial-notes on blocks 2, 3, 4, 5, 6, 12, 13, 14, 16, 17 (10). No white spacer characters. Printed quirks preserved: `لا ييجعن`/`لا ييجع` (blocks 2, 10); `الانسان` without hamza (block 12); `الّذي` with shadda (block 16); `أبي يعلى` (block 17) as printed.

No analysis notes or page-intros on the three pages. No splits or merges: segment count = block count on all three pages.

**Post-commit aftercheck:** Originals re-fetched and compared against the committed `main` files (content, field ownership, source-block boundaries, numbers, order) with full segment coverage, including exact normalized character comparison of texts (each segment reconstructed character-by-character from the fields), the ordered-sequence check, and exact field asserts for scholar/book/chapter/ref/number/editorial; Main16 PASS (12 topics, total 261, rows 9–11 = 16/5/17): **PASS, zero unexplained mismatches** beyond whitespace/bidi normalization, the separator dashes at field boundaries, the outer title parentheses, the top and bottom navigation in the originals, the header numbers (7312; 7371/10922) placed once with a single separator dash in the chapter, the footnote marker `- الحاشية رقم : 1` moved to ref-info, the white spacer characters omitted (8 on 9Qbr, 3 on 10Moqe), and comparison under NFC normalization of the diacritics' combining order (the files carry the original's own codepoints) (token coverage 9Qbr 2,242, 10Moqe 937, 11bwl 2,593). An independent cross-check also passed: 9Qbr 16/16, 10Moqe 5/5, 11bwl 17/17 block texts match the original's paragraphs in DOM order (lxml-itertext extraction, an independent code path; the header numbers 7371/10922 accounted as one extra occurrence in the original). Production `https://kingoflinks.vercel.app/Aqydatona/9Tbarrok/9Qbr.html` (21,457 bytes, 16 blocks, source-count 16), `10Moqe.html` (8,808 bytes, 5 blocks, source-count 5) and `11bwl.html` (23,996 bytes, 17 blocks, source-count 17) returned HTTP 200 byte-identical to the committed files (SHA-256 prefixes `c94768630f7c`, `b5b908c99911`, `fd7b37f4e9ac`); production `modern.css` HTTP 200 (15,877 bytes). Decision: mark all three `[x]`; Aqydatona advances **51/183 → 54/183**. Next unchecked pages in `tjek.md` order: `Aqydatona/9Tbarrok/12Baqi.html`, `Aqydatona/9Tbarrok/Main16.html`, `Aqydatona/10Twassol/1Adam.html`.
