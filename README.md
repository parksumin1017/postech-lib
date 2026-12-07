# POSTECH 도서관 시설 빠른 예약 (GitHub Pages 버전)

포스텍 도서관(`zzim.postech.ac.kr`)의 4개 시설(`GSR`, `PC ZONE`, `MEDIA ROOM`, `STUDIO & MEDIA WALL`)을 원하는 날짜·시간·인원 기준으로 빠르게 조회하고 예약할 수 있는 정적 웹페이지입니다.

## 주요 기능
- **로그인**: 도서관 계정(`POST /smufu-api/api/login`)으로 바로 로그인 (`Pyxis-Auth-Token`을 브라우저 `localStorage`에 저장)
- **시설 조회 (기본: `GSR`, 1개 선택)** 및 **3단계 자동 정렬**:
  1. 사용 가능 시작 시간이 원하는 시작 시간에 가까운 순
  2. 종료 시간이 원하는 종료 시간에 가까운 순
  3. 이용자 수에 가까운 순 (동일하면 정원이 더 적은 방 순)
- **빠른 예약**: 빈 시간대 버튼 클릭 → 시간 미세 조정 및 이용 목적 선택 → 즉시 예약
- **친구 POVIS ID 저장**: `친구 ID 관리` 탭에 자주 같이 가는 친구의 POVIS ID를 저장해 두고 예약 시 원클릭으로 동반자 추가
- **내 예약 관리**: `내 예약` 탭에서 진행/예정 예약 확인 및 취소

## GitHub Pages 배포 방법
1. 새 GitHub 저장소를 만듭니다 (예: `postech-lib-fast`).
2. `index.html` 파일을 저장소 루트에 업로드합니다.
3. GitHub 저장소의 **Settings → Pages**로 이동합니다.
4. **Build and deployment → Source**를 `Deploy from a branch`, 브랜치를 `main` / `/ (root)`로 선택하고 **Save**를 누릅니다.
5. 몇 분 뒤 `https://<본인아이디>.github.io/postech-lib-fast/` 주소로 접속해 바로 사용할 수 있습니다.
