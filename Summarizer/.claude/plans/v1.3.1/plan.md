# Summarizer v1.3.1 — 구현 계획 (Plan)

> `research.md`(사용자 작성)의 목표사항을 기준으로 작성한 구현 계획이다.
> 각 스토리는 `[신규]` 태그로 표시되며, 작업 진행 시 `[진행]` / `[완료]`로 갱신한다.

---

## 분석 요약

### 현재 구조 (v1.3.0 기준)

`MessageConverter.cs`의 관련 흐름은 다음과 같다.

- `Convert()`가 시간 표시(`오전/오후HH:mm`) 단위로 대화를 문단으로 나누고, 문단마다 `ConvertCategorizedText()`를 호출한 뒤 `string.Join(" / ", convertedTexts)`로 이어 붙인다.
- `ConvertCategorizedText()`는 발신자가 직원(`님이 보냄 보낸 메시지 가이드`)이면 `ConvertStaffText()`, 손님이면 `ConvertCustomerText()`를 호출한다.
- `ConvertStaffText()`는 줄 단위(`SplitTextContents()`)로 `ApplyReplaceMessages()`를 적용하고 `builder.Append()` 후 **줄 인덱스가 마지막이 아니면 무조건 `" / "`를 덧붙인다.**
  - 치환 결과가 빈 문자열/공백이어도 구분자는 그대로 붙으므로 `A /  / B`, 또는 마지막 줄이 비면 `A / ` 처럼 결과가 남는다. (목표 1의 원인)
  - 또한 문단 전체의 결과가 빈 문자열이어도 `convertedTexts`에 그대로 추가되어 문단 사이에 `/ /`가 생긴다.
- `ConvertCustomerText()`는 `SummarizeTextContents()`로 `formMessages` 레이블을 제거한 뒤 이어 붙인다. 레이블만 있고 값이 없는 항목(예: `상담부위 -`)은 빈 문자열이 되어 이어 붙이기에서 건너뛴다. (구현 중 확인: 건너뛰기가 구분자 추가보다 앞에 있어 중간의 빈 항목은 흔적 없이 사라지고, 마지막 항목이 빈 경우에만 끝에 `/`가 남는다.) 이 동작은 변경하지 않는다.
- `SummarizeTextContents()`는 줄마다 **처음으로 매칭되는 `formMatcher` 하나만** 적용하여 매칭 부분을 `string.Empty`로 치환한다.
- `AppSettings.FormMessages` 기본값은 `AppSettings.cs`와 `AppSettings.json` 두 곳에 동일하게 9건이 있고, 그중 `첫\s*수술\s*or\s*재\s*수술\s*\(\s*재\s*수술일?\s*경우\s*마지막\s*수술\s*시기\s*\)\s*-\s*`가 목표 3의 변경 대상이다.
- `AppSettings.FormMessages`는 `string[]`이며 `regex:` 접두어로 정규표현식 여부를 구분한다. 항목 하나에 별도 옵션을 붙일 수 없는 구조다.

### 변경 필요 사항

| 목표 | 현재 | 변경 방향 |
|------|------|-----------|
| 1. 직원 메시지 빈 변환 결과 생략 | 빈 결과에도 `" / "` 유지 | 줄 결과와 문단 결과를 **이어 붙이기 전에** 빈/공백 검사 후 제외. 손님 메시지는 미적용 |
| 2. `남겨주시면 확인 후 예약 도와드리겠습니다~ ^^` 제거 | 변환 대상에 그대로 남음 | 해당 멘트를 제거하되, 제거 후 남는 것이 없으면 **항목 자체를 결과에서 제외** |
| 3. 첫수술 / 재수술 형식 변경 | `첫수술or 재수술 (재수술일경우 마지막 수술시기 ) - ` 1항목 | `첫수술or 재수술 - ` + `재수술일경우 마지막 수술시기와 수술하셨던 방법 - ` 2항목으로 `formMessages` 변경 |
| 4. 재수술 항목의 값이 공백/`x`/`X`이면 제거 | 레이블만 제거되고 값(`x`)이 남음 | 이 항목만 값이 공백/`x`/`X`이면 항목 자체를 결과에서 제외. 다른 항목은 기존 동작 유지 |

목표 3은 `formMessages` 기본값 교체(v1.2.5의 정규표현식 방식 그대로)로 처리한다. 목표 2, 4는 모두 "패턴에 매칭되는 부분을 제거하고, 남은 텍스트가 비어 있거나 `x`/`X`이면 항목 자체를 제외한다"는 하나의 규칙으로 표현된다. 이 규칙을 **기존 `formMessages`와 분리된 신규 설정 `omitFormMessages`** 로 제공하는 방안으로 설계한다. (사용자 승인 완료)

---

## Story 1 — 직원 메시지의 빈 변환 결과 생략

### [신규] 1-1. `ConvertStaffText()` 이어 붙이기 방식 변경

줄별 변환 결과를 `List<string>`에 모은 뒤 `string.Join(" / ", ...)`로 결합한다. 빈 문자열/공백 문자열(`string.IsNullOrWhiteSpace`)인 결과는 목록에 넣지 않는다.

```csharp
List<string> convertedLines = [];
foreach (var splitText in splitTexts)
{
    var currentText = splitText;
    // ... 기존 전화번호 / 생년월일 표준화
    currentText = ApplyReplaceMessages(currentText);

    if (!string.IsNullOrWhiteSpace(currentText))
        convertedLines.Add(currentText);
}

if (ReservationRegex().IsMatch(splitTexts[^1]))
    convertedLines.Add($"{settings.ReservationConfirmMessage} // {settings.StaffName}");

return string.Join(" / ", convertedLines);
```

- 변환 결과가 비어 있지 않은 줄의 출력은 기존과 동일하다. (구분자 `" / "`, 예약 확인 문구 형식 `... / {확인문구} // {직원명}` 유지)
- 모든 줄이 비면 `string.Empty`를 반환한다. (예약 확인 문구 조건에 해당하면 그 문구만 남는다.)
- 각 줄의 앞뒤 공백은 기존과 동일하게 자르지 않는다. (검사에만 `IsNullOrWhiteSpace` 사용)

### [신규] 1-2. `Convert()`에서 빈 직원 문단 생략

`ConvertCategorizedText()`에 `out bool isStaffMessage`를 추가하여 직원 문단 여부를 알린다. `Convert()`는 **직원 문단이면서 결과가 빈/공백 문자열인 경우** `convertedTexts`에 추가하지 않는다. 손님 문단은 결과와 무관하게 기존대로 처리한다.

- 첫 문단(시간 표시 없는 최초 화자)과 이후 문단, 두 호출 지점 모두에 적용한다.
- 직원 문단을 생략해도 `customerName` 추출은 손님 문단에서만 이루어지므로 영향이 없다.
- 모든 문단이 생략되어 `convertedTexts`가 비면 기존대로 빈 문자열을 반환한다.

---

## Story 2 — `formMessages` 첫수술 / 재수술 항목 형식 변경 (목표 3)

### [신규] 2-1. 기본값 정규표현식 설계

기존 1건을 2건으로 교체한다. 기존 항목의 위치(5번째)에 그대로 두 항목을 연이어 배치한다. v1.2.5와 같은 방식으로 `-` 앞뒤 공백과 복합명사 띄어쓰기를 `\s*`로 허용한다.

| 구분 | 값 (C# verbatim 표기) |
|------|----------------------|
| 삭제 | `regex:첫\s*수술\s*or\s*재\s*수술\s*\(\s*재\s*수술일?\s*경우\s*마지막\s*수술\s*시기\s*\)\s*-\s*` |
| 추가 | `regex:첫\s*수술\s*or\s*재\s*수술\s*-\s*` |
| 추가 | `regex:재\s*수술일?\s*경우\s*마지막\s*수술\s*시기\s*와\s*수술\s*하셨던\s*방법\s*-\s*` |

- 첫 번째 추가 패턴은 `첫수술or 재수술` 바로 뒤에 `-`가 오는 줄만 매칭한다. 두 번째 줄(`재수술일경우 …`)은 `첫수술or`로 시작하지 않으므로 서로 겹치지 않는다.
- 두 번째 추가 패턴은 Story 3의 `omitFormMessages` 기본값과 **같은 레이블**을 가리킨다. (`omitFormMessages`를 비워도 레이블 제거는 `formMessages`가 담당하도록 두 곳 모두에 둔다.)

### [신규] 2-2. `AppSettings.json` / `AppSettings.cs` 수정

- `Summarizer.App/AppSettings.json`의 `formMessages`를 9건 → 10건으로 교체한다. (JSON 이스케이프 `\\s`)
- `Summarizer.Core/AppSettings.cs`의 `FormMessages` 기본값도 동일하게 교체한다. 두 위치의 값은 정확히 일치해야 한다.
- 설정 GUI는 `formMessages` 목록을 그대로 표시하므로 수정이 필요 없다.

---

## Story 3 — `omitFormMessages` 설정 추가 (목표 2, 4)

### [신규] 3-1. `AppSettings` 설정 추가 및 기본값

`AppSettings.cs`에 `OmitFormMessages`(`string[]`)를 추가한다. `formMessages`와 동일하게 `regex:` 접두어로 정규표현식 여부를 구분한다.

```csharp
public string[] OmitFormMessages { get; set; } =
[
    @"regex:남겨\s*주시면\s*확인\s*후\s*예약\s*도와\s*드리겠습니다\s*[~!]*\s*\^*\s*",
    @"regex:재\s*수술일?\s*경우\s*마지막\s*수술\s*시기\s*와\s*수술\s*하셨던\s*방법\s*-\s*"
];
```

- `Summarizer.App/AppSettings.json`에 `omitFormMessages`를 같은 값으로 추가한다. (JSON 이스케이프 `\\s`) 두 위치의 값은 정확히 일치해야 한다.
- 기존 사용자 JSON에 이 키가 없으면 역직렬화 시 `AppSettings.cs` 기본값이 사용된다. (마이그레이션 불필요, v1.3.0 `gangnamUnniFieldLabels`와 동일)

### [신규] 3-2. `MessageConverter`에 생략 규칙 반영

`formMatchers`와 같은 방식으로 `omitMatchers`를 생성한다. (`ParseFormMatcher()` 재사용)

`SummarizeTextContents()` 줄 처리 순서를 다음과 같이 바꾼다.

1. `omitMatchers` 중 처음으로 매칭되는 것을 찾는다.
2. 매칭 부분을 제거한 나머지 텍스트(`remainder`)를 구한다.
   - `remainder`가 공백이거나 `x`/`X`(앞뒤 공백 무시)이면 **이 줄을 결과 목록에 추가하지 않는다.** (구분자도 생기지 않음)
   - 그렇지 않으면 `remainder`(앞뒤 공백 제거)를 이 줄의 텍스트로 삼고 3번으로 이어 간다. (예: 멘트가 값 뒤에 붙어 있으면 멘트만 제거되고 값은 보존)
3. 기존 `formMatchers` 로직을 (1번에서 매칭이 없었으면 원문에, 있었으면 `remainder`에) 그대로 수행한다. (구현 중 보완: 레이블이 남은 줄도 레이블이 제거되도록 함)

- `formMatchers`로 빈 값이 된 항목의 처리는 기존과 동일하다. 이번에 새로 생략되는 것은 `omitMatchers`에 매칭된 줄뿐이다.
- 직원 메시지 경로(`ConvertStaffText()`)는 `SummarizeTextContents()`를 쓰지 않으므로 영향이 없다.
- `x`/`X` 판정은 단독 값일 때만이다. (`xyz`, `엑스` 등은 값으로 취급)
- 모든 줄이 생략되어 목록이 비는 경우: `ConvertCustomerText()`가 `[  ]`를 만들지 않도록, 목록이 비면 `string.Empty`를 반환한다.

---

## Story 4 — 설정 GUI에서 `omitFormMessages` 편집 지원

v1.3.0에서 정한 원칙("`AppSettings.json`의 설정값은 설정 GUI에서도 편집 가능해야 한다")에 따라 기존 `formMessages` 편집 방식과 동일하게 구현한다.

### [신규] 4-1. `AppSettingsDialogViewModel` 연동

- `ObservableCollection<FormMessageItemViewModel> OmitFormMessages` 추가 (`FormMessageItemViewModel` 재사용: 선택 / 텍스트 / 정규표현식 여부)
- 커맨드 5종 추가: 추가, 삭제, 위로, 아래로, 모두선택
- `LoadFromSettings()` / `SaveToSettings()`에서 `regex:` 접두어 처리를 포함해 `settings.OmitFormMessages`와 연동한다. 저장 시 빈 텍스트는 제외한다.

### [신규] 4-2. `AppSettingsDialog.xaml`에 편집 영역 추가

- "상담 메시지 형식" 영역 아래에 "상담 메시지 생략 규칙" 영역을 추가한다. (목록 + 버튼 5종 + 정규표현식 체크박스, `formMessages` 영역과 동일한 레이아웃)
- 영역 설명 문구를 한 줄 넣는다: "매칭 부분을 제거한 뒤 남는 값이 비어 있거나 x이면 해당 항목을 결과에서 제외합니다."

---

## Story 5 — 버전 업데이트 및 빌드 검증

### [신규] 5-1. 버전 v1.3.1로 업데이트

- `App.xaml.cs`: `Version = "1.3.1"`
- `MainWindow.xaml`: `Title="Summarizer (v1.3.1)"`
- `Summarizer.App.csproj`: `1.3.0` → `1.3.1`
- `Summarizer.Core.csproj`: `1.3.0` → `1.3.1`

### [신규] 5-2. 빌드 검증

- Debug 빌드: 경고 0, 오류 0
- Release 빌드: 경고 0, 오류 0

### [신규] 5-3. 동작 검증 (가상 시나리오)

모든 시나리오는 `[가상]` 인물·내용만 사용한다. 실제 대화가 담긴 `예제.txt`, `example.txt`(미추적 파일)는 사용하지 않는다. 검증은 저장소 외부의 임시 콘솔 프로젝트에서 수행하고 저장소에는 포함하지 않는다.

**(a) 직원 메시지 빈 결과 생략 (목표 1)**

| 상황 | 기대 결과 |
|------|----------|
| 직원 문단의 중간 줄이 `안녕하세요~`처럼 치환 후 빈 문자열이 되는 경우 | `/ /` 없이 `A / B` |
| 직원 문단의 마지막 줄이 치환 후 빈 문자열인 경우 | 끝에 `/`가 남지 않음 |
| 직원 문단 전체가 치환 후 빈 문자열인 경우 | 해당 문단이 결과에서 생략되어 문단 사이 `/ /`가 없음 |
| 공백만 남는 줄 | 위와 동일하게 생략 |
| 손님 문단 (값 없는 항목 포함) | **기존과 동일 출력** (회귀 확인) |
| 예약 확정 직원 문단 | `... / {확인문구} // {직원명}` 형식 유지 |

**(b) 생략 규칙 (목표 2, 4)**

| 입력 줄 | 기대 결과 |
|---------|----------|
| `[가상] 남겨주시면 확인 후 예약 도와드리겠습니다~ ^^` (단독 줄) | 항목 자체가 결과에서 제외 |
| 값 뒤에 같은 멘트가 붙은 줄 | 멘트만 제거, 값 유지 |
| `재수술일경우 마지막 수술시기와 수술하셨던 방법 - ` (값 없음) | 항목 제외 |
| `재수술일경우 마지막 수술시기와 수술하셨던 방법 - x` / `X` | 항목 제외 |
| `재수술일경우 마지막 수술시기와 수술하셨던 방법 - 2020년 절개` | 레이블 제거, 값 `2020년 절개` 유지 |
| `상담부위 - ` (값 없음, 생략 규칙 대상 아님) | **기존과 동일한 출력** (회귀 확인: 중간의 빈 항목은 이어 붙이기에서 사라짐) |
| `omitFormMessages`를 `[]`로 설정 | v1.3.0과 동일한 출력 |

**(c) 첫수술 / 재수술 형식 변경 (목표 3)**

| 입력 | 기대 결과 |
|------|----------|
| `첫수술or 재수술 - 첫수술` | `첫수술` |
| `첫수술or재수술- 재수술` | `재수술` |
| `재수술일경우 마지막 수술시기와 수술하셨던 방법 - 2020년 절개` | `2020년 절개` |
| 위 3종 줄이 포함된 [가상] 상담 형식 전체 메시지 | 각 레이블이 제거되고 값만 `[ ... / ... ]`에 이어 붙음 |
| 기존 형식 `첫수술or 재수술 (재수술일경우 마지막 수술시기 ) - 첫수술` | 결정 필요 사항 2번의 결정에 따름 |

**(d) 설정 GUI**

- 설정창에서 생략 규칙을 추가 / 삭제 / 순서 변경 / 정규표현식 전환하고 창을 닫으면 `AppSettings.json`에 `omitFormMessages`가 저장되는지 확인한다. (사용자 실행 확인)

---

## 파일 변경 목록

### 신규 생성
- 없음 (`task.md`는 `plan.md` 승인 후 작성)

### 수정
- `Summarizer.Core/MessageConverter.cs` — `ConvertStaffText()` 이어 붙이기, `Convert()` 빈 직원 문단 생략, `omitMatchers` 및 `SummarizeTextContents()` 처리
- `Summarizer.Core/AppSettings.cs` — `FormMessages` 기본값(첫수술 / 재수술 2항목), `OmitFormMessages` 프로퍼티 및 기본값
- `Summarizer.App/AppSettings.json` — `formMessages` 기본값(첫수술 / 재수술 2항목), `omitFormMessages` 기본값
- `Summarizer.App/ViewModels/AppSettingsDialogViewModel.cs` — 생략 규칙 목록 / 커맨드 / 불러오기·저장
- `Summarizer.App/AppSettingsDialog.xaml` — 생략 규칙 편집 영역
- `Summarizer.App/App.xaml.cs` — Version
- `Summarizer.App/MainWindow.xaml` — Title
- `Summarizer.App/Summarizer.App.csproj` — 버전
- `Summarizer.Core/Summarizer.Core.csproj` — 버전

---

## 결정 필요 사항

1. **목표 2, 4를 `formMessages`가 아닌 신규 설정 `omitFormMessages`로 제공** → **승인됨**
   → `formMessages`의 형식과 동작은 변경하지 않고, 항목 자체를 제외하는 `omitFormMessages`를 신규 추가한다.

2. **기존 형식(`첫수술or 재수술 (재수술일경우 마지막 수술시기 ) - `)의 지원 여부**
   → research.md의 "기존 → 변경" 지시에 따라 기존 항목을 **삭제하고 교체**한다. 따라서 예전 양식으로 작성된 상담 메시지는 이 줄의 레이블이 제거되지 않는다.
   → 기본 방향: 교체만 수행한다. 예전 양식도 계속 처리해야 하면 기존 패턴을 한 건 더 남겨 두도록 지시해 달라.

3. **`omitFormMessages`와 `formMessages`의 이중 지정**
   → 재수술 레이블(`재수술일경우 … 수술하셨던 방법 -`)은 `formMessages`와 `omitFormMessages` 양쪽에 있다. 실행 시에는 `omitFormMessages`가 먼저 평가되어, 값이 비어 있거나 `x`/`X`이면 줄을 제외하고 그렇지 않으면 레이블만 제거한다. `omitFormMessages`를 비우면 `formMessages`가 레이블만 제거한다.
   → 이의 없으면 그대로 진행한다.

4. **`x` / `X` 판정 범위**
   → `omitFormMessages`의 모든 항목에 공통으로 "남은 값이 공백, `x`, `X`"이면 제외한다. 레이블별로 다르게 지정하는 기능은 만들지 않는다. (현재 기본값 2건에서는 문제가 없다.)
   → 이의 없으면 그대로 진행한다.

5. **직원 문단의 빈 결과 판정 시점**
   → 줄별 치환(`replaceStaffMessages`) 직후와 문단 단위, 두 단계 모두에서 검사한다. 문단 안의 앞뒤 공백은 자르지 않는다. (출력 형식 변화 최소화)
   → 이의 없으면 그대로 진행한다.

6. **기존 사용자 `AppSettings.json`**
   → `AppSettingsLoader`는 파일이 없을 때만 기본값을 쓰므로, 이미 설정 파일이 있는 PC는 `formMessages` 교체가 반영되지 않는다. (`omitFormMessages`는 키가 없으면 기본값이 쓰이므로 반영된다.) 별도 마이그레이션은 구현하지 않고, 배포 대상 PC에서는 설정창에서 직접 수정하도록 안내한다. (v1.2.5와 동일한 방침)
   → 자동 마이그레이션이 필요하면 별도로 지시해 달라.
