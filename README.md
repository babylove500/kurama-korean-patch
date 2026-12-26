# 야마무라 미사 서스펜스 - 교토쿠라마산장 살인사건 한글패치

<img src="images/cover.jpg" width="480" alt="한글판 표지">

3DO 추리 어드벤처 『山村美紗サスペンス 京都鞍馬山荘殺人事件』(1994, 디스크 2장)의 한글패치입니다.

- 버전: 1.0 (2026년 12월 26일)
- 제작과 번역: AI(Claude)
- 번역 검수, 자막 싱크: 아애수

**패치 파일만 있습니다. 게임 파일은 들어 있지 않으며, 요청하셔도 드릴 수 없습니다.**

## 내려받기

| 디스크 | 패치 파일 |
|---|---|
| 1 | [kurama_disc1_ko.xdelta](https://github.com/babylove500/kurama-korean-patch/raw/HEAD/kurama_disc1_ko.xdelta) |
| 2 | [kurama_disc2_ko.xdelta](https://github.com/babylove500/kurama-korean-patch/raw/HEAD/kurama_disc2_ko.xdelta) |

## 적용 방법

1. xdelta 패치 프로그램(예: [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases))을 준비합니다.
2. 원본 bin 파일과 디스크 번호가 같은 패치 파일을 고릅니다.
3. **Delta Patcher는 설정에서 `Backup original file`을 먼저 켜세요.** 켜지 않으면 원본 bin이 지워지고 한글판으로 바뀝니다. 켜고 적용하면 원본은 남고, 이름 끝에 `PATCHED`가 붙은 새 파일이 생깁니다.
4. cue 파일을 메모장으로 열어, 안에 적힌 bin 파일 이름을 새 파일 이름으로 바꿉니다.
5. 디스크 2도 똑같이 합니다.

`checksum mismatch` 오류가 나오면 원본 파일이 다르거나 디스크 번호가 바뀐 것입니다.

<details>
<summary><b>원본이 chd 파일일 때</b></summary>

패치는 bin 파일에만 적용됩니다. chdman으로 풀고, 패치한 뒤 다시 묶으세요.

```
chdman extractcd -i 원본.chd -o 원본.cue -ob 원본.bin
chdman createcd -i 한글판.cue -o 한글판.chd
```

</details>

<details>
<summary><b>명령어로 적용할 때</b></summary>

xdelta3 3.1.0으로 확인했습니다.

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
| 디스크 1 | `ad8e0643` | `6d48e1e4cb092d5ac477be0611968384` |
| 디스크 2 | `932735c9` | `97d0301a58c75309bbe972925ee361a2` |

</details>

## 알아 둘 점

- RetroArch(Opera 코어)에서 처음부터 엔딩까지 확인했습니다. 3DO 실기에서는 확인하지 못했습니다.
- 레벨 5까지는 디스크 1, 레벨 6부터는 디스크 2입니다. 디스크 1이 끝나면 저장한 뒤 디스크 2로 이어서 하세요.
- 미니게임의 GAME, EXPLAIN, END는 원본 그대로 영어입니다.

## 작업 내역

<img src="images/work.png" width="640" alt="작업 내역">

## 비교 화면

<img src="images/screens.jpg" width="640" alt="원본과 한글판 게임 화면 비교">

<img src="images/pictures.jpg" width="640" alt="그림 속 글자 비교">
