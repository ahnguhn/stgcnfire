model_test/demo_html — 데모 페이지 (2026-11-08: 프로젝트의 유일한 데모 페이지, {demo_html} = {base}\model_test\demo_html)
  성능 시연:  model_test> python make_demo_html_dem.py   (상위 5 · 하위 5 · 랜덤 5, 실행할 때마다 requests · results 를 비우고 새로 생성)
  보기:    이 폴더의 index.html 을 브라우저로 열기 (열려 있으면 [⟳ 다시 불러오기])
  공간정보 building\ 갱신: model_test> python make_demo_html_dem.py --space-only   (2026-12-03: market_building.gpkg 도형 + 추론 그래프 nodes.csv 의 구획 외피 · 재질.
                          make_demo_html_dem.py 를 그냥 돌려도 같이 갱신된다 · geopandas 가 없으면 demo_webservice\data\building\space_data.json 을 쓴다)
  infer.py · 웹 서비스(?save=1) · make_request.py 결과도 이 폴더 requests\ · results\ 에 들어온다 (make_demo_html_dem.py 를 돌리면 비워짐)

demo_html — 화재 확산 추론 데모 (단일 파일 index.html, 외부 라이브러리 없음, 3D/2D)

폴더
  index.html                         데모 페이지 (더블클릭으로 열기)
  building\space_data.json  + .js    공간정보   model_test> python make_demo_html_dem.py --space-only
  requests\<id>.json  + _bundle.js   추론 입력  model_test> python make_request.py --id <id> --ignition <구획ID> --wind 6 --dir 225 --rh 60
  results\<id>_result.json + _bundle.js  추론 출력  code\inference> python infer.py --input ..\..\model_test\demo_html\requests\ --output ..\..\model_test\demo_html\results\
                                                     (make_request.py 에 --run 을 붙이면 입력 저장과 추론을 한 번에)
자동 불러오기
  index.html 을 열면 building · requests · results 의 데이터를 자동으로 읽는다. 새 결과를 만든 뒤 [⟳ 다시 불러오기] 를 누르면 다시 읽는다
  (보고 있던 시나리오 · 시점 · 선택 구획 유지).
  브라우저는 file:// 에서 폴더 목록을 읽지 못하므로 각 폴더의 .js 묶음(space_data.js · _bundle.js)을 읽는다.
  묶음은 make_request.py · infer.py · make_demo_html.py 가 파일을 쓸 때 자동 갱신된다.
  JSON 을 손으로 넣거나 지웠으면:  code\inference> python demo_bundle.py
  묶음 없이 보려면 [폴더 직접 선택] 으로 demo_html 폴더를 고르거나 JSON 파일을 창에 끌어다 놓는다.
화면 (2026-12-03: 웹 서비스 화면 demo_webservice 와 같은 구성 — 조건을 넣어 계산하는 대신 저장된 시나리오를 골라 본다)
  머리말 건물 수 · 구획 수 · 모델과 결과를 만든 시각 · 시나리오 수 (결과가 없는 요청이 있으면 결과 수도)
  왼쪽   발화 위치 · 기상 — 고른 시나리오의 조건(읽기 전용, 구획을 누르면 지도에서 보기. 기상은 실제 적용한 값)
         [⟳ 다시 불러오기] · [폴더 직접 선택] · 불러오기 기록
         시나리오 목록 (requests ↔ results, request_id 로 짝) — [상위 n] · [하위 n] · [랜덤 n] 표시, 발화 구획 · 기상 · F1 · 확산 구획 수.
         결과가 없는 요청은 '결과 없음' — 누르면 조건만 지도에 표시
  가운데 지도 — 3D(기본: 드래그 회전 · Shift/우클릭 드래그 이동 · 휠 확대 · 보이는 층 '~n층' 으로 위층 숨김) / 2D(층별 평면)
         모드: 시간별 확산(슬라이더 5분 × 12 · ▶ 재생) · 도달시각 · 60분 확률, 호실 클릭 → 확률 곡선에 추가
         바람 표시: 3D 는 나침반 옆, 2D 는 오른쪽 아래 (적용한 풍향 · 풍속)
         색(2026-12-03): 확산만 · 건물 외피 · 구획 외피 · 내장재 — 구획을 재료 색으로 칠한다 (파랑 콘크리트·벽돌 C · 초록 목재·합판 W · 보라 판넬 P · 회색 미기재).
                         불이 번진 구획은 확산 색, 나머지는 재료 색(옅게). 범례에 재료별 구획 수
  오른쪽 실행 조건(발화 · 이미 연소 · 풍속 · 풍향 · 습도, 적용값 · 설명 · 모델 · 계산 시각) · 구획 정보(마우스를 올린 호실의 건물 외피 · 구획 외피 · 내장재 · 격벽 · 업종 · 아케이드)
         · 확산 요약(구획 · 층 · 건물 표) · 착화 확률 곡선
         외피 · 격벽 · 업종은 모델이 쓰는 값(space_data 의 node_attr = 추론 그래프 nodes.csv), 내장재는 공간정보(gpkg) 값
공간정보 · 모델을 다시 만들면(04 → train → predict/graph) building\space_data.json 도 다시 만들고 결과 JSON 도 새 모델로 다시 돌린다.
requests · results 의 '예시_라벨Y기반_…' 2건은 모델 출력이 아니라 학습 라벨로 만든 예시 — 실제 결과가 생기면 지운 뒤 demo_bundle.py 실행.
