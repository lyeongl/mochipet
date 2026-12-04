<div align="center">
  <img src="gallery/hero.ko.gif" alt="MochiPet" width="100%" />
  <h1><img src="gallery/icon.png" alt="" width="44" align="absmiddle" />&nbsp;MochiPet</h1>
  <p>Claude Code 세션이 진행 중인지, 승인을 기다리는지, 완료했는지를<br>몸짓으로 알려 주는 macOS 바탕화면 펫입니다.</p>
  <p>
    <img alt="License" src="https://img.shields.io/badge/license-MIT-yellow" />
    <img alt="Swift" src="https://img.shields.io/badge/Swift-6.3-F05138?logo=swift&logoColor=white" />
    <img alt="macOS" src="https://img.shields.io/badge/macOS-15%2B-000000?logo=apple&logoColor=white" />
    <img alt="Release" src="https://img.shields.io/github/v/tag/lyeongl/mochipet?label=release&color=6f42c1" />
  </p>
  <p><a href="README.md">English</a> · <b>한국어</b></p>
</div>

---

## 지원하는 AI 도구

- **Claude Code**: 터미널에서 띄운 `claude` CLI. 펫을 누르면 그 세션의 터미널 창이 앞으로 옵니다. (손쉬운 사용 권한 필요) 이름표에 `/rename` 으로 붙인 세션 이름이 나옵니다.
- **Claude Desktop**: Code 탭의 세션. 펫을 누르면 그 세션이 열리고, 이름표에 세션 이름이 나옵니다.

## 기능

- **세션 상태 알림**: 진행 중에는 망치질하고, 권한 승인을 기다릴 때는 `!` 를 띄우고, 턴이 끝나면 꽃가루와 함께 뜁니다. 펫을 누르거나 그 세션을 열어 볼 때까지 계속 뜁니다.
- **세션마다 한 마리**: `/pet on` 을 한 세션마다 펫이 생깁니다. 이름표는 펫에 마우스를 올렸을 때, 펫이 승인을 기다릴 때, 끝나서 뛸 때 머리 위에 뜹니다. 세션이 끝나거나 Claude Desktop 에서 세션을 보관·삭제하면 펫도 사라집니다.
- **세 종류의 도트 펫**: 토끼, 강아지, 고양이에 무늬와 컬러를 입힙니다.
- **혼자 놀기**: 할 일이 없으면 걷고, 자고, 낚시하고, 풍선을 탑니다. 창을 타고 올라가 그 위에 서고, 펫끼리 부딪히기도 합니다.
- **집어서 옮기기**: 펫을 마우스로 끌어서 아무 데나 놓습니다.
- **펫 우클릭**: 종류, 무늬, 컬러를 바꾸고, 색을 섞거나 그 펫을 끕니다.
- **메뉴 막대의 세션 목록**: 발바닥 아이콘을 누르면 세션 목록과 상태가 보입니다. 줄을 누르면 그 세션으로 갑니다.
- **메뉴 막대 조절**: 같은 메뉴에서 펫을 지금 화면으로 모으고, 색을 모두 섞고, 랜덤으로 뽑을 줄을 무늬와 컬러 중에 고르고, 투명도와 크기를 바꾸고, 날지 않게 하거나 모두 숨길 수 있습니다.
- **자동 켜기**: 메뉴 막대에서 "자동 켜기"를 켜 두면, `/pet on` 없이도 세션에 첫 프롬프트를 보낼 때 펫이 켜집니다. `/pet off` 로 끈 세션은 꺼진 채로 둡니다.
- **띄워 두는 세션 목록**: 메뉴 막대의 세션 목록을 작은 창으로 띄워 둡니다. 일반 창처럼 다른 창에 가려지고 Mission Control 에 보입니다. 핀을 누르면 다른 창 위에 고정되고 모든 데스크탑에 따라옵니다. 옮긴 자리와 바꾼 크기는 기억합니다.

## 설치

macOS 전용입니다. 아래가 필요합니다.

- Xcode Command Line Tools (`xcode-select --install`)
- Claude Code 또는 Claude Desktop

터미널에서 아래 명령을 실행합니다.

```bash
claude plugin install mochipet --marketplace lyeongl/mochipet
```

- 새로 여는 세션부터 `/pet on` 을 쓸 수 있습니다. 처음 켤 때는 펫 앱을 빌드하느라 10~20초쯤 걸립니다.
- 훅 5개와 `/pet` 스킬이 플러그인에 들어 있습니다. `~/.claude/settings.json` 은 고치지 않습니다.
- 메뉴는 맥의 첫째 언어가 한국어면 한국어로, 아니면 영어로 나옵니다.

### 업데이트

```bash
claude plugin update mochipet@mochipet
```

업데이트한 뒤에는 아래 순서로 합니다.

1. Claude Desktop 을 완전히 끄고(`Cmd+Q`) 다시 엽니다. 터미널에서는 `claude` 를 끝내고 다시 실행합니다. 열려 있던 세션은 직접 다시 시작하기 전까지 펫 상태가 멈출 수 있습니다.
2. 아무 세션에서 `/pet on` 을 칩니다. 펫 앱이 새 버전으로 뜨고 메뉴 막대에 발바닥 아이콘이 생깁니다.
3. 자동 켜기를 쓰려면 발바닥 아이콘을 눌러 "자동 켜기"를 켭니다. 한 번 켜 두면 유지되고, 다음 업데이트부터는 2번을 건너뛰어도 첫 프롬프트에서 펫이 켜집니다.
4. 터미널에서 `claude` CLI 를 쓴다면 손쉬운 사용 권한을 다시 줍니다. 업데이트하면 펫 앱을 다시 빌드하고, macOS 는 다시 빌드한 앱을 새 앱으로 봅니다.

### 삭제

```bash
claude plugin uninstall mochipet@mochipet
```

- 펫의 상태와 설정(투명도, 크기 등)은 플러그인의 데이터 폴더에 있어서 함께 지워집니다.
- 마켓 등록까지 지우려면 `claude plugin marketplace remove mochipet` 을 실행합니다.

### 1.x 를 썼다면

1.x 는 `git clone` 과 `./install.sh` 로 설치했습니다. 2.x 를 설치하기 전에, 받아 둔 폴더에서 아래 명령으로 예전 설치를 지웁니다. 두 가지가 같이 있으면 훅이 두 번 걸립니다.

```bash
./install.sh uninstall
```

## 사용법

Claude 세션에서 아래 명령을 입력합니다.

| 명령 | 하는 일 |
|---|---|
| `/pet on` | 이 세션의 펫을 켭니다. 종류와 색은 다른 펫과 덜 겹치게 무작위로 정합니다 |
| `/pet on 세션 이름` | 이름표를 정해서 켭니다. 이름을 주지 않으면 세션 이름(터미널에서는 `/rename` 으로 붙인 이름)이 이름표가 됩니다 |
| `/pet kind dog` | 펫 종류를 바꿉니다. `bunny`(토끼), `dog`(강아지), `cat`(고양이)이 있습니다 |
| `/pet color` | 색을 다시 무작위로 뽑습니다 |
| `/pet color pink` | 색을 이름(아래 색 그림 참고)이나 색상환 각도(0~360)로 정합니다 |
| `/pet color default` | 그 종류의 기본 색으로 돌아갑니다 |
| `/pet name 새 세션 이름` | 이름표를 바꿉니다 |
| `/pet off` | 펫을 끕니다 |


## 스크린샷

<table align="center">
  <tr>
    <td align="center" colspan="2" width="33%"><img src="gallery/working.gif" alt="진행 중" width="160" /></td>
    <td align="center" colspan="2" width="33%"><img src="gallery/waiting.gif" alt="승인 대기" width="160" /></td>
    <td align="center" colspan="2" width="33%"><img src="gallery/done.gif" alt="완료" width="160" /></td>
  </tr>
  <tr>
    <th align="center" colspan="2">진행 중</th>
    <th align="center" colspan="2">승인 대기</th>
    <th align="center" colspan="2">완료</th>
  </tr>
  <tr>
    <td align="center" colspan="6"><img src="gallery/idle.gif" alt="노는 중" width="640" /></td>
  </tr>
  <tr>
    <th align="center" colspan="6">노는 중</th>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="gallery/menu.ko.png" alt="메뉴 막대" width="310" /></td>
    <td align="center" colspan="2"><img src="gallery/float.ko.png" alt="띄운 창 (밝은 모드)" width="310" /></td>
    <td align="center" colspan="2"><img src="gallery/float.dark.ko.png" alt="띄운 창 (어두운 모드)" width="310" /></td>
  </tr>
  <tr>
    <th align="center" colspan="2">메뉴 막대</th>
    <th align="center" colspan="2">띄운 창 (밝은 모드)</th>
    <th align="center" colspan="2">띄운 창 (어두운 모드)</th>
  </tr>
  <tr>
    <td align="center" colspan="6"><img src="gallery/context.ko.png" alt="펫 우클릭 메뉴" width="330" /></td>
  </tr>
  <tr>
    <th align="center" colspan="6">펫 우클릭 메뉴</th>
  </tr>
</table>

### 색

![색마다 세운 토끼, 강아지, 고양이. 위는 무늬, 아래는 컬러입니다](gallery/colors.ko.png)

## 개발

그림은 모두 코드(`Sources/Pet.swift`)로 그려서 저장소에 스프라이트 파일이 없습니다.

```bash
./build.sh
```

`MochiPet.app` 을 빌드하고 셀프 테스트를 돌립니다. 통과하면 `selftest ok` 가 찍힙니다.

```bash
./build.sh gallery
```

빌드한 뒤 `gallery/` 의 그림과 GIF 를 같은 그리기 코드에서 다시 뽑습니다. 펫이나 판의 모양을 바꿨을 때 돌립니다.

## 라이선스

[MIT](LICENSE)
