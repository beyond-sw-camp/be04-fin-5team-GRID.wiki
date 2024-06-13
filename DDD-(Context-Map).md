### 도메인 주도 설계(DDD, Domain-Driven Design)

```
도메인 주도 설계(DDD, Domain-Driven Design) 개발 방식을 채택하여
비즈니스 도메인의 요구 사항을 중심으로 소프트웨어를 설계하고 개발하였습니다.
```
#### DDD 설계 과정

<details>
  <summary>도메인 이미지 모음</summary>

  ![평가_직원](https://github.com/beyond-sw-camp/be04-fin-5team-GRID/assets/127740594/a1bb6663-daf1-4e3d-a6ac-33296b04a935)
  ![출퇴근_결재라인](https://github.com/beyond-sw-camp/be04-fin-5team-GRID/assets/127740594/37a956d9-e546-4777-b8ba-4b2e0a5cea9b)
  ![단축 근무 결재](https://github.com/beyond-sw-camp/be04-fin-5team-GRID/assets/127740594/b5a3908c-3f1c-4d55-beb3-49210238ca85)
  ![시간외_근무_결재](https://github.com/beyond-sw-camp/be04-fin-5team-GRID/assets/127740594/250f5a91-b31b-405e-a8cf-3c1df969a2db)
  ![휴가_결재](https://github.com/beyond-sw-camp/be04-fin-5team-GRID/assets/127740594/8b16c38f-f248-4461-891e-52134da64bab)
  ![휴가](https://github.com/beyond-sw-camp/be04-fin-5team-GRID/assets/127740594/0fd6baf3-716f-46b8-b1d3-928cc67b59b9)
  ![업적_평가_목표](https://github.com/beyond-sw-camp/be04-fin-5team-GRID/assets/127740594/b9f21971-c36a-467e-9f15-2f63e4b48f95)
  ![업적평가_종합업적평가](https://github.com/beyond-sw-camp/be04-fin-5team-GRID/assets/127740594/328608d5-c960-4d0d-aad1-7842498ccc78)

</details>

#### Context Map

-**결재 관련**

![image](https://github.com/beyond-sw-camp/be04-fin-5team-GRID/assets/108782390/1c18bdce-82c6-48c2-a53a-5ec8ac4cd4b4)
<br>


-**평가 관련**

![image](https://github.com/beyond-sw-camp/be04-fin-5team-GRID/assets/108782390/195f96c1-4802-45b1-91c8-d28b75877fdb)

> HR ERP의 기본이 되는 결재 기능을 4개의 도메인으로 나누어 처리하였습니다. <br> 
> 또한, 평가, 부서, 팀, 휴가, 회원 등 라이프 사이클이 다른 기능들을 각각의 도메인으로 분리하여 관리하였습니다.

  <details>
    <summary>직원&부서&팀</summary>

    - 직원: 직원에 대한 정보 관리
    - 부서: 부서에 대한 정보 관리
    - 팀: 팀에 대한 정보 관리
    - 직원은 팀과 부서를 하나씩만 가진다.

  </details>

  <details>
    <summary>직원&출퇴근</summary>

    - 출퇴근: 직원의 출근 시간과 퇴근 시간 정보 관리
    - 직원은 하루에 한 번 출퇴근을 찍을 수 있다.

  </details>

  <details>
    <summary>결재</summary>

    - 출장 결재: 출장 결재에 대한 정보 관리
    - 시간외 근무 결재: 시간외 근무 결재에 대한 정보 관리
    - 단축 근무 결재: 단축 근무 결재에 대한 정보 관리
    - 휴가 결재: 휴가 결재에 대한 정보 관리
    - 결재별 결재 라인: 결재 문서 하나당 결재 상태, 결재자에 대한 정보 관리
    - 결재 라인: 문서 유형별 결재자를 정의한 정보 관리
    - 결재 문서를 작성할 때 결재 라인에 있는 결재자를 불러와 문서별 결재라인에 결재하는 직원의 정보를 저장한다.
    - 문서별 결재라인에서 결재자의 결재 상태를 확인할 수 있다.

  </details>

  <details>
    <summary>휴가</summary>

    - 보유 휴가: 직원이 보유하고 있는 휴가에 대한 정보 관리
    - 휴가 유형: 등록되어있는 휴가 유형에 대한 정보 관리
    - 휴가 정책: 등록 되어있는 휴가 유형별 정책에 대한 정보 관리
    - 휴가 유형별 직원이 휴가를 몇 개를 가지고 있는지 저장한다

  </details>

  <details>
    <summary>동료 평가</summary>

    - 동료 평가 내역: 동료 평가 문서에 대한 정보 관리
    - 동료평가: 동료 평가와 그에 대한 동료 평가 항목에 대한 정보 관리
    - 평가 항목: 평가할 동료 평가에 대한 항목 내용 정보 관리

  </details>

  <details>
    <summary>업적 평가</summary>

    - 업적 평가 목표: 업적 평가 목표에 대한 정보 관리
    - 업적 평가 목표 항목: 업적 평가 목표에 들어가는 목표에 대한 정보 관리
    - 업적 평가: 중간 업적 평가와 연말 업적 평가에 대한 정보 관리
    - 업적 평가 항목: 업적 평가 목표 항목을 기반으로 들어가는 평가 항목에 대한 정보 관리
    - 종합 업적 평가: 중간 업적 평가와 연말 업적 평가를 합산한 결과에 대한 정보 관리

  </details>
