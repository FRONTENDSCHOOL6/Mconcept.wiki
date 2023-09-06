---
### 폴더 컨벤션 Folder Convention
---

**📂 api**

- api 관련된 파일들이 구성됨
    - 예시 **🛤️ :**  `pocketbase.js`

**📂 components**

- React를 구성하는 가장 작은 단위인 component를 기반으로 설계
- 공통으로 쓰여질 것을 고려하여, 재사용성을 항상 생각하면서 개발하기📝
    - 예시 **🛤️ :**  `Button.jsx`

**📂 assets/images**

- 해당 페이지에 관련된 이미지가 들어갈 폴더
- 해당 이미지는 각페이지 별 폴더 ➡️ `해당브랜치명`과 + `스네이크케이스` 로 구성된 이미지 파일명을 원칙으로 한다
    - 예시 **🛤️ :**  `main_images`

**📂 assets/images/common**

- 공통 이미지가 들어갈 폴더
- 해당 이미지는`스네이크케이스` 로 구성된 이미지 파일명을 원칙으로 한다
    - 예시 **🛤️ :**  `images`

**📂 hooks**

- 사용자 정의 CustomHook이 구성될 폴더
    - 예시 **🛤️ :**  `useFetchData.js`

**📂 layout**

- UI에 공통적으로 들어가야할 레이아웃 디자인 컴포넌트가 구성될 폴더
    - 예시 **🛤️ :**  `RootLayout.jsx`

**📂 routes**

- `routes/routes.js`로 구성하는것을 원칙으로 하며, 해당 routes 폴더 내에서 `router`가 관리되어야 한다
    - 예시 🛤️ : **** `routes.jsx`

**📂 views**

- 각 페이지별 페이지 컴포넌트가 구성될 폴더
    - 예시 🛤️ :  `Home.jsx`

**📂 store**

- `zustand`에서 전역적으로 상태관리 되어야 할 로직 및 상태들이 구성될 폴더 `store/store.js`에서 전체적으로 전부 관리하는 것을 원칙으로 한다
    - 예시 🛤️ : `store.js`

**📂 styles**

- CSS가 공통적으로 관리될 폴더
    - 예시 🛤️ : `tailwind.css`

**📂 utils**

- 재사용이 가능한 유틸리티 함수가 구성될 폴더
    - 예시 🛤️ : `debounce.js`

**📂 docs**

- .md 파일을 넣어두는 폴더
    - 예시 🛤️ : `pull_request_template.md`

---
### 파일 컨벤션 File Convention
---
**📝 컴포넌트 파일**

- 컴포넌트로 분리된 파일은 PascalCase를 적용한다.
    - 예시 **🛤️ :**  `Header.jsx`

**📝 컴포넌트 이외의 파일**

- 컴포넌트가 아닌 파일은 camelCase 스타일을 적용한다.
    - 예시 **🛤️ :**  `fetchApi.js`

- 스타일 시트 파일(CSS)은 스타일 시트 적용할 파일명과 동일하게 맞춘다.
    - 예시 **🛤️ :**  `Header.css`

- 컴포넌트 폴더의 컨벤션은 PacalCase 으로 작성한다.
    - 예시 **🛤️ :**  `components/Buttons(복수)`
