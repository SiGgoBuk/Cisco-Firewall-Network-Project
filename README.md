# CCIE-Based Firewall Network Configuration Project

> CCIE 기반 Cisco ASA 방화벽 구성 — Multi-Context · Active/Active Failover · 보안 구역 분리

<br>

## 개요

| 항목 | 내용 |
|------|------|
| **기간** | 2026.03 |
| **플랫폼** | GNS3 |
| **규모** | Router 5대 (R1-R5) · Switch 4대 (SW1-SW4) · ASA 방화벽 2대 (FW1, FW2) |
| **역할** | 조장 — 역할 분배, 자료 구성 기획, PPT 작성 |

> GNS3 환경 특성상 일부 ASA 기능은 제한적으로 동작하여, 해당 부분은 생략했습니다.

<br>

## 구성도

![Physical](images/physical_diagram.png)
![Logical](images/logical_diagram.png)


### 보안 구역 (Security Zone)

| Zone | 인터페이스 | Security Level | 네트워크 |
|------|-----------|---------------|---------|
| Outside | G0 | 0 | 43.43.5.0/24 |
| DMZ3 | G1 | 100 | 43.43.3.0/24 |
| Inside | G2 | 100 | 43.43.2.0/24 |
| Failover Link | G3 | - | 43.43.100.0/24 |

<br>

## 설정 목차

1. [스위치 구성](#1-스위치-구성)
2. [라우터 구성](#2-라우터-구성)
3. [방화벽 기본 구성](#3-방화벽-기본-구성)
4. [방화벽 이중화 (Failover)](#4-방화벽-이중화-failover)
5. [Multi-Context 구성](#5-multi-context-구성)
6. [ACL 및 라우팅](#6-acl-및-라우팅)

<br>

---

## 1. 스위치 구성

```cisco
! SW1
interface f1/5
 no switchport
 ip address 43.43.155.250 255.255.255.0

ip routing
router eigrp 43
 no auto-summary
 network 43.43.155.250 0.0.0.0

! SW2
interface f1/5
 no switchport
 ip address 43.43.55.250 255.255.255.0

ip routing
router eigrp 43
 no auto-summary
 network 43.43.55.250 0.0.0.0

! SW3
interface f1/3
 no switchport
 ip address 43.43.33.250 255.255.255.0

! SW4
interface lo0
 ip address 150.1.43.10 255.255.255.0

interface f1/10
 no switchport
 ip address 43.43.2.250 255.255.255.0

ip routing
ip route 0.0.0.0 0.0.0.0 43.43.2.253   ! 방화벽 Inside IP를 GW로
```

<br>

---

## 2. 라우터 구성

### R1

```cisco
! R1
interface lo0
 ip address 43.43.0.1 255.255.255.255

interface lo100
 ip address 111.111.111.111 255.255.255.0

interface f0/0
 no shutdown
 ip address 43.43.3.1 255.255.255.0

ip route 0.0.0.0 0.0.0.0 43.43.3.253   ! 방화벽 Outside IP를 GW로
```

### R2

```cisco
! R2
interface lo0
 ip address 43.43.0.2 255.255.255.255

interface lo100
 ip address 222.222.222.222 255.255.255.255

interface f0/0
 no shutdown
 ip address 43.43.5.2 255.255.255.0    ! Outside (방화벽 연결)

interface f0/1
 no shutdown
 ip address 43.43.25.2 255.255.255.0   ! R5 연결

interface s0/0
 no shutdown
 ip address 43.43.24.2 255.255.255.0   ! R4 연결
 ip ospf network broadcast

interface s0/1
 no shutdown
 ip address 43.43.23.2 255.255.255.0   ! R3 연결
 ip ospf network broadcast

router ospf 1
 router-id 43.43.0.2
 network 43.43.24.2 0.0.0.0 area 0
 network 43.43.23.2 0.0.0.0 area 0
 network 43.43.25.2 0.0.0.0 area 0
 default-information originate         ! 기본 경로 OSPF로 광고

ip route 0.0.0.0 0.0.0.0 43.43.5.253   ! 방화벽 Outside IP를 GW로
ip route 43.43.3.0 255.255.255.0 43.43.5.253
```

### R3 — OSPF Area 0 (DR 선출 제외)

```cisco
interface lo0
 ip address 43.43.0.3 255.255.255.255

interface f0/0
 no shutdown
 ip address 43.43.33.3 255.255.255.0

interface s0/1
 no shutdown
 ip address 43.43.23.3 255.255.255.0
 ip ospf network broadcast
 ip ospf priority 0                     ! DR 선출 제외

router ospf 1
 router-id 43.43.0.3
 network 43.43.23.3 0.0.0.0 area 0
```

### R4 — OSPF Area 0 (DR 선출 제외)

```cisco
interface lo0
 ip address 43.43.0.4 255.255.255.255

interface s0/0
 no shutdown
 ip address 43.43.24.4 255.255.255.0
 ip ospf network broadcast
 ip ospf priority 0

router ospf 1
 router-id 43.43.0.4
 network 43.43.24.4 0.0.0.0 area 0
```

### R5 — OSPF ↔ EIGRP 43 재분배 포인트

```cisco
interface lo0
 ip address 43.43.0.5 255.255.255.255

interface lo100
 ip address 155.155.155.155 255.255.255.255

interface f0/0
 no shutdown
 ip address 43.43.155.5 255.255.255.0  ! SW1 연결 (EIGRP)

interface f0/1
 no shutdown
 ip address 43.43.25.5 255.255.255.0   ! R2 연결 (OSPF)

interface f1/0
 no shutdown
 ip address 43.43.55.5 255.255.255.0   ! SW2 연결 (EIGRP)

router ospf 1
 router-id 43.43.0.5
 network 43.43.25.5 0.0.0.0 area 0
 redistribute eigrp 43 subnets         ! EIGRP → OSPF 재분배

router eigrp 43
 no auto-summary
 network 43.43.55.5 0.0.0.0
 network 43.43.155.5 0.0.0.0
 redistribute ospf 1 metric 1 1 1 1 1  ! OSPF → EIGRP 재분배
```

<br>

---

## 3. 방화벽 기본 구성

### 3-1. FW1/FW2 공통 — Multiple Context 모드 활성화

```asa
! FW1
hostname FW1
mode multiple          ! Single → Multiple Context 모드 전환
reload                 ! 재부팅 필요
show mode              ! 확인: Security context mode: multiple

! FW2
hostname FW2
mode multiple
reload
show mode
```

### 3-2. 인터페이스 활성화

```asa
! FW1, FW2 공통
interface g0
 no shutdown           ! Outside

interface g1
 no shutdown           ! DMZ

interface g2
 no shutdown           ! Inside

interface g3
 no shutdown           ! Failover Link
```

<br>

---

## 4. 방화벽 이중화 (Failover)

FW1을 Primary, FW2를 Secondary로 구성하여 장애 시 자동 전환

### 4-1. A/S (Active/Standby) Failover 기본 구성

```asa
! FW1 (Primary)
no failover
failover lan unit primary              ! 이 장비를 Primary로 지정
failover lan interface fover g3        ! Failover 통신용 인터페이스
failover link fover g3
failover interface ip fover 43.43.100.100 255.255.255.0 standby 43.43.100.101
failover                               ! Failover 활성화

! FW2 (Secondary)
no failover
failover lan unit secondary            ! 이 장비를 Secondary로 지정
failover lan interface fover g3
failover link fover g3
failover interface ip fover 43.43.100.100 255.255.255.0 standby 43.43.100.101
```

### 4-2. A/A (Active/Active) Failover — Failover Group 구성

```asa
! FW1 System Context
ch sys                    ! System Context로 이동
no failover

failover group 1
 preempt                  ! FW1이 Primary → Group 1 Active

failover group 2
 secondary
 preempt                  ! FW2가 Secondary → Group 2 Active

context c2
 join-failover-group 1    ! c2 컨텍스트는 Group 1 소속

context c1
 join-failover-group 2    ! c1 컨텍스트는 Group 2 소속

failover
failover active
```

### 4-3. Failover 검증

```asa
show failover
```

> **A/A Failover 동작 원리**: FW1은 Group 1(c2)의 Active, FW2는 Group 2(c1)의 Active. 한 장비가 장애나도 나머지 장비가 두 그룹 모두를 처리함

<br>

---

## 5. Multi-Context 구성

하나의 물리 ASA를 여러 가상 방화벽(Context)으로 분리

### 5-1. Context 생성 및 인터페이스 할당

```asa
! FW1 System Context
context c1
 config-url disk0:/c1.cfg
 allocate-interface g0
 allocate-interface g1
 allocate-interface g2

context c2
 config-url disk0:/c2.cfg
 allocate-interface g0
 allocate-interface g2
```

```asa
! 결과 확인
show context
```

### 5-2. Context c1 인터페이스 설정

```asa
! FW1 — Context c1로 이동
changeto context c1

interface g0
 nameif outside
 security-level 0
 ip address 43.43.5.253 255.255.255.0 standby 43.43.5.254

interface g1
 nameif DMZ3
 security-level 100
 ip address 43.43.3.253 255.255.255.0 standby 43.43.3.254

interface g2
 nameif inside
 security-level 100
 ip address 43.43.2.253 255.255.255.0 standby 43.43.2.254
```

### 5-3. Context c1 라우팅

```asa
route outside 0.0.0.0 0.0.0.0 43.43.5.2            ! 기본 경로 → R2
route inside 150.1.43.0 255.255.255.0 43.43.2.250  ! Inside 내부망
route DMZ3 43.43.0.1 255.255.255.255 43.43.3.1     ! R1 Loopback
```

<br>

---

## 6. ACL 및 라우팅

### ACL — Outside → Inside ICMP 허용

```asa
! Context c1
access-list acl_oi permit icmp any any
access-group acl_oi in interface outside

same-security-traffic permit inter-interface   ! 동일 보안레벨 간 통신 허용
```

```asa
! 검증
show access-list
```

<br>

---

## 검증 명령어

```asa
! 방화벽 모드 확인
show mode

! Failover 상태 확인
show failover

! Context 목록 확인
show context

! 인터페이스 확인
show run interface

! ACL 확인
show access-list

! 라우팅 테이블
show route
```

<br>

## 참고

- GNS3 환경 특성상 일부 ASA 기능 제한
- 팀명: HISTORY
- 팀 구성: 조장 김동진 / 조원 장규혁, 이영훈, 정성현
