# WBS(임시)

**3주차**

- 페이지 navigate 연결 재구성 @whyyhyh 
  - 각 버튼이 의도대로 동작하도록 임시 구성된 라우팅 고치기
  - LandingPage는 서비스 최초 진입시 한번만 띄우도록 하기

- UI 컴포넌트 구현 @whyyhyh
  - 사용자 초대 UI 구현
  - PDF 생성 UI 구현

- ~~MSW Mock API 셋업 (BE와 상의 후 작업) @seongjin0320~~ 취소사유: 4주차에 백엔드 AWS 배포
  - ~~테크스펙 API 명세 기반 Mock API 만들기~~

- 테크스펙에 명시된 누락된 기능 구현 @Moderator11 
  - 회원 탈퇴 UI 구현
  - 새로운 여행 생성하기 UI 구현

- 컴포넌트 인터페이스 정의(Waypoint, Arrow, Memo) @Moderator11 
  - Figma에서 정리된 정보 기반 컴포넌트 인터페이스 정의

- API 연동 (axios, tanstack query) @seongjin0320
  - 인증 정보 전역 컨텍스트 제공 
  - 인증 토큰 interceptor 삽입

**4주차**

- API 연동 (axios, tanstack query) @Moderator11 
  - CRUD API 기능 세부 구현

- Canvas & Interaction 구현 (React Flow) @Moderator11 @whyyhyh @seongjin0320 
  - 줌, 드래그, 선택, 편집, 툴바 구현
  - 좌표계 관리 (뷰포트 위치에 따른 상대적 위치 렌더링)
  - 메모 drag 후 컴포넌트 위에서 drop시 종속 시키기
  - Undo / Redo 이력 관리
  - 그리드 보조선 정렬

- 컴포넌트 세부 사항 수정 UI 만들기 @whyyhyh 
  - 각 컴포넌트에서 세부 디테일 (시간, 장소)등을 수정할 수 있는 UI 구현
  - 카테고리별 아이콘, 컬러 세팅

- 데스크탑 / 모바일 편집 UI 구현 @seongjin0320 

**5주차**

- 소켓 연동 (stomp) @Moderator11 
  - 구독 url 상수화, 이벤트 관리 및 상태 관리

- 사용자 권한(에디터, 뷰어) 기능 구현 @whyyhyh 

- 데스크탑 / 모바일 편집 UI 구현(계속) @seongjin0320 