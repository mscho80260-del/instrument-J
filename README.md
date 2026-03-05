# 🔧 AB PLC MSG PATH 생성기

Allen-Bradley ControlLogix / CompactLogix MSG Instruction Path Generator

> 모바일에서도 쉽게 사용할 수 있는 AB PLC MSG PATH 생성 도구

---

## 📱 바로 사용하기 (GitHub Pages 배포 후)

```
https://[내-아이디].github.io/ab-plc-msg-path/
```

---

## ✨ 주요 기능

| 탭 | 기능 |
|---|---|
| **ENET** | EtherNet/IP MSG PATH 생성 — 랙 슬롯 선택 + IP 입력 |
| **브릿지** | 경유 PLC 통해 다른 랙 CPU 연결 — ENET/CNET/혼합 지원 |
| **CNET** | ControlNet MSG PATH 생성 |
| **MSG설정** | 기종별 MSG Type / Source·Destination 태그 가이드 |
| **에러코드** | MSG 에러코드 검색 + 조치사항 (터치하면 펼쳐짐) |
| **가이드** | PATH 구조 / 브릿지 사용법 설명 |

- 🖥️ AB 1756 랙 UI로 슬롯 직접 선택
- ↔️ A→B / B→A 양방향 PATH 자동 생성
- 🔀 브릿지 경유 최대 3홉 지원 (ENET ↔ CNET 혼합 가능)
- 📋 원터치 복사
- 📱 모바일 완전 최적화 / PWA 홈 화면 추가 가능
- ✈️ 오프라인에서도 동작 (Service Worker)

---

## 🚀 GitHub Pages 배포 방법 (5분 완성)

### 1단계 — 저장소 만들기

1. [github.com](https://github.com) 로그인
2. 우측 상단 **`+`** 버튼 → **New repository**
3. Repository name: `ab-plc-msg-path`
4. **Public** 선택 ✅
5. **Create repository** 클릭

### 2단계 — 파일 업로드

저장소 페이지에서 **"uploading an existing file"** 클릭

아래 6개 파일을 **한꺼번에 드래그&드롭**:

```
index.html       ← 메인 앱 (필수)
manifest.json    ← PWA 설정 (필수)
sw.js            ← 오프라인 지원
icon-192.png     ← 앱 아이콘
icon-512.png     ← 앱 아이콘 (대형)
README.md        ← 설명 (선택)
```

**Commit changes** 클릭

### 3단계 — GitHub Pages 켜기

1. 저장소 상단 **Settings** 탭 클릭
2. 왼쪽 메뉴 **Pages** 클릭
3. Source → **"Deploy from a branch"** 선택
4. Branch → **main** / **(root)** 선택
5. **Save** 클릭
6. **1~2분 후** 상단에 URL 표시됨

```
✅ Your site is live at https://[아이디].github.io/ab-plc-msg-path/
```

---

## 📲 스마트폰 홈 화면에 앱으로 추가

### iPhone / iPad (Safari)
1. Safari로 페이지 열기
2. 하단 **공유 버튼 (□↑)** 탭
3. **"홈 화면에 추가"** 탭
4. 이름 확인 후 **추가** 탭

### Android (Chrome)
1. Chrome으로 페이지 열기
2. 우측 상단 **⋮** 메뉴
3. **"홈 화면에 추가"** 또는 **"앱 설치"** 탭

> 설치 후에는 인터넷 없이도 사용 가능합니다.

---

## 🗂️ 지원 기종

| 기종 | MSG Type |
|---|---|
| ControlLogix / CompactLogix | CIP Data Table Read/Write |
| PLC-5 | PLC5 Typed Read/Write |
| SLC 500 / MicroLogix | SLC Typed Read/Write |
| PLC-3 | PLC3 Typed Read/Write |
| PLC-2 | PLC2 Unprotected Read/Write |

---

## 📋 PATH 구조 요약

**직접 연결 (ENET):**
```
1,[내 ENET Slot],2,[상대방 IP],1,0,2,[CPU Slot],1,[CPU Slot]
```

**브릿지 경유 (1홉):**
```
1,[내 슬롯],2,[경유IP],1,0,2,[경유출력슬롯],2,[목적지IP],1,0,2,[CPU],1,[CPU]
```

---

## 📄 License

MIT License — 자유롭게 사용, 수정, 배포 가능합니다.
