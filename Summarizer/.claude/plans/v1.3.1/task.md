# Summarizer v1.3.1 — 작업 결과 (Task)

> plan.md 승인 완료 기준으로 작성된 세부 과업 목록이다.
> 각 과업이 완료되면 해당 과업에 대한 커밋을 수행한다.

---

## Story 1 — 직원 메시지의 빈 변환 결과 생략

### [완료] 1-1. `ConvertStaffText()` 이어 붙이기 방식 변경

- 줄별 결과를 `List<string>`에 모아 `string.Join(" / ", ...)`로 결합. 빈 문자열 / 공백 문자열 결과는 목록에 넣지 않음
- 예약 확정 문구(`{확인문구} // {직원명}`)는 목록의 마지막 항목으로 추가하여 기존 출력 형식 유지

### [완료] 1-2. `Convert()`에서 빈 직원 문단 생략

- `ConvertCategorizedText()`에 `out bool isStaffMessage` 추가
- `IsOmittedStaffText()` 헬퍼 추가. 직원 문단이면서 결과가 빈/공백이면 `convertedTexts`에 추가하지 않음 (최초 문단 / 이후 문단 두 지점 모두 적용). 손님 문단은 대상 아님

---

## Story 2 — `formMessages` 첫수술 / 재수술 항목 형식 변경

### [완료] 2-1. 기본값 정규표현식 설계

- 기존 `첫수술or 재수술 (재수술일경우 마지막 수술시기 ) - ` 1건 → `첫수술or 재수술 - ` + `재수술일경우 마지막 수술시기와 수술하셨던 방법 - ` 2건 (plan.md 표와 동일)

### [완료] 2-2. `AppSettings.json` / `AppSettings.cs` 수정

- `formMessages` 9건 → 10건. 두 위치의 값이 일치함 (JSON 파싱으로 10건 확인)

---

## Story 3 — `omitFormMessages` 설정 추가

### [완료] 3-1. `AppSettings` 설정 추가 및 기본값

- `AppSettings.OmitFormMessages` 추가, 기본값 2건 (`남겨주시면 …` 멘트, `재수술일경우 … 수술하셨던 방법 - ` 레이블)
- `AppSettings.json`에 `omitFormMessages` 추가

### [완료] 3-2. `MessageConverter`에 생략 규칙 반영

- `omitMatchers` 생성. `SummarizeTextContents()`에서 `formMatchers`보다 먼저 평가
- 매칭 부분 제거 후 남은 값이 공백 / `x` / `X`이면 항목 제외. 값이 남으면 남은 텍스트(앞뒤 공백 제거)에 기존 `formMatchers`를 이어서 적용
- 모든 항목이 제외되면 `ConvertCustomerText()`는 빈 문자열 반환
- **계획 대비 변경**: ① 값이 남은 줄에도 `formMatchers`를 이어서 적용 (검증 중 레이블이 남는 문제 발견), ② plan.md의 "빈 항목 위치가 보존된다"는 분석이 사실과 달랐음 (기존 코드는 중간의 빈 항목이 이미 사라짐). plan.md 해당 문구를 정정함. 설계(`omitFormMessages` 신규 설정)는 그대로 유지

---

## Story 4 — 설정 GUI에서 `omitFormMessages` 편집 지원

### [완료] 4-1. `AppSettingsDialogViewModel` 연동

- `OmitFormMessages` 컬렉션(`FormMessageItemViewModel` 재사용)과 커맨드 5종 추가, 불러오기 / 저장(`regex:` 접두어 처리, 빈 텍스트 제외) 연동

### [완료] 4-2. `AppSettingsDialog.xaml`에 편집 영역 추가

- "상담 메시지 형식" 아래에 "상담 메시지 생략 규칙" 영역 추가 (설명 문구, 버튼 5종, 정규표현식 체크박스)

---

## Story 5 — 버전 업데이트 및 빌드 검증

### [완료] 5-1. 버전 v1.3.1로 업데이트

- `App.xaml.cs`, `MainWindow.xaml`, `Summarizer.App.csproj`, `Summarizer.Core.csproj`

### [완료] 5-2. 빌드 검증

- Debug 빌드: 경고 0, 오류 0 ✓
- Release 빌드: 경고 0, 오류 0 ✓

### [완료] 5-3. 동작 검증

저장소 외부(임시 콘솔 프로젝트)에서 [가상] 시나리오 15건 실행 (저장소에는 포함하지 않음). 전부 통과.

- (a) 직원 중간 줄 / 마지막 줄 / 문단 전체 / 공백만 남는 문단 → `/ /` 및 끝의 `/` 없음, 예약 확정 문구 형식 유지, 손님 문단 출력 기존과 동일
- (b) 멘트 단독 줄 제외, 재수술 방법 값 공백 / `x` / `X` 제외, 값이 있으면 레이블만 제거, 값 뒤에 붙은 멘트는 멘트만 제거, 다른 항목의 `x`는 유지, `omitFormMessages=[]`이면 v1.3.0과 동일
- (c) 신규 형식 레이블(`첫수술or재수술- `, `재수술일경우 … 방법 - `) 제거
- (d) 설정 GUI 동작은 사용자 실행 확인 필요 (미확인)

---

## 결정 사항 이행 현황

1. `omitFormMessages` 신규 설정 → 승인대로 구현
2. 기존 형식 `첫수술or 재수술 (재수술일경우 마지막 수술시기 ) - ` → 교체만 수행 (옛 양식은 레이블이 제거되지 않음)
3. `omitFormMessages` / `formMessages` 이중 지정 → `omitFormMessages` 먼저 평가, 값이 남으면 `formMessages`를 이어서 적용
4. `x` / `X` 판정 → `omitFormMessages` 전 항목 공통
5. 직원 문단 빈 결과 판정 → 줄 단위, 문단 단위 두 단계 모두 검사, 줄 앞뒤 공백은 자르지 않음
6. 기존 사용자 `AppSettings.json` 마이그레이션 → 구현하지 않음
