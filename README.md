# 야마무라 미사 서스펜스 - 교토쿠라마산장 살인사건 한글패치

<img src="images/cover.jpg" width="480" alt="한글판 표지">

3DO 추리 어드벤처 『山村美紗サスペンス 京都鞍馬山荘殺人事件』(1994, 디스크 2장)의 한글패치입니다.

- 게임명: 야마무라 미사 서스펜스 - 교토쿠라마산장 살인사건
- 제작자: 제작과 번역 AI(Claude) / 번역 검수, 자막 싱크 아애수
- 플랫폼: 3DO
- 장르: 추리 어드벤처
- 패치 버전: 1.0 (2026년 12월 26일)
- 패치 기반 언어: 일본어
- 한글화 작업에 도움 주신 분: **하스피** 님, **killamax** 님 감사드립니다

**패치 파일만 있습니다. 게임 파일은 들어 있지 않으며, 요청하셔도 드릴 수 없습니다.**

## 내려받기

| 디스크 | 패치 파일 |
|---|---|
| 1 | [kurama_disc1_ko.xdelta](https://github.com/babylove500/kurama-korean-patch/raw/HEAD/kurama_disc1_ko.xdelta) |
| 2 | [kurama_disc2_ko.xdelta](https://github.com/babylove500/kurama-korean-patch/raw/HEAD/kurama_disc2_ko.xdelta) |

## 적용 방법

원본이 chd 파일이라면 먼저 [아래 방법](#chd-파일을-bincue로-바꾸기)으로 bin 파일을 만드세요.

1. [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases)를 내려받습니다.
2. **원본 bin 파일을 다른 곳에 복사해 둡니다.** 패치하면 원본 bin이 한글판으로 바뀝니다.
3. Delta Patcher에서 원본 bin 파일과 디스크 번호가 같은 패치 파일을 골라 적용합니다.
4. bin 파일 이름이 그대로이므로 cue 파일은 고치지 않아도 됩니다.
5. 디스크 2도 똑같이 합니다.

**xdeltaUI를 쓴다면** 결과가 새 파일로 저장됩니다. 다른 폴더에 원본 bin과 같은 이름으로 저장하고, cue 파일을 그 폴더에 복사하세요.

`checksum mismatch` 오류가 나오면 원본 파일이 다르거나 디스크 번호가 바뀐 것입니다.

## CHD 파일을 BIN/CUE로 바꾸기

패치는 bin 파일에만 적용됩니다. [chdman.zip](https://github.com/anzz1/DotUI-X/files/11522389/chdman.zip)을 내려받아 압축을 풀고, 그 폴더에 chd 파일을 넣으세요.

**방법 1. 더블클릭**

`chd2cue.bat`을 더블클릭합니다. 검은 창이 저절로 닫히면 끝입니다. 폴더 안의 chd가 모두 바뀝니다.

**방법 2. 터미널**

폴더 창의 주소 칸에 `cmd`를 치고 Enter를 누른 다음, 아래 명령을 넣습니다. `disc1`은 가지고 있는 파일 이름으로 바꾸세요.

```
chdman extractcd -i "disc1.chd" -o "disc1.cue"
```

같은 폴더에 bin과 cue 파일이 생깁니다. 이 bin 파일에 패치를 적용하면 됩니다.

<details>
<summary><b>패치를 명령어로 적용할 때</b></summary>

xdelta3 3.1.0으로 확인했습니다. 새 파일이 생기므로, cue 파일에 적힌 bin 이름을 새 이름으로 바꿔야 합니다.

```
xdelta3 -d -s "원본 디스크1.bin" kurama_disc1_ko.xdelta "한글판 디스크1.bin"
```

</details>

<details>
<summary><b>파일 확인용 값 (크기, CRC32, MD5)</b></summary>

원본은 일본판 디스크의 bin 파일(섹터 2352바이트, 트랙 1개)이며, Redump에 등록된 것과 같습니다.

| 원본 | 크기 | CRC32 | MD5 |
|---|---|---|---|
| 디스크 1 | 648,928,560 | `b4a0ced8` | `9073cb7fc2d198ad8d9275e477f24092` |
| 디스크 2 | 768,998,160 | `d178e14e` | `5a978f62db8a0c0fe4d9b4cdb4feb592` |

| 적용 결과 | CRC32 | MD5 |
|---|---|---|
| 디스크 1 | `a13a3a84` | `8b15f2a9714767631784ec23f6d0ef4e` |
| 디스크 2 | `1cbdc4d6` | `9719e72fcab7f1e67c972cff5af24a6b` |

</details>

## 알아 둘 점

- RetroArch(Opera 코어)에서 처음부터 엔딩까지 확인했습니다. 3DO 실기에서는 확인하지 못했습니다.
- 레벨 5까지는 디스크 1, 레벨 6부터는 디스크 2입니다. 디스크 1이 끝나면 저장한 뒤 디스크 2로 이어서 하세요.
- 비공식 한글패치이며, 게임 저작권은 원저작권자에게 있습니다. 패치를 적용한 게임 파일은 배포하지 마세요.

## 작업 내역

<img src="images/work.png" width="640" alt="작업 내역">

## 비교 화면

<img src="images/screens.jpg" width="640" alt="원본과 한글판 게임 화면 비교">

<img src="images/pictures.jpg" width="640" alt="그림 속 글자 비교">
