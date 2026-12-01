# Programs List: Degree Links (Pseudocode)

A filterable list of every program offered at the university. One row per program from the
**Majors/Minors/Programs (RWD)** content type. Each row has a title, a "Degrees Offered" line,
and one link per degree type the program offers (Minor, Micro, Major, Grad). Each link goes
to that degree's detail page.

```
Adolescence Education: Biology                                 [Major] [Grad]
DEGREES OFFERED: B.A., M.S.T.

History                                               [Minor] [Major] [Grad]
DEGREES OFFERED: MINOR, B.A., M.A.

Teaching English to Speakers of Other Languages (TESOL)  [Micro] [Major] [Grad]
DEGREES OFFERED: MICROCREDENTIAL, B.A., M.S.ED.
```


---

## The rule


1. **The degree type decides how the link is built.** Every major's value has the same format, every minor's has the same format, and so on. Each type has exactly one way to build its link, so the code never inspects a value to work out its format.
2. **An override field handles the exceptions within a type.** If it's filled in, it replaces the normal value for that one record.



| Type | Normal field | How it's built | Override field |
|----|----|----|----|
| Major | `urlTitle` (+ `urlSection`?) | Relative path to the URL-mapped detail page | `alternateUrl` |
| Minor | `apiMinor` | Program code → API-backed detail page | `overrideApiUrl` |
| Grad | `apiGradProgram` | Program code → API-backed detail page | `url` |
| Micro | `microcredentialUrl` | Direct link, used as-is | none |

Field-name traps:

* The grad override's variable is just `url`, while the minor's is `overrideApiUrl`. They do
  the same job but have different names.
* `catalogUrl` is labeled "Catalog Program Code", so it probably holds a code, not a URL.
  Don't put it in an `href` without checking.
* `transferPlanningSheetUrl` and `primaryDepartmentUrl` are separate links on the major.
  They aren't the degree link.
* `advisementPath` is a Radio (read `.selectValue`). `typeOfMajors` is a Category field
  (loop over it, read `.categoryName`).


---

## Pseudocode

### Config

```
// One template per type. Every record of a type uses its pattern.
MAJOR_PATTERN = "/academics/{urlSection}/{urlTitle}"   // TODO: real URL Map Pattern
MINOR_PATTERN = "/academics/minor?code={code}"          // TODO: page that renders a minor from the API
GRAD_PATTERN  = "/graduate/program?code={code}"         // TODO: page that renders a grad program from the API

// Display order matches the design: Minor, Micro, Major, Grad
DEGREE_KEYS      = ["minor",       "micro",           "major",       "grad"]
DEGREE_LABELS    = ["Minor",       "Micro",           "Major",       "Grad"]
DEGREE_A11Y      = ["minor",       "microcredential", "major",       "graduate program"]
DEGREE_RESOLVERS = [resolveMinor,  resolveMicro,      resolveMajor,  resolveGrad]
```

### Resolvers (one per degree type)

Each one returns `{ href, usedOverride }`, or `null` if the program doesn't offer that degree.

```
function resolveMajor(p):
    if notBlank(p.alternateUrl): return { href: p.alternateUrl, usedOverride: true }
    if notBlank(p.urlTitle):
        return { href: fill(MAJOR_PATTERN, urlSection = p.urlSection, urlTitle = p.urlTitle),
                 usedOverride: false }
    return null

function resolveMinor(p):
    if notBlank(p.overrideApiUrl): return { href: p.overrideApiUrl, usedOverride: true }   // see open question 1
    if notBlank(p.apiMinor):
        return { href: fill(MINOR_PATTERN, code = urlEncode(p.apiMinor)), usedOverride: false }
    return null

function resolveGrad(p):
    if notBlank(p.url): return { href: p.url, usedOverride: true }                        // see open question 1
    if notBlank(p.apiGradProgram):
        return { href: fill(GRAD_PATTERN, code = urlEncode(p.apiGradProgram)), usedOverride: false }
    return null

function resolveMicro(p):
    if notBlank(p.microcredentialUrl): return { href: p.microcredentialUrl, usedOverride: false }
    return null
```

### New tab or same tab

Decided per type, not by inspecting the URL. Overrides are the one exception: they can point
anywhere, so check those.

```
function opensNewTab(type, href, usedOverride):
    if usedOverride: return href starts with "http" AND not contains "cortland.edu"
    return type == "micro"        // TODO: set this to whatever is true for microcredential links
```

### "Degrees Offered" text

Built in the same loop as the links, so it comes out in the same order: "Minor, B.A., M.A.".

```
function degreesOfferedText(p, key):
    if key == "minor": return ["Minor"]
    if key == "micro": return ["Microcredential"]
    if key == "major": return categoryNames(p.typeOfMajors)   // e.g. ["B.A."] or ["B.A.", "B.S."]
    if key == "grad":  return gradCredentialNames(p)          // e.g. ["M.S.T."]; see open question 2
    return []
```

### Building and rendering the list

```
programs = pull all "+contentType:<MajorsMinorsPrograms var> +live:true", sort by score
sort programs A-Z by title (in code, not in the query)

for each p in programs:
    links   = []
    offered = []

    for i in 0..3:
        r = DEGREE_RESOLVERS[i](p)
        if r == null: continue
        links.add({ key:   DEGREE_KEYS[i],
                    label: DEGREE_LABELS[i],
                    a11y:  DEGREE_A11Y[i],
                    href:  r.href,
                    newTab: opensNewTab(DEGREE_KEYS[i], r.href, r.usedOverride) })
        offered.addAll(degreesOfferedText(p, DEGREE_KEYS[i]))

    if links is empty: skip p

    render:
      <li class="program-row" data-types="{join(links.key, ' ')}" ...other filter attrs>
        <h3>{p.title}</h3>
        <p class="degrees-offered">Degrees offered: {join(offered, ", ")}</p>
        <div class="degree-links">
          for each l in links:
            <a class="degree-btn degree-btn--{l.key}" href="{l.href}"
               [if l.newTab: target="_blank" rel="noopener"]>
              {l.label}<span class="visually-hidden"> – {p.title} {l.a11y}</span>
            </a>
        </div>
      </li>
```

Rendering notes:

* **Use** `<a>` elements, not `<button>`. They navigate to another page, and links show
  their URL on hover and let people open them in a new tab.
* **Keep the hidden text inside each link.** Without it, a screen reader's list of links is
  just "Major, Grad, Major, Grad…" repeated many times. With it, each one reads as, for
  example, "Major – History major". Bootstrap 5 already includes `.visually-hidden`.
* **Use one class per degree type** (`degree-btn--minor`, `--micro`, `--major`, `--grad`)
  for the colors.
* **Filtering:** `data-types` on each row lets a "has a minor" filter be a one-line check in
  JavaScript (`row.dataset.types.split(' ').includes('minor')`).


---

## Velocity translation notes

This dotCMS instance has some quirks that affect how the pseudocode above gets written:

* **No map literals.** `#set($x = {"k": v})` blanks the whole page with no error. Hold each
  row's links in parallel lists (`$linkKey`, `$linkHref`, `$linkNewTab`) and reset them at
  the top of each program with `#set($linkKey = [])`.
* **No functions that return values.** Write each resolver as an `#if/#elseif` chain that
  sets `$href` and `$usedOverride`. Reset both before every resolver, or the previous
  program's value carries over:

  ```velocity
  #set($href = "")
  #set($usedOverride = false)
  #if("$!p.alternateUrl" != "")
    #set($href = $p.alternateUrl)
    #set($usedOverride = true)
  #elseif("$!p.urlTitle" != "")
    #set($href = "/academics/$!p.urlSection/$!p.urlTitle")
  #end
  #if($href != "")
    #set($ok = $linkKey.add("major"))
    #set($ok = $linkHref.add($href))
    ...
  #end
  ```
* `$!` hides typos. A misspelled variable looks exactly like an empty field. Before
  building, pull one record through the REST API and confirm the exact variable names,
  especially `url` and `overrideApiUrl`.
* **Sorting:** `$dotcontent.pull()` sort-by-field comes back empty in this instance. Sort by
  `score` and do the A-Z sort in Velocity or JavaScript.
* **No** `$foreach.count`. Use your own counter (`#set($i = $i + 1)`), for example to skip
  the `", "` before the first item in the "Degrees Offered" line.
* **Hyphens:** never put a hyphen directly against a reference (`"$!a-$!b"`); this engine
  reads it as part of the variable name. Put spaces on both sides.
* **Don't do math inside** `.get()` or `[...]` (`$list.get($i - 1)`). `#set` the index to its
  own variable first.
* `.add()` prints `true` unless you capture it: `#set($ok = $list.add(...))`.
* **Testing:** check on the live URL with view-source, not in the editor preview.


---

## Open questions


1. **What do the "Override API URL" fields replace?** (`url` on the Graduate tab,
   `overrideApiUrl` on the Minor tab.) Two possible readings, with different code:
   * **The page people land on.** The override is the link itself. That's what the
     pseudocode above assumes.
   * **The API endpoint the detail page fetches from.** People still land on the normal
     detail page, and the override is passed along for that page to use, for example
     `fill(GRAD_PATTERN, ...) + "&api=" + urlEncode(p.url)`. In that case the list page
     never links to the override directly.

   The field label "Override API URL" makes the second reading more likely. Check with
   whoever designed the content type.
2. **Where do the grad abbreviations (M.A., M.S.T., M.S.Ed.) come from?** The content type
   has no field for them. If they come from the grad API, the list makes one API call per
   grad program on every page load. A text field on the Graduate tab (for example
   `gradCredential`) avoids that.
3. **Does** `typeOfMajors` hold "B.A." and "B.S." as category names? If the names are spelled
   out ("Bachelor of Arts"), the line needs a mapping to the short forms. Use the category
   key, or two parallel lists, since this engine doesn't support map literals.
4. **The real pattern for each type.** Fill in the three `TODO` patterns from one known-good
   record per type. If one record of a type works, the rest will too.
5. **Microcredentials have no override field.** That's fine as long as `microcredentialUrl`
   holds a full link used as-is. If microcredentials ever need the code-plus-pattern setup
   that minors and grads use, they'll need an override field added.
6. **The link for joint programs.** Exercise Science B.S. / Doctor of Physical Therapy 3+3
   has only a Major link. It probably needs `alternateUrl` set so it doesn't fall back to a
   built URL that may not exist.


