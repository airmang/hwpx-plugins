---
name: hwpx
description: 한/글 문서(.hwpx·.hwp)를 다룰 때 쓰는 안내 스킬. 첨부한 .hwpx의 글을 읽어 요약·질문 답변을 하고, 편집(칸 채우기·문구 바꾸기·서식·새 문서 만들기)이 필요하면 편집이 되는 hwpx-plugin을 설치하는 방법을 알려 준다. '한글 문서', 'hwpx', '한/글 파일', 가정통신문·공문 같은 한/글 문서 요청이면 이 스킬을 쓴다.
---

# hwpx (안내판)

이 판은 글 읽기만 합니다. 편집 엔진과 MCP 서버는 들어 있지 않습니다.
편집이 되는 hwpx-plugin은 `airmang/python-hwpx-automation` 마켓플레이스에 있습니다.

## 할 일

1. 사용자가 편집을 부탁하면(칸 채우기, 문구 바꾸기, 서식 바꾸기, 새 문서 만들기, `.hwp` 다루기)
   이 판으로는 할 수 없다고 먼저 말하고, 아래 [설치 안내](#설치-안내)를 알려 준다.
2. 사용자가 `.hwpx`의 내용을 묻거나 요약을 부탁하면 아래 [글 읽기](#글-읽기)로 글을 꺼내 답한다.
   이 방법은 표의 칸 구분이나 서식을 살리지 못한다고 함께 알린다.
3. XML을 직접 고쳐 `.hwpx`를 다시 만들지 않는다. 한/글이 열지 못하는 파일이 되기 쉽다.

## 설치 안내

- **claude.ai·Claude 앱**: 사이드바 **플러그인** → **추가** → **마켓플레이스 추가** → **저장소에서 추가**에
  `airmang/python-hwpx-automation`을 넣고 동기화한 뒤, 목록의 **hwpx-plugin**을 추가한다.
  이 안내판(hwpx-plugin, 디렉터리)은 이름이 같으므로 먼저 제거한다.
- **Claude Code**:

  ```
  claude plugin marketplace add airmang/python-hwpx-automation
  claude plugin install hwpx-plugin@hwpx
  ```

자세한 내용: <https://github.com/airmang/python-hwpx-automation#설치>

## 글 읽기

`.hwpx`는 ZIP 안에 XML이 든 파일이다. 본문은 `Contents/section0.xml`, `section1.xml` … 순서로 있다.
코드 실행 도구가 있으면 Python 표준 라이브러리만으로 문단 글을 꺼낸다.

```python
import re
import zipfile
from xml.etree import ElementTree as ET

HP = "{http://www.hancom.co.kr/hwpml/2011/paragraph}"


def hwpx_paragraphs(path):
    """문단마다 글 한 줄. 표 칸 안의 문단은 표가 있는 자리에 이어서 나온다."""
    with zipfile.ZipFile(path) as package:
        sections = [n for n in package.namelist() if re.fullmatch(r"Contents/section\d+\.xml", n)]
        sections.sort(key=lambda n: int(re.search(r"\d+", n).group()))
        for name in sections:
            root = ET.fromstring(package.read(name))
            for paragraph in root.iter(HP + "p"):
                text = "".join("".join(t.itertext()) for t in paragraph.findall(f"{HP}run/{HP}t"))
                if text.strip():
                    yield text


for line in hwpx_paragraphs("문서.hwpx"):
    print(line)
```

- `.hwp`(옛 한/글 형식)는 이 방법으로 읽을 수 없다. 한/글에서 `.hwpx`로 저장해 달라고 하거나 편집이 되는 hwpx-plugin을 안내한다.
- 암호가 걸린 문서, 그림 속 글은 읽을 수 없다.
