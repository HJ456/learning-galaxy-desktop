# Learning Galaxy Desktop

> 공부한 모든 것이 당신의 우주가 된다.

로컬 퍼스트 학습 우주 앱. 파일을 업로드하면 별이 생기고, 관련 자료끼리 은하를 이루며, 복습 타이밍에 맞춰 별이 깜빡입니다.

## Tech Stack

- **Tauri v2** - 네이티브 데스크탑 래퍼 (Mac/Windows)
- **React 19 + TypeScript** - UI 프레임워크
- **Three.js** - 3D 우주 시각화
- **SQLite** - 로컬 데이터 저장
- **FSRS-5** - 간격 반복 복습 알고리즘
- **Ollama** (선택) - 로컬 AI 자동 분류

## Architecture

```
로컬 퍼스트: 모든 데이터는 사용자 기기에 저장
서버 비용 $0: 무료 사용자는 클라우드 불필요
로컬 AI: Ollama로 자동 분류 (선택 설치)
```

## Getting Started

> 아직 개발 초기 단계입니다.

```bash
# Prerequisites: Node.js 20+, Rust (for Tauri)
npm install
npm run tauri dev
```

## Documents

- [Design Doc](docs/design/design-doc.md) - 프로젝트 디자인 문서

## Related

- [Learning Galaxy Web](https://github.com/HJ456/learning-galaxy) - 기존 웹앱 (Next.js)

## License

MIT
