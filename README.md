# claude-skills

직접 만든 Claude Code 스킬을 모아 여러 기기에서 쓰는 저장소의 템플릿. GitHub의 **Use this template**으로 내 계정에 **`claude-skills`**라는 이름(비공개 권장)으로 만들고, 아래의 `YOUR_ID`를 내 GitHub 아이디로 바꾼다. 여러 Mac에서 자동으로 맞추려면 [agent-config-template](https://github.com/heitzes/agent-config-template)도 함께 쓴다.

직접 만든 Claude Code 스킬 모음. 폴더 하나가 스킬 하나이고, 여기서 고친 내용을 커밋해 다른 기기와 주고받는다.

저장소는 `~/dev/claude-skills`에 두고, Claude Code가 개인 스킬을 읽는 `~/.claude/skills`는 그 폴더를 가리키는 심볼릭 링크로 만든다. 저장소가 다른 프로젝트처럼 `~/dev` 아래에 있어야 Orca 같은 도구에서 프로젝트로 등록하고 워크트리를 만들 수 있다. `~/.claude` 안에 두면 숨김 설정 폴더라 그렇게 쓰기 어렵다.

## 스킬을 넣는 법

폴더 하나가 스킬 하나다. 최상위에 `<스킬 이름>/SKILL.md`를 만든다(SKILL.md 형식은 Claude Code 문서의 Skills를 따른다). 처음에는 비어 있다.

## 새 Mac에 설치

GitHub에 로그인돼 있어야 한다(`gh auth login` 뒤 `gh auth setup-git`). 시작하기 전에 Claude Code(Orca 등 Claude Code를 띄우는 앱 포함)를 모두 종료한다. 켜 둔 채로 하면 Claude Code가 옮기는 도중에 `~/.claude/skills/synced`를 다시 만들 수 있다.

먼저 지금 상태를 본다.

```bash
ls -A ~/.claude/skills
```

| 결과 | 할 일 |
|---|---|
| 폴더가 없다는 오류 | 1 → 3 |
| `.git`이 있다 (예전 README대로 이 폴더에 바로 clone한 기기) | 아래 "예전 방식에서 옮기기" |
| 그 밖 (`synced/` 등이 있다) | 1 → 2 → 3 |

**1. 저장소를 받는다.**

```bash
git clone https://github.com/YOUR_ID/claude-skills.git ~/dev/claude-skills
```

**2. `~/.claude/skills` 안의 것을 저장소로 옮기고 폴더를 지운다.**

```bash
mv ~/.claude/skills/synced ~/dev/claude-skills/    # synced/ 말고 다른 폴더가 있으면 그것도
rm -f ~/.claude/skills/.DS_Store
rmdir ~/.claude/skills                             # 비어 있어야 지워진다
```

- `synced/`와 `*/local/`은 `.gitignore`에 있어 저장소에 올라가지 않는다.
- 저장소의 스킬과 이름이 같은 폴더(예: `new-project`)가 있으면 `mv`가 거부한다. 그 폴더는 저장소 밖(예: `~/skills-backup/`)으로 옮기고, 그 안에 `local/`이 있으면 `local/`만 `~/dev/claude-skills/<같은 이름>/local/`로 옮긴다. 저장소 안에 다른 이름으로 두면 같은 이름의 스킬이 두 개가 된다.
- `rmdir`이 `Directory not empty`로 실패하면 3으로 가지 말고 `ls -A ~/.claude/skills`로 남은 것을 확인한다. 폴더가 남은 채 링크를 만들면 링크가 그 폴더 "안에" 생겨 스킬이 읽히지 않는다.

**3. 링크를 만들고 확인한다.**

```bash
mkdir -p ~/.claude
ln -sn ~/dev/claude-skills ~/.claude/skills
readlink ~/.claude/skills
```

`readlink`가 `/Users/<이름>/dev/claude-skills`를 출력하면 된다. 아무것도 출력하지 않으면 `~/.claude/skills`가 아직 실제 폴더라는 뜻이니 2로 돌아간다.

Claude Code를 새로 열면 스킬이 보인다.

### 예전 방식에서 옮기기

`~/.claude/skills`가 저장소 자체인 기기는 폴더를 통째로 옮긴다. `synced/`, `local/`, 커밋하지 않은 수정이 모두 그대로 따라온다.

```bash
cd ~/.claude/skills && git status    # 커밋하지 않은 수정이 있으면 먼저 커밋하고 push
mkdir -p ~/dev
mv ~/.claude/skills ~/dev/claude-skills
ln -sn ~/dev/claude-skills ~/.claude/skills
readlink ~/.claude/skills
```

`~/dev/claude-skills`가 이미 있으면 `mv`가 그 안으로 들어가 버리니, 먼저 없는지 확인한다.

## 고친 내용 주고받기

`agent-config` 저장소의 `install.sh`를 돌린 기기에서는 자동이다. `sync.sh`가 5분마다 이 저장소의 main을 커밋·pull·push 한다(자세한 동작은 `agent-config` README의 "기기 간 자동 동기화"). 자동 동기화를 켜지 않은 기기에서는 직접 한다.

```bash
cd ~/dev/claude-skills
git pull                                  # 다른 기기에서 고친 것 받기
git add <스킬 폴더> && git commit -m "…" && git push    # 여기서 고친 것 올리기
```

## 스킬을 새로 만들 때

`~/dev/claude-skills/<이름>/SKILL.md`를 만든다. `~/.claude/skills`가 이 폴더를 가리키므로 바로 쓸 수 있다. `agent-config`의 자동 동기화가 켜져 있으면 몇 분 안에 커밋·push 되어 다른 기기에도 생긴다. 한 기기에만 둘 스킬은 `.gitignore`의 "한 기기에만 두는 스킬"에 이름을 넣는다.

워크트리에서 고친 스킬은 main에 합치기 전까지 실제로 쓰이지 않는다. Claude Code는 `~/.claude/skills`, 곧 `~/dev/claude-skills`에 지금 꺼내져 있는 파일만 읽는다. 그래서 이 폴더는 main에 두고 쓴다.

기기마다 달라지는 내용(설치 상태, 프로젝트 위치, 쓰는 포트)은 스킬 폴더 안의 `local/`에 둔다. `local/`은 저장소에 올라가지 않는다.

## 저장소에 올라가지 않는 것

| 경로 | 이유 |
|---|---|
| `synced/`, `.trash/` | Claude Code가 계정에서 내려받아 관리하는 기본 스킬 |
| `.gitignore`의 "한 기기에만 두는 스킬" | 한 기기에만 두는 스킬 |
| `*/local/` | 기기마다 따로 두는 메모 |
| `*-workspace/` | 스킬을 시험하며 생기는 작업 폴더 |
