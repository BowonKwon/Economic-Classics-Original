# 데이터 · Data

두 파일 모두 UTF-8 CSV 이고, 첫 줄이 칸 이름이다. 사이트의 표와 그림이 이 파일에서 만들어진다. · Both files are UTF-8 CSV with a header row. The site's table and chart are built from them.

## `myths.csv` — 통념 대 원문 70줄 · 70 common claims against the original

| 칸 · Column | 뜻 · Meaning |
|---|---|
| `page` | 면 이름(사이트 주소의 마지막 부분, 예: `ricardo`) · Page slug (last part of the page address, e.g. `ricardo`) |
| `no` | 그 면 「통념 대 원문」 표의 줄 번호 · Row number in that page's table |
| `myth` | 통념(한국어) · The common claim (Korean) |
| `myth_en` | 통념(영어) · The common claim (English) |
| `verdict` | 판정 기호: ✅ 원문과 맞다 · ⚠️ 일부만 맞거나 원문의 한정이 빠졌다 · ❌ 원문과 반대이거나 원문에 근거가 없다 · ❓ 이 면의 자료로는 판정하지 않는다 · Verdict: ✅ agrees with the original · ⚠️ partly right, or drops a qualification · ❌ contrary to the original, or without basis in it · ❓ not judged from this page's materials |
| `pages` | 판정에 쓴 원문의 주요 위치(한국어 표기) · Main locations in the original used for the verdict (Korean notation) |
| `pages_en` | 같은 위치(영어 표기) · The same locations (English notation) |

판정은 각 면이 읽은 판과 범위 안의 문언에 대한 것이다. 원문 인용과 판 대조는 각 면의 표에 있다. · Each verdict concerns the wording within the edition and range that the page read; the quotations and edition comparisons are in each page's table.

## `timeline.csv` — 연대표 · Timeline

| 칸 · Column | 뜻 · Meaning |
|---|---|
| `kind` | `life` 생몰 · `first` 이 사이트가 읽은 저작의 초판 · `compared` 대조한 다른 판·책 · `base` 초판이 아닌 판을 기준 본문으로 삼은 경우 · `life` lifespan · `first` first edition of the work read · `compared` another edition or book compared · `base` a non-first edition used as the base text |
| `author` | 저자 식별자 · Author key |
| `author_ko`, `author_en` | 저자 이름 · Author's name |
| `page` | 해당 면 이름(생몰 줄은 비어 있다) · Page slug (empty for lifespan rows) |
| `year`, `year_end` | 연도. 생몰 줄은 태어난 해와 죽은 해 · Year; for lifespan rows, the years of birth and death |
| `label_ko`, `label_en` | 그림에 붙는 이름 · Label shown on the chart |
| `source` | 근거(전거 레코드 번호, 스캔 식별자와 표제면 연도 등) · Basis (authority record numbers, scan identifiers and title-page years, etc.) |

라이선스: CC BY-NC 4.0 (저장소의 `LICENSE.md`). · License: CC BY-NC 4.0 (see `LICENSE.md` in the repository).
