# 최적화 모델 실행 안내

이 프로젝트의 메인 실행 파일은 `202412551.mos`입니다. 나머지 `.mos` 파일들은 메인 파일에서 `include`로 불러오는 부품 파일입니다.

## 실행 방법

FICO Xpress Mosel 환경에서 `202412551.mos`를 실행하면 됩니다.

예시:

```powershell
mosel 202412551.mos
```

Xpress-IVE를 쓰는 경우에도 프로젝트 루트에서 `202412551.mos`를 열고 실행하면 됩니다.

실행 전 확인할 것:

- `data/orders2.txt`가 입력 파일로 존재해야 합니다.
- 출력 파일은 `data/OD01_STAT.csv`, `data/OD02_RESULT.csv`로 덮어써집니다.
- `.mos` 파일들은 CP949 인코딩으로 저장되어 있습니다. 한글 주석이 깨지면 인코딩을 CP949로 열어보세요.

## 전체 구조

`202412551.mos`는 아래 순서로 모듈을 실행합니다.

1. `1_Input.mos`
   - `data/orders2.txt`를 읽습니다.
   - 각 줄은 `ProdID W L D` 형식입니다.
   - 입력 파일을 열 수 없거나 줄 형식이 맞지 않으면 `OD01_STAT.csv`에 `-1, -1`을 쓰고 종료합니다.

2. `2_Pattern(1).mos`
   - 가능한 폭 조합 패턴을 생성합니다.
   - 현재 기준은 최대 7개 lane, 최대 3종 제품 조합입니다.
   - 각 패턴의 제품별 lane 수는 전역 배열 `A(i,p)`에 저장됩니다.

3. `3_Solve(5).mos`
   - 생성된 패턴을 바탕으로 MILP를 구성하고 풉니다.
   - 목적함수는 총 사용 원지 길이 `sum y(p)` 최소화입니다.
   - 수요 제약, 길이 제약, cycle lower bound, overproduction cut, adaptive length-rounding cut 등을 사용합니다.
   - 최종 해는 `ObjValue`, `sol_y`, `sol_n_cut`에 저장됩니다.

4. `4_CheckSolution.mos`
   - 저장된 해가 실제로 수요, 폭, lane 수, 제품 종류 수, 길이 조건을 만족하는지 검증합니다.
   - 검증 실패 시 `OD01_STAT.csv`에 `-1, -1`을 쓰고 종료합니다.

5. `5_Output.mos`
   - 최종 결과를 CSV로 출력합니다.
   - `OD01_STAT.csv`: 목적값과 상태 코드
   - `OD02_RESULT.csv`: 실제 cutting setup 결과

## 메인 설정값

`202412551.mos` 상단의 `parameters`에서 주요 설정을 바꿀 수 있습니다.

```mosel
DATA_DIR = './data'
FILE_NAME = 'orders2.txt'
W_MAX = 2800
TIME_LIMIT = 60
```

- `DATA_DIR`: 입력 및 출력 파일 폴더
- `FILE_NAME`: 사용할 주문 파일 이름
- `W_MAX`: 원지 최대 폭
- `TIME_LIMIT`: 최종 MIP 제한 시간, 초 단위

입력 파일을 `orders1.txt`로 바꾸려면 `FILE_NAME = 'orders1.txt'`로 수정하면 됩니다.

## 부품 갈아끼우는 방법

현재 구조는 모듈식으로 나뉘어 있어서, 특정 단계만 교체하기 쉽습니다.

### 입력 형식을 바꾸고 싶을 때

`1_Input.mos`를 수정하면 됩니다.

단, 이후 모듈들이 아래 전역 변수를 사용하므로 이 값들은 유지되어야 합니다.

- `N`: 제품 수
- `NODES`: 제품 인덱스 집합
- `ProdID(i)`: 제품 ID
- `W(i)`: 제품 폭
- `L(i)`: 제품 길이
- `D(i)`: 수요량
- `IOCheck`: 입력 오류 여부

### 패턴 생성 방식을 바꾸고 싶을 때

`2_Pattern(1).mos`를 교체하거나 수정하면 됩니다.

반드시 최종적으로 아래 값을 채워야 합니다.

- `NumPatterns`: 생성된 패턴 수
- `PATTERNS`: `1..NumPatterns`
- `A(i,p)`: 패턴 `p`에서 제품 `i`가 차지하는 lane 수

현재 패턴 생성기는 1종, 2종, 3종 제품 조합을 만들고, 총 lane 수는 7 이하로 제한합니다.

### 최적화 모델을 바꾸고 싶을 때

`3_Solve(5).mos`를 교체하거나 수정하면 됩니다.

출력 모듈과 검증 모듈이 아래 값을 기대합니다.

- `ObjValue`: 최종 목적값
- `sol_y(p)`: 패턴 `p`의 사용 길이
- `sol_n_cut(i,p)`: 제품 `i`를 패턴 `p`에서 몇 번 절단했는지

새 solver 모듈을 만들더라도 위 세 값을 저장해두면 `4_CheckSolution.mos`, `5_Output.mos`는 그대로 재사용할 수 있습니다.

### 검증 또는 출력 형식을 바꾸고 싶을 때

- 검증 기준을 바꾸려면 `4_CheckSolution.mos`
- CSV 출력 형식을 바꾸려면 `5_Output.mos`

을 수정하면 됩니다.

## 주의사항

- `202412551.mos`만 실행하면 됩니다. `1_Input.mos`부터 `5_Output.mos`까지 따로 실행하는 구조가 아닙니다.
- `include` 파일들은 메인 모델 내부에 그대로 붙어서 실행됩니다. 따라서 변수 이름 충돌에 주의해야 합니다.
- `MaxNodes = 100`, `MaxPatterns = 100000`으로 선언되어 있습니다. 입력 제품 수나 패턴 수가 이를 넘으면 배열 크기를 늘려야 합니다.
- 패턴 생성과 solver는 `W_MAX`, 최대 lane 수 7, 최대 제품 종류 수 3이라는 현재 문제 조건에 맞춰져 있습니다.
- `3_Solve(5).mos`는 `XPRS_THREADS`를 12로 설정합니다. 실행 환경에 맞게 줄여도 됩니다.
- 최적성이 증명되지 않고 시간 제한 등으로 멈춘 경우에도, Mosel 상태가 `XPRS_UNF`이면 best available solution을 사용하도록 되어 있습니다.
- 입력 오류, infeasible, 검증 실패는 모두 `OD01_STAT.csv`에 `-1, -1`을 쓰는 방식으로 처리됩니다.

## legacy 폴더

`legacy`는 현재 최종 제출용 실행 경로에는 필요하지 않은 이전 실험 코드 모음입니다.

- `legacy/project_modelA.mos`
  - 1-cutter을 model 형태로 정의한 코드입니다.

- `legacy/naive model/`
  - pattern based가 아닌 naive 형태로 구현한 모델입니다.
  - 현재 메인 모델과 비교하거나 기본 formulation을 확인할 때 참고용으로 보면 됩니다.

- `legacy/pattern_based_model/`
  - 현재 구조와 가장 가까운 pattern-based 모델의 과거 실험 파일들입니다.
  - `2_Pattern...`, `3_Solve...`의 여러 버전이 있어 패턴 생성/solver 개선 과정을 추적할 수 있습니다. 만약 성능 향상을 보고 싶으시면 이걸 덮어씌우거나, 파일을 끌고 와서 `202412551.mos` 에서 불러오는 파일 이름을 수정해보세요.

- `legacy/column_generation/`
  - column generation 방식으로 실험한 버전입니다.

- `legacy/data/`, `legacy/*/data/`
  - 과거 실험에 사용한 입력 및 출력 파일입니다.

일반 실행은 루트의 `202412551.mos`와 루트의 `data` 폴더만 사용하면 됩니다. `legacy` 안의 파일은 참고용이며, 현재 실행 경로에는 포함되지 않습니다.
