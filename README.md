  Part 1: 초급 - Ansible 시작하기
  이 단계의 목표: Ansible의 기본 개념을 이해하고, 간단한 명령을 실행하여 자동화의 맛을 보는 것입니다.


   1. Ansible 소개
       * Ansible이란 무엇인가? (IT 자동화, 구성 관리, 오케스트레이션)
       * Ansible의 특징 및 철학 (Agentless, 선언적, 단순성)
       * 다른 도구(Shell Script, Puppet, Chef)와의 차이점


   2. 기본 환경 구축
       * 제어 노드(Control Node)에 Ansible 설치하기 (Linux/macOS/WSL)
       * 관리 노드(Managed Node) 준비하기 (가상머신, Docker, 클라우드 인스턴스)
       * SSH Key 기반 인증 설정 (비밀번호 없는 접속)

   3. 인벤토리 (Inventory)
       * 인벤토리란 무엇인가?
       * 정적 인벤토리 파일 작성법 (.ini 또는 .yml 형식)
       * 호스트 그룹핑 및 그룹 변수 기초


   4. Ad-Hoc 명령어 (Ad-Hoc Commands)
       * Ad-Hoc 명령이란? (플레이북 없이 실행하는 단일 태스크)
       * 주요 모듈 사용해보기
           * ping: 연결 테스트
           * command, shell: 원격 명령어 실행
           * apt/yum/dnf: 패키지 관리
           * debug: 변수나 메시지 출력



  Part 2: 중급 - 플레이북 핵심 마스터하기
  이 단계의 목표: Ansible의 핵심인 플레이북을 작성하고, 다양한 모듈을 활용하여 의미 있는 자동화 작업을 수행하는
  것입니다.


   1. 플레이북 기초
       * YAML 문법 기초 (들여쓰기, Key-Value, 리스트)
       * 플레이북의 기본 구조 (Play, Tasks, Hosts, become)
       * 첫 플레이북 작성 및 실행 (ansible-playbook 명령어)


   2. 핵심 모듈 활용
       * 파일 관리: copy, template, file, lineinfile
       * 패키지 관리: apt, yum, dnf, pip
       * 서비스 관리: service, systemd
       * 사용자 및 그룹 관리: user, group


   3. 변수 (Variables)
       * 플레이북 내에서 변수 정의 (vars, vars_files)
       * 인벤토리에서 변수 정의 (호스트 변수, 그룹 변수)
       * Ansible Facts: 관리 노드에서 자동으로 수집하는 정보 (ansible_os_family 등)
       * 변수 우선순위의 이해


   4. 조건문과 루프 (Conditionals and Loops)
       * when을 사용한 조건부 태스크 실행 (예: OS별로 다른 작업 수행)
       * loop를 사용한 반복 작업 (예: 여러 패키지 한 번에 설치, 여러 사용자 생성)


   5. 핸들러와 템플릿 (Handlers and Templates)
       * template 모듈과 Jinja2 템플릿을 사용하여 동적 설정 파일 생성하기
       * notify와 handlers: 특정 태스크의 상태가 변경되었을 때만 다른 태스크(주로 서비스 재시작) 실행하기


  Part 3: 고급 - 재사용성과 확장성 높이기
  이 단계의 목표: 복잡한 플레이북을 체계적으로 구조화하고, 다른 사람의 작업을 재사용하여 생산성을 극대화하는 것입니다.


   1. 역할 (Roles)
       * Role이란 무엇이며 왜 사용하는가? (재사용성, 구조화)
       * Role의 표준 디렉토리 구조 (tasks, handlers, vars, templates, defaults, meta)
       * 플레이북에서 Role 호출하여 사용하기
       * 직접 Role 작성해보기 (예: nginx 웹서버 설치 및 설정 Role)


   2. Ansible Galaxy
       * Ansible Galaxy란? (커뮤니티 기반 Role 저장소)
       * 다른 사람이 만든 Role 검색, 다운로드 및 활용하기
       * requirements.yml 파일을 통한 Role 의존성 관리


   3. Ansible Vault
       * Vault란 무엇인가? (비밀번호, API 키 등 민감 데이터 암호화)
       * Vault 생성, 편집, 암호화/복호화
       * 플레이북 실행 시 Vault 비밀번호 제공하기



  Part 4: 실전 - 운영 및 심화 과정
  이 단계의 목표: 실제 운영 환경에서 Ansible을 효과적으로 사용하기 위한 고급 기술과 모범 사례를 익히는 것입니다.

   1. 고급 인벤토리
       * 동적 인벤토리 (Dynamic Inventory): 클라우드(AWS, Azure, GCP) 환경과 연동하여 자동으로 호스트 목록 가져오기


   2. 고급 플레이북 전략
       * 오류 처리 (ignore_errors, failed_when, changed_when)
       * 태스크 위임 (delegate_to, run_once)
       * 태그(Tags)를 사용하여 플레이북의 특정 부분만 실행하기
       * 전략(Strategy) 플러그인 (예: free - 노드별 병렬 실행)


   3. Ansible 컬렉션 (Collections)
       * 컬렉션이란? (모듈, Role, 플러그인 등을 포함하는 차세대 콘텐츠 배포 방식)
       * 컬렉션 설치 및 사용법


   4. Ansible 자동화 플랫폼 (AWX / Tower)
       * AWX (오픈소스) / Ansible Automation Platform (상용) 소개
       * 웹 기반 대시보드, 접근 제어(RBAC), 작업 스케줄링, 중앙 로깅 등의 이점

   5. 프로젝트 실습
       * 지금까지 배운 내용을 총동원하여 3-Tier 웹 애플리케이션(웹-WAS-DB) 자동 구성 프로젝트 진행하기
