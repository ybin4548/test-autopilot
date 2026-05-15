# Todo App Plan

## Phase 1: Core Data Model
- [ ] [id: todo-model] [auto] Todo 모델 정의 — src/models/todo.js에 Todo 클래스 구현. id(uuid), title(string), completed(boolean), createdAt(Date), priority(low/medium/high) 필드. toJSON() 메서드 포함
- [ ] [id: todo-store] [auto] (depends: todo-model) 인메모리 스토어 구현 — src/store.js에 TodoStore 클래스. add(todo), remove(id), update(id, fields), getAll(), getById(id), filter(predicate) 메서드

## Phase 2: Business Logic
- [ ] [id: todo-service] [auto] (depends: todo-store) Todo 서비스 레이어 — src/services/todo-service.js에 createTodo(title, priority), toggleComplete(id), deleteTodo(id), listByPriority(priority), listCompleted(), listPending() 구현
- [ ] [id: sort-utils] [auto] 정렬 유틸리티 — src/utils/sort.js에 sortByDate(todos), sortByPriority(todos), sortByTitle(todos) 함수 구현. priority 순서는 high > medium > low
- [ ] [id: search-utils] [auto] 검색 유틸리티 — src/utils/search.js에 searchByTitle(todos, query), filterByDateRange(todos, start, end) 함수 구현

## Phase 3: Statistics & Formatting
- [ ] [id: stats] [auto] (depends: todo-service) 통계 모듈 — src/stats.js에 getCompletionRate(todos), countByPriority(todos), getAverageCompletionTime(todos) 함수 구현. 퍼센트는 소수점 1자리까지
- [ ] [id: formatter] [auto] (depends: todo-model) 출력 포매터 — src/utils/formatter.js에 formatTodo(todo), formatTodoList(todos), formatStats(stats) 함수. 터미널 출력용 텍스트 포맷팅

## Phase 4: CLI Interface
- [ ] [id: cli-commands] [auto] (depends: todo-service, sort-utils, search-utils) CLI 명령어 — src/cli.js에 add, list, done, delete, search, stats 명령어 파싱. process.argv 기반, 외부 의존성 없이 구현
- [ ] [id: cli-output] [auto] (depends: cli-commands, formatter, stats) CLI 출력 통합 — src/cli.js에 각 명령어의 출력을 formatter와 stats 모듈로 연결. list --sort=priority, list --filter=completed 옵션 지원

## Phase 5: Testing
- [ ] [id: model-tests] [auto] (depends: todo-model) 모델 테스트 — test/todo-model.test.js에 Todo 클래스 생성, toJSON, 필드 검증 테스트
- [ ] [id: store-tests] [auto] (depends: todo-store) 스토어 테스트 — test/todo-store.test.js에 CRUD 및 filter 테스트
- [ ] [id: service-tests] [auto] (depends: todo-service) 서비스 테스트 — test/todo-service.test.js에 createTodo, toggleComplete, listByPriority 테스트
- [ ] [id: utils-tests] [auto] (depends: sort-utils, search-utils) 유틸 테스트 — test/utils.test.js에 정렬, 검색 함수 테스트
