# 마일드코드 Claude Code 플러그인

유튜브 채널 마일드코드의 영상에서 선물로 드리는 Claude Code 플러그인 모음입니다.
목록과 설명은 [mildcode.me/tools](https://mildcode.me/tools) 에서 볼 수 있습니다.

## 설치

Claude Code 대화창에 붙여 넣으세요. 마켓플레이스 추가는 처음 한 번만 하면 됩니다.

```
/plugin marketplace add mildcodes/claude-plugins
/plugin install <플러그인 이름>@mildcode
```

## 플러그인을 더할 때 (관리용)

플러그인 파일을 이 저장소에 복사하지 않습니다. 원본 저장소를 가리킵니다.
원본을 고치면 설치한 사람이 업데이트할 때 그대로 따라갑니다.

```json
{
  "name": "polaris",
  "source": { "source": "github", "repo": "retemper/polaris" },
  "description": "코드를 쓰기 전에 미션과 스펙부터 세우게 합니다"
}
```

- **설명(`description`)은 한국어 문장으로 씁니다.** 설치 화면에 그대로 보이는 문장입니다.
  Claude Code, 스킬 이름, Twelve-Factor 같은 고유명사는 영어 그대로 둡니다. 원본 저장소의
  설명이 영어 문장이면 여기서는 한국어로 다시 씁니다. 사이트 배포 전 점검은 한국어가 한 글자도
  없는 설명만 막습니다.
- **`name` 은 mildcode.me 에 등록한 플러그인 이름과 같아야 합니다.** 다르면 사이트에
  적힌 설치 명령어가 실패합니다. 이 저장소를 먼저 고치고 푸시한 뒤 사이트에 등록합니다.
