# ide-page-design-catalog

[简体中文](#简体中文) | [English](#english) | [日本語](#日本語) | [한국어](#한국어)

自研 IDE / 代码编辑器的用户可见页面规范。A page specification for in-house IDEs. 自社開発 IDE のページ仕様。자체 개발 IDE 페이지 규격.

---

## 简体中文

自研 IDE / 代码编辑器的用户可见页面规范：54 页全集、位置与出现时机、五态矩阵、布局与断点、对标 VS Code / IntelliJ IDEA / Xcode 的取法与裁定、版本规则。

### 内容

- 54 页（45 张常备页 + 9 张条件页），逐页给出位置、出现时机、含义、设计思路
- 三方对标：结构差异、逐页对照、独有能力清单、15 条冲突裁定
- 布局区与容器：主侧栏 / 副侧栏、分屏组、多窗口、Zen
- 尺寸与断点、页面状态矩阵、入口与快捷键、焦点与键盘顺序
- 流转闭环，构建记录，页面生命周期与新增 / 废弃评审条件
- 版本规则：Beta 0.0.1 Build(1) → Alpha 0.1.X → Release 1.X.X

### 用法

把整个目录放进 `skills/` 下，目录名保持 `ide-page-design-catalog`。

`SKILL.md` 的 frontmatter 必须保持六行结构：第 1 行 `---`，第 2 行 `name:`，第 3 行空行，第 4 行 `description:`，第 5 行 `---`。不要对该文件执行编辑器的「格式化文档」，会把分隔线改成 `***` 并使 skill 无法加载。

---

## English

An in-house IDE or code editor needs a defined set of user-visible pages. This repository specifies all of them: the full set of 54 pages with placement and trigger timing, a five-state matrix, layout regions and breakpoints, benchmarked against VS Code, IntelliJ IDEA and Xcode with conflict rulings, plus version rules.

### Contents

- 54 pages (45 standard pages plus 9 conditional pages), each with placement, trigger timing, meaning and design rationale
- Three-way benchmark: structural differences, page-by-page comparison, unique capabilities, 15 conflict rulings
- Layout regions and containers: primary and secondary sidebars, split groups, multi-window, Zen
- Sizing and breakpoints, page state matrix, entry points and shortcuts, focus and keyboard order
- Flow closure, build records, page lifecycle and criteria for adding or retiring a page
- Version rules: Beta 0.0.1 Build(1) → Alpha 1.0.X → Release 1.X.X

### Usage

Place the whole directory under `skills/`, keeping the directory name `ide-page-design-catalog`.

The frontmatter of `SKILL.md` must keep its six-line shape: line 1 `---`, line 2 `name:`, line 3 blank, line 4 `description:`, line 5 `---`. Never run the editor's format-document command on this file; it rewrites the delimiters as `***` and the skill stops loading.

---

## 日本語

自社開発 IDE / コードエディタに必要なユーザー可視ページの仕様です。54 ページの全体像、配置場所と表示タイミング、5 状態マトリクス、レイアウト領域とブレークポイント、VS Code / IntelliJ IDEA / Xcode との比較と 15 項目の衝突裁定、そしてバージョン規則を収録しています。

### 収録内容

- 54 ページ（常設 45 ページ＋条件付き 9 ページ）。各ページの配置場所、表示タイミング、意味、設計意図を記載
- 三者比較：構造の差異、ページ単位の対照、独自機能の一覧、15 項目の衝突裁定
- レイアウト領域とコンテナ：メイン／サブサイドバー、分割グループ、マルチウィンドウ、Zen
- サイズとブレークポイント、ページ状態マトリクス、入口とショートカット、フォーカスとキーボード順序
- 遷移の閉ループ、ビルド記録、ページのライフサイクルと追加・廃止の審査条件
- バージョン規則：Beta 0.0.1 Build(1) → Alpha 1.0.X → Release 1.X.X

### 使い方

ディレクトリごと `skills/` の下に置いてください。ディレクトリ名は `ide-page-design-catalog` のままにします。

`SKILL.md` の frontmatter は 6 行の構成を保つ必要があります。1 行目が `---`、2 行目が `name:`、3 行目が空行、4 行目が `description:`、5 行目が `---` です。このファイルにエディタの「ドキュメントのフォーマット」を実行しないでください。区切り線が `***` に書き換えられ、skill が読み込まれなくなります。

---

## 한국어

자체 개발 IDE / 코드 편집기에 필요한 사용자 노출 페이지 규격입니다. 54개 페이지 전체, 배치 위치와 표시 시점, 5가지 상태 매트릭스, 레이아웃 영역과 브레이크포인트, VS Code / IntelliJ IDEA / Xcode 대비와 15개 충돌 판정, 그리고 버전 규칙을 담았습니다.

### 수록 내용

- 54개 페이지(상시 45개 + 조건부 9개). 각 페이지의 배치 위치, 표시 시점, 의미, 설계 의도를 제시합니다.
- 3자 비교: 구조 차이, 페이지별 대조, 고유 기능 목록, 15개 충돌 판정
- 레이아웃 영역과 컨테이너: 기본/보조 사이드바, 분할 그룹, 다중 창, Zen
- 크기와 브레이크포인트, 페이지 상태 매트릭스, 진입점과 단축키, 포커스와 키보드 순서
- 흐름 폐쇄, 빌드 기록, 페이지 수명 주기와 추가·폐기 심사 조건
- 버전 규칙: Beta 0.0.1 Build(1) → Alpha 1.0.X → Release 1.X.X

### 사용 방법

디렉터리 전체를 `skills/` 아래에 넣습니다. 디렉터리 이름은 `ide-page-design-catalog` 그대로 유지합니다.

`SKILL.md`의 frontmatter는 6줄 구조를 유지해야 합니다. 1번째 줄 `---`, 2번째 줄 `name:`, 3번째 줄 빈 줄, 4번째 줄 `description:`, 5번째 줄 `---`입니다. 이 파일에 편집기의 "문서 서식" 기능을 실행하지 마십시오. 구분선이 `***`로 바뀌면 skill이 로드되지 않습니다.

---

## 许可 / License

MIT, Copyright (c) 2026 Xino.

- 许可全文 / full text: `LICENSE`
- 署名与来源 / attribution: `ATTRIBUTION.md`
- 作者信息 / authors: `AUTHORS.md`

Based on ide-page-design-catalog by Xino
https://github.com/KimShenwei/ide-page-design-catalog
