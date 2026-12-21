# 공휴일 데이터 검수 기록

자동 수집은 [한국천문연구원 특일 정보 API](https://www.data.go.kr/data/15012690/openapi.do)를 사용한다. 아래는 실제 배포와 공식 발표를 별도로 대조한 결과다. 검수 기록의 날짜는 휴일 데이터의 변경 시각과 다르다.

## 2026-11-27 (KST)

- [예약 수집·배포](https://github.com/hegelty/holidays-kr/actions/runs/45935550275) 성공. [배포 상태](https://holidays.hegelty.me/status.json)에서 한국천문연구원 출처와 공휴일 2018–2028년 제공을 확인했다. 데이터 기준 커밋은 `247695b`다.
- 배포된 연도별 JSON과 ICS의 공휴일 날짜 집합을 대조했다. [2026년](https://holidays.hegelty.me/2026.json)은 22개, [2027년](https://holidays.hegelty.me/2027.json)은 24개 날짜가 양쪽에 동일했다. 주간 일요일을 별도로 추가하지 않은 데이터의 날짜 수다.
- [우주항공청 2027년 월력요항 발표](https://www.kasa.go.kr/prog/plcyBrf/brief/kor/sub01_01_04/view.do?plcyBrfNo=431)와 설·추석 연휴, 노동절·제헌절 및 주요 대체공휴일을 대조했다. 발표에서 2026년부터 추가됐다고 설명한 노동절(5월 1일)과 제헌절(7월 17일)도 2026년 배포에서 확인했다.
- 위 검수 범위에서 수정할 차이를 발견하지 않았다. 기념일 전체와 모든 역사 연도를 별도로 검증한 것은 아니며, 데이터 파일은 변경하지 않았다.


## 2026-12-21 (KST)
- [공개 상태](https://holidays.hegelty.me/status.json)에서 한국천문연구원 특일 정보 API 출처와 공휴일 2018–2028년 제공을 확인했다.
- 공개 배포의 [2026 JSON](https://holidays.hegelty.me/2026.json)과 [ICS](https://holidays.hegelty.me/2026.ics)는 22개, [2027 JSON](https://holidays.hegelty.me/2027.json)과 [ICS](https://holidays.hegelty.me/2027.ics)는 24개로 각 연도의 날짜 집합이 일치했다.
- [우주항공청 2027년 월력요항 발표](https://www.kasa.go.kr/prog/plcyBrf/brief/kor/sub01_01_04/view.do?plcyBrfNo=431)를 기준으로 2027년 설·추석 연휴, 노동절·제헌절과 주요 대체공휴일, 그리고 2026년에 추가된 노동절(5월 1일)과 제헌절(7월 17일)을 대조했다. 이 범위에서 차이는 없었다.
- [예약 실행 #95](https://github.com/hegelty/holidays-kr/actions/runs/50701380503/job/156450809516#step:6:11)는 2018년 공휴일 API 요청이 네 차례 타임아웃되어 수집에 실패했고, 새 배포는 실행되지 않았다. 위 결과는 기존 공개 배포본에 대한 검수이며, 최신 자동 수집 성공을 뜻하지 않는다. 데이터, 기념일, 역사 연도 및 수집 코드는 변경하지 않았다.
