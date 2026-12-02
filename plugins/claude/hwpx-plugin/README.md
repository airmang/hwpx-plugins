# hwpx-plugin (Claude 디렉터리)

한/글 문서(`.hwpx`, `.hwp`)를 읽고, 문구를 바꾸고, 표의 라벨 칸과 누름틀을 채우고, 새 문서를 만드는 스킬입니다.
결과는 늘 새 `.hwpx` 파일이고, `.hwp`는 읽기만 합니다.

이 플러그인에는 Markdown과 텍스트 문서만 들어 있습니다. 엔진은 대화 중에 코드 실행 환경(claude.ai·Claude 앱)에
PyPI의 [python-hwpx](https://pypi.org/project/python-hwpx/) 7.0.3과
[python-hwpx-automation](https://pypi.org/project/python-hwpx-automation/) 8.0.2를 버전을 고정해 설치해 씁니다.
사용자의 컴퓨터(Claude Code 등)에서는 설치 전에 먼저 묻습니다.

- 문서는 코드 실행 환경 밖으로 보내지 않습니다.
- 줄 바꿈·쪽 넘김 같은 화면 모양은 확인할 수 없으니 결과는 한/글에서 열어 확인해 주세요.
- 미리보기 이미지·PDF, 복잡한 양식 채움·시험지·평가계획은 지원하지 않습니다.
- 한글과컴퓨터와 관련 없는 독립 오픈소스 프로젝트입니다. 라이선스: Apache-2.0
