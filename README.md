# 서보 속도·가감속 제한값 계산기

## GitHub Pages 배포
1. GitHub에서 새 Repository를 생성합니다.
2. `index.html`을 저장소 최상위(root)에 업로드합니다.
3. Settings → Pages → Build and deployment에서 `Deploy from a branch`를 선택합니다.
4. Branch는 `main`, 폴더는 `/ (root)`로 설정하고 Save를 누릅니다.
5. 생성된 Pages 주소로 접속합니다.

## 계산식
- 속도(선택한 이동량 단위/s) = 1회전당 이동량 × RPM ÷ 60
- 가속도 = 속도 ÷ 가속 시간(s)
- 감속도 = 속도 ÷ 감속 시간(s)

가속도·감속도는 정지 상태에서 목표 속도까지 일정한 가속도로 변화한다고 가정한 평균값입니다. 실제 장비 허용값을 보증하지 않으므로 모터/앰프/모션 모듈 사양, 부하 관성, 토크, 저크 및 기계적 제한을 확인해야 합니다.

지원 이동량 단위: µm, mm, nm, m, degree
지원 속도 단위: 이동량 단위/ms, /s, /µs, /ns, /min
