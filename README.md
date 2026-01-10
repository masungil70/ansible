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


