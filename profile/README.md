<p align="center">
  <img src="icon.png" width="160" alt="couple-talk 아이콘" />
</p>

<h1 align="center">couple-talk</h1>

<p align="center">둘만 쓰는 작은 데스크톱 메신저와, 바탕화면을 돌아다니는 두 캐릭터</p>

---

서로 다른 곳에서 일하는 두 사람이 가볍게 말을 걸고, 지금 뭐 하는지 보여주고, 하트를 주고받는 앱입니다. 대화는 각자의 PC에서 암호화된 뒤 나가기 때문에 서버 운영자도 내용을 읽을 수 없습니다.

- **종단간 암호화**: 페어링 코드는 서버를 거치지 않고 직접 전달합니다. 서버는 암호문만 중계합니다
- **대화**: 글, 사진, 캐릭터 스티커를 암호화해서 보내고, 읽음 표시와 접속 상태도 보입니다
- **상태와 액션**: 💻 일하는 중, 🗓️ 회의 중 같은 기본 상태에 직접 만든 상태를 더할 수 있습니다. 자리를 비우면 자동으로 표시되고, 하트·콕 찌르기·안아주기도 보낼 수 있습니다
- **바탕화면 캐릭터 둘**: 내 캐릭터와 상대 캐릭터가 화면 아래를 걸어 다니며 상태와 액션에 반응합니다
- **캐릭터 팩**: ChatGPT 같은 이미지 생성기로 만든 캐릭터도 규격대로 넣으면 똑같이 움직입니다. 고른 캐릭터는 암호화돼서 상대 화면에도 보입니다
- **일하면서 쓰기**: 트레이에 두고 새 메시지 알림을 받고, 단축키로 창과 캐릭터를 한 번에 숨깁니다. 한 사람이 여러 PC에서 쓸 수도 있습니다
- **직접 띄우는 서버**: 내용을 모르는 작은 중계 서버를 Docker로 띄울 수 있습니다. 상대가 받은 메시지는 서버에서 바로 지우고, 못 받은 메시지도 7일 뒤 지우는 모드가 있습니다

## 다운로드

[최신 릴리스](https://github.com/couple-talk/couple-talk/releases/latest)에서 macOS(.dmg)와 Windows(.exe, .msi) 설치 파일을 받을 수 있습니다. 아직 코드 서명이 없어 처음 실행할 때 경고가 뜹니다. 여는 방법은 [앱 빌드](https://github.com/couple-talk/couple-talk#앱-빌드)에 있습니다.

## 저장소

| 저장소 | 내용 |
| --- | --- |
| [couple-talk](https://github.com/couple-talk/couple-talk) | 데스크톱 앱(Tauri, Windows·macOS)과 중계 서버(Node, WebSocket, SQLite) |

보안 모델과 막을 수 없는 것은 [README](https://github.com/couple-talk/couple-talk#보안-모델)에, 캐릭터 팩 만드는 법은 [docs/character-pack.md](https://github.com/couple-talk/couple-talk/blob/main/docs/character-pack.md)에, 앞으로의 계획은 [로드맵](https://github.com/couple-talk/couple-talk/issues/13)에 있습니다.

## 만드는 사람

[@seunggulee1007](https://github.com/seunggulee1007) · [@cyeji](https://github.com/cyeji)

코드는 AGPL-3.0입니다. 앱 이름과 캐릭터 이미지는 라이선스와 별개로 저작권자에게 있습니다.
